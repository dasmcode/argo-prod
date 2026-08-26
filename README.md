# Argo Workflows Production Blueprint

This repository contains the **Kustomize configuration layer** for deploying Argo Workflows in a company GKE environment.

The repository is intentionally kept separate from the upstream Argo installation manifest. The upstream Argo release manifest is used as the **base**, while this repository contains environment-specific patches and additional resources required by the organization's deployment.

The current blueprint was developed and validated first in a local `kind` environment designed to simulate a restricted/air-gapped enterprise cluster.

---

## Architecture

The target production architecture is:

```text
                           Corporate Users
                                |
                              HTTPS
                                |
                                v
                         +--------------+
                         | GKE Gateway  |
                         | TLS termina. |
                         +------+-------+
                                |
                    /genai/argo/*
                                |
                         URL path rewrite
                                |
                                v
                       +----------------+
                       |  Argo Server   |
                       | HTTP :2746     |
                       +--------+-------+
                                |
                         Argo Kubernetes
                              API
                                |
                   +------------+------------+
                   |                         |
                   v                         v
          Workflow Controller          Workflow Pods
                                             |
                                      argo-workflow KSA
                                             |
                                 +-----------+-----------+
                                 |                       |
                                 v                       v
                          Kubernetes RBAC        GKE Workload
                                                Identity / IAM
                                                     |
                                  +------------------+------------------+
                                  |                  |                 |
                                  v                  v                 v
                                 GCS          Artifact Registry     Other GCP APIs
```

Internal services that need to submit workflows should communicate directly with the Kubernetes Service:

```text
http://argo-server.argo.svc.cluster.local:2746
```

They do not need to route through the external Gateway.

External users access the UI through the Gateway using:

```text
https://<company-domain>/genai/argo/
```

---

## Why this repository exists

The project was first tested locally because the main goal was to understand and reproduce the operational problems that appear when Argo is deployed in an environment with restricted Internet access.

The local environment demonstrated the following:

- Kind control-plane and worker nodes are Docker containers.
- A private Docker registry can be attached to the `kind` Docker network.
- Nodes can communicate with the internal registry while Internet access is blocked.
- Docker host firewall rules can be used to block external node traffic.
- Containerd must explicitly know that the internal registry is an HTTP registry.
- Argo itself needs all of its required images mirrored to the internal registry.
- Argo workflow pods also need the `argoexec` executor image from the private registry.
- Workflow pods require an appropriately scoped Kubernetes ServiceAccount and RBAC.
- Artifact storage must be handled separately from Argo installation itself.

The local `kind` environment therefore served as the reference implementation for this production blueprint.

---

# Repository structure

```text
argo-prod/
├── README.md
├── base/
│   ├── install.yaml
│   └── kustomization.yaml
│
└── overlays/
    └── gke/
        ├── kustomization.yaml
        ├── argo-server-patch.yaml
        ├── argo-user-rbac.yaml
        ├── workflow-controller-configmap-patch.yaml
        ├── workflow-controller-patch.yaml
        └── workflow-rbac.yaml
```

The exact set of files may grow as additional production integrations are added, but the intended separation remains:

```text
base    = upstream Argo installation
overlay = company/environment-specific configuration
```

---

# Kustomize model

The upstream Argo release manifest is kept unchanged.

`base/kustomization.yaml` contains the upstream release:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - install.yaml
```

The GKE overlay consumes the base and applies all environment-specific changes:

```text
install.yaml
     |
     v
base/kustomization.yaml
     |
     v
overlays/gke/kustomization.yaml
     |
     +-- image replacements
     +-- Argo Server patch
     +-- workflow controller patch
     +-- executor image configuration
     +-- ServiceAccounts/RBAC
     |
     v
final rendered Kubernetes manifests
```

Render the production manifests without applying them:

```bash
kubectl kustomize overlays/gke/
```

Or save them for review:

```bash
kubectl kustomize overlays/gke/ > /tmp/argo-prod.yaml
```

Apply the complete overlay:

```bash
kubectl apply -k overlays/gke/
```

---

# Upstream Argo installation

The base is pinned to a specific Argo Workflows release.

Example:

```bash
curl -L \
  https://github.com/argoproj/argo-workflows/releases/download/v4.1.1/install.yaml \
  -o base/install.yaml
```

The base should remain an upstream release manifest and should not be manually edited for environment-specific changes.

Argo documentation:

- Installation: https://argo-workflows.readthedocs.io/en/latest/installation/
- Server: https://argo-workflows.readthedocs.io/en/latest/argo-server/
- Workflow controller configuration: https://argo-workflows.readthedocs.io/en/latest/workflow-controller-configmap/

---

# Private image registry

The local `kind` environment used:

```text
kind-registry:5000
```

The production environment will use the company's private Artifact Registry / private container registry.

The following Argo images have to be available from the private registry:

```text
argocli:v4.1.1
workflow-controller:v4.1.1
argoexec:v4.1.1
```

Workflow-specific images are also expected to come from the private registry.

The GKE overlay should therefore rewrite the upstream Argo image references:

```text
quay.io/argoproj/argocli:v4.1.1
        ->
<PRIVATE_REGISTRY>/company/argo/argocli:v4.1.1

quay.io/argoproj/workflow-controller:v4.1.1
        ->
<PRIVATE_REGISTRY>/company/argo/workflow-controller:v4.1.1
```

The executor image is configured separately through:

```text
workflow-controller-configmap
```

using:

```yaml
data:
  executor: |
    image: <PRIVATE_REGISTRY>/company/argo/argoexec:v4.1.1
```

This is an important production requirement. The Argo installation itself may only reference `argocli` and `workflow-controller`, but workflow execution also introduces the `argoexec` image.

---

# Argo Server

The production design uses the company's Gateway as the TLS termination point.

Therefore:

```text
Client
  |
  | HTTPS
  v
GKE Gateway
  |
  | HTTP
  v
Argo Server :2746
```

Argo Server is configured with:

```text
--secure=false
```

and:

```text
--base-href
/genai/argo/
```

The readiness probe must also use HTTP because Argo Server itself is not terminating TLS.

The local validation confirmed the required reverse-proxy behavior:

```text
Browser:
https://company-domain/genai/argo/

Gateway:
strip /genai/argo

Argo Server:
/
```

The Gateway API `HTTPRoute` responsible for the external path belongs in the production deployment and should match the existing company Gateway configuration.

---

# Argo Server exposure

There are two different access paths.

## External users

External users should use the company Gateway:

```text
https://<company-domain>/genai/argo/
```

The Gateway terminates TLS and forwards HTTP to:

```text
argo-server:2746
```

## Internal workloads

A backend running inside the same GKE cluster can call Argo directly:

```text
http://argo-server.argo.svc.cluster.local:2746
```

or, when running in the `argo` namespace:

```text
http://argo-server:2746
```

The internal client does not need to go through the external Gateway merely to reach Argo.

---

# ServiceAccounts and RBAC

The upstream Argo installation already creates its own ServiceAccounts, including:

```text
argo
argo-server
```

These belong to Argo itself and should not be replaced by the custom workload/user identities.

The production blueprint adds two custom ServiceAccounts.

## `argo-workflow`

This is the ServiceAccount assigned to workflow pods.

It is intended to provide:

- Kubernetes permissions required by the workflow/executor
- access to resources required by actual workloads
- GKE Workload Identity linkage for Google Cloud APIs

The local validation demonstrated the minimum Argo executor permission needed for workflow task results:

```text
workflowtaskresults
  create
  patch
```

The production Role should be extended only when actual workflows require additional Kubernetes resources.

Do not automatically give this ServiceAccount `cluster-admin` just because a workflow may eventually need broad access.

The production KSA also contains the GKE Workload Identity linkage, for example:

```yaml
annotations:
  iam.gke.io/gcp-service-account: argo-workflow@<PROJECT_ID>.iam.gserviceaccount.com
```

The corresponding Google IAM configuration is performed outside Kubernetes through GCP IAM.

## `argo-user`

This ServiceAccount is intended for human access to Argo Server for the current phase of the deployment.

SSO/OIDC is intentionally **not** part of this initial deployment.

Instead, users can receive a short-lived ServiceAccount token:

```bash
kubectl create token argo-user -n argo
```

The token is then used as a bearer token when accessing Argo Server.

The account is intentionally kept minimally privileged and read-oriented.

SSO/OIDC can be introduced later without changing the overall Argo installation structure.

---

# Node pool placement

The Argo Server and Workflow Controller are pinned to a dedicated GKE node pool using:

```yaml
nodeSelector:
  cloud.google.com/gke-nodepool: argo-system
```

The upstream Argo manifests already include:

```yaml
kubernetes.io/os: linux
```

so the effective selector is:

```yaml
nodeSelector:
  cloud.google.com/gke-nodepool: argo-system
  kubernetes.io/os: linux
```

Both conditions must match.

The workflow pods themselves are not automatically pinned to this node pool by this configuration. Workflow workload placement should be decided separately based on workload isolation/resource requirements.

---

# Artifact storage

MinIO was used during local development to prove the artifact-repository path.

**MinIO is not part of the GKE production architecture.**

Production artifact storage will use Google Cloud Storage.

The intended production flow is:

```text
Workflow Pod
     |
     v
GKE Workload Identity
     |
     v
Google IAM
     |
     v
GCS bucket
```

No service-account JSON key should be mounted into workflow pods for this architecture.

The exact GCS artifact repository configuration and required IAM permissions are part of the remaining GKE integration work.

---

# Workflow execution model

The final workflow execution path is:

```text
Python / Hera client
        |
        v
Argo Server
        |
        v
Workflow Controller
        |
        v
Workflow Pod
   +----------------------+
   | argoexec             |
   | private registry     |
   |                      |
   | application image    |
   | private registry     |
   +----------------------+
        |
        v
GCP services / artifacts
```

The local environment demonstrated that:

- Hera can submit workflows to Argo.
- In-cluster clients can use the Kubernetes ServiceAccount token mounted into their pod.
- Argo Server requires a bearer token when using client authentication.
- The ServiceAccount token already injected into a pod can be read from:
  `/var/run/secrets/kubernetes.io/serviceaccount/token`
- Workflow pods can use a dedicated `argo-workflow` ServiceAccount.
- Argo executor images can be redirected to the private registry.
- Workflow images can also be redirected to the private registry.
- Multiple-task DAG workflows work with private images.

---

# Important ServiceAccount token behavior

When a pod uses a Kubernetes ServiceAccount, Kubernetes provides:

```text
/var/run/secrets/kubernetes.io/serviceaccount/
├── ca.crt
├── namespace
└── token
```

These files have different purposes:

- `token` — ServiceAccount bearer credential
- `ca.crt` — CA certificate used to verify the Kubernetes API server
- `namespace` — pod's namespace

The files are exposed through the Kubernetes projected-volume mechanism.

The visible files are symlinks through:

```text
..data/
```

which points to the currently active versioned directory.

This indirection allows Kubernetes to atomically switch the whole projected credential set when it refreshes/rotates the data.

---

# Local air-gap validation performed before production

The local `kind` environment was intentionally made restrictive.

The test environment demonstrated:

```text
Node -> private registry        ✅
Node -> Internet                ❌
IPv4 external traffic           ❌
IPv6 external traffic           ❌
Argo images from private repo   ✅
Workflow images from private repo ✅
argoexec from private repo      ✅
Workflow RBAC                   ✅
Internal MinIO connectivity     ✅
Argo artifact repository path   tested
```

The local Docker network had both IPv4 and IPv6 enabled.

Docker firewall rules were used to block traffic originating from the Kind network from reaching outside the internal network.

The important containerd configuration detail was that the internal registry is HTTP, so every Kind node required a containerd registry `hosts.toml` entry.

Example:

```toml
server = "http://kind-registry:5000"

[host."http://kind-registry:5000"]
  capabilities = ["pull", "resolve"]
```

This was necessary because connectivity to the registry alone does not tell containerd that the registry should be contacted over HTTP instead of HTTPS.

---

# Production checklist

Before deployment to GKE, verify every item below.

## Argo installation

- [ ] Correct, pinned Argo Workflows release is used.
- [ ] Upstream `install.yaml` is not manually modified.
- [ ] Kustomize overlay renders successfully.

## Private images

- [ ] `argocli:v4.1.1` exists in private registry.
- [ ] `workflow-controller:v4.1.1` exists in private registry.
- [ ] `argoexec:v4.1.1` exists in private registry.
- [ ] All workflow application images exist in private registry.
- [ ] No `quay.io/argoproj/*` references remain in the rendered production manifests.

## Argo Server

- [ ] `--secure=false` is configured.
- [ ] `--base-href /genai/argo/` is configured.
- [ ] Readiness probe uses HTTP.
- [ ] Argo Server is pinned to the intended GKE node pool.
- [ ] Gateway API `HTTPRoute` is configured.
- [ ] Gateway strips/re-writes `/genai/argo/` correctly.
- [ ] External URL works.
- [ ] UI assets and API requests work through the sub-path.

## ServiceAccounts

- [ ] Upstream `argo` ServiceAccount retained.
- [ ] Upstream `argo-server` ServiceAccount retained.
- [ ] `argo-workflow` ServiceAccount exists.
- [ ] `argo-workflow` has required Kubernetes RBAC.
- [ ] `argo-workflow` has GKE Workload Identity configuration.
- [ ] `argo-user` ServiceAccount exists.
- [ ] `argo-user` is minimally privileged.
- [ ] Short-lived token access works.

## GKE / Google Cloud

- [ ] GKE Workload Identity is enabled/available.
- [ ] IAM configuration for `argo-workflow` is complete.
- [ ] GCS artifact bucket exists.
- [ ] GCS IAM permissions are least-privilege.
- [ ] Artifact Registry permissions are configured as required.
- [ ] No GCP service-account JSON key is required inside workflow pods.

## Artifact storage

- [ ] Production uses GCS, not MinIO.
- [ ] Argo artifact repository configuration points to GCS.
- [ ] Workflow can upload an artifact.
- [ ] Workflow can consume an artifact.
- [ ] Artifact permissions work through Workload Identity.

## Workflows

- [ ] Hera/Python backend can submit workflows.
- [ ] Backend uses the internal Argo Service.
- [ ] Workflow uses `argo-workflow`.
- [ ] Workflow executor uses the private `argoexec` image.
- [ ] Workflow workload images use the private registry.
- [ ] Multi-step DAG works.
- [ ] Workflow logs work.
- [ ] Artifact passing works.
- [ ] Failure/retry behavior has been tested.

## Production hardening

- [ ] Resource requests/limits reviewed.
- [ ] Workflow controller/server resource sizing reviewed.
- [ ] Node-pool capacity verified.
- [ ] Authentication strategy reviewed.
- [ ] SSO/OIDC decision revisited if required.
- [ ] Network policies / platform firewall rules reviewed.
- [ ] Monitoring/metrics integrated.
- [ ] Backup/retention requirements reviewed.

---

# Rendering and validation workflow

Before every production change:

```bash
kubectl kustomize overlays/gke/ > /tmp/argo-prod.yaml
```

Check for public Argo images:

```bash
grep -n 'quay.io/argoproj' /tmp/argo-prod.yaml
```

This should return no output.

Check Argo images:

```bash
grep -A1 -n 'image:' /tmp/argo-prod.yaml | \
  grep -E 'argocli|workflow-controller|argoexec'
```

Check node placement:

```bash
yq '
  select(.kind == "Deployment" and .metadata.name == "argo-server") |
  .spec.template.spec.nodeSelector
' /tmp/argo-prod.yaml

yq '
  select(.kind == "Deployment" and .metadata.name == "workflow-controller") |
  .spec.template.spec.nodeSelector
' /tmp/argo-prod.yaml
```

Review the final manifest before applying.

Only after review:

```bash
kubectl apply -k overlays/gke/
```

---

# Current status

The following parts have been validated locally and are considered the reference behavior for the production implementation:

```text
Private Argo installation        ✅
Private argoexec                  ✅
Private workflow images           ✅
Restricted external access        ✅
Containerd private registry       ✅
Workflow ServiceAccount/RBAC      ✅
In-cluster Hera client             ✅
Argo Server HTTP                   ✅
Argo base path                    ✅
Reverse-proxy path rewriting      ✅
Dedicated node-pool placement      ✅
Local artifact storage path        ✅
```

The remaining production-specific integration work is primarily:

```text
GKE Workload Identity
        ↓
GCS artifact repository
        ↓
Gateway API HTTPRoute
        ↓
Final GKE deployment
        ↓
End-to-end production workflow
```

---

# References

Argo Workflows:

- https://argo-workflows.readthedocs.io/en/latest/installation/
- https://argo-workflows.readthedocs.io/en/latest/argo-server/
- https://argo-workflows.readthedocs.io/en/latest/workflow-controller-configmap/
- https://argo-workflows.readthedocs.io/en/latest/workflow-rbac/
- https://argo-workflows.readthedocs.io/en/latest/access-token/
- https://argo-workflows.readthedocs.io/en/latest/service-accounts/

Hera:

- https://hera.readthedocs.io/en/stable/user-guides/hera-tutorial/
- https://hera.readthedocs.io/en/stable/walk-through/script-templates/
- https://hera.readthedocs.io/en/stable/walk-through/artifacts/

Google Cloud / GKE:

- https://cloud.google.com/kubernetes-engine/docs/concepts/workload-identity
- https://cloud.google.com/kubernetes-engine/docs/how-to/deploying-gateways
- https://cloud.google.com/kubernetes-engine/docs/how-to/service-accounts
