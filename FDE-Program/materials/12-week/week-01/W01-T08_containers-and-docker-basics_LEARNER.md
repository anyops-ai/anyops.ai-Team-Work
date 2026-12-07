# Containers and Docker basics

> Week 1 · Topic W01-T08 · Read before the Thursday 15:45 session and again before the Friday 09:30 lab · About 50 min to read

## What you will learn

- The difference between an image and a container, and why "it works on my machine" mostly stops being true once you ship an image.
- How an image is built from layers, how the build cache decides what to redo, and how to order a Dockerfile so rebuilds take seconds.
- How to read a Dockerfile instruction by instruction and write a sensible one from scratch.
- Why multi-stage builds make images smaller and safer, and how to run as a non-root user.
- What a `.dockerignore` file protects you from, and why secrets never belong in `ENV`, `ARG` or `COPY`.
- What an image vulnerability scan does, what it cannot tell you, and how to read its output.

## Why this matters for a Forward Deployed Engineer

You arrive at a customer with a working service on your laptop. Their platform team asks for "an image we can run in our cluster" and wants to know what is inside, who it runs as, and whether it has known vulnerabilities. If your answer is "I'll zip up the folder", the conversation is over. If your answer is "here is a 90 MB image that runs as an unprivileged user, here is the scan report, here is the Dockerfile you can read in two minutes", you have done in an afternoon what often takes a week of back-and-forth. The same image will later run on AWS container services and in Kubernetes (Weeks 2 and 3); everything in those weeks starts from an image you built here. For Kestrel Freight, whatever service you build will be handed to their operations team as an image.

## Before you start

- You can use a terminal and read a Python file ([W01-T02](W01-T02_shell-git-and-the-pr-loop_LEARNER.md), [W01-T04](W01-T04_python-for-ops-types-pydantic-pytest_LEARNER.md)).
- You know what a port and `curl` are ([W01-T03](W01-T03_linux-and-the-network-from-the-shell_LEARNER.md)).
- You have Docker installed from Monday's toolchain set-up. Check with `docker --version`. Many commands also need the Docker daemon running (on a laptop, Docker Desktop must be started).

Labels: **everything in this chapter is `illustrative`**. The Docker daemon was not running on the machine used to write it, so none of the builds or runs below were executed. The Dockerfile syntax and the instruction behaviour come from Docker's official documentation (links at the end); sizes and outputs are examples of the *shape* of what you will see, not measurements. Always measure your own with `docker images`.

The example service in this chapter is a small, made-up web service called **lockerboard**: it reports how many compartments are free in a parcel-locker bank. It is not the Kestrel service you will containerise in the lab; the ideas transfer directly.

---

## 1. Image versus container

A **container** is an ordinary process (or group of processes) on a computer, started with a restricted view of the system: its own file system, its own process list, its own network. It is not a small virtual machine; it shares the host's operating system kernel. That is why it starts in a fraction of a second and uses little memory. (Isolation uses Linux kernel features; you do not need to know their names this week.)

An **image** is the packaged, read-only file tree plus metadata (which command to run, which user, which port) that a container starts from. The relationship is the one you know from programming:

| | Image | Container |
|---|---|---|
| Analogy | A class, or a recipe | An object, or a cooked meal |
| State | Read-only | Has a thin writable layer on top, which is thrown away when the container is removed |
| Made by | `docker build` | `docker run` (or a platform such as Kubernetes) |
| How many | One | Many, from the same image |
| Lives in | A registry (for example Docker Hub, or AWS's ECR in Week 2) or your disk | Running memory |

```text
  Dockerfile ──docker build──▶ IMAGE ──docker run──▶ CONTAINER (running process)
                                  │                       ▲
                                  └──docker push──▶ REGISTRY ──docker pull──┘
```

Why this matters: when the same image runs on your laptop, in CI and in the customer's cluster, the **dependencies are the same**. The operating-system packages, the Python version and the libraries are inside the image. You have not made the world identical (the kernel and the hardware still differ, as the architecture trap in section 8 shows), but you have removed the biggest source of "it worked on my machine".

## 2. Layers and the build cache

An image is a stack of **layers**. Docker's documentation puts it this way: each instruction in a Dockerfile translates to a layer in your final image. Each layer is a set of file-system changes on top of the layers below it.

The build cache follows one rule from Docker's caching documentation: **if a layer changes, all the layers after it are also affected** and must be rebuilt, even if they would produce the same result. A layer whose instruction and inputs have not changed, with nothing above it changed, is reused from cache.

Here is the classic mistake, using lockerboard (a FastAPI service with a `requirements.txt`):

```dockerfile
# illustrative: slow to rebuild
FROM python:3.12-slim
WORKDIR /app
# layer 3: all source files
COPY . .
# layer 4: depends on layer 3
RUN pip install -r requirements.txt
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

Edit one line of `app/main.py`: layer 3 changes, so layer 4 (the slow dependency install) reruns on every code change.

The fix is to copy the file that changes rarely first:

```dockerfile
# illustrative: fast to rebuild
FROM python:3.12-slim
WORKDIR /app
# layer 3: only changes when dependencies change
COPY requirements.txt .
# layer 4: cached unless layer 3 changed
RUN pip install --no-cache-dir -r requirements.txt
# layer 5: your code, changes often
COPY app ./app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

What a second build looks like after editing only `app/main.py` (shape of BuildKit output, `illustrative`):

```text
 => CACHED [2/5] WORKDIR /app
 => CACHED [3/5] COPY requirements.txt .
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt
 => [5/5] COPY app ./app
```

**Rule of thumb:** order instructions from least often changed to most often changed. Docker's own page does not spell this ordering out as advice; it follows from the invalidation rule.

Two related points:

- **Layers add up.** Deleting a file in a later layer does not shrink the image, because the file still exists in the earlier layer. If you download a 300 MB archive in one `RUN` and delete it in the next, the image still carries it. Do the download, the use and the cleanup in the same `RUN`, or better, use a multi-stage build (section 5).
- **`apt-get update` and `apt-get install` go in the same `RUN`.** Docker's best-practices page says to always combine them; otherwise a cached `update` layer can serve stale package lists to a new `install`.

You can see layers with `docker history lockerboard:dev` (it lists each layer and its size).

## 3. Reading a Dockerfile

A Dockerfile is a recipe of instructions, executed top to bottom. The ones you need in week one:

| Instruction | What it does | Notes |
|---|---|---|
| `FROM image:tag` | Starts a build stage from a base image | Always the first instruction (a build stage can be named: `FROM x AS build`) |
| `WORKDIR /app` | Sets the working directory for later instructions and for the running container | Creates it if missing |
| `COPY src dest` | Copies files from the build context into the image | Prefer `COPY` over `ADD`; Docker's guide says to use `ADD` mainly to fetch a remote artifact |
| `RUN command` | Runs a command at *build time* and saves the result as a layer | Install packages, compile code |
| `ENV KEY=value` | Sets an environment variable in the image | Persists in the image; never for secrets |
| `ARG NAME` | A build-time variable | Also visible in image history; never for secrets |
| `EXPOSE 8080` | Documents the port the app listens on | Does not publish it; `docker run -p` does |
| `USER name` | Sets the user for later instructions and for the running container | Use a non-root user (section 6) |
| `HEALTHCHECK` | Tells Docker how to check the container is healthy | Optional but useful |
| `CMD ["exe", "arg"]` | The default command when a container starts | Use the exec (JSON array) form. Docker's guide says CMD should almost always be used in this form |
| `ENTRYPOINT` | A fixed executable that `CMD` arguments are passed to | Often not needed for simple services |

**Build time versus run time** is the concept learners mix up most. `RUN` happens when you build the image; `CMD` happens when someone starts a container. `ENV` at build time is baked into the image; configuration that changes per environment (a URL, a model name, a secret) should come in at run time.

The **build context** is the folder you give to `docker build` (the final `.` in `docker build -t lockerboard:dev .`). Everything in it can be copied into the image, and the whole thing is sent to the builder, so keep it small and clean (section 7).

### 3.1 A complete simple Dockerfile, read line by line

A Dockerfile comment must start a line with `#`. A `#` after an instruction is *not* a comment; Docker passes it on as part of the instruction's arguments. [Unverified: from the Dockerfile reference; I did not open that page this session.] That is why the comments in this chapter's snippets sit on their own lines, and why the lines below are numbered in the explanation rather than in the file.

```dockerfile
# illustrative
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
EXPOSE 8080
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

1. Start from an official slim Python image. **Pin the tag** (a specific minor version) and, for supply-chain integrity, consider pinning a digest; Docker's best-practices page recommends pinning to a digest for full control. Do not use `latest`: it changes underneath you.
2. All further paths are relative to `/app`.
3. Copy only the dependency list first (cache-friendly, section 2).
4. Install dependencies. `--no-cache-dir` stops pip from storing its download cache in the layer, which keeps the image smaller.
5. Copy the application code last.
6. Documentation that the app listens on 8080.
7. The start command, in exec form. Note `--host 0.0.0.0`: inside a container, an app that listens only on `127.0.0.1` is unreachable from outside the container. This is the most common "my container runs but nothing answers" problem.

Build and run (`illustrative`):

```bash
docker build -t lockerboard:dev .
docker run --rm -p 8080:8080 lockerboard:dev
# in another terminal
curl -s localhost:8080/healthz
```

`-p 8080:8080` publishes container port 8080 on host port 8080 (host side first). `--rm` removes the container when it stops, which keeps your machine tidy.

## 4. Configuration, not baked-in secrets

An image is meant to be copied around: to registries, to colleagues, to a customer. Anything inside it travels with it. Therefore:

- **Never put a secret in the image.** That includes `ENV API_KEY=...`, `ARG TOKEN=...`, and `COPY .env .`. Docker's secrets documentation says build arguments and environment variables are inappropriate for passing secrets to a build because their values persist in the final image. Docker's best-practices page makes a related point about `ENV`: even if you unset a variable in a later layer, it still persists in the layer where it was set.
- **Inject configuration at run time:**

```bash
# illustrative: values come from the shell or an env file kept out of git
docker run --rm -p 8080:8080 -e MODEL -e BASE_URL -e API_KEY lockerboard:dev
```

`-e NAME` with no value passes the variable through from your current shell. In a real deployment the platform injects values from a secrets service (see [W01-T09](W01-T09_secrets-least-privilege-and-the-lethal-trifecta_LEARNER.md)).

- **If a build step genuinely needs a secret** (say, to fetch a private package), use a build secret mount, which does not end up in the image. Docker documents `RUN --mount=type=secret,id=...` in the Dockerfile and `docker build --secret id=...,src=...` on the command line.

**Why this is not paranoia:** anyone who can pull the image can read its layers and its history. `docker history` shows the instructions that built it. A secret in an old layer cannot be removed by a later instruction.

## 5. Multi-stage builds

Many builds need tools that the running service does not: compilers, headers, package managers, test frameworks. If those stay in the final image, it is larger and has more software that can contain vulnerabilities.

A **multi-stage build** uses several `FROM` lines in one Dockerfile. Earlier stages do the building; the final stage copies in only what it needs. From Docker's documentation: "the end result is a tiny production image with nothing but the binary inside", and none of the build tools are included in the resulting image. You can name stages with `AS` and copy between them with `COPY --from=<name>`; you can also stop at a stage with `docker build --target <name>`.

For a Python service, a common pattern is to build the dependencies as wheels in one stage and install from them in the final stage (`illustrative`):

```dockerfile
# ---- stage 1: build wheels (has compilers, may be large) ----
FROM python:3.12-slim AS build
WORKDIR /src
COPY requirements.txt .
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

# ---- stage 2: runtime (small) ----
FROM python:3.12-slim AS runtime
WORKDIR /app
COPY --from=build /wheels /wheels
COPY requirements.txt .
RUN pip install --no-cache-dir --no-index --find-links=/wheels -r requirements.txt \
    && rm -rf /wheels
COPY app ./app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

What to notice:

- Stage 1 can be as messy as it likes; none of its layers are in the final image (unless you copy something in).
- Stage 2 starts again from a clean base. `COPY --from=build` is the only bridge.
- The `rm -rf /wheels` is in the same `RUN` as the install. Because the `COPY --from=build /wheels` happens earlier, the wheels still sit in an earlier layer. For a truly lean result, mount the wheels instead of copying them, or install straight into a virtual environment in stage 1 and copy that directory across. Both are common; pick one and check the size.

The second variant, copying a virtual environment (`illustrative`):

```dockerfile
FROM python:3.12-slim AS build
WORKDIR /src
RUN python -m venv /opt/venv
COPY requirements.txt .
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements.txt

FROM python:3.12-slim AS runtime
COPY --from=build /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
WORKDIR /app
COPY app ./app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

The venv is copied as one directory, so no stray wheel files remain. (A venv copied between images works when both stages use the same base image and Python path, as here.)

**Illustrative size comparison.** The numbers below are *examples of the order of magnitude*, not measurements; run `docker images` yourself.

| Approach | Typical outcome |
|---|---|
| Full-size language image, everything copied | Large (hundreds of MB to over 1 GB) |
| Slim base, single stage | Moderate |
| Slim base, multi-stage, only runtime files | Smaller, and with fewer packages to scan |
| Distroless or minimal base (advanced) | Smallest, harder to debug (no shell) |

Docker's best-practices page says to choose a minimal base image that matches your requirements, so the image stays small and has fewer vulnerabilities. A size target such as "under 200 MB" is a good forcing function for these choices.

## 6. Run as a non-root user

By default, the process inside a container runs as **root** (user ID 0). Root inside a container is not the same as root on the host, but it is more power than a web service needs, and some escapes and misconfigurations make it matter. Docker's guide says: if a service can run without privileges, use `USER` to change to a non-root user.

On a Debian-based image such as `python:3.12-slim`, you create a user and switch to it (`illustrative`):

```dockerfile
FROM python:3.12-slim AS runtime
# a fixed numeric ID
RUN useradd --system --uid 10001 --no-create-home app
WORKDIR /app
COPY --from=build /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY --chown=app:app app ./app
# switch before CMD
USER 10001
EXPOSE 8080
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

Notes:

- A **numeric** `USER` lets platforms (some Kubernetes policies, for example) check that the user is non-root without needing the name to exist.
- Ports above 1024 do not need root. Listen on 8080, not 80.
- The app must be able to read its files and write only where it should. If it needs a writable directory (a cache, `/tmp`), create it and give it to the user; or write to `/tmp`.
- `COPY --chown=app:app` sets ownership at copy time.

Check what you built (`illustrative`):

```bash
docker run --rm lockerboard:dev id
# uid=10001(app) gid=... groups=...
```

If it prints `uid=0(root)`, the `USER` line is missing or in the wrong stage. Remember `USER` applies to the stage it is in: put it in the *final* stage.

## 7. `.dockerignore` and the build context

When you run `docker build .`, Docker sends the whole folder (the **context**) to the builder. Two problems appear if the folder is messy: it is slow, and `COPY . .` can pull things into the image that you never meant to ship: `.git` history, a local `.env`, virtual environments, `__pycache__`, keys, test data.

A `.dockerignore` file at the root of the context, with patterns similar to `.gitignore`, keeps those out (`illustrative`):

```text
.git
.venv
__pycache__/
*.pyc
.env
*.pem
tests/
.pytest_cache/
Dockerfile
```

Two things to check:

- It is a **safety net**, not a substitute for being careful. A secret that is in your working folder and not ignored will be copied by `COPY . .`.
- It also speeds up builds and improves cache hits, because irrelevant file changes (like editing a README) no longer invalidate a `COPY .` layer.

It is good practice to copy specific paths (`COPY app ./app`) rather than everything (`COPY . .`), and to use both.

## 8. Things that go wrong in week one

| Symptom | Likely cause | What to do |
|---|---|---|
| `curl: (7) Failed to connect` or empty reply, but the container is "Up" | App listens on `127.0.0.1` inside the container, or you forgot `-p` | Bind `0.0.0.0`; check `docker ps` for the port mapping |
| Rebuild takes minutes after a one-line change | Source copied before dependencies | Reorder (section 2) |
| Image is huge | Build tools in the final stage; large base; leftover files | Multi-stage; slim base; `.dockerignore` |
| `Permission denied` at start after adding `USER` | App needs to write somewhere owned by root | Create and `chown` the directory, or write to `/tmp` |
| Container exits immediately | The command crashed or finished | `docker logs <container>`; run with `-it ... sh` to explore |
| Works on a Mac laptop, fails on the deployed server with "exec format error" | CPU architecture mismatch (Apple Silicon builds `arm64`; many servers are `amd64`) | Build for the target: `docker build --platform linux/amd64 ...` (documented build option; confirm your target architecture) |
| Ctrl-C does not stop the container | The process is not receiving signals (shell form `CMD`) | Use exec form `CMD [...]` |
| `latest` tag pulled something different today | Moving tag | Pin a version or digest |
| A secret appears in `docker history` | `ENV` or `ARG` or `COPY .env` | Rotate it now (see W01-T09), then fix the Dockerfile |

(`illustrative`: the table is built from Docker's documented behaviours and common experience; verify the platform flag against your Docker version with `docker build --help`.)

## 9. Vulnerability scanning: the concept

Your image contains many packages you did not write: the base operating system's libraries and your Python dependencies. Some of them will have **known vulnerabilities**, published as CVEs (Common Vulnerabilities and Exposures) with a severity such as low, medium, high or critical.

An **image scanner** works in two steps. First it builds a list of what is inside the image (a **Software Bill of Materials**, SBOM). Then it matches that list against a database of known vulnerabilities and reports the matches. Docker describes Docker Scout this way: it builds an SBOM for your images and matches it against a continuously updated vulnerability database. Other scanners (Trivy, covered in Week 3, and Grype among them) follow the same idea.

With Docker Scout's CLI, `docker scout cves` takes an image (or, if you omit it, the most recently built image). Documented options include `--only-severity` (filter by severity such as critical), `--exit-code` (return exit code 2 when vulnerabilities are found, which is how a CI job fails) and `--format` (default is a per-package list; others include `sarif` and `markdown`). Example shape (`illustrative`):

```bash
docker scout cves --only-severity critical,high lockerboard:dev
```

Docker notes that its Personal plan includes a limited number of repositories, so check what your account allows. The lab will tell you which scanner you use.

How to read a scan result:

| Observation | What it means | What you do |
|---|---|---|
| Many findings in the **base image** | The base OS packages are old or large | Choose a newer, slimmer base; rebuild to pick up patches |
| Findings in **your dependencies** | A library has a known issue | Upgrade the library; check if a fixed version exists |
| A finding marked "not fixed" / no fix available | Nothing to upgrade to yet | Judge exposure; document; revisit. Do not hide it |
| Zero critical findings today | The database knows no critical issue *now* | Rescan on a schedule: new vulnerabilities are published daily |
| A critical finding in a package your service never uses | Real but low practical risk | Remove the package (smaller image) rather than argue |

What a scan **cannot** tell you:

- Whether your own code is secure. A scanner looks at packages, not logic.
- Whether a vulnerability is actually *reachable* in your service. Triage is a human judgment.
- Anything about vulnerabilities published after the scan. A clean scan is a snapshot.

A good habit: put the scan in the pipeline (Week 2) so the result is a gate and not a one-off, and keep images small, which shrinks the list.

## 10. Cost and cleanup

- Docker on a laptop is free to run, but images and stopped containers use disk. `docker images` and `docker ps -a` show them; `docker image prune` and `docker container prune` remove unused ones (read the confirmation prompt; there is also `docker system prune`, which removes more).
- Pushing images to a cloud registry has storage costs; AWS ECR comes in Week 2. Delete test images from any shared registry when you are done.
- Do not leave test containers running on a shared machine; `docker ps` shows what is running.

## Common mistakes and how to avoid them

| Mistake | Why it hurts | Better |
|---|---|---|
| `FROM python:latest` | The base changes without notice | Pin a minor version, consider a digest |
| `COPY . .` before installing dependencies | No cache reuse | Copy dependency files first |
| `ENV API_KEY=...` in the Dockerfile | The secret is in every copy of the image | Run-time injection; build secrets for build needs |
| Running as root | More power than needed | Create a user and set `USER` in the final stage |
| No `.dockerignore` | `.git`, `.env` and caches get copied | Add one; also copy specific paths |
| One giant stage with compilers in it | Big image, large scan surface | Multi-stage |
| Binding to `127.0.0.1` | Unreachable from outside | Bind `0.0.0.0` |
| Shell-form `CMD` | Signals do not reach your app | Exec form |
| Treating a clean scan as "secure" | It is a point-in-time check of packages only | Rescan regularly; review code separately |

## Try it yourself

These exercises are practice, not the graded lab. They need Docker running locally; if you cannot run Docker, do them on paper and compare with a classmate.

1. **Cache experiment.** Write the two Dockerfiles from section 2 for any tiny Python script with a `requirements.txt`. Build each, change one line of code, rebuild. Which layers are cached each time?
   *A good answer:* the "dependencies first" version reuses the install layer; the other reinstalls. You can name the layer that was invalidated and why.
2. **Find the root problem.** Build any image without a `USER` line and run `docker run --rm yourimage id`. Add a non-root user and repeat.
   *A good answer:* first output shows `uid=0(root)`; the second a non-zero uid; you explain which line made the difference and in which stage it must live.
3. **Shrink it.** Take a single-stage Dockerfile and convert it to multi-stage. Compare `docker images` sizes before and after.
   *A good answer:* a smaller image, with a sentence on what was left behind (compilers, caches, wheels). If it is not smaller, find out why (a copied file, a big base).
4. **Leak hunt.** Without running anything, find three mistakes in this Dockerfile: `FROM python`, `COPY . /app`, `ENV OPENAI_API_KEY=KEYEXAMPLE-NOT-REAL`, `RUN apt-get update`, `RUN apt-get install -y gcc`, `CMD python app.py`.
   *A good answer:* unpinned base; secret in `ENV`; `update` and `install` split; shell-form `CMD`; no `USER`; no `.dockerignore` with `COPY .`; and the point that the secret must also be rotated, not just removed.
5. **Read a scan.** A scan reports 12 findings: 9 in base-image packages, 2 in a Python library with a fixed version available, 1 critical with no fix. Write the order you would work in and why.
   *A good answer:* upgrade the library with a fix (cheap, certain), try a newer or slimmer base to remove many base-image findings, then document the unfixed critical with exposure reasoning and a date to recheck.

## Self-check

1. What is the difference between an image and a container?
2. Why does the order of `COPY` and `RUN pip install` matter?
3. What does a multi-stage build leave behind?
4. Why must secrets not be set with `ENV` or `ARG`?
5. What does `.dockerignore` do, and why is it not enough on its own?
6. Why is a numeric `USER` helpful?
7. Name two things a vulnerability scan cannot tell you.
8. A container is "Up" but `curl localhost:8080` fails. Give two likely causes.

<details>
<summary>Answers</summary>

1. An image is a read-only packaged file tree plus metadata; a container is a running instance of it with a writable layer on top.
2. If a layer changes, every layer after it must rebuild. Putting rarely changed files (dependency lists) first keeps the slow install cached.
3. The build tools, caches and intermediate files of earlier stages; only what you copy with `COPY --from` is kept.
4. The values persist in the image layers and history, so anyone with the image can read them; a later instruction cannot remove them from the earlier layer.
5. It excludes files from the build context so they are not copied or sent. It is a safety net, not a replacement for copying specific paths and keeping secrets out of the folder.
6. Platform policies can verify that the user is non-root without the name existing in the image.
7. Any two of: whether your code is secure; whether a vulnerability is reachable; vulnerabilities published after the scan.
8. The port is not published (`-p` missing) or the app binds to `127.0.0.1` inside the container.
</details>

## Glossary

- **Build context:** the folder sent to `docker build`.
- **CVE:** a published identifier for a known vulnerability.
- **Container:** a running, isolated process started from an image.
- **Digest:** a content hash that identifies exactly one image.
- **Image:** a read-only packaged file tree plus metadata.
- **Layer:** the file-system changes made by one Dockerfile instruction.
- **Multi-stage build:** a Dockerfile with several `FROM` stages, keeping only what the last stage copies in.
- **Registry:** a service that stores images (Docker Hub, ECR).
- **SBOM:** Software Bill of Materials, the list of what is in an image.
- **Tag:** a human-readable label on an image (can move).

## Further reading

All URLs below were opened while writing this chapter (2026-12-07).

- https://docs.docker.com/build/building/multi-stage/ : the official multi-stage guide with named stages and `--target`.
- https://docs.docker.com/build/cache/ : how layers and cache invalidation work.
- https://docs.docker.com/build/building/best-practices/ : pinning, minimal bases, `USER`, exec-form `CMD`, `.dockerignore`.
- https://docs.docker.com/build/building/secrets/ : build secrets and why `ARG`/`ENV` leak.
- https://docs.docker.com/scout/ and https://docs.docker.com/reference/cli/docker/scout/cves/ : what Scout is and the options of `docker scout cves`.

## How this connects to your lab

In **W1-L7 (Docker 101, Friday 09:30 to 12:00)** you containerise the Kestrel service as a multi-stage image. The lab asks for a small image, a non-root process, a `docker run` that works from a clean machine, and a scan report with no critical findings. This chapter gives you the concepts and a different example; it does not give you the Kestrel Dockerfile. Plan to read your own image's `docker history`, check `id` inside it, measure its size, and look at a scan before you call it done.
