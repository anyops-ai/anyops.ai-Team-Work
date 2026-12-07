# W02-T04 · Docker deeper: ECR, compose and scanning — TUTOR GUIDE
> Week 2 · Tue (D7) 12:00–12:30 instruction (recap, registries and ECR) + 13:15–14:15 instruction (multi-stage, compose, scanning); 14:15–17:15 lab · 1.5 h instruction / 3 h lab · Domain D2 (DEV block) · Lab W2-L4
> Learner companion: W02-T04_docker-deeper-ecr-compose-and-scanning_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Write a multi-stage Dockerfile with a non-root user and explain what it removes from the final image.
- Order Dockerfile instructions for the build cache and say why a changed layer invalidates later ones.
- Define a healthcheck and a compose file for an app plus Postgres that waits for the database to be healthy.
- Run a Trivy scan, read the report, and triage findings (update base, bump package, remove, or suppress with reason and expiry).
- Create an ECR repository, push an image, and justify immutable tags and avoiding `latest`.

## 2. Place in the program
- Prerequisites: W01-T08 (images, layers, multi-stage basics, non-root, scanning intro), W01-T09 (secrets habits), W02-T03 (users and permissions inside the container).
- Later dependencies: W02-T06 (the Actions pipeline builds and pushes the image to ECR via OIDC), W02-T07 (Trivy and gitleaks as CI gates; seeded critical CVE must fail the build), W03-T03/T04 (ECS pulls from ECR), W03-T10 (Trivy in CI at depth), W03-T09 (Kubernetes uses these images).
- Kestrel Freight: the exception tracker image built here is reused in Weeks 3-4. Teach with the Pinecone Catalog bookshop example, not the lab image.

## 3. Teaching outline

### 3.1 Recap and registries (about 12 min; the 12:00 slot)
Overview: image vs container vs layer; a registry stores images; a tag is a movable label, a digest is a content hash.
- Key points: image reference anatomy (registry/repo:tag or @sha256:digest); ECR private registry per account and Region, repository per image; auth is a short-lived token (`aws ecr get-login-password | docker login --username AWS --password-stdin <registry>`), so no stored keys.
- Cue: draw `123456789012.dkr.ecr.us-east-1.amazonaws.com/pinecone-catalog:<tag>` and label each part.
- Check: "What is the difference between a tag and a digest?"

### 3.2 ECR tags, immutability and why `latest` is risky (about 12 min)
Overview: mutable tags move silently; `latest` is only a name. ECR immutability returns `ImageTagAlreadyExistsException` on an existing tag. Tag with commit SHA or release version.
- Key points: unreproducible deploys, no rollback target, broken audit; record the digest; exclusion filters exist (so "immutable" can have exceptions you configure); re-running CI for the same commit will fail the push by design; lifecycle policies control storage cost (preview first; expiry within 24 h of meeting criteria).
- Cue: ask "which image was running when the Monday KPI broke?" and show how `latest` cannot answer.
- Check: "Why does a second CI run for the same commit fail on an immutable repo, and is that bad?"

### 3.3 ECR scanning options (about 6 min; concept level)
Overview: basic scanning (AWS native, OS packages, on push or manual, one scan per 24 h per image) versus enhanced (Inspector integration, OS and language packages, continuous). Registry-level configuration is recommended.
- Key points: switching types hides earlier scan results until you switch back; enhanced pricing not verified (point to Inspector pricing); registry scanning does not replace scanning in CI before push.
- Cue: show the two options side by side from the ECR docs (see Sources).
- Check: "Which option finds vulnerable Python packages?"

### 3.4 Multi-stage builds (about 15 min; the 13:15 slot)
Overview: several `FROM` stages in one Dockerfile; copy only what you need with `COPY --from`; `--target` stops at a stage.
- Key points: build tools stay out of the runtime image; non-root `USER` with explicit UID/GID; Python pattern: venv in build stage, copied to runtime stage with the same Python version; slim images lack `curl` (so use Python for healthchecks).
- Cue: live-build the Pinecone Catalog image single-stage, then multi-stage; compare `docker images` sizes. Pre-stage the base image pull so the room does not wait on network.
- Check: "What does `COPY --from=build` copy from?"

### 3.5 Layer caching and `.dockerignore` (about 10 min)
Overview: a changed layer invalidates every later layer; order instructions from stable to volatile.
- Key points: copy dependency manifests first; combine `apt-get update` with install; `.dockerignore` keeps `.git`, venvs and `.env` out of the context; never put secrets in `ENV`/`ARG`/`COPY`; `--pull` and scheduled rebuilds for security updates.
- Cue: change one line of code and rebuild twice, with bad and good ordering; show the `CACHED` lines.
- Check: "Which steps rerun after editing one source file in the bad ordering?"

### 3.6 Healthchecks and compose for app + Postgres (about 12 min)
Overview: `HEALTHCHECK` exit 0 = healthy, 1 = unhealthy (defaults 30 s interval, 30 s timeout, 0 s start period, 3 retries). Compose runs app and Postgres on one network; `depends_on` with `condition: service_healthy` waits for the DB's healthcheck.
- Key points: service name is the hostname; named volume persists data, and the Postgres data path differs for 18+ versus 17 and earlier; `POSTGRES_PASSWORD` required; `${VAR:?msg}` fails fast; `docker compose config` validates without a daemon; plain Docker only records health, it does not restart on unhealthy.
- Cue: show the compose file in the learner chapter and run `docker compose config`; then `up`, `ps` and watch `starting` become `healthy`.
- Check: "Why would the API crash on first start without `service_healthy`?"

### 3.7 Scanning with Trivy and reading a report (about 10 min)
Overview: a scanner matches installed packages to CVE databases; report columns: Library, Vulnerability, Severity, Status, Installed Version, Fixed Version, Title.
- Key points: commands `trivy image`, `--severity`, `--ignore-unfixed`, `--format`, `--exit-code`; severity source (vendor first, then CVSS bands, else UNKNOWN); triage order (newer base, bump package, remove the package, assess reachability, suppress with reason and expiry in `.trivyignore`); a clean scan today can fail tomorrow.
- Cue: use the illustrative report with placeholder CVE IDs to practise reading; "the scan report is the teacher" (plan stall point 3: bloat and root users). Do not use real exploitable CVEs in teaching images.
- Check: "A HIGH finding has no Fixed Version. What are your options?"

## 4. Labs and project work linked to this topic
- `W2-L4` Containerise, scan and push to ECR · D2 · 3 h · Deliverable: Image + compose file (app + Postgres) pushed to ECR with an immutable tag.
- Pass criteria (from the plan): Reproducible build; healthcheck works; Trivy shows 0 critical; compose up works on a clean machine.
- Plan teaching note: "Short lecture then lab; 'do it manually first, then automate'."

## 5. Common misconceptions and stall points
- Image bloat and root users (plan stall point 3: "the scan report is the teacher"). Ask the learner to explain the largest rows of the report before changing anything.
- "`latest` means newest." It is a default tag name.
- "`depends_on` waits for readiness." It waits for running only.
- Using `localhost` for the database inside compose.
- Mounting the Postgres volume at the wrong path for the pinned version.
- Treating suppression as a way to turn the gate green. Require reason and expiry.
- Learners without a running Docker daemon or on Apple silicon pulling the wrong architecture (platform); check early. [Unverified] platform behaviour was not tested.
- ECR login errors: wrong region or registry hostname, or missing `ecr:GetAuthorizationToken`.
- Instructor only: the lab's service is separate from the learner chapter's example; do not hand out the lab Dockerfile.

## 6. Checks for understanding
1. Q: Benefit of multi-stage? A: Smaller runtime image without build tools; fewer packages and findings.
2. Q: Why can editing code re-run `pip install`? A: A changed `COPY . .` layer invalidates later layers; copy requirements first.
3. Q: Healthcheck exit codes? A: 0 healthy, 1 unhealthy; 2 reserved.
4. Q: How does the compose app wait for Postgres? A: Healthcheck on `db` plus `depends_on: condition: service_healthy`.
5. Q: What does ECR immutability do? A: Rejects pushes to an existing tag with `ImageTagAlreadyExistsException`.
6. Q: Why not deploy `latest`? A: It moves, so deployments are unreproducible and rollback and audit break; use commit SHA or version, record the digest.

## 7. Facilitation notes
- Pairing: pairs; one builds the image, one runs the scan and reads the report aloud; swap after the first clean scan.
- Escalation ladder: 0 min read the error and the scan report; 10 min ask your pair; 25 min floating instructor with a written question; 40 min instructor drives. Blameless language.
- Pre-stage: Docker running on every machine; base images (`python` slim, `postgres` alpine) pulled in advance; Trivy installed and its database cached (first run downloads it); an ECR sandbox with a repository-creation permission and billing guardrails; short-lived credentials only. I could not run Docker, Trivy or ECR when writing the learner file, so rehearse every command on your image before teaching.
- Hazards: Docker Desktop disk usage; huge build contexts without `.dockerignore`; secrets in `.env` committed by accident; deleting a repository with `--force` removes all images.
- Cost: ECR bills storage per GB-month and data transfer out (the pricing page example showed $0.10 per GB-month for private storage; verify); nothing hourly runs. Tell learners to delete test images and repositories at the end. Immutable tags mean a re-push of the same tag fails: pick a new tag.
- Safety: no long-lived AWS keys on laptops; authenticate with short-lived credentials (`get-login-password`).

## 8. Sources
Opened and read:
- https://docs.docker.com/build/building/multi-stage/, .../build/cache/, .../build/building/best-practices/, https://docs.docker.com/reference/dockerfile/#healthcheck
- https://docs.docker.com/compose/how-tos/startup-order/, .../environment-variables/set-environment-variables/
- https://hub.docker.com/_/postgres
- http://trivy.dev/latest/docs/target/container_image/, https://trivy.dev/latest/docs/configuration/filtering/, .../configuration/reporting/, .../scanner/vulnerability/, .../references/configuration/cli/trivy_image/
- https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-cli.html, .../image-tag-mutability.html, .../image-scanning.html, .../image-scanning-basic.html, .../LifecyclePolicies.html
- https://aws.amazon.com/ecr/pricing/
- Tested locally: `docker compose config` parse/expansion of the compose file (no daemon); the Python healthcheck one-liner against a local server.
- [Unverified]: Dockerfile build, Trivy run, ECR push (not run); enhanced-scanning price; base-image size claims; `docker inspect --format` health expression; Trivy `--exit-code` behaviour with `--severity` beyond the CLI help sentence.
