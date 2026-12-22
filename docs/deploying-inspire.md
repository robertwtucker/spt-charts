# Deploying Quadient Inspire on Kubernetes

A guide for Presales engineers and Partners who need Inspire running on a Kubernetes cluster for a demo or a proof of concept.

You'll end up with ICM, Scaler and Interactive (Inspire R17) running in one namespace on a single-node cluster, backed by PostgreSQL, installed from a signed Helm chart. Adding Adapt is optional and covered near the end.

> [!IMPORTANT]
> This is a demo and POC setup. It runs everything on one node, keeps data on local disk and reaches the applications through `kubectl port-forward`. See the [Unified Kubernetes deployment guide (R17)] for production considerations and the platforms R&D supports.

## Contents

- [What gets deployed](#what-gets-deployed)
- [Before you start](#before-you-start)
- [Set up a cluster](#set-up-a-cluster)
- [Deploy Inspire](#deploy-inspire)
- [Check that it works](#check-that-it-works)
- [Add Adapt (optional)](#add-adapt-optional)
- [Upgrade, back up and tear down](#upgrade-back-up-and-tear-down)
- [When something goes wrong](#when-something-goes-wrong)
- [About the charts](#about-the-charts)

## What gets deployed

```mermaid
flowchart LR
  you["Your machine<br/>Designer, browser"] -- "kubectl port-forward" --> ns
  subgraph ns["namespace: inspire"]
    icm["ICM<br/>:30353"]
    scaler["Scaler + IPS<br/>:30600"]
    interactive["Interactive + IPS<br/>:30701"]
    pg[("PostgreSQL 16")]
    es[("Elasticsearch<br/>optional")]
    scaler --> icm
    interactive --> icm
    icm --> pg
    scaler --> pg
    interactive --> pg
    interactive -.-> es
  end
```

| Piece                      | Where it comes from                                               | Notes                                                                                                    |
| -------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| ICM, Scaler, Interactive   | The `inspire` chart, `oci://ghcr.io/robertwtucker/charts/inspire` | Chart `1.0.0`, appVersion `17.4`. Scenario Engine and Automation are in the chart but switched off here. |
| PostgreSQL 16              | [`examples/postgresql.yaml`](examples/postgresql.yaml)            | One StatefulSet with 4 databases: `icm`, `scaler`, `interactive`, `scenario`.                            |
| Elasticsearch 8            | [`examples/elasticsearch.yaml`](examples/elasticsearch.yaml)      | Only needed for full-text search in Interactive.                                                         |
| Scaler storage and logging | [`examples/scaler-prereqs.yaml`](examples/scaler-prereqs.yaml)    | A shared-storage PVC and a logger ConfigMap.                                                             |
| Your settings              | [`examples/inspire-values.yaml`](examples/inspire-values.yaml)    | Image tags, database wiring, resource sizes for a small node.                                            |

The database and Elasticsearch are plain manifests on purpose. They're small, you can read every line, and nothing in them is tied to a third-party chart that can disappear upstream.

## Before you start

### A cluster

Any conformant Kubernetes 1.23 or later should work. These are the 3 this guide covers:

| Target                                  | Use it for                                                | Status                            |
| --------------------------------------- | --------------------------------------------------------- | --------------------------------- |
| [Colima](#colima-on-a-mac)              | Day-to-day work on a Mac                                  | Tested                            |
| [Rancher Desktop](#rancher-desktop)     | A packaged, GUI-driven cluster on macOS, Windows or Linux | Tested                            |
| [K3s on a Linux VM](#k3s-on-a-linux-vm) | A shared demo server                                      | Tested (SPT's hosted demo server) |

All 3 run K3s underneath and ship the `local-path` storage class, which is why the same manifests work on each.

Managed clouds (AKS, EKS, GKE, OKE) and OpenShift are out of scope. The chart supports them; this guide doesn't test them.

### Tools

- `kubectl`, with its context pointed at your cluster
- `helm` 3.14 or later. Use Helm 4 if you plan to add Adapt.
- `openssl`, to generate passwords
- `git`, to get the example files:

```bash
git clone https://github.com/robertwtucker/spt-charts.git
cd spt-charts
```

Every command below runs from the root of that clone.

### Access

You need 2 things from Quadient before you can install:

1. **Credentials for the Inspire container registry.** The example values pull from `registry.sptcloud.com/flex/*`, SPT's registry. For partners, you will need to pull images from Quadient's distribution registry (quadientdistribution.azurecr.io/flex/\*) and store them in your own registry. See the [Obtaining Container Images reference guide](https://www.quadient.com/documentation?productId=inspire-flex-general&prefix=deployment&component=obtaining-container-images&documentType=reference-guide&version=17.0&language=en) for more information. Be sure to change every `image.name` in `inspire-values.yaml` to match your configuration.
2. **A cloud licensing URL.** Inspire in containers uses cloud licensing. Inspire License Manager isn't supported there.

### Sizing

4 CPUs and 8 GiB of memory runs this stack on Colima. I'd give it 10 GiB if you add Elasticsearch, and plan on roughly 50 GiB of disk for images and volumes.

The example values cut the chart's default resource requests way down. The chart assumes a production node (IPS alone asks for 2 CPUs and 3 GiB). If pods get `OOMKilled`, IPS memory is the first thing to raise.

### Apple Silicon

Inspire images are `linux/amd64` only. On an M-series Mac they run under emulation, and the choice of emulator matters a lot:

- **Rosetta (via Apple's Virtualization framework): use this.** The stack installs in about 4.5 minutes.
- **QEMU: avoid it.** Its translator breaks the JVM's JIT compiler. Scaler and Interactive crash with `SIGILL` or `SIGSEGV`, and the JVM flags that stop the crashes make startup take 30 minutes or more.

## Set up a cluster

Pick one. When `kubectl get nodes` shows a `Ready` node, move on to [Deploy Inspire](#deploy-inspire).

### Colima on a Mac

```bash
brew install colima socket_vmnet
sudo brew services start socket_vmnet

colima start \
  --arch aarch64 \
  --vm-type vz \
  --vz-rosetta \
  --cpu 4 \
  --memory 8 \
  --disk 100 \
  --kubernetes \
  --network-address
```

`--network-address` gives the VM an IP your Mac can route to. Without it, `kubectl` fails with "no route to host".

If `kubectl` still points at an old cluster after you delete and recreate Colima, run `colima kubernetes reset`. That clears the old K3s state and rewrites your kubeconfig.

### Rancher Desktop

1. Install Rancher Desktop and open **Preferences**.
2. **Kubernetes:** enabled. Any 1.23+ version.
3. **Container Engine:** `containerd` or `dockerd`, either works.
4. **Virtual Machine:** 4 CPUs, 8 GB memory.
5. **On an Apple Silicon Mac:** under **Virtual Machine → Emulation**, choose **VZ** and turn on **Rosetta support**.
6. **On Windows:** Rancher Desktop runs in WSL 2, so memory and CPU limits come from `%UserProfile%\.wslconfig` rather than the Preferences dialog.

Rancher Desktop sets the `rancher-desktop` kubectl context for you.

### K3s on a Linux VM

Use an `x86_64` VM with at least 4 vCPUs and 8 GB of memory.

```bash
curl -sfL https://get.k3s.io | sh -
sudo cat /etc/rancher/k3s/k3s.yaml   # kubeconfig; copy it to your workstation
```

If the VM is on the internet, don't open the Kubernetes API port (6443) to it. Leave 22 and 443 open, and reach the API through an SSH tunnel:

```bash
ssh -N -L 16443:127.0.0.1:6443 -o ExitOnForwardFailure=yes you@your-vm
```

Then set the `server:` in your copied kubeconfig to `https://127.0.0.1:16443`. TLS verification still works, because K3s puts `127.0.0.1` in its certificate. `ssh -N` prints nothing when it succeeds. A terminal that looks hung is the tunnel working.

## Deploy Inspire

Set the namespace once, and every command below uses it:

```bash
export NS=inspire
kubectl create namespace "$NS"
```

### 1. Create the secrets

You create each Secret yourself, and the database and admin passwords are generated on the spot. The repo holds no passwords.

```bash
# Container registry. read -s keeps the password out of your shell history.
read -rp 'Registry user: ' REG_USER
read -rsp 'Registry password: ' REG_PASS; echo
kubectl -n "$NS" create secret docker-registry spt-registry \
  --docker-server=registry.sptcloud.com \
  --docker-username="$REG_USER" \
  --docker-password="$REG_PASS"
unset REG_PASS

# PostgreSQL superuser
kubectl -n "$NS" create secret generic postgresql \
  --from-literal=postgres-user=postgres \
  --from-literal=postgres-password="$(openssl rand -hex 16)"

# Inspire admin password and cloud licensing URL
kubectl -n "$NS" create secret generic spt-secrets \
  --from-literal=admin-pass="$(openssl rand -hex 16)" \
  --from-literal=license-server='<your cloud licensing URL>'
```

`admin-pass` is the password for ICM's admin and for the Scaler and Interactive system users. You'll read it back in [Check that it works](#check-that-it-works).

### 2. Install PostgreSQL

```bash
kubectl -n "$NS" apply -f docs/examples/postgresql.yaml
kubectl -n "$NS" rollout status statefulset/inspire-db-postgresql --timeout=5m
```

The first start creates the 4 Inspire databases. The pod only reports Ready once that has finished.

### 3. Install Elasticsearch (optional)

Skip this unless you want full-text search in Interactive.

```bash
kubectl -n "$NS" create secret generic elasticsearch \
  --from-literal=elastic-username=elastic \
  --from-literal=elastic-password="$(openssl rand -hex 16)"

kubectl -n "$NS" apply -f docs/examples/elasticsearch.yaml
kubectl -n "$NS" rollout status statefulset/inspire-es-elasticsearch --timeout=5m
```

Elasticsearch runs with authentication on and HTTP TLS off. That's a deliberate choice for traffic that never leaves the cluster. Turn TLS on before you expose it anywhere.

### 4. Create Scaler's storage and logger config

```bash
kubectl -n "$NS" apply -f docs/examples/scaler-prereqs.yaml
```

The chart's own Scaler volume asks for `ReadWriteMany`, which `local-path` can't provide. This pre-creates a `ReadWriteOnce` claim and the values file points Scaler at it. On `local-path` the claim shows `Pending` until Scaler's pod is scheduled. That's normal.

### 5. Install the chart

Open `docs/examples/inspire-values.yaml` and set the image tags to the hotfix you want.

Make sure every tag exists in the registry you pull from. A newly published hotfix may not have reached `registry.sptcloud.com` yet, and the pods sit in `ImagePullBackOff` until it does. If you use a Docker-based engine, you can pull the images from Quadient's registry, retag them with the names in the values file, and let the cluster use the local copies. The example pull policy is `IfNotPresent`, so no push is needed. The [Obtaining Container Images reference guide](https://www.quadient.com/documentation?productId=inspire-flex-general&prefix=deployment&component=obtaining-container-images&documentType=reference-guide&version=17.0&language=en) covers the pull.

```bash
docker pull quadientdistribution.azurecr.io/flex/icm:<tag>
docker tag quadientdistribution.azurecr.io/flex/icm:<tag> registry.sptcloud.com/flex/icm:<tag>
```

Repeat for `scaler`, `interactive` and `ips`. Then install:

```bash
helm upgrade --install inspire oci://ghcr.io/robertwtucker/charts/inspire \
  --version 1.0.0 \
  --namespace "$NS" \
  --values docs/examples/inspire-values.yaml \
  --wait --timeout 15m
```

If you installed Elasticsearch in step 3, add a second values file. Later files win:

```bash
  --values docs/examples/inspire-values.yaml \
  --values docs/examples/inspire-values-fulltext.yaml \
```

Expect about 5 minutes on Colima with Rosetta. Scaler is usually last.

If `--wait` times out (for example, while images are still pulling), Helm marks the release `failed` even though the pods may recover on their own. Fix the cause, then run the same command again. It's safe to repeat and brings the release to `deployed`.

Helm prints the release notes at the end. Keep them; they list the port-forward commands.

## Check that it works

### Pods

```bash
kubectl -n "$NS" get pods
```

You want `inspire-icm`, `inspire-scaler` and `inspire-interactive` pods `Running` with every container ready, and no `CrashLoopBackOff` or `ImagePullBackOff`.

On a fresh install, Scaler also runs a one-off job that imports its starting configuration into ICM. Wait for it:

```bash
kubectl -n "$NS" wait --for=condition=complete job/inspire-scaler-import --timeout=15m
kubectl -n "$NS" delete job/inspire-scaler-import
```

### Reach the applications

Run each in its own terminal, or background them:

```bash
kubectl -n "$NS" port-forward svc/inspire-icm 30353:30353
kubectl -n "$NS" port-forward svc/inspire-scaler 30600:30600
kubectl -n "$NS" port-forward svc/inspire-interactive 30701:30701
```

| Application                 | Address                              | User     |
| --------------------------- | ------------------------------------ | -------- |
| ICM (connect from Designer) | `localhost:30353`                    | `admin`  |
| Scaler                      | <http://localhost:30600/>            | `scaler` |
| Interactive                 | <http://localhost:30701/interactive> | `system` |

All 3 use the password you generated in step 1:

```bash
kubectl -n "$NS" get secret spt-secrets -o jsonpath='{.data.admin-pass}' | base64 -d; echo
```

## Add Adapt (optional)

Adapt adds the Adapt License Server and puts the Adapt UA binaries inside every Scaler pod, so Scaler workflows can call UA. The [adapt chart's README](../adapt/README.md) covers it in detail. What matters for this guide:

- **The `adapt` chart includes Inspire.** It pulls the same `inspire` chart in as a subchart. So `adapt` replaces step 5. Installing both fails, because the 2 releases try to own the same objects. Steps 1 to 4 stay the same.
- You need Helm 4. The Scaler-side change ships as a Helm 4 post-renderer plugin.
- You need 2 license files from Quadient: `LicSer.lic` for the License Server and `adeptua.lic` for UA. The demo license is pinned to the hostname `sandbox`.
- You need access to `registry.sptcloud.com` for the Adapt images. The UA image reference is fixed in the chart.

Your Inspire settings move under an `inspire:` key. With [`yq`](https://github.com/mikefarah/yq) that's one command:

```bash
yq '{"inspire": .} | .inspire.enabled = true | .imagePullSecrets = [{"name": "spt-registry"}]' \
  docs/examples/inspire-values.yaml > adapt-values.yaml

helm plugin install ./adapt/post-renderer   # once per machine

helm upgrade --install adapt oci://ghcr.io/robertwtucker/charts/adapt \
  --version 1.0.0 \
  --namespace "$NS" \
  --values adapt-values.yaml \
  --set licenseServer.license="$(base64 < LicSer.lic | tr -d '\n')" \
  --set ua.license="$(base64 < adeptua.lic | tr -d '\n')" \
  --post-renderer adapt-scaler-inject \
  --wait --timeout 15m
```

The license files are binary, so they go in base64-encoded. `base64 < file | tr -d '\n'` gives the same one-line output on macOS and Linux.

Two limits worth knowing: one Adapt release per namespace, and an Adapt install without `ua.license` still succeeds but UA fails its license check at runtime.

## Upgrade, back up and tear down

### Before any upgrade

**Back up the databases first.** Helm can't roll back a schema migration, and Scaler and Interactive migrate their schemas on startup.

```bash
mkdir -p backup
for db in icm scaler interactive; do
  kubectl -n "$NS" exec inspire-db-postgresql-0 -- \
    pg_dump -U postgres -Fc "$db" > "backup/$db.dump"
done
```

Check the new image tags still exist before you rely on them, and the old ones too if your rollback plan is "go back to the previous tag". Quadient can withdraw tags from its registry. A running pod proves nothing: it can keep running for years on a cached copy of an image whose tag is gone. Pull each tag once (`docker pull`, `crane manifest`) and see that it resolves.

To see what's actually running, read the images off the pods. `helm list` shows the chart's `appVersion` in its `APP VERSION` column, and that can differ from the image tags:

```bash
kubectl -n "$NS" get pods -o custom-columns='POD:.metadata.name,IMAGES:.spec.containers[*].image'
```

### Upgrade with Interactive scaled to zero

**Keep Interactive down while ICM upgrades.** During a rolling upgrade there are briefly 2 ICM pods, old and new, behind one Service. An Interactive pod that starts in that window can connect to the old ICM, fail its version check and stay broken: Tomcat keeps running, so the pod never restarts, `restartCount` stays 0, and it serves 404s while looking like it's still starting. It doesn't recover by itself.

```bash
kubectl -n "$NS" scale deploy/inspire-interactive --replicas=0

helm upgrade inspire oci://ghcr.io/robertwtucker/charts/inspire \
  --version <new chart version> --namespace "$NS" \
  --values docs/examples/inspire-values.yaml \
  --set interactive.replicaCount=0 \
  --wait --timeout 30m

# Wait until exactly one ICM pod is listed, on the new image, and ready
kubectl -n "$NS" get pods -l role=icm \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[0].image,READY:.status.containerStatuses[0].ready'

# Then bring Interactive back
helm upgrade inspire oci://ghcr.io/robertwtucker/charts/inspire \
  --version <new chart version> --namespace "$NS" \
  --values docs/examples/inspire-values.yaml \
  --wait --timeout 15m
```

The `--set interactive.replicaCount=0` keeps Helm from scaling Interactive back up partway through the first upgrade.

If you already have an Interactive pod stuck that way, delete it once ICM is fully upgraded. Its replacement will start cleanly.

### Tear down

```bash
helm -n "$NS" uninstall inspire
kubectl -n "$NS" delete -f docs/examples/scaler-prereqs.yaml
kubectl -n "$NS" delete -f docs/examples/elasticsearch.yaml --ignore-not-found
kubectl -n "$NS" delete -f docs/examples/postgresql.yaml
```

That keeps the database volume, so a reinstall picks up where you left off. To start from nothing, delete the namespace, which takes the volumes and secrets with it:

```bash
kubectl delete namespace "$NS"
```

## When something goes wrong

| What you see                                                    | Likely cause                                            | What to do                                                                                      |
| --------------------------------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Scaler or Interactive crash with `SIGILL` / `SIGSEGV` on a Mac  | Running under QEMU                                      | Recreate the cluster with VZ and Rosetta ([Apple Silicon](#apple-silicon))                      |
| Scaler's PVC stays `Pending` and Scaler never schedules         | The chart created its own `ReadWriteMany` claim         | Check `scaler.sharedStorage.existingClaim` is set and you applied `scaler-prereqs.yaml`         |
| `ImagePullBackOff`                                              | Wrong registry credentials, or the tag no longer exists | `kubectl -n "$NS" describe pod <pod>` shows which. Check the tag resolves.                      |
| A pod is `OOMKilled`                                            | Resource requests set for a small node                  | Raise `ips.resources` memory first, then the JVM container's limit                              |
| Interactive stuck at 1/2 ready, serving 404, 0 restarts         | It started against an old ICM during an upgrade         | Delete the pod once ICM is fully upgraded ([Upgrade](#upgrade-with-interactive-scaled-to-zero)) |
| Scaler killed by its liveness probe before it finishes starting | Slow node or emulation                                  | Raise `scaler.livenessProbe.initialDelaySeconds` (the example uses 240)                         |
| `helm upgrade --wait` died halfway on a remote cluster          | The SSH tunnel dropped and took the connection with it  | Run long upgrades from `tmux` on the server itself                                              |

### Ingress

The example reaches everything through `kubectl port-forward`, and that's deliberate. Chart 4.0.0 only builds Ingress objects for `haproxy`, `nginx` or Azure Application Gateway (`global.ingress.type`), and it routes ICM and Interactive by path prefix. K3s, Colima and Rancher Desktop ship Traefik.

If you need hostnames on a shared server, leave the chart's ingress off and write your own `Ingress` objects for the 3 Services. On Traefik v3, raise `readTimeout` too: its 60-second default includes the request body and cuts off large uploads.

## About the charts

The `inspire` chart in this repo is a **verbatim mirror** of the chart R&D publishes with each Inspire release. SPT changes no templates. Everything specific to a deployment lives in a values file like the one in `examples/`. The one exception is a `dependencies:` block added to `Chart.yaml` so `helm lint` passes. R&D has agreed to add it to their next chart version, and then the mirror goes back to byte-identical.

Chart versions follow their own SemVer line, separate from Inspire's. Chart `1.x` is Inspire R17; R18 will start `2.x`. The upstream chart version is recorded in the `com.quadient.spt.refarch.upstream-chart-version` annotation:

```bash
helm show chart oci://ghcr.io/robertwtucker/charts/inspire --version 1.0.0
```

Every published chart is signed with cosign (keyless, from GitHub Actions). To verify one before you install it:

```bash
cosign verify ghcr.io/robertwtucker/charts/inspire:1.0.0 \
  --certificate-identity-regexp '^https://github.com/robertwtucker/spt-charts/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

How charts get built, tested and released is in [RELEASING.md](../RELEASING.md).
