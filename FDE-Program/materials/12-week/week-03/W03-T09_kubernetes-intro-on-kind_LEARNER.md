# Kubernetes Introduction on kind

> Week 3 · Topic W03-T09 · Read before Thursday 13:45 (the instruction hour) and again before the afternoon lab · About 45 min to read

## What you will learn

- Why Kubernetes exists, what problem it solves, and when it is the wrong tool.
- The parts of a cluster (API server, etcd, scheduler, controller manager, kubelet) and the difference between a node and a Pod.
- The core objects you will use every day: Pod, ReplicaSet, Deployment, Service, ConfigMap, Secret, Namespace.
- How declarative YAML and `kubectl apply` work, and the five commands you will use to look at a running system.
- What liveness, readiness and startup probes do, why readiness gates traffic, and how rolling updates use `maxSurge` and `maxUnavailable`.
- What "a Secret is only base64-encoded" really means, and how to run a throwaway local cluster with kind.

## Why this matters for a Forward Deployed Engineer

Imagine a logistics customer whose platform team has already standardised on Kubernetes. You arrive with a small service that you built in week 1 and containerised in week 2. Their onboarding checklist does not say "give us a container image"; it says "give us a Deployment, a Service, a ConfigMap and a probe configuration." If you cannot read those words, you cannot ship into their world, and you cannot debug it at 16:30 on a Friday when a rollout is "stuck at 2 of 3 replicas". You will not be a Kubernetes administrator. You need to read and write the basic objects, tell the cluster what you want, and find out why it has not happened yet. This chapter teaches that, locally, on a cluster that costs nothing and that you can throw away in ten seconds.

## Before you start

- You can build and run a container image (Docker basics: [W01-T08](W01-T08_containers-and-docker-basics_LEARNER.md) and [W02-T04](../week-02/W02-T04_docker-deeper-ecr-compose-and-scanning_LEARNER.md)). Kubernetes runs containers; it does not build them.
- You are comfortable in the shell and know what an HTTP health endpoint is ([W01-T03](../week-01/W01-T03_linux-and-the-network-from-the-shell_LEARNER.md)).
- You have seen why secrets should never live in an image or a repo ([W01-T09](../week-01/W01-T09_secrets-least-privilege-and-the-lethal-trifecta_LEARNER.md)).
- You have Docker running locally. kind uses Docker (or Podman/nerdctl) to create its "nodes".

Cost note: **everything in this chapter runs on your laptop.** No AWS account is used. Amazon EKS (the managed Kubernetes service on AWS) is deliberately not part of this week; it costs money while it runs and is reserved for scheduled lab windows later in the program.

A word on snippet labels. The kind and `kubectl` commands in this chapter come from the official docs and were not run against a live cluster when this chapter was written (no Docker daemon was running on the author's machine). They are marked `illustrative`. Two small things were `tested locally`: the base64 round trip and `kubectl create secret ... --dry-run=client`, and the YAML manifest was parsed to confirm it is syntactically valid YAML. Whether the cluster accepts it is something you will find out when you apply it.

## 1. Why Kubernetes exists (and when it is overkill)

You already know how to run one container: `docker run`. Now suppose the container must serve real traffic. Questions appear quickly.

- What if the container crashes at 03:00? Someone must restart it.
- What if one machine is not enough? You need copies on several machines and a way to spread requests across them.
- How do you ship version 2 without dropping requests?
- Where do configuration and passwords go, and how do they differ between test and production?
- If a machine dies, who moves the containers elsewhere?

Kubernetes (often written K8s) is an **orchestrator**: software that answers those questions by continuously comparing what you *asked for* with what is *actually running* and fixing the difference. The official overview describes it as a framework "to run distributed systems resiliently" that "takes care of scaling and failover for your application, provides deployment patterns, and more." Its listed capabilities include service discovery and load balancing, automated rollouts and rollbacks, self-healing, secret and configuration management, and horizontal scaling.

The central idea is **desired state**. You do not tell Kubernetes "start three containers". You write "I want three copies of this container running" and hand that statement to the cluster. Controllers inside the cluster watch for any gap between that statement and reality and close it. The overview page puts it as "a set of independent, composable control processes that continuously drive the current state towards the provided desired state."

```text
        you write                      the cluster keeps
   +-----------------+   apply    +---------------------------+
   | "3 replicas of  | ---------> |  reality: 3 Pods running  |
   |  image X v2"    |            |  (a Pod dies -> replaced) |
   +-----------------+            +---------------------------+
        desired state                    actual state
                      ^---- controllers close the gap ----^
```

### What Kubernetes is not

The overview page is explicit: Kubernetes is not a traditional all-in-one PaaS (platform as a service). It does not build your code, it does not provide a database or a cache, and it does not choose your logging or monitoring for you. You bring the image, the metrics and the data store.

### When it is overkill

Kubernetes has a real operating cost: a lot of concepts, a control plane to keep healthy, upgrades, networking, and security hardening. Be honest with a customer about that. Typical signs that it is too much:

| Situation | Simpler option that often fits |
|---|---|
| One small service, one team, modest traffic | A single container service, for example ECS on Fargate ([W03-T04](W03-T04_ecs-fargate-behind-an-alb_LEARNER.md)), or a plain VM |
| Event-driven glue with spiky load | Functions plus queues ([W03-T08](W03-T08_serverless-and-event-driven-patterns_LEARNER.md)) |
| Nobody on the team can be on call for the platform itself | A managed service where the provider runs the platform |
| "Everybody uses it" is the only reason | Write down what problem it solves for you; if the list is empty, wait |

It earns its keep when you run many services, need portable deployment across environments or clouds, want a common deployment language across teams, or already have a platform team operating it. A fair FDE answer is: "Kubernetes is a good fit if X and Y; for what you have today, Z is cheaper to operate. Here is what would change my mind."

## 2. The architecture at a new-grad level

A cluster is a set of machines (**nodes**) plus a **control plane** that decides what runs where. The official components page lists them.

```text
                       CONTROL PLANE
   +----------------------------------------------------------+
   |  kube-apiserver  <--->  etcd                              |
   |  (front door,           (key-value store: all cluster     |
   |   the only thing        state lives here)                 |
   |   that talks to etcd)                                     |
   |                                                           |
   |  kube-scheduler          kube-controller-manager          |
   |  (picks a node           (runs controllers: Deployment,   |
   |   for each new Pod)       ReplicaSet, Node, ...)          |
   +--------------------------^-------------------------------+
                              | watches / reports
        +---------------------+----------------------+
        |                                            |
   +----v-------------------+              +---------v--------------+
   | NODE 1                 |              | NODE 2                 |
   |  kubelet               |              |  kubelet               |
   |  kube-proxy            |              |  kube-proxy            |
   |  container runtime     |              |  container runtime     |
   |  [Pod] [Pod]           |              |  [Pod] [Pod]           |
   +------------------------+              +------------------------+
```

In plain words (descriptions follow the official docs):

- **kube-apiserver** exposes the Kubernetes HTTP API. `kubectl`, controllers and kubelets all talk to it. Nothing else reads or writes the cluster state directly.
- **etcd** is a consistent, highly available key-value store holding all API server data. If etcd is lost without a backup, the cluster forgets what it was supposed to run.
- **kube-scheduler** looks for Pods that are not yet assigned to a node and assigns each to a suitable one.
- **kube-controller-manager** runs the **controllers**. A controller is a loop: watch the current state, compare to the desired state, act. The Deployment controller is the one you will meet most.
- **kubelet** runs on each node and makes sure the Pods assigned to that node, and their containers, are running. It is also the component that executes your probes.
- **kube-proxy** (optional, on nodes) maintains network rules that implement Services.
- **Container runtime** actually runs containers.

### Node versus Pod

A **node** is a machine (a VM, a physical server, or in kind a Docker container pretending to be one). A **Pod** is the smallest thing Kubernetes schedules: one or more containers that share a network identity and storage. The Pods docs describe Pods as "relatively ephemeral, disposable entities" and add that you "rarely create individual Pods directly." Pods are cattle, not pets: when one dies, a new one with a new name and a new IP replaces it.

> Mental model: nodes are the seats, Pods are the guests. The scheduler assigns guests to seats; the kubelet at each seat checks that the guest is still at the table.

### Worked trace: what happens when you apply a Deployment

1. `kubectl apply -f` sends the YAML to the API server, which stores it in etcd.
2. The Deployment controller notices a new Deployment and creates a ReplicaSet.
3. The ReplicaSet controller notices it has 0 of 3 Pods and creates three Pod objects (not yet on any node).
4. The scheduler assigns each Pod to a node.
5. The kubelet on each node sees a Pod assigned to it, tells the runtime to pull the image and start the container, then runs the probes and reports status back.

Notice that no step is "start this container now". Every step is a component reacting to a changed record. That is why Kubernetes is eventually consistent: things take seconds, and `kubectl get` shows the *current* progress.

## 3. The core objects

Everything in Kubernetes is an **object** with `apiVersion`, `kind`, `metadata` and (usually) `spec`. You write the `spec` (what you want); the cluster fills in `status` (what is true now).

| Object | What it is | You usually create it... |
|---|---|---|
| **Pod** | One or more containers sharing network and storage | Indirectly, through a Deployment |
| **ReplicaSet** | Keeps N identical Pods running | Indirectly, through a Deployment |
| **Deployment** | Declares "N replicas of this Pod template", manages rollouts and rollbacks | Directly: your main workload object |
| **Service** | A stable address and load balancer in front of a changing set of Pods | Directly |
| **ConfigMap** | Non-secret configuration as key-value pairs or files | Directly |
| **Secret** | Sensitive values (tokens, passwords) as key-value pairs or files | Directly (but see section 7) |
| **Namespace** | A named partition of the cluster to group and separate objects | Directly |

### Labels and selectors: how objects find each other

A Deployment does not "contain" Pods by name. Pods carry **labels** (key-value tags), and Deployments and Services use **selectors** (label queries) to find them. If a Service's selector does not match the Pod labels, the Service has no endpoints, and nothing is served. This is the most common beginner bug and is cheap to diagnose (section 5).

### Deployment, ReplicaSet, Pod

A Deployment owns ReplicaSets, and a ReplicaSet owns Pods. When you change the Pod template (for example a new image tag), the Deployment creates a *new* ReplicaSet and gradually scales it up while scaling the old one down. The docs state that a rollout is triggered only by a change to the Pod template, and that "each rollback updates the revision of the Deployment". Old ReplicaSets are kept (default `revisionHistoryLimit` is 10) so you can roll back.

```text
Deployment notes-web
 +-- ReplicaSet notes-web-7d9c  (old: image 1.26)  scaled down to 0
 +-- ReplicaSet notes-web-5b4f  (new: image 1.27)  scaled up to 3
        +-- Pod notes-web-5b4f-abcde
        +-- Pod notes-web-5b4f-fghij
        +-- Pod notes-web-5b4f-klmno
```

### Service

A Service gives a stable virtual address to a group of Pods. The docs define it as "a method for exposing a network application that is running as one or more Pods in your cluster." You select Pods with a `selector`, map `port` (what clients use) to `targetPort` (what the container listens on), and the default type is `ClusterIP`, which is reachable only from inside the cluster. Other types (`NodePort`, `LoadBalancer`, `ExternalName`) expose it more widely [the page excerpt read for this chapter did not describe these; see the Service docs]. Behind the scenes Kubernetes keeps a list of ready Pod addresses (EndpointSlices) up to date as Pods come and go.

### ConfigMap and Secret

Both hold configuration separate from the image, so one image can run in test and production. A ConfigMap is for non-sensitive values. A Secret is for sensitive ones, and has important limits, covered in section 7. Both can be injected as environment variables or mounted as files.

### Namespace

A Namespace groups objects, for example one per team, or per environment. Names must be unique within a namespace, not across the cluster. Most `kubectl` commands act on the `default` namespace unless you pass `-n <name>`. In this chapter we use a namespace called `notes-demo` so that clean-up is one command.

## 4. Declarative YAML and `kubectl apply`

Kubernetes supports imperative commands (`kubectl run`, `kubectl create`) and declarative files. For anything you want to keep, use files. The docs describe the declarative method as storing configuration files in a directory and using `kubectl apply` "to recursively create and update those objects as needed."

- You edit YAML in git. The file is the source of truth.
- `kubectl apply -f file.yaml` creates what is missing and updates what changed. It records the applied configuration in an annotation (`kubectl.kubernetes.io/last-applied-configuration`) so later applies can compute a diff.
- `kubectl diff -f file.yaml` previews what `apply` would change (it uses server-side dry-run).
- `kubectl delete -f file.yaml` removes what the file describes.

### A complete example application

This example uses a deliberately different app from anything you will build in the lab: a small nginx page called `notes-web`. It shows every object type and each piece of configuration you need.

`illustrative` (the YAML parses as valid YAML; it has not been applied to a cluster):

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: notes-demo
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: notes-config
  namespace: notes-demo
data:
  GREETING: "hello from a ConfigMap"
  LOG_LEVEL: "info"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notes-web
  namespace: notes-demo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: notes-web          # must match the template labels below
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: notes-web
    spec:
      containers:
      - name: web
        image: nginx:1.27     # a pinned tag, not :latest
        ports:
        - containerPort: 80
        envFrom:
        - configMapRef:
            name: notes-config
        env:
        - name: API_TOKEN
          valueFrom:
            secretKeyRef:
              name: notes-secret
              key: token
        resources:
          requests: {cpu: 50m, memory: 32Mi}
          limits: {memory: 64Mi}
        startupProbe:
          httpGet: {path: /, port: 80}
          periodSeconds: 2
          failureThreshold: 15
        livenessProbe:
          httpGet: {path: /, port: 80}
          periodSeconds: 10
          failureThreshold: 3
        readinessProbe:
          httpGet: {path: /ready.html, port: 80}
          periodSeconds: 3
          failureThreshold: 2
---
apiVersion: v1
kind: Service
metadata:
  name: notes-web
  namespace: notes-demo
spec:
  selector:
    app: notes-web
  ports:
  - port: 80
    targetPort: 80
```

Things to notice:

- Four objects in one file, separated by `---`.
- The Deployment `selector.matchLabels` and the Pod template `labels` match. They must.
- The Service `selector` matches the Pod labels, not the Deployment name.
- The `API_TOKEN` is not written here. The Deployment only says *where to read it from* (`secretKeyRef`). The Secret is created separately (section 7), so it never appears in this file.
- The image tag is pinned. `:latest` makes rollouts and rollbacks ambiguous, and with kind it changes pull behaviour (section 8).
- `resources` are set. A container with no limits can starve its neighbours. The values here are small illustrations, not recommendations.

### The five commands you will use all day

`illustrative`. Realistic output follows each command; names and numbers will differ on your cluster.

```bash
kubectl apply -f app.yaml
```
```text
namespace/notes-demo created
configmap/notes-config created
deployment.apps/notes-web created
service/notes-web created
```

```bash
kubectl get pods -n notes-demo
```
```text
NAME                         READY   STATUS    RESTARTS   AGE
notes-web-5b4f8c9d6b-abcde   1/1     Running   0          42s
notes-web-5b4f8c9d6b-fghij   1/1     Running   0          42s
notes-web-5b4f8c9d6b-klmno   0/1     Running   0          42s
```

Read `READY 0/1` and `STATUS Running` together: the container is running but not passing its readiness probe, so it receives no traffic. `Running` does not mean "ready."

```bash
kubectl describe pod notes-web-5b4f8c9d6b-klmno -n notes-demo
```
Look at the bottom, the **Events** section: image pulls, scheduling, probe failures ("Readiness probe failed: HTTP probe failed with statuscode: 404") and restarts appear there in time order. This is where the cluster tells you *why*.

```bash
kubectl logs deployment/notes-web -n notes-demo
```
Logs are the container's standard output. For a crashing container add `--previous` to see the last run before the restart. [`--previous` is general kubectl knowledge; confirm with `kubectl logs --help`.]

```bash
kubectl rollout status deployment/notes-web -n notes-demo
```
```text
Waiting for rollout to finish: 2 out of 3 new replicas have been updated...
deployment "notes-web" successfully rolled out
```

(The two lines above follow the docs' sample output.) `rollout status` blocks until the rollout finishes or fails: ideal in scripts and pipelines. Its siblings are `kubectl rollout history deployment/<name>` and `kubectl rollout undo deployment/<name>`.

### The debugging ladder (smallest question first)

1. `kubectl get pods`: is it Pending, Running, CrashLoopBackOff, ImagePullBackOff?
2. `kubectl describe pod`: read Events at the bottom.
3. `kubectl logs`: what did the application say?
4. `kubectl get endpoints` (or `endpointslices`) for the Service: are any Pods behind it?
5. `kubectl port-forward service/<name> 8080:80`, then `curl localhost:8080`: does it work from your laptop? (`port-forward` forwards a local port to a Pod, Service or Deployment, TCP only, and does not return, so use a second terminal.)

## 5. Probes: liveness, readiness and startup

The kubelet can ask your container "are you OK?" using a **probe**. There are three kinds with three different consequences. Mixing them up causes most real-world Kubernetes outages that start with "a health check".

| Probe | Question | If it fails | Typical endpoint |
|---|---|---|---|
| **Liveness** | Is the process stuck beyond recovery? | The kubelet **kills and restarts** the container | A cheap check: "event loop alive" |
| **Readiness** | Can it serve a request right now? | The Pod is marked **not Ready** and removed from Service endpoints. It is **not restarted** and keeps being probed; it returns to Ready when probes pass | A check that dependencies it needs are reachable |
| **Startup** | Has it finished starting? | Until it succeeds, liveness and readiness are disabled; if it never succeeds within `failureThreshold x periodSeconds`, the container is restarted | Same as liveness, with a generous budget |

(Semantics per the official probes page. Its text was only partly readable when fetched; the field defaults below match the same page's field list as extracted and the general Kubernetes docs.)

Fields common to all probes, with defaults:

| Field | Default | Meaning |
|---|---|---|
| `initialDelaySeconds` | 0 | Wait this long after container start before the first probe |
| `periodSeconds` | 10 | How often to probe |
| `timeoutSeconds` | 1 | A probe that takes longer counts as a failure |
| `failureThreshold` | 3 | Consecutive failures before acting |
| `successThreshold` | 1 | Consecutive successes to count as healthy (must be 1 for liveness and startup) |

For an HTTP probe, a status code of at least 200 and below 400 is success; anything else is failure. Other mechanisms are `exec` (run a command), `tcpSocket` and `grpc`.

### Worked example of why they differ

Suppose your service needs 40 seconds to warm a cache and also depends on a database.

- With **no startup probe** and a liveness probe that starts at 10 s and fails 3 times, the kubelet kills the container at about 40 s. It restarts, warms up again, and gets killed again: a restart loop. A `startupProbe` with `periodSeconds: 5`, `failureThreshold: 30` gives the container up to 150 s before liveness starts counting.
- If the database goes down for two minutes, **readiness** should fail (the Pod cannot do useful work), so traffic goes to other replicas or gets a clean error. **Liveness** should *not* fail: restarting every Pod does not bring the database back and can create a thundering herd of reconnects. This is the single most useful probe rule of thumb:

> Liveness answers "should I restart this?". Readiness answers "should I send traffic to this?". Do not put dependency checks in liveness.

### Seeing readiness work

In the example manifest the readiness probe requests `/ready.html`, which a stock nginx image does not serve, so the Pods start as `0/1`. Create the file inside each Pod and they flip to ready.

`illustrative`:

```bash
kubectl exec -n notes-demo deploy/notes-web -- sh -c 'echo ok > /usr/share/nginx/html/ready.html'
kubectl get pods -n notes-demo -w     # -w watches changes; Ctrl-C to stop
```

Note that `exec deploy/...` picks one Pod, so repeat per Pod (use the Pod names from `kubectl get pods`). Then remove the file from one Pod and watch it go `1/1` to `0/1` while *staying* Running, with `RESTARTS` unchanged. Check the Service's endpoints before and after:

```bash
kubectl get endpointslices -n notes-demo
```

The not-ready Pod's address disappears from the list. That is "readiness gates traffic" made visible. (A learner might ask why a trick like this is not how you would do it in production: it is a teaching device to flip readiness by hand, nothing more.)

## 6. Rolling updates

When you change the Pod template, the default strategy is `RollingUpdate`: replace Pods gradually so the service stays up. Two knobs control the pace (quotes from the Deployment docs):

- **`maxSurge`**: "the maximum number of Pods that can be created over the desired number of Pods." Absolute number or percentage, percentage **rounded up**, default 25%.
- **`maxUnavailable`**: "the maximum number of Pods that can be unavailable during the update process." Absolute or percentage, percentage **rounded down**, default 25%.
- Both cannot be 0 at the same time (the rollout could not move).

Worked arithmetic. `replicas: 3`.

| Settings | Max Pods at once | Min available at once | Behaviour |
|---|---|---|---|
| Defaults (25% / 25%) | 3 + ceil(0.75) = 4 | 3 - floor(0.75) = 3 | Add one new, wait for ready, remove one old, repeat |
| `maxSurge: 1`, `maxUnavailable: 0` | 4 | 3 | Same as above, written explicitly; capacity never dips |
| `maxSurge: 0`, `maxUnavailable: 1` | 3 | 2 | No extra capacity needed; one old Pod removed first, so capacity dips |
| `replicas: 10`, defaults | 10 + ceil(2.5) = 13 | 10 - floor(2.5) = 8 | Up to 3 new and up to 2 down at once |

### The role of readiness in a rolling update

The controller counts a new Pod as **available** only when it is Ready (and, if you set `minReadySeconds`, has stayed ready that long without crashing; default 0). It removes an old Pod only when enough new ones are available. So readiness is not only for incidents: it is what makes a rolling update safe.

Consider two cases for a new image that is broken (it listens on the wrong port).

- **No readiness probe:** the container starts, Kubernetes assumes it is ready the moment the process is running, sends traffic, and requests fail. The old Pods are being removed at the same time. You have an outage during your own deployment.
- **With a readiness probe:** the new Pod never becomes Ready, receives no traffic, and the old Pods are never removed (with `maxUnavailable: 0`). The rollout stalls and `kubectl rollout status` waits. After `progressDeadlineSeconds` (default 600) it reports `ProgressDeadlineExceeded`, but the old version keeps serving. You then `kubectl rollout undo` or fix forward.

Triggering and observing a rollout (`illustrative`):

```bash
kubectl set image deployment/notes-web web=nginx:1.27.1 -n notes-demo   # or edit the YAML and apply
kubectl rollout status deployment/notes-web -n notes-demo
kubectl rollout history deployment/notes-web -n notes-demo
kubectl rollout undo deployment/notes-web -n notes-demo
```

Prefer editing the YAML and running `apply`, so git stays the source of truth. Mixing `kubectl set image` and file-based apply is how a cluster drifts away from the repo.

A subtle limit: a rolling update protects against *new Pods that are not ready*. It does not protect against a Pod that is ready but wrong (bad business logic). That is what staged rollouts and tests are for, and a probe cannot know.

Another subtlety: when a Pod is removed, in-flight requests can be cut unless the application handles the termination signal (SIGTERM) and finishes work, and the endpoint removal propagates before the container stops. A graceful-shutdown setting and a short `preStop` delay are the usual remedies. [General Kubernetes knowledge; not verified against a page for this chapter.] If your load test shows a few failures during a rollout even though readiness is correct, look here.

## 7. ConfigMaps and Secrets, and what "base64" means

### ConfigMap: non-secret config out of the image

The example above injects every key of `notes-config` as an environment variable with `envFrom`. A ConfigMap can also be mounted as files. Rule of thumb: if you would be happy to see the value in a log, it is a ConfigMap candidate; if not, it is a Secret.

Changing a ConfigMap does not automatically restart Pods that consumed it as environment variables [general Kubernetes knowledge, marked unverified for this chapter]: environment variables are read when a container starts. A common habit is to roll the Deployment after a config change.

### Secret: sensitive values, with real limits

Create a Secret without writing the value in a YAML file you will commit. `tested locally` (client-side dry run, which prints what *would* be created; the value is a fake placeholder):

```bash
kubectl create secret generic notes-secret -n notes-demo \
  --from-literal=token='EXAMPLE-not-real' --dry-run=client -o yaml
```
```text
apiVersion: v1
data:
  token: RVhBTVBMRS1ub3QtcmVhbA==
kind: Secret
metadata:
  name: notes-secret
  namespace: notes-demo
```

Drop `--dry-run=client -o yaml` to actually create it on a cluster. The official guide advises single quotes for literals containing characters like `$`, `\`, `*`, `=` and `!`, and `echo -n` when writing values to files so that no trailing newline is encoded into the secret.

Now look at the `data` field: `RVhBTVBMRS1ub3QtcmVhbA==`. That is **base64**, an encoding that turns bytes into printable characters. It is not encryption. Anyone can reverse it with no key. `tested locally`:

```bash
echo RVhBTVBMRS1ub3QtcmVhbA== | base64 --decode
```
```text
EXAMPLE-not-real
```

The Kubernetes docs say it plainly: "Kubernetes Secrets are, by default, stored unencrypted in the API server's underlying data store (etcd). Anyone with API access can retrieve or modify a Secret, and so can anyone with access to etcd. Additionally, anyone who is authorized to create a Pod in a namespace can use that access to read any Secret in that namespace; this includes indirect access such as the ability to create a Deployment."

What that means in practice:

- **Base64 is formatting, not protection.** Why does Kubernetes use it? Secret values can be binary, and the API needs a text-safe form for them.
- **A Secret object is better than an environment literal in YAML for access control and hygiene**, but only if RBAC (role-based access control) limits who can read Secrets and only if you never commit a Secret manifest with real values.
- **Anyone who can read the Secret via the API can decode it**, and anyone who can create a Pod in the namespace can mount it and print it.
- **Never put a real secret into a ConfigMap, an image layer, or a git repo**; a base64 value in git is a plaintext secret in git ([W01-T09](../week-01/W01-T09_secrets-least-privilege-and-the-lethal-trifecta_LEARNER.md)).

The docs recommend four precautions: enable encryption at rest for Secrets, enable least-privilege RBAC for Secrets, restrict Secret access to specific containers, and consider external secret store providers (for example a cloud secrets manager with the Secrets Store CSI driver). On AWS you would normally keep the real value in a manager such as AWS Secrets Manager and sync or fetch it, rather than create it by hand.

For a local kind cluster the practical position is: Secrets are acceptable for throwaway test values; the habit you are building is that **the value is created outside the repo and the image, and workloads only reference it by name**.

Consuming a Secret as a file (rather than an environment variable) is also possible; the docs show a `volumes` entry with `secret.secretName` and a `volumeMounts` entry with `readOnly: true`. Volume-mounted Secrets are refreshed by the kubelet eventually, whereas environment variables are fixed at container start [general knowledge; the page excerpt read did not state it, so treat as unverified]. Size limit: Secrets are limited to about 1 MiB [unverified here].

Reading a value back, as the official guide recommends, without leaving the encoded text in shell history (`illustrative`):

```bash
kubectl get secret notes-secret -n notes-demo -o jsonpath='{.data.token}' | base64 --decode
```

## 8. kind: a local cluster

**kind** ("Kubernetes IN Docker") runs Kubernetes nodes as containers on your machine. It was originally designed to test Kubernetes itself and is widely used for local development and CI [Unverified: the quick-start page read for this chapter does not state this]. It is not production infrastructure.

Install and requirements (from the kind quick start): download the release binary for your platform and put it on your `PATH`, or use a community-maintained package manager. On macOS, Homebrew is `brew install kind`. The docs warn that on macOS and Windows the Docker VM needs at least 6 GB of RAM for *building* node images and recommend 8 GB; the prebuilt node image is lighter. `kubectl` is not required by kind itself but you need it for this chapter.

Check the version, because the docs and the node image move quickly. At the time of writing the quick start referenced kind v0.33.0; always take the current version from the docs.

`illustrative` (not run; the commands are from the quick start):

```bash
kind create cluster --name notes --wait 60s
kubectl cluster-info --context kind-notes
kubectl get nodes
```
```text
NAME                  STATUS   ROLES           AGE   VERSION
notes-control-plane   Ready    control-plane   40s   v1.xx.x      (version depends on the kind release)
```

- The default cluster name is `kind`; `--name` changes it.
- The kubectl context is named `kind-<name>`, here `kind-notes`. kind writes it into `~/.kube/config` (or the file in `KUBECONFIG`). Before running any `kubectl apply`, check which context is active with `kubectl config current-context`. Applying a manifest to the wrong cluster is a classic and costly mistake; a local-only chapter is a good place to build the habit.
- A multi-node cluster uses a config file with `apiVersion: kind.x-k8s.io/v1alpha4` and a list of nodes with `role: control-plane` or `role: worker`, passed with `--config`.

### Getting your own image into kind

A kind node cannot see the images in your laptop's Docker cache by default. Load the image into the cluster:

```bash
docker build -t my-app:1.0 .
kind load docker-image my-app:1.0 --name notes
```

The docs note: avoid the `:latest` tag, or set `imagePullPolicy` to `IfNotPresent` or `Never`, so the loaded image is used rather than a pull attempt that fails with `ErrImagePull`. This is why the earlier manifest pins a tag. Loading a new build with the *same* tag does not roll Pods that already use it: give each build a new tag.

### Reaching your service from your laptop

The simplest approach is `kubectl port-forward service/notes-web 8080:80 -n notes-demo`, then `curl http://localhost:8080/`. Alternatives (`extraPortMappings` on a node with a NodePort Service, or an ingress controller) exist and are described in the kind docs; they need more setup than a first exercise requires.

### Clean-up

```bash
kubectl delete namespace notes-demo        # removes everything in the demo namespace
kind delete cluster --name notes           # removes the whole cluster; no error if it does not exist
```

Cost: a kind cluster uses local CPU and memory only. Delete it when you finish so Docker is not holding gigabytes you need.

## Common mistakes and how to avoid them

| Mistake | Symptom | Fix |
|---|---|---|
| Service selector does not match Pod labels | Service exists, `curl` fails, no endpoints | `kubectl get endpointslices`; compare labels with `kubectl get pods --show-labels` |
| Image tag `:latest` (or a build not loaded into kind) | `ErrImagePull` / `ImagePullBackOff` | Pin a tag; `kind load docker-image`; check `imagePullPolicy` |
| No readiness probe | Rollout "succeeds" but users see errors | Add readiness; verify it flips by hand |
| Dependency checks in liveness | Pods restart in a loop when a database is slow | Move dependency checks to readiness |
| Liveness starts before a slow app is ready | `CrashLoopBackOff` right after start | Add a `startupProbe` |
| Real secret in a ConfigMap, image, or committed manifest | Credential leak | Create the Secret out of band; reference by name |
| Believing "Secret" means "encrypted" | False sense of safety | Remember: base64 is not encryption; restrict RBAC |
| Applying to the wrong context | Surprise changes on a shared cluster | `kubectl config current-context` before every apply |
| Editing live objects with `kubectl edit` or `set image`, forgetting the YAML | Cluster and repo disagree | Change the file, `apply` the file |
| Reading `Running` as `Ready` | Traffic goes to a Pod that is not serving | Read the `READY` column |

## Try it yourself

These are practice exercises, not the graded lab. They use the `notes-web` example, not the lab service.

1. **Draw the trace.** On paper, draw the five steps from section 2 for the `notes-web` Deployment. Label which component acts at each step. *A good answer* names the API server, etcd, Deployment controller, ReplicaSet controller, scheduler and kubelet in the right order and says which one actually starts containers (kubelet and runtime).
2. **Predict the rollout.** For `replicas: 6` with `maxSurge: 25%` and `maxUnavailable: 25%`, compute the maximum total Pods and minimum available Pods during an update. *A good answer:* surge = ceil(1.5) = 2, so 8 total at most; unavailable = floor(1.5) = 1, so at least 5 available.
3. **Break the selector.** In the manifest, change the Service selector to `app: notes-wb`. Before applying, predict what `kubectl get pods` and `kubectl get endpointslices` will show. Apply and check. *A good answer:* the Pods are unaffected by the Service change (their Ready state depends only on their own probes); the Service has no endpoints at all; fix by correcting the label.
4. **Flip readiness.** Run the `ready.html` experiment from section 5. Record `READY` and `RESTARTS` before and after removing the file from one Pod. *A good answer:* `READY` goes 1/1 to 0/1; `RESTARTS` stays 0; the Pod's address leaves the endpoint list; it returns when the file is back.
5. **Decode a secret honestly.** Create a Secret with a fake value, read it back with `jsonpath` and decode it. Then write two sentences for a customer's security reviewer explaining why this is not a vulnerability *of base64* but a reason to restrict who can read Secrets. *A good answer* names RBAC and encryption at rest and says the value never went into the image or repo.

## Self-check

1. In one sentence each, what do the API server, etcd, scheduler, controller manager and kubelet do?
2. What is the difference between a node and a Pod?
3. Why do you usually create a Deployment and not a Pod?
4. A Pod shows `STATUS Running` and `READY 0/1`. What does that mean, and which command shows why?
5. Which probe failure restarts the container, and which one only removes the Pod from the Service?
6. With `replicas: 4`, `maxSurge: 1`, `maxUnavailable: 0`, what is the maximum number of Pods during an update, and what is the minimum number available?
7. Is a Secret's base64 value encrypted? What are two protections that actually matter?
8. When would you advise a customer *not* to adopt Kubernetes yet?

<details>
<summary>Answers</summary>

1. API server: the front door to the cluster state via an HTTP API. etcd: the key-value store holding all that state. Scheduler: assigns unscheduled Pods to nodes. Controller manager: runs control loops (Deployment, ReplicaSet and others) that move actual state toward desired state. Kubelet: on each node, runs and monitors the Pods assigned to it, including probes.
2. A node is a machine that runs Pods. A Pod is one or more containers sharing network and storage; it is the unit that gets scheduled onto a node.
3. A bare Pod is not replaced if it dies or its node fails. A Deployment keeps N replicas, replaces failed Pods, and manages rollouts and rollbacks.
4. The container process is running but the readiness probe is failing, so the Pod receives no Service traffic. `kubectl describe pod` shows the failing probe in Events; `kubectl logs` shows what the app said.
5. Liveness (and a startup probe that exhausts its budget) restarts the container. Readiness failure only marks the Pod not Ready and removes it from endpoints; it is probed again and can recover.
6. Maximum 5 Pods; minimum 4 available.
7. No. Base64 is a reversible encoding. Real protections: least-privilege RBAC on Secrets and encryption at rest in etcd; also keep values out of images and repos and consider an external secret store.
8. When there is one small service, no one to operate the platform, or no problem Kubernetes would solve that a simpler managed container or serverless service does not. Say what would change your mind.

</details>

## Glossary

- **Cluster**: a control plane plus a set of nodes that run your workloads.
- **Control plane**: the components (API server, etcd, scheduler, controller manager) that decide what should run.
- **Node**: a machine (or, in kind, a container acting as one) that runs Pods.
- **Pod**: the smallest deployable unit: one or more containers sharing network and storage.
- **ReplicaSet**: keeps a given number of identical Pods running.
- **Deployment**: declares desired Pods and manages ReplicaSets, rollouts and rollbacks.
- **Service**: a stable address and load balancing for a set of Pods chosen by a label selector.
- **ConfigMap / Secret**: configuration and sensitive values kept outside the image.
- **Namespace**: a named partition of cluster objects.
- **Label / selector**: key-value tags on objects, and the query used to find them.
- **Controller**: a loop that compares desired and actual state and acts.
- **kubelet**: the node agent that runs Pods and executes probes.
- **Probe**: a health check run by the kubelet: liveness, readiness or startup.
- **Desired state**: what you declared; the cluster works to make reality match it.
- **kind**: Kubernetes IN Docker, a local cluster tool.
- **RBAC**: role-based access control: who may do which verbs on which resources.

## Further reading

All URLs below were opened while writing this chapter.

- https://kubernetes.io/docs/concepts/overview/ — why Kubernetes exists, what it is and is not, the deployment-era history.
- https://kubernetes.io/docs/concepts/overview/components/ — official one-line definitions of every component.
- https://kubernetes.io/docs/concepts/workloads/pods/ — Pods as ephemeral, why you rarely create them directly.
- https://kubernetes.io/docs/concepts/workloads/controllers/deployment/ — rollouts, `maxSurge`, `maxUnavailable`, `minReadySeconds`, rollback.
- https://kubernetes.io/docs/concepts/services-networking/service/ — Services, selectors, `port` and `targetPort`.
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/ — probe types, fields, examples (a long page; part of it did not load when fetched).
- https://kubernetes.io/docs/concepts/configuration/secret/ — the "stored unencrypted in etcd" statement and the four recommended precautions.
- https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-kubectl/ — creating and decoding Secrets safely with `kubectl`.
- https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/ — `apply`, `diff`, last-applied annotation.
- https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/ — reaching a workload from your laptop.
- https://kind.sigs.k8s.io/docs/user/quick-start/ — install, `create cluster`, `load docker-image`, `delete cluster`, config file.

## How this connects to your lab

In `W3-L9` (3 hours, Thursday afternoon) you will take the Kestrel service you containerised earlier and run it on a local kind cluster, described as a Deployment plus a Service, with its configuration in a ConfigMap and its secret in a Secret, and with probes. The plan's pass criteria are: rolling update with zero failed requests under light load; readiness probe gates traffic; secret not in image or ConfigMap. Everything you need to *understand* is above; the work in the lab is to make those choices for that service (which health endpoints it has, what each probe should check, what its update settings should be, how you will measure "zero failed requests", and where the secret value comes from) and to prove each claim with output. The example here deliberately uses a different application so those decisions remain yours. Remember the cost rule: kind only; EKS is reserved for scheduled windows. Delete your cluster at the end.
