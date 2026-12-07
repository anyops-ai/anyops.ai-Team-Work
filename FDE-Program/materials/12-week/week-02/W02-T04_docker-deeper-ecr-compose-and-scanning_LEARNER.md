# Docker deeper: multi-stage builds, compose, scanning, and ECR
> Week 2 · Topic W02-T04 · Read before Tuesday 12:00 (skim) and after the lab · About 55 min to read

## What you will learn
- Write a multi-stage Dockerfile that keeps build tools out of the final image.
- Order Dockerfile instructions so the build cache works for you, and explain why a changed layer invalidates everything after it.
- Add a healthcheck to an image and to a compose service, and make a database-dependent service wait for the database to be healthy.
- Describe a Docker Compose file for an application plus Postgres, with named volumes and environment variables.
- Scan an image with Trivy, read the report, and decide what to fix, what to defer and what to suppress with a written reason.
- Create an Amazon ECR repository, authenticate Docker to it, push an image, and explain why tags should be immutable and why `latest` is risky.

## Why this matters for a Forward Deployed Engineer
A customer's operations team asks, "Can you give us something we can run ourselves?" A container image in a registry is the answer that travels: the same bits run on your laptop, in CI, on the customer's servers and in the cloud. But an image is also a supply chain. If your Kestrel Freight exception tracker ships with a 1 GB image containing a compiler, a root user and a known critical vulnerability, the customer's security team will reject it, and they will be right. And if "the image tagged `latest`" silently changed overnight, nobody can answer "what version was running when the Monday KPI broke?" This chapter turns the Week 1 Docker basics into a delivery habit: small images, reproducible builds, scanned before shipping, stored under tags that never change.

## Before you start
- Image versus container, layers, a basic Dockerfile, running as a non-root user (Week 1, W01-T08 `containers-and-docker-basics`).
- AWS accounts, IAM principals, and "no long-lived keys" (Week 1, W01-T06 and W01-T09).
- Users, groups and file permissions inside a container are the same as on any Linux machine (Week 2, W02-T03 `linux-operations-systemd-permissions-logs`).
- Docker Desktop, or Docker Engine, with Compose v2 (`docker compose`, no hyphen) installed. ECR examples need an AWS account; everything else in this chapter works offline.

Snippet labels: `tested locally` = run on my laptop; `illustrative` = not run. My laptop's Docker daemon was not running, so **no image was built or scanned for this chapter**. The one thing I did run was `docker compose config`, which validates and expands a compose file without needing a daemon. Treat Dockerfile, Trivy and ECR examples as illustrative and verify on your own machine. Version numbers, tag names and report output below are examples, not current facts.

---

## 1. Recap: images, layers, registries

- An **image** is a read-only template: a stack of **layers** (file-system changes) plus metadata (default command, environment, exposed port).
- A **container** is a running instance of an image with a thin writable layer on top.
- Each Dockerfile instruction that changes the file system (`RUN`, `COPY`, `ADD`) creates a layer. Layers are cached and shared between images.
- A **registry** stores images. An image reference has the form `registry/repository:tag`, or `registry/repository@sha256:...` when pinned to a **digest**. A **tag** is a human-friendly, *movable* label; a **digest** is a content hash that identifies exactly one image. This distinction runs through the whole chapter.

## 2. Multi-stage builds

### 2.1 The problem
Building software needs compilers, headers, package managers and caches. Running it does not. If you build and run in one stage, all of that stays in the final image: bigger downloads, more packages to patch, a larger attack surface.

### 2.2 The idea
A **multi-stage build** puts several `FROM` instructions in one Dockerfile. Each starts a new stage with its own base image. You copy only what you need from an earlier stage into the final one. The Docker documentation describes the syntax: `FROM ... AS <name>` names a stage, and `COPY --from=<stage>` copies files from it (or from another image). With BuildKit only the stages the target depends on are built, and `docker build --target <name>` stops at a named stage, which is handy for a debug or test stage.

The Docker documentation's own example (Go compiles to one static binary, so the final stage can be nearly empty):

```dockerfile
FROM golang:1.26 AS build
WORKDIR /src
COPY main.go .
RUN go build -o /bin/hello ./main.go

FROM scratch
COPY --from=build /bin/hello /bin/hello
CMD ["/bin/hello"]
```

### 2.3 A Python example for a different service
Our example service is **Pinecone Catalog**, a small web API for a bookshop (imaginary; not the Kestrel lab service). It has `requirements.txt`, an `app/` package and listens on port 8080. Python does not compile to one binary, so the trick is to install dependencies into a virtual environment in a build stage and copy the whole environment across (`illustrative`, not built):

```dockerfile
# syntax=docker/dockerfile:1

# ---- build stage: has pip, may have compilers; discarded after the build ----
FROM python:3.12-slim AS build
WORKDIR /build
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ---- runtime stage: only the venv and our code ----
FROM python:3.12-slim AS runtime
RUN groupadd --system --gid 10001 app && useradd --system --uid 10001 --gid app --no-create-home app
WORKDIR /srv/app
COPY --from=build /opt/venv /opt/venv
COPY app/ ./app/
ENV PATH="/opt/venv/bin:$PATH" PYTHONUNBUFFERED=1
USER app
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import sys,urllib.request; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8080/healthz', timeout=2).status == 200 else 1)"]
CMD ["python", "-m", "app"]
```

Things to notice:
- Two `FROM` lines, two stages. Everything installed by `pip` in `build` that is not copied is gone from the final image.
- The runtime stage creates and switches to a **non-root user** (`USER app`). The Docker best-practices page recommends this when the service does not need privileges, and suggests an explicit UID/GID for determinism. Files copied with `COPY` are owned by root and readable by everyone by default, which is enough for read-only code; give the app write access only to a directory it actually needs.
- Base-image choices change image size: `slim` variants are smaller than full ones; Alpine is smaller still but uses a different C library (musl), which can break some Python wheels; "distroless" images contain no shell or package manager. **[Unverified]** I am giving these from general knowledge and did not check current sizes. Measure with `docker images`.
- The base image tag `python:3.12-slim` is an example. Pin to a version you have checked, and see section 8 about the difference between tags and digests.

### 2.4 Pitfalls
- Copying a virtual environment between images only works when both stages use the **same** Python version and compatible OS libraries. Using the same `FROM python:3.12-slim` in both stages guarantees this here.
- A tool that is needed at runtime (for example `curl` for a healthcheck) is not in a `slim` image unless you install it. That is why the healthcheck above uses Python itself.
- `docker build --target build -t pinecone-catalog:debug .` builds only up to the `build` stage, useful for inspecting what the build stage contains.

## 3. Layer caching: order your instructions

Docker caches each layer and reuses it when the instruction and its inputs have not changed. The Docker cache documentation states the consequence: when a layer changes, **every layer after it must be rebuilt**, even if it would produce the same result.

So put things that change **rarely** first and things that change **often** last. The usual culprit is copying all your source before installing dependencies:

```dockerfile
# BAD ordering (illustrative): any code edit re-runs pip install
COPY . .
RUN pip install -r requirements.txt

# GOOD ordering (illustrative): pip install only re-runs when requirements.txt changes
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ ./app/
```

What a rebuild looks like with BuildKit after you edit one line of application code (illustrative output; exact wording varies by Docker version):

```text
 => CACHED [build 2/4] RUN python -m venv /opt/venv
 => CACHED [build 3/4] COPY requirements.txt .
 => CACHED [build 4/4] RUN pip install --no-cache-dir -r requirements.txt
 => [runtime 5/6] COPY app/ ./app/                      <- the first changed layer; rebuilt
```

Other cache-related habits from the Docker best-practices page:
- **`.dockerignore`**: exclude `.git`, `.venv`, `__pycache__`, test data and local `.env` files from the build context. It uses patterns like `.gitignore`. Without it, `COPY . .` sends everything, changes the layer on every unrelated edit, and may copy secrets into the image.
- **Combine `apt-get update` and `apt-get install` in the same `RUN`**; otherwise a cached stale `update` layer can make later installs fail or fetch outdated packages.
- `docker build --pull` refreshes the base image; `--no-cache` rebuilds every step.
- Never put secrets in `ENV`, `ARG` or `COPY`; they stay in image layers and metadata, and anyone who can pull the image can read them. (Week 1, W01-T09.)

A trade-off to know about: caching speeds up builds but can make you miss security updates in base layers. CI pipelines commonly build with `--pull` on a schedule for this reason.

## 4. Healthchecks

A running container is not the same as a **healthy** service: the process can be up while the app is deadlocked or the database is unreachable. A **healthcheck** is a command Docker runs periodically inside the container.

From the Dockerfile reference, `HEALTHCHECK` options and defaults:

| Option | Default | Meaning |
|---|---|---|
| `--interval` | 30s | Time between checks |
| `--timeout` | 30s | A check taking longer counts as failed |
| `--start-period` | 0s | Start-up grace time; failures here do not count toward retries |
| `--start-interval` | 5s | Check frequency during the start period (needs Docker Engine 25.0 or later) |
| `--retries` | 3 | Consecutive failures before the container is `unhealthy` |

The command's **exit code** is the signal: `0` = healthy, `1` = unhealthy, `2` is reserved (do not use). Container health states are `starting`, `healthy` and `unhealthy`.

The command should exercise something real but cheap, such as an HTTP `/healthz` endpoint that checks the app can reach its dependencies. Because slim images often lack `curl`, a Python one-liner works. I tested this exact check logic against a local HTTP server:

```text
# tested locally (Python 3.10, against a throwaway local HTTP server)
python -c "import sys,urllib.request; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:PORT/healthz', timeout=2).status == 200 else 1)"
server answering 200  -> exit code 0
server not running    -> exit code 1   (the connection error is an unhandled exception, which exits 1)
```

Inspect health with `docker ps` (the STATUS column shows `(healthy)`) or `docker inspect --format '{{json .State.Health}}' <container>`. **[Unverified]** I did not run `docker inspect` here; the `--format` expression is a standard Go template but check on your machine.

Important: plain Docker only **records** health. It does not restart an unhealthy container by itself. Orchestrators (Compose with `depends_on`, ECS, Kubernetes) act on it. You will see this again with load-balancer health checks in W02-T11.

## 5. Docker Compose for an app plus Postgres

**Compose** describes a multi-container application in one YAML file and starts it with one command. It is ideal for local development and for demonstrating "this runs on a clean machine". It is not a production orchestrator.

This file is for the Pinecone Catalog example (service name, database name, ports are invented). I validated its syntax with `docker compose config`, which parses and expands the file without needing a running daemon (`tested locally`: expanded correctly with a `.env` present, and refused with `required variable DB_PASSWORD is missing a value` when absent). The images were not pulled or run.

```yaml
# compose.yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: catalog
      POSTGRES_PASSWORD: ${DB_PASSWORD:?set DB_PASSWORD in .env}
      POSTGRES_DB: catalog
    volumes:
      - dbdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U catalog -d catalog"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s

  api:
    build: .
    image: pinecone-catalog:dev
    environment:
      DATABASE_URL: postgresql://catalog:${DB_PASSWORD}@db:5432/catalog
    ports:
      - "8080:8080"
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import sys,urllib.request; sys.exit(0 if urllib.request.urlopen('http://localhost:8080/healthz', timeout=2).status == 200 else 1)"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 10s

volumes:
  dbdata:
```

And a `.env` file next to it (never committed; add it to `.gitignore`):

```text
DB_PASSWORD=change-me-local-only
```

What to notice, line by line:
- **Service names are hostnames.** Compose puts the services on a shared network, so the API reaches the database at host `db`, port 5432, not `localhost`. (`localhost` inside the `api` container is the `api` container.)
- **`depends_on` with `condition: service_healthy`.** By default, the Compose documentation says, Compose "does not wait until a container is ready, only until it's running." Postgres takes seconds to initialise; without this condition the API may start first and crash. `service_healthy` makes Compose wait until the database's healthcheck passes.
- **`pg_isready`** is the Postgres-supplied tool for the check, and `CMD-SHELL` runs the string through a shell.
- **A named volume (`dbdata`)** keeps database files across `docker compose down` (data is removed only with `down -v`). The Postgres image documentation says to mount the data volume at `/var/lib/postgresql/data` for PostgreSQL 17 and earlier, and that from PostgreSQL 18 the layout changed (the volume moved to `/var/lib/postgresql`). Always check the image's page for the version you pin, because a wrong mount path can silently fail to persist data.
- **`POSTGRES_PASSWORD` is required** by the image and must not be empty. The `POSTGRES_USER`, `POSTGRES_DB` variables take effect only when the data directory is empty (first start); changing them later does nothing to an existing database.
- **`${DB_PASSWORD:?message}`** makes Compose fail fast with a message if the variable is missing, instead of starting with a blank password.
- **Secrets caveat.** The Compose documentation advises against passing sensitive data through environment variables and points to Compose secrets. A `.env` file with a throwaway local password is fine for development; real credentials come from a secret store (Week 1, W01-T09).
- The `api` service both `build`s the image and names it with `image:`, so `docker compose build` produces `pinecone-catalog:dev`, ready to be tagged for a registry.

Everyday commands (illustrative):

```bash
docker compose config            # validate and print the fully expanded file (works without a daemon)
docker compose up -d --build     # build if needed, start in the background
docker compose ps                # shows state and health of each service
docker compose logs -f api       # follow one service's logs
docker compose down              # stop and remove containers and the network (keeps named volumes)
docker compose down -v           # ... and delete the named volumes (wipes the database)
```

**The clean-machine test.** "It works on my machine" is not evidence. To check reproducibility, run on a machine (or fresh directory and a fresh Docker context) with no cached images, with only the files you would give a colleague: `git clone`, create `.env`, `docker compose up -d --build`, wait for health, call the API. If that needs a hidden step, document or automate it.

## 6. Scanning images with Trivy

### 6.1 What a scanner does and does not do
An **image scanner** unpacks an image, inventories installed packages (operating-system packages like `libssl`, and language packages like Python wheels), and compares them against vulnerability databases of published **CVEs** (Common Vulnerabilities and Exposures, public IDs for known flaws). It reports which packages have known vulnerabilities, how severe, and in which version the vendor fixed them. It does **not** prove you are exploitable, and it cannot find unknown flaws in your own code.

**Trivy** is an open-source scanner. For OS packages it uses advisories from the OS vendor (for example Debian or Red Hat), because vendors often backport fixes; for language packages it uses sources such as the GitHub Advisory Database. Trivy downloads and caches its databases automatically (Trivy docs).

### 6.2 Commands
These come from the Trivy documentation (illustrative; Trivy was not installed on my machine):

```bash
trivy image pinecone-catalog:dev                         # vulnerabilities and secrets by default
trivy image --scanners vuln pinecone-catalog:dev         # vulnerabilities only
trivy image --severity HIGH,CRITICAL pinecone-catalog:dev
trivy image --ignore-unfixed --severity HIGH,CRITICAL pinecone-catalog:dev
trivy image --format json --output result.json pinecone-catalog:dev
trivy image --exit-code 1 --severity CRITICAL pinecone-catalog:dev   # non-zero exit for CI gates
```

Option facts from the Trivy CLI reference: `--severity` accepts `UNKNOWN,LOW,MEDIUM,HIGH,CRITICAL` (all shown by default); `--ignore-unfixed` shows only vulnerabilities that have a fix; `--scanners` takes `vuln,misconfig,secret,license` (default `vuln,secret`); `--format` defaults to `table`, with `json`, `sarif` and others; `--exit-code` is described as "specify exit code when any security issues are found". I did not verify how `--exit-code` interacts with `--severity` beyond that sentence, so confirm in your CI: run it once with a known-bad image and check `echo $?`.

### 6.3 Reading a report
Trivy's table output has columns Library, Vulnerability, Severity, Status, Installed Version, Fixed Version and Title, and a summary line like "Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 1, HIGH: 0, CRITICAL: 0)". Here is an **illustrative** report (package names real, CVE identifiers deliberately fake placeholders so you do not mistake them for real findings):

```text
pinecone-catalog:dev (debian 12.x)
Total: 3 (HIGH: 1, CRITICAL: 1, MEDIUM: 1)

┌───────────┬────────────────┬──────────┬──────────┬───────────────────┬───────────────┬────────────────────────────┐
│  Library  │ Vulnerability  │ Severity │  Status  │ Installed Version │ Fixed Version │           Title            │
├───────────┼────────────────┼──────────┼──────────┼───────────────────┼───────────────┼────────────────────────────┤
│ libexpat1 │ CVE-2099-0001  │ CRITICAL │ fixed    │ 2.5.0-1           │ 2.5.0-1+deb12u2│ example: memory corruption │
│ zlib1g    │ CVE-2099-0002  │ HIGH     │ affected │ 1:1.2.13          │               │ example: crafted input DoS │
│ perl-base │ CVE-2099-0003  │ MEDIUM   │ will_not_fix │ 5.36.0-7      │               │ example: ...               │
└───────────┴────────────────┴──────────┴──────────┴───────────────────┴───────────────┴────────────────────────────┘
```

How to read each column:
- **Library / Installed Version**: which package is in your image. Language packages appear in a separate table per ecosystem file (for example a `requirements.txt` or a site-packages path).
- **Vulnerability**: the CVE or advisory ID. Open it; read what conditions make it exploitable.
- **Severity**: Trivy takes severity from the selected data source, preferring vendor ratings; if none, it falls back to the CVSS score bands (Low 0.1-3.9, Medium 4.0-6.9, High 7.0-8.9, Critical 9.0-10.0); if nothing is available it says `UNKNOWN`.
- **Status**: whether a fix exists. Trivy's filtering documentation describes `--ignore-unfixed` as a shorthand for ignoring the statuses `affected`, `will_not_fix`, `fix_deferred` and `end_of_life`. Statuses and their support vary by operating system.
- **Fixed Version**: the version that contains the fix. Blank means no fix is available from the vendor yet.

### 6.4 Triage: what do you do with a finding?
A zero-critical gate is easy to state and takes judgement to meet. A workable order:

1. **Can I just update the base image?** Many OS findings vanish when you rebuild on a newer base (`docker build --pull`). Try this first; it costs nothing.
2. **Is there a Fixed Version?** If it is a language package, bump it in `requirements.txt` and rebuild. If it is an OS package in your own layer, upgrade it.
3. **Is the package needed at all?** Multi-stage builds and slimmer bases remove entire packages (and their findings). If a build tool shows up in the runtime image, your multi-stage build is not doing its job. **The scan report is a teacher.**
4. **No fix exists.** Decide: is the vulnerable code reachable in your service? Can you switch to a different base distribution where it is fixed? If you accept the risk, suppress it with a **written reason and an expiry date**.
5. **Never suppress to make a gate green without a reason.** Suppressions are a documented risk decision, not a silencer.

Trivy supports a `.trivyignore` file: one finding ID per line, `#` for comments, and an optional expiry in the form `exp:YYYY-MM-DD`, per its filtering documentation. For example (illustrative; placeholder ID):

```text
# CVE-2099-0002: zlib issue; only reachable via a path we never expose (we do not decompress user input).
# Owner: platform team. Revisit when base image is updated.
CVE-2099-0002 exp:2027-03-01
```

Remember that a scan is a snapshot: new CVEs are published daily, so an image that scanned clean last month can fail today without any change. That is why registries and CI rescan (next section, and Week 2's CI gates).

## 7. Registries and Amazon ECR

### 7.1 Concepts
A **registry** stores and serves images. **Amazon Elastic Container Registry (ECR)** is AWS's registry. A private registry belongs to your AWS account and Region; inside it you create **repositories**, typically one per image (for example `pinecone-catalog`). Images are addressed as:

```text
123456789012.dkr.ecr.us-east-1.amazonaws.com/pinecone-catalog:2026-12-07-a1b2c3d
|-- account ID -|            |-- region --|   |-- repository --|   |-- tag --|
```

(Account ID `123456789012` is a placeholder.)

### 7.2 Authenticate, tag, push, pull
The ECR "getting started" guide gives these steps (illustrative; needs an AWS account and costs storage while images exist):

```bash
# 1. create a repository (once)
aws ecr create-repository --repository-name pinecone-catalog --region us-east-1

# 2. authenticate Docker to the registry (token is short-lived)
aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

# 3. tag the local image with the registry path, then push
docker tag pinecone-catalog:dev 123456789012.dkr.ecr.us-east-1.amazonaws.com/pinecone-catalog:2026-12-07-a1b2c3d
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/pinecone-catalog:2026-12-07-a1b2c3d

# 4. pull from anywhere you are authenticated
docker pull 123456789012.dkr.ecr.us-east-1.amazonaws.com/pinecone-catalog:2026-12-07-a1b2c3d
```

Notes:
- The username is literally `AWS`; the "password" is the token printed by `get-login-password`, so it is **short-lived**, not a stored secret. Your IAM principal needs `ecr:GetAuthorizationToken` (the guide says so) plus repository push permissions. In CI you will obtain these through OIDC with no long-lived keys (W02-T06).
- You must `docker login` to each registry hostname; if you work with several registries you repeat the step.
- Make the image name inside your compose file or CI configuration match the registry path. A typo in the registry hostname produces an authentication or "repository does not exist" error.

### 7.3 Tags: mutable, immutable, and why `latest` is risky
A tag is a pointer. In a **mutable** repository you can push a different image to the same tag, and the pointer silently moves. The tag `latest` is only a *name* (the default when you give no tag); it does **not** mean "newest". Problems:

- **Unreproducible deployments.** "Deploy `latest`" means different things on different days. Two servers pulling a minute apart may run different code.
- **No rollback target.** If `latest` was overwritten by a bad build, the previous good image no longer has a name to return to.
- **Broken audit trail.** After an incident you cannot say which build ran.
- **Stale caches.** A node that already has `latest` cached may not pull the new one.

The Docker best-practices page says the same thing in general terms: tags like `3.21` are mutable, so the same tag can point to different builds over time; pinning to a **digest** (`image@sha256:...`) guarantees the same image, at the price of opting out of automatic security fixes (so pair it with automated update proposals).

ECR can enforce **tag immutability**. From the ECR documentation: with immutability on, pushing an image with a tag that already exists returns `ImageTagAlreadyExistsException`, and the setting affects all tags (there are also exclusion filters, in which you list tag names or wildcard patterns that are exceptions, such as allowing `latest` to move):

```bash
# illustrative; from the ECR docs
aws ecr create-repository --repository-name pinecone-catalog --image-tag-mutability IMMUTABLE --region us-east-1
aws ecr put-image-tag-mutability --repository-name pinecone-catalog --image-tag-mutability IMMUTABLE --region us-east-1
```

What goes in the tag, then? Something unique per build. Good choices:
- The **git commit SHA** (short form, such as `a1b2c3d`), which ties the image to exact source.
- A **release version** (`1.4.2`) for human-driven releases, where each version is pushed once.
- Optionally a date plus SHA for sortability, as in the example above.

Avoid reusing `dev`, `stable` or `latest` as the thing you deploy. If you want a moving convenience tag for humans, keep it out of the immutable repository, or use exclusion filters deliberately, and never make deployments depend on it. A deployment should record the **digest** it actually ran (`docker inspect`/ECR show it), so rollback is "deploy that digest again".

An important consequence of immutability: CI that re-runs for the same commit and pushes the same tag will **fail** the second time. That is the system working. Decide whether your pipeline should skip the push when the tag exists or build a new tag.

### 7.4 ECR scanning options (concept level)
The ECR documentation (opened) describes two scanning types:
- **Basic scanning**: uses AWS native technology and a CVE database to scan for **operating-system** vulnerabilities. You choose scan on push or manual scans. An image can be scanned once per 24 hours (that includes the scan on push). Results are retrieved with the `DescribeImageScanFindings` API.
- **Enhanced scanning**: integrates with **Amazon Inspector** for automated, continuous scanning of OS **and programming-language package** vulnerabilities, with scan on push or continuous scan. New vulnerabilities update existing results and Inspector emits an event to EventBridge.

The docs add that it is best practice to set scan configuration at the **private registry level** (with repository filters), and that switching between enhanced and basic scanning makes previously established scans unavailable until you switch back. **[Unverified]** I did not find enhanced-scanning pricing on the ECR pricing page; check the Amazon Inspector pricing page before enabling it broadly. Whichever you use, remember that ECR scanning is a second opinion: you still scan in CI **before** pushing, so a vulnerable image never reaches the registry.

### 7.5 Lifecycle policies and cost
ECR bills for storage per GB-month and for data transfer out; transfer in is free, and the pricing page I read showed $0.10 per GB-month in its private-storage example. Check the pricing page for current numbers. Every pushed build stays (and bills) until deleted, so use a **lifecycle policy**: rules that expire images by count (`imageCountMoreThan`) or age (`sinceImagePushed`). The ECR documentation says images expire within 24 hours of meeting the criteria, that rules are evaluated by priority, and that you should use the **lifecycle policy preview** before applying one. With immutable SHA tags, a rule such as "keep the last 30 images" is a sensible default.

### 7.6 Clean-up (every AWS exercise ends here)
```bash
# illustrative: delete one image, or an entire repository and all its images
aws ecr batch-delete-image --repository-name pinecone-catalog --image-ids imageTag=2026-12-07-a1b2c3d --region us-east-1
aws ecr delete-repository --repository-name pinecone-catalog --force --region us-east-1
docker logout 123456789012.dkr.ecr.us-east-1.amazonaws.com
docker compose down -v      # local clean-up: containers, network and the database volume
```
Costs: ECR storage while images exist; nothing runs, so no hourly charge. Never leave AWS access keys on your laptop for this; use the sandbox's temporary credentials.

## Common mistakes and how to avoid them
- **One giant stage.** Compilers and caches ship to production. Use multi-stage builds and check with `docker images` and the scan report.
- **Copying everything before installing dependencies.** Every code edit reinstalls everything. Copy dependency manifests first.
- **No `.dockerignore`.** Huge build contexts, cache churn and leaked secrets.
- **Running as root in the image.** Add a non-root `USER`.
- **Treating `depends_on` as readiness.** Add a healthcheck and `condition: service_healthy`.
- **`localhost` for the database inside Compose.** Use the service name (`db`).
- **Mounting the Postgres volume at the wrong path for your version.** Read the image page.
- **Secrets in the image or in git.** A `.env` file is for throwaway local values only; keep it out of git and out of the build context.
- **Suppressing scan findings without a reason or expiry.**
- **Deploying `latest`.** Use unique, immutable tags (commit SHA) and record the digest.
- **Assuming ECR scanning replaces CI scanning.** Scan before you push as well.

## Try it yourself
1. **Cache reasoning.** Given this Dockerfile order: `FROM`, `COPY . .`, `RUN pip install -r requirements.txt`, `CMD`. You change one comment in `app/main.py`. Which steps rerun, and how would you reorder? A good answer: `COPY . .` is invalidated, so `pip install` reruns too (every layer after a changed one rebuilds); reorder to copy `requirements.txt`, install, then copy the code.
2. **Stage planning.** List what you would keep and what you would leave behind when containerising a Node app that needs `npm run build`. A good answer: build stage with dev dependencies and source; runtime stage with only the built output and production dependencies, non-root user.
3. **Validate a compose file.** Write a compose file for any app plus Postgres with a healthcheck and `service_healthy`, then run `docker compose config` (no daemon needed). Remove the `.env` file and see the failure message from `${VAR:?...}`. A good answer expands cleanly with `.env` present and fails with your message without it.
4. **Read a report.** Using the illustrative table in section 6.3, say what you would do for each of the three rows. A good answer: row 1 (fixed): rebuild on a newer base or upgrade the package; row 2 (no fix, HIGH): assess reachability, consider a different base image, suppress only with reason and expiry if accepted; row 3 (will_not_fix, MEDIUM): document and move on, or switch distribution if policy demands.
5. **Tag policy.** Write a one-paragraph tagging policy for your team's ECR repository. A good answer: immutable repository; tags are commit SHAs (and release versions for releases); no deployment by `latest`; deployments record the digest; lifecycle rule keeps the last N images.

## Self-check
1. What is the benefit of a multi-stage build, and what keyword copies files between stages?
2. Why does editing one source file sometimes re-run `pip install`, and how do you prevent it?
3. What does a Dockerfile `HEALTHCHECK` exit code of 0 versus 1 mean?
4. Why does `depends_on` alone not guarantee the database is ready?
5. In Compose, what hostname does the app use to reach a service called `db`?
6. What are CVE severity, status and fixed version in a Trivy report?
7. What does ECR tag immutability do, and which error appears when you violate it?
8. Why is `latest` risky, and what do you tag with instead?

<details>
<summary>Answers</summary>

1. The final image contains only runtime files, so it is smaller and has fewer packages to patch. `COPY --from=<stage>` copies between stages (stages are named with `FROM ... AS name`).
2. A changed layer invalidates all layers after it. If you `COPY . .` before `pip install`, any change invalidates the install. Copy `requirements.txt` and install first, then copy the source.
3. 0 means healthy; 1 means unhealthy (2 is reserved). After the configured number of consecutive failures (default 3) the container is marked `unhealthy`.
4. By default Compose waits only until the container is running, not until it is ready. Use a healthcheck and `condition: service_healthy`.
5. `db` (the service name), on the container port (5432), not `localhost`.
6. Severity: how serious (from the vendor, or CVSS bands). Status: whether a fix exists (`fixed`, `affected`, `will_not_fix`, and so on). Fixed version: the package version containing the fix, blank if none.
7. It stops an existing tag from being overwritten; pushing an existing tag returns `ImageTagAlreadyExistsException`.
8. `latest` is just a movable name, so deployments are unreproducible, rollback targets disappear and audits fail. Tag with a unique value such as the commit SHA or a release version, and deploy by digest if you can.

</details>

## Glossary
- **Image / layer / container**: read-only template, one file-system change in it, a running instance.
- **Multi-stage build**: a Dockerfile with several `FROM` stages; only the last (or targeted) stage becomes the image.
- **Build cache**: reuse of unchanged layers; a changed layer invalidates later ones.
- **`.dockerignore`**: file listing paths excluded from the build context.
- **Healthcheck**: a command Docker runs to decide whether the container is healthy.
- **Compose**: a tool and file format to run multi-container applications.
- **Named volume**: Docker-managed storage that outlives containers.
- **CVE**: a public identifier for a known vulnerability.
- **CVSS**: a numeric severity score from 0 to 10.
- **Trivy**: an open-source vulnerability, secret and misconfiguration scanner.
- **ECR**: Amazon Elastic Container Registry.
- **Tag / digest**: a movable label for an image / the content hash identifying exactly one image.
- **Tag immutability**: a repository setting that prevents overwriting existing tags.
- **Lifecycle policy**: rules that expire old images automatically.

## Further reading
All opened while writing this chapter.
- Docker, Multi-stage builds: https://docs.docker.com/build/building/multi-stage/ (syntax and `--target`).
- Docker, Build cache: https://docs.docker.com/build/cache/ (invalidation cascades down).
- Docker, Building best practices: https://docs.docker.com/build/building/best-practices/ (pinning, `.dockerignore`, `USER`, apt-get).
- Dockerfile reference, HEALTHCHECK: https://docs.docker.com/reference/dockerfile/#healthcheck (options and defaults).
- Docker Compose, startup order: https://docs.docker.com/compose/how-tos/startup-order/ ; environment variables: https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/
- Postgres official image: https://hub.docker.com/_/postgres (data directory change in 18+, required variables).
- Trivy, container image scanning: http://trivy.dev/latest/docs/target/container_image/ ; filtering and `.trivyignore`: https://trivy.dev/latest/docs/configuration/filtering/ ; reporting: https://trivy.dev/latest/docs/configuration/reporting/ ; vulnerability scanner and severity: https://trivy.dev/latest/docs/scanner/vulnerability/ ; `trivy image` reference: https://trivy.dev/latest/docs/references/configuration/cli/trivy_image/
- ECR, getting started with the CLI: https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-cli.html ; tag immutability: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html ; image scanning: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html and basic scanning: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning-basic.html ; lifecycle policies: https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html ; pricing: https://aws.amazon.com/ecr/pricing/

## How this connects to your lab
In `W2-L4` (Containerise, scan and push to ECR, 3 h) you build an image for a given service, add a compose file with the app plus Postgres, scan the image, and push it to ECR under an immutable tag. The goals are a reproducible build, a working healthcheck, Trivy reporting zero critical findings, and a `compose up` that works on a clean machine. This chapter used a different example service, so you will make the same kinds of decisions on new code: how to stage the build, what to order first for caching, what the scan report is telling you, and what to put in the tag. The plan's advice is "do it manually first, then automate": get the image, scan and push working by hand before Week 2's pipeline automates them. Delete test images and repositories when you finish.
