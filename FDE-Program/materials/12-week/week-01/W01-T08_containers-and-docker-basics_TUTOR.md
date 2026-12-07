# W01-T08 · Containers and Docker basics — TUTOR GUIDE
> Week 1 · Thu 15:45–17:15 (instruction 1.5 h), Fri 09:30–12:00 (lab 2.5 h, W1-L7) · 1.5 h instruction / 2.5 h lab · Domain D2 Cloud & Platform (scanning touches D3) · Block DEV
> Learner companion: W01-T08_containers-and-docker-basics_LEARNER.md

## 1. Outcomes (by the end a learner can…)
- Explain image vs container and why shipping an image removes most "works on my machine" problems.
- Order a Dockerfile so rebuilds are fast, and say why (a changed layer invalidates all later layers).
- Read a Dockerfile instruction by instruction and write a multi-stage one with a non-root `USER` and a `.dockerignore`.
- Keep secrets out of images (`ENV`, `ARG`, `COPY .env`) and inject configuration at run time.
- Run an image scan and say what it can and cannot tell you.

## 2. Place in the program
- **Prerequisites:** W01-T02 (shell, git), W01-T03 (ports, `curl`), Monday's toolchain (Docker installed; daemon running).
- **Later topics:** W01-T09 (a secret baked into an image is a leak path; rotate first), Week 2 W02-T04 (multi-stage depth, compose, scanning, ECR, immutable tags), Week 3 (ECS Fargate behind an ALB, Kubernetes on kind, Trivy in CI). Every later compute topic starts from an image built here.
- **Kestrel Freight:** the Kestrel service built in the week-1 ship is handed to the customer as an image. The lab image is the Kestrel service. **Use a different service in your demos** (the learner chapter uses "lockerboard", a parcel-locker status service) so the lab still asks learners to do the thinking.
- **Hands-on first:** the plan says "worked example, then lab; image scan introduced".

## 3. Teaching outline (90 min instruction)

### 3.1 Image versus container (10 min)
Overview: an image is a read-only packaged file tree plus metadata; a container is a process started from it with a thin writable layer. Not a VM: it shares the host kernel.
- The class/object analogy; one image, many containers; registries.
- Teaching cue: run `docker run --rm hello-style image` (any tiny image) and then `docker ps -a` to show the container is gone with `--rm`. Draw build, push, pull, run.
- Check: where do the Python version and the libraries live when you ship an image?

### 3.2 Layers and the build cache (15 min)
Overview: each instruction makes a layer; if a layer changes, all later layers rebuild. Order from least to most changed.
- Live demo with lockerboard: build the "copy everything first" Dockerfile, change one line, rebuild (slow); reorder (dependencies first), change one line, rebuild (fast, `CACHED`).
- Layers add up: deleting a file later does not shrink the image.
- Teaching cue: ask learners to predict which steps will show `CACHED` before you run it.
- Check: you edit `requirements.txt`; which layers rebuild?

### 3.3 Reading and writing a Dockerfile (15 min)
Overview: `FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `EXPOSE`, `USER`, `CMD`. Build time vs run time. The build context.
- `CMD` in exec form; bind `0.0.0.0`; pin the base tag (consider digest); never `latest`.
- Comments must start a line with `#`; an inline `#` is passed as arguments (a classic copy-paste trap).
- Teaching cue: show a six-line Dockerfile and ask a learner to explain each line aloud; then `docker run -p` and `curl`.
- Check: what is the difference between `RUN` and `CMD`?

### 3.4 Configuration, not baked-in secrets (8 min)
Overview: images travel. Anything in them travels too. Inject configuration at run time; use build secret mounts if a build step needs one.
- `docker history` shows instructions; `ENV`/`ARG` persist in layers (Docker docs).
- Teaching cue: show `docker history` on an image built with an `ENV` containing a fake placeholder key (use `KEYEXAMPLE-NOT-REAL`) and let learners read it. Do not use a real key, ever.
- Check: can a later `RUN unset` remove a secret set by an earlier `ENV`? (No.)
- Link forward: the full secrets story is W01-T09, minutes later.

### 3.5 Multi-stage builds (15 min)
Overview: build in one stage, copy only what you need into a clean final stage. Smaller, fewer packages to scan.
- `FROM ... AS build`, `COPY --from=build`, `--target`.
- Python options: wheels, or a virtual environment copied across (note the leftover-layer subtlety with wheels).
- Honest size talk: measure with `docker images`; do not quote numbers from slides.
- Teaching cue: convert the single-stage lockerboard Dockerfile live and compare sizes.
- Check: what is left behind in stage 1?

### 3.6 Non-root and `.dockerignore` (10 min)
Overview: default is root; a web service does not need it. Create a user, numeric `USER` in the final stage, listen on a port above 1024. `.dockerignore` keeps `.git`, `.env`, caches and keys out of the context.
- Verify with `docker run --rm image id`.
- Teaching cue: add `USER` to the wrong stage, show `id` still says root, fix it.
- Check: why is a numeric `USER` helpful?

### 3.7 Vulnerability scanning concept (10 min)
Overview: a scanner lists what is inside (SBOM) and matches it against a vulnerability database. It reports packages, not logic; it is a snapshot; triage is a human job.
- Reading output: base-image findings vs library findings vs "no fix available".
- Docker Scout `docker scout cves` (options `--only-severity`, `--exit-code`, `--format`) is one tool; the lab names the scanner to use. Trivy arrives in Week 3.
- Teaching cue: scan the lockerboard image and ask learners to sort the findings into "upgrade", "change base", "document".
- Check: name two things a scan cannot tell you.

### 3.8 Lab brief for Friday (7 min)
Restate the W1-L7 pass criteria. Remind: base images pre-pulled, `make verify` should include a Docker check, ask for help with the 0/10/25/40 ladder.

## 4. Labs and project work linked to this topic

| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W1-L7` Docker 101 (D2) | 2.5 | Multi-stage image of the Kestrel service | Image <200 MB, runs as non-root, `docker run` works from a clean machine; scan report shows 0 critical findings |

## 5. Common misconceptions and stall points
- "A container is a lightweight VM." Say: it is a process with an isolated view; same kernel.
- "Deleting the file in the next layer shrinks the image." It does not; use one `RUN` or multi-stage.
- "`EXPOSE` opens the port." It documents; `-p` publishes.
- "My container runs but curl fails." Usually bound to `127.0.0.1` or no `-p`.
- "A clean scan means secure." A snapshot of packages only.
- Apple Silicon vs amd64: an image built on a Mac may not run on an amd64 server ("exec format error"). Discuss `--platform`; confirm the target architecture with the platform owner [Unverified for this cohort's cloud runners].
- Plan stall points that touch this topic: stall point 1 (set-up friction) can recur if Docker Desktop is not running or a base-image pull is slow on shared Wi-Fi. Pre-pull.
- Instructor-only: no seeded fault is attached to W1-L7 in the plan; do not invent one.

## 6. Checks for understanding
1. Image vs container? *Read-only template vs running instance with a writable layer.*
2. Why copy `requirements.txt` before the source? *So the dependency layer stays cached.*
3. What does multi-stage drop? *Build tools and intermediate files of earlier stages.*
4. Why not `ENV API_KEY=...`? *It persists in layers and history; anyone with the image can read it.*
5. How do you check the user a container runs as? *`docker run --rm image id`.*
6. What can a scan not tell you? *Code security, reachability, vulnerabilities published later.*

## 7. Facilitation notes
- **Pairing:** pairs on laptops; swap driver every 20–30 minutes in the lab. One person types, one reads the Docker docs.
- **Ladder:** 0–10 min stuck, you do nothing; 10–25 ask a question ("what does `docker history` show?"); 25–40 hint; 40+ direct help. Log hints and the stall point.
- **Pre-stage:** Docker running on every machine; base images pulled; a tiny sample service for demos that is *not* the Kestrel service; the scanner tool and any login it needs; a sample `.dockerignore`.
- **Cost and safety:** local Docker is free; shared registries cost money (ECR is Week 2). No real keys in demos; remind learners to delete test images from shared registries.
- **Facts that change:** tags and base-image contents (pin and re-measure), scanner plans and limits (Docker's Personal plan limits repositories), and CLI flags. Point to docs.
- **Snippets are untested:** the learner chapter's Docker snippets are `illustrative`; run them yourself before class and correct any drift with your Docker version.

## 8. Sources
Opened 2026-12-07:
- https://docs.docker.com/build/building/multi-stage/
- https://docs.docker.com/build/cache/
- https://docs.docker.com/build/building/best-practices/
- https://docs.docker.com/build/building/secrets/
- https://docs.docker.com/scout/ and https://docs.docker.com/reference/cli/docker/scout/cves/
- [Unverified] The Dockerfile reference (comment rules, `USER`), `docker build --platform`, and the claim that `docker image prune` / `docker container prune` exist were not opened; they are from general knowledge.
- [Unverified] Exact image sizes: the learner file gives orders of magnitude only; the Docker daemon was not running while writing, so no build was run.
