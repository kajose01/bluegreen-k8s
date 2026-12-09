# Blue-Green Deployment on Kubernetes

Two versions of a small Node.js service (blue and green) run side by side. One Service decides which version receives traffic, so a release is a single selector change and a rollback is the same change in reverse.

## 1. Problem Statement

XYZ Corporation needs releases with no downtime and an instant rollback. The task is to:

- run a Blue Deployment and a Green Deployment at the same time,
- switch traffic between them through a Service,
- keep each version on its own Git branch (`blue` and `green`),
- show that traffic moves to green and can move back to blue.

## 2. Repository Layout

    app/        Node.js service, Dockerfile, version.json (the only file that differs between versions)
    k8s/        namespace, deployment-blue, deployment-green, service (the traffic switch)
    scripts/    switch.sh (switch traffic), check.sh (send 10 requests, show who answered)
    evidence/   switch-test.log

**Branches:** `main` holds the shared tooling and the blue version. `blue` holds the blue release and `green` holds the green release. The two release branches differ only in `app/version.json`. Images are `kaj1/bluegreen-app:blue` and `kaj1/bluegreen-app:green`.

## 3. Steps to Build and Run

Prerequisites: a Kubernetes cluster (k3s), `kubectl`, Docker.

    # 1. Build and push each version from its own branch
    git checkout blue  && docker build -t kaj1/bluegreen-app:blue  app/ && docker push kaj1/bluegreen-app:blue
    git checkout green && docker build -t kaj1/bluegreen-app:green app/ && docker push kaj1/bluegreen-app:green
    git checkout main

    # 2. Deploy both versions and the Service
    kubectl apply -f k8s/namespace.yaml
    kubectl apply -f k8s/
    kubectl -n bluegreen get pods,svc --show-labels

    # 3. Check which version answers (Service starts on blue)
    ./scripts/check.sh

    # 4. Switch to green, then roll back
    ./scripts/switch.sh green && ./scripts/check.sh
    ./scripts/switch.sh blue  && ./scripts/check.sh

`switch.sh` waits for the target Deployment to be fully rolled out, patches the Service selector (`version: blue|green`), waits 3 seconds, then prints the selector it set.

## 4. Switch Test Result

Output from `evidence/switch-test.log` (10 requests per step):

| Step | Service selector | Answers received |
|---|---|---|
| Before | version: blue | 10 x blue |
| After switch | version: green | 10 x green |
| Rollback | version: blue | 10 x blue |

Both Deployments stay running (2 replicas each), so the idle version is ready for an instant rollback.

## 5. Optimization Techniques Used

- **One image, two tags:** the versions differ by a single file, so builds are small and fast.
- **Switch only after readiness:** `switch.sh` runs `rollout status` on the target first, so traffic never goes to pods that are not ready.
- **Readiness and liveness probes** on `/health`.
- **Instant rollback:** the old version stays deployed, so rolling back is one `patch`, not a redeploy.
- **Non-root, locked-down containers:** `runAsNonRoot`, `allowPrivilegeEscalation: false`, Alpine base image.
- **Resource requests and limits** on both Deployments.
- **No hard-coded port in the test:** `check.sh` reads the NodePort from the Service.

## 6. Challenges Faced and Solutions

| Challenge | Solution |
|---|---|
| The first test run looked successful but tested nothing. `kubectl apply` rejected the Service because NodePort 30090 was already used by another app on the cluster, and the check script still curled that port. | Moved the Service to NodePort 30191, made `check.sh` read the port from the Service, and made it print only the `version` field, so a response from the wrong app shows as `no-response`. |
| Right after switching back to blue, the check still got green answers, although the selector was already `blue`. | The selector changes instantly, but kube-proxy takes a moment to update its routing rules. `switch.sh` now waits 3 seconds after the patch. |
| The fixes had to reach all branches. | Committed on `main`, then merged `main` into `blue` and `green` so every branch has the same scripts and manifests. |

## Architecture and traffic flow
Client -> NodePort Service `bluegreen-svc` (selector `app=bluegreen-demo, version=<blue|green>`) -> pods of `app-blue` or `app-green`. Switching changes only the Service's `version` selector; both Deployments keep running, so rollback is another selector change.

## Release validation (scripts)
- `scripts/check.sh [version] [n]`: sends n requests and exits 1 on any missing or unexpected version.
- `scripts/switch.sh blue|green`: requires all target replicas Ready, patches the selector, verifies 10/10 real responses, and rolls back automatically if verification fails. Outcomes are logged to `evidence/release.log`.
- Failed-release test: `evidence/failed-release.log` shows a broken green image being rejected while blue kept serving.

## Scope and limitations
- This is a blue-green deployment demonstration. A real application with a shared database would need backward-compatible (expand/contract) schema changes so both versions can run against the same data during a release.
- The cluster is single-node, so replica spreading across nodes and node-failure recovery were not tested.
- Hardening: non-root, no privilege escalation, `seccompProfile: RuntimeDefault`. A read-only root filesystem was not evaluated.
- Images are published as `blue`/`1.0.0-blue` and `green`/`1.0.0-green`, and both Deployments pin the image digest (`evidence/images.md`). The exact commit each image was built from was not recorded at build time, so it is not claimed.
- Not done: a realistic application endpoint (the app returns its version for every path, including unknown ones), a load test to size resources, and a read-only root filesystem test. CPU/memory values (50m/32Mi requests, 200m/64Mi limits) are starting values, not measured.
- Anti-affinity or topology spread would only matter with several nodes, so it was not added.


## Service selector and Deployment labels

| Object | Labels / selector | Role |
|---|---|---|
| `app-blue` pods | `app=bluegreen-demo, version=blue` | blue release, 2 replicas |
| `app-green` pods | `app=bluegreen-demo, version=green` | green release, 2 replicas |
| Service `bluegreen-svc` | selector `app=bluegreen-demo, version=<blue or green>` | the only traffic switch; NodePort 30191 |

A pod receives traffic only if its labels match the Service selector **and** its readiness probe passes. The inactive version keeps running and Ready, which is what makes rollback a one-line selector change.

## Readiness and liveness

- **Readiness** (`/health`, every 5 s): decides whether a pod is in the Service endpoints. A failing pod is removed from traffic but not restarted.
- **Liveness** (`/health`, every 10 s): restarts a container that stops responding.
- `/health` only checks that the process answers; it does not check dependencies.

## Evidence (all executed on this single-node cluster)

| Test | Result | File |
|---|---|---|
| Delete one active (blue) pod | 8 samples of 5 requests, all 5/5 from blue; pod replaced | `evidence/resilience-test.log` |
| Delete one inactive (green) pod | replaced, rollout completed | `evidence/resilience-test.log` |
| Switch to a target whose new pod is not Ready | `REJECTED`, exit 1, blue kept serving (10/10), selector stayed `blue` | `evidence/unhealthy-test.log`, `evidence/release.log` |
| Earlier failed green release | rejected, blue kept serving | `evidence/failed-release.log` |
| Image digests and versions | each image reports its own version | `evidence/images.md` |

**Caveat on the unready test.** The app cannot make `/health` fail, so the unready target was simulated by replacing the readiness probe with an always-failing exec probe on green. It shows that the release process rejects an unready target. It does not test a failing HTTP health endpoint or a dependency failure.

**Not demonstrated:** automatic rollback after a post-switch failure (the code path exists in `switch.sh` but no test triggered it), node failure, and behaviour under load.

## Capacity

Both versions run at once (4 pods). At the time of testing the node had room for them alongside other workloads, but CPU requests were close to the node's limit when other projects were running, so a release should check `kubectl describe node` first.
