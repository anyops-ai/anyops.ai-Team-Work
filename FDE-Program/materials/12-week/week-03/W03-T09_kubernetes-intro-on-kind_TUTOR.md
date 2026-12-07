# W03-T09 · Kubernetes Introduction on kind — TUTOR GUIDE

> Week 3 · Thursday 13:45–14:45 (instruction) and 14:45–17:45 (lab) · Duration: 1 h instruction / 3 h lab · Domain D2 (cloud and DevOps) · Block code DEV
> Learner companion: W03-T09_kubernetes-intro-on-kind_LEARNER.md

## 1. Outcomes

By the end a learner can:

- Explain in plain words why an orchestrator exists, and name two situations where Kubernetes is the wrong choice.
- Name the control-plane and node components and say which one starts containers and which one decides where.
- Write and apply a Deployment, Service, ConfigMap and Secret, and inspect them with `kubectl get/describe/logs/rollout`.
- Say what liveness, readiness and startup probes each do on failure, and why readiness is what makes a rolling update safe.
- State truthfully what a Kubernetes Secret protects (very little by default) and what to do about it.

## 2. Place in the program

- **Prerequisites:** containers (W01-T08, W02-T04) because Kubernetes only runs images; secrets habits (W01-T09); health endpoints and curl (W01-T03). The Thursday morning serverless block (W03-T08) is the contrast: functions versus containers on an orchestrator.
- **Later dependence:** W03-T10 scans the same image and the Kubernetes/Terraform files; the CD topic (W03-T07) used the ECS rolling-deploy idea, which this topic generalises. Week 10 returns to real clusters.
- **Customer link:** the carried Kestrel service is what the lab deploys. The teaching example is a different app (a small nginx page, `notes-web`) so the lab remains the learner's own work. FDE framing: a customer's platform team may already run Kubernetes and expect Deployments, not images.
- **Cost guardrail:** local kind only. EKS is reserved for scheduled windows because of cost [plan W3.3, Judgment: foundation §9.2]. Say this aloud at the start.

## 3. Teaching outline

### 3.1 Why orchestration, and when it is overkill (about 8 min)
- Overview: start from `docker run` and ask five questions it cannot answer (crash at 03:00, scale, release without downtime, config, dead machine). Introduce desired state.
- Key points:
  - Desired state versus actual state, closed by controllers.
  - Kubernetes is not a PaaS: it does not build code or provide a database.
  - Honest cost: concepts, upgrades, on-call for the platform. Overkill for one small service with no platform owner.
- Teaching cue: draw the "you write / cluster keeps" loop. Ask: "what would make you tell a customer not to adopt it yet?"
- Check: Name one workload where ECS Fargate or a function beats Kubernetes, and why.

### 3.2 Architecture at new-grad level (about 10 min)
- Overview: control plane (API server, etcd, scheduler, controller manager) and node components (kubelet, kube-proxy, runtime). Nodes versus Pods.
- Key points:
  - Only the API server talks to etcd; everything else watches the API.
  - Kubelet runs Pods and executes probes. Scheduler only decides placement.
  - Pods are disposable; a replacement has a new name and IP.
- Teaching cue: trace `kubectl apply` of a Deployment through the five hops on the board (API server, Deployment controller, ReplicaSet controller, scheduler, kubelet). Stress there is no "start now" command.
- Check: "Which component notices that a Pod has no node, and which one then starts the container?"

### 3.3 Core objects and labels (about 10 min)
- Overview: Pod, ReplicaSet, Deployment, Service, ConfigMap, Secret, Namespace; ownership chain Deployment, ReplicaSet, Pod.
- Key points:
  - You write Deployments, rarely Pods.
  - Labels and selectors are the glue; a Service with a selector typo has zero endpoints.
  - Namespaces group and make clean-up one command.
- Teaching cue: live demo (instructor machine, kind running before class) of `kubectl get all -n notes-demo` and `--show-labels`.
- Check: "A Service exists, Pods are Running, curl fails. First two commands?"

### 3.4 Declarative YAML and the kubectl loop (about 10 min)
- Overview: files as source of truth; `apply`, `diff`, `delete -f`; the five inspection commands; the debugging ladder (get, describe, logs, endpoints, port-forward).
- Key points:
  - `Running` is not `Ready`; read the READY column.
  - Events at the bottom of `describe` explain most failures.
  - Check `kubectl config current-context` before every apply.
- Teaching cue: apply a manifest with a deliberately wrong image tag and walk the ladder aloud, learners predicting each output before it appears.
- Check: "Where do you look first when a Pod is `ImagePullBackOff`, and why there?"

### 3.5 Probes (about 12 min)
- Overview: three probes, three consequences. This is the highest-value ten minutes of the session.
- Key points:
  - Liveness failure restarts; readiness failure removes from endpoints without restart; startup probe holds the other two off during slow boot.
  - Never put dependency checks in liveness (restart storms).
  - Defaults: period 10, timeout 1, failureThreshold 3.
- Teaching cue: flip readiness on one Pod of the demo (create/remove `/usr/share/nginx/html/ready.html`), show `get pods -w` and `get endpointslices` side by side.
- Check: "The database is down for two minutes. Which probe should fail, and what should happen to traffic?"

### 3.6 Rolling updates (about 8 min)
- Overview: new ReplicaSet scales up while old scales down; `maxSurge` rounds up, `maxUnavailable` rounds down, default 25% each, never both 0.
- Key points:
  - Readiness decides when a new Pod counts as available, so it also gates the rollout.
  - A broken image with a readiness probe stalls the rollout and the old version keeps serving; without it you cause the outage yourself.
  - `rollout status/history/undo`; change the YAML, not the live object.
  - Graceful shutdown can still drop in-flight requests: note it, do not teach it deeply.
- Teaching cue: arithmetic on the board for 3, 6 and 10 replicas. Then roll a broken tag on the demo and watch it stall.
- Check: "replicas 4, maxSurge 1, maxUnavailable 0: maximum Pods and minimum available?" (5 and 4.)

### 3.7 ConfigMaps, Secrets and what base64 means (about 7 min)
- Overview: config outside the image; Secrets are base64-encoded, stored unencrypted in etcd by default.
- Key points:
  - Decode a value live (`base64 --decode`) to remove the mystery.
  - Real protections: RBAC, encryption at rest, external secret stores; and values never in image, ConfigMap or repo.
  - Anyone who can create a Pod in the namespace can read its Secrets.
- Teaching cue: create a Secret from a fake literal, decode it in front of the room. Ask the room what they just proved.
- Check: "Your reviewer says 'it's base64, so it's encrypted.' Reply in two sentences."

### 3.8 kind, the local cluster (about 5 min, then straight into the lab)
- Overview: kind runs nodes as Docker containers; `create cluster`, context `kind-<name>`, `load docker-image`, `delete cluster`.
- Key points:
  - Avoid `:latest` or set `imagePullPolicy`; load images into the cluster or pulls fail.
  - Same tag, new build does not roll Pods: use a new tag per build.
  - Delete the cluster at the end.
- Teaching cue: show `docker ps` with the kind node, then `kind load docker-image`.
- Check: "Why does a freshly built local image give `ErrImagePull` inside kind?"

## 4. Labs and project work linked to this topic

| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W3-L9` Kubernetes intro on kind | 3 | Kestrel service as Deployment + Service + ConfigMap + Secret with probes | Rolling update with zero failed requests under light load; readiness probe gates traffic; secret not in image or ConfigMap |

Evidence to ask for: `kubectl get` and `rollout status` output, the request log or counter showing no failures during the update, `kubectl describe` showing the readiness gating, and a grep or inspection showing the secret is in neither image layers nor the ConfigMap. Local only; EKS is not part of this lab.

## 5. Common misconceptions and stall points

- "Running means working." Show READY 0/1.
- "A Secret is encrypted." It is encoded; stored unencrypted in etcd by default.
- "Liveness and readiness are the same health check." Use the database outage example.
- "The rolling update will protect me from a bad release." Only from Pods that never become Ready, not from wrong business behaviour.
- Selector or label mismatch; wrong kubectl context; image not loaded into kind; `:latest`.
- Not in the plan's stall list for this week (the list covers Terraform, RDS, IAM, API and scope), so expect these Kubernetes-specific stalls: image loading, port-forwarding (needs a second terminal), probe paths that do not exist in the Kestrel service.
- Zero failed requests may fail due to in-flight request cuts at Pod termination; hint at SIGTERM handling and a short preStop delay only on the 25-minute rung of the ladder. [Instructor only: this is general Kubernetes practice, not verified against a page.]

## 6. Checks for understanding

1. *What does the kubelet do that the scheduler does not?* It runs the assigned Pod's containers on its node and executes probes; the scheduler only picks the node.
2. *Why do Services use selectors and not Pod names?* Pods are ephemeral and replaced; labels identify the current set.
3. *Which probe failure restarts a container?* Liveness (and an exhausted startup probe). Readiness only removes the Pod from endpoints.
4. *With maxSurge 25% and maxUnavailable 25% on 10 replicas, bounds?* Up to 13 Pods, at least 8 available (surge rounds up, unavailable rounds down).
5. *Is base64 encryption?* No; reversible without a key.
6. *When is Kubernetes overkill?* One small service, no platform owner, no problem that simpler managed compute does not solve.

## 7. Facilitation notes

- **Pairing:** learners work in pairs or trios on one cluster each; the lab is individual evidence, discussed in the pair.
- **Escalation ladder (0/10/25/40):** at 0 minutes stuck, re-read the error and run `describe`; at 10 minutes ask the pair, then post a written question in the channel (what I expected, what I saw, what I tried); at 25 minutes ask the floating instructor with the `describe` Events output; at 40 minutes the instructor pairs and the stall is logged. Remind the cohort it is fine to ask early and the 40-hour week is a hard line.
- **Pre-stage:** Docker running on every laptop; kind and kubectl installed and a throwaway `kind create cluster` run once beforehand so the node image is cached (first pull is slow and bandwidth-heavy); the Kestrel image tagged and available; confirm the Docker VM has enough memory (kind docs: at least 6 GB, 8 GB recommended for building node images; the prebuilt image is lighter). Verify current kind version from the docs; it moves quickly.
- **Hazards:** wrong kube context (everyone is on kind but check anyway); port 8080 conflicts for port-forward; leftover clusters eating RAM; real secrets pasted into YAML (stop and use a fake value).
- **Cost and safety:** no cloud spend. Insist on `kind delete cluster` at close. Cost note on EKS stays: reserved for scheduled windows.
- **Wellbeing:** do not demo at speed; Kubernetes vocabulary overwhelms quickly. Say "you are not expected to memorise YAML; you are expected to read it and find the answer."
- **Seeded-fault note:** this topic has no seeded fault in the plan.

## 8. Sources

URLs opened while preparing this material:

- https://kubernetes.io/docs/concepts/overview/
- https://kubernetes.io/docs/concepts/overview/components/
- https://kubernetes.io/docs/concepts/workloads/pods/
- https://kubernetes.io/docs/concepts/workloads/controllers/deployment/ (maxSurge, maxUnavailable, defaults, minReadySeconds, progressDeadlineSeconds read verbatim from the later part of the page)
- https://kubernetes.io/docs/concepts/services-networking/service/ (partly truncated)
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/ (truncated; probe semantics and field defaults for readiness/startup are [Unverified] against the exact page text and match standard documentation as relayed by the fetch tool)
- https://kubernetes.io/docs/concepts/configuration/secret/ (Secret precautions verified; the 1 MiB size limit and env-var-versus-volume refresh behaviour are [Unverified])
- https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-kubectl/
- https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/
- https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/
- https://kind.sigs.k8s.io/docs/user/quick-start/ (v0.33.0 was current on the page when read)

Snippet status: no Docker daemon and no kind binary were available locally, so kind and cluster commands are `illustrative`. Tested locally: `kubectl create secret generic ... --dry-run=client -o yaml`, base64 decode, and YAML syntax parse of the example manifest.
