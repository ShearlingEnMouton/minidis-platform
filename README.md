# minidis-platform

Infrastructure for running [minidis](https://github.com/ShearlingEnMouton/minidis) on Google Kubernetes Engine (GKE) Autopilot. The cloud resources are defined with Terraform, and the workloads are deployed with Argo CD from this repository (GitOps).

The state bucket, the GKE cluster, the Argo CD installation, [minidis-operator](https://github.com/ShearlingEnMouton/minidis-operator) and a minidis instance managed by it, and Prometheus and Grafana from kube-prometheus-stack are in place. `terraform plan` in pull requests is planned.

## Architecture

```mermaid
flowchart LR
  repo["GitHub repository<br/>Terraform code, Argo CD apps"]
  ci["GitHub Actions<br/>fmt and validate on pull requests"]
  tf["Terraform<br/>bootstrap, gke, argocd"]
  state[("Cloud Storage<br/>Terraform state")]
  opRepo["minidis-operator repository<br/>CRD, RBAC, controller"]
  ghcr[("GHCR<br/>minidis and operator images")]

  subgraph gcp["Google Cloud, europe-west9"]
    subgraph gke["GKE Autopilot cluster, custom VPC"]
      argocd["Argo CD"]
      operator["minidis-operator"]
      cr["Minidis resource"]
      minidis["minidis<br/>StatefulSet, Services"]
      sealed["sealed-secrets controller"]
      monitoring["kube-prometheus-stack<br/>Prometheus, Grafana"]
    end
  end

  repo --> ci
  repo --> tf
  tf --> state
  tf -->|creates cluster, installs Argo CD| gke
  argocd -->|watches argocd/apps, deploy/minidis, deploy/monitoring| repo
  argocd -->|reads release tag| opRepo
  argocd -->|deploys| operator
  argocd -->|deploys| cr
  operator -->|reconciles| cr
  operator -->|creates| minidis
  argocd -->|deploys| sealed
  argocd -->|deploys| monitoring
  monitoring -->|scrapes /metrics| minidis
  minidis -.->|pulls image| ghcr
```

Terraform creates the cloud resources, installs Argo CD and registers one root Application. From there, Argo CD deploys whatever `argocd/apps` on the default branch describes: minidis-operator, and a `Minidis` resource that the operator turns into a running minidis server.

## Layout

| Path | Content |
| --- | --- |
| `terraform/bootstrap` | The Cloud Storage bucket that stores the Terraform state of the other configurations |
| `terraform/gke` | The VPC network and subnet, and the GKE Autopilot cluster |
| `terraform/argocd` | The Argo CD installation on the cluster, from the official Helm chart |
| `argocd/apps` | Helm chart that renders the Argo CD Applications. `values.yaml` pins the version of each application |
| `deploy/minidis` | Helm chart that renders the `Minidis` resource, the `PodMonitor` that scrapes it and the Grafana dashboard |
| `deploy/monitoring` | Plain manifests for the `monitoring` namespace: the `SealedSecret` that holds the Grafana admin credentials |

## Requirements

- Terraform 1.17 or later
- The Google Cloud CLI (`gcloud`), signed in with an account that can create resources in the target project:

  ```sh
  gcloud auth login
  gcloud auth application-default login
  gcloud auth application-default set-quota-project <project-id>
  ```

  Terraform reads the Application Default Credentials (ADC) created by the second command. No service account key is stored in this repository.

## Bootstrap

The other configurations store their state in a Cloud Storage bucket, so the bucket has to exist first. `terraform/bootstrap` creates it and keeps its own state locally, because the bucket it would use does not exist yet.

```sh
cd terraform/bootstrap
cp terraform.tfvars.example terraform.tfvars   # set project_id
terraform init
terraform plan
terraform apply
```

The bucket is named `<project-id>-tfstate` and is created in `europe-west9` by default. Object versioning is enabled, so an earlier version of a state file can be restored after a bad write. Access is controlled through IAM only (uniform bucket-level access), and public access is blocked.

`terraform output state_bucket` prints the bucket name.

The local state file `terraform/bootstrap/terraform.tfstate` is not committed. It is needed only to change or delete the bucket later. If it is lost, the bucket can be brought back under Terraform with `terraform import`.

| Variable | Default | Description |
| --- | --- | --- |
| `project_id` | none | Google Cloud project that holds the bucket |
| `region` | `europe-west9` | Location of the bucket |

## GKE cluster

`terraform/gke` creates:

- The Kubernetes Engine and Compute Engine APIs in the project. Destroying the configuration leaves them enabled, because other tools in the project may rely on them.
- A custom-mode VPC network named after the cluster, without automatically created subnets.
- One subnet in the cluster region. Its primary range holds the node addresses, and two secondary ranges hold the Pod and Service addresses, as required by VPC-native clusters. GKE Autopilot clusters are always VPC-native.
- A regional GKE Autopilot cluster on the default release channel. Google manages the nodes: they are created when Pods are scheduled, so a new cluster has no nodes.

The state is stored in the bootstrap bucket under the `gke` prefix. Run the bootstrap step first, and update the `bucket` value of the `backend "gcs"` block in `versions.tf` if the project ID is different. A backend block cannot use variables.

```sh
cd terraform/gke
cp terraform.tfvars.example terraform.tfvars   # set project_id
terraform init
terraform plan
terraform apply
```

Creating the cluster takes about ten minutes. Deletion protection is turned off on the cluster, so `terraform destroy` removes it. Review the plan before applying any change that replaces the cluster.

To connect `kubectl`, run the command printed by `terraform output -raw get_credentials_command`. It adds the cluster to the kubeconfig file and makes it the current context.

| Variable | Default | Description |
| --- | --- | --- |
| `project_id` | none | Google Cloud project that holds the network and the cluster |
| `region` | `europe-west9` | Region of the subnet and the cluster |
| `cluster_name` | `minidis` | Name of the cluster. Also used for the network and the secondary range names |
| `subnet_node` | `10.10.0.0/20` | Primary range of the subnet, for node addresses |
| `subnet_pod` | `10.20.0.0/16` | Secondary range for Pod addresses |
| `subnet_service` | `10.30.0.0/20` | Secondary range for Service ClusterIP addresses |

The three ranges must not overlap. They cannot be changed on an existing cluster without recreating it, so the Pod range is sized generously: GKE reserves a block of Pod addresses for each node, not for each Pod.

| Output | Description |
| --- | --- |
| `cluster_name` | Name of the cluster |
| `cluster_location` | Region of the cluster |
| `get_credentials_command` | `gcloud` command that adds the cluster to the local kubeconfig |

## Argo CD

`terraform/argocd` installs Argo CD into the `argocd` namespace with the `argo-cd` chart from the Argo project Helm repository. It is a separate configuration from `terraform/gke`: the Helm provider needs the address and credentials of a cluster that already exists, and configuring a provider from a resource created in the same configuration breaks when the cluster does not exist yet or is replaced.

The configuration reads the cluster created by `terraform/gke` with a `google_container_cluster` data source and gets a short-lived access token from `google_client_config`, so no kubeconfig file and no stored credential is involved. Its state is stored in the bootstrap bucket under the `argocd` prefix.

```sh
cd terraform/argocd
cp terraform.tfvars.example terraform.tfvars   # set project_id
terraform init
terraform plan
terraform apply
```

The chart version is pinned in `main.tf`. `values.yaml` holds only the values that differ from the chart defaults:

- The application controller, the repo server, the API server and Redis run with small resource requests. GKE Autopilot bills Pod requests and gives every container without requests 0.5 vCPU and 2 GiB of memory, so each component sets its own.
- Dex (single sign-on), the notifications controller and the ApplicationSet controller are turned off, because this setup does not use them.
- `configs.cm` adds a health check for `Minidis` resources. Argo CD has no built-in health assessment for custom resources, so a short Lua script reads the `Ready` condition that minidis-operator sets: `True` is reported as Healthy, the `ReconcileFailed` reason as Degraded, and anything else as Progressing.

A second release installs the `argocd-apps` chart with `apps-values.yaml`. It creates one Application, `apps`, that points Argo CD at `argocd/apps` on the default branch of this repository. This is the only Application that Terraform manages. `argocd/apps` is a Helm chart, which Argo CD detects from its `Chart.yaml` and renders into the other Applications; changing an application only needs a commit to that directory. See [Applications](#applications).

The Argo CD server is reachable only inside the cluster (`ClusterIP`). To open the web UI:

```sh
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Then open `https://localhost:8080` and sign in as `admin`. `terraform output -raw argocd_admin_password_command` prints the command that reads the initial password. The password is not exposed as a Terraform output, so it is not written to the Terraform state.

| Variable | Default | Description |
| --- | --- | --- |
| `project_id` | none | Google Cloud project that holds the cluster |
| `region` | `europe-west9` | Region of the cluster |
| `cluster_name` | `minidis` | Name of the cluster created by `terraform/gke` |

## Applications

`argocd/apps/values.yaml` holds the version of every application. Rolling out a new version means changing it there and merging the change to `main`; Argo CD picks it up on its next poll of the repository.

```yaml
operator:
  version: v0.4.0
minidis:
  version: "1.1.1"
kubePrometheusStack:
  version: 94.4.1
  values: {}
sealedSecrets:
  version: 2.22.0
  values: {}
```

For the charts from external Helm repositories, `values` holds the chart values. The Application passes them to the chart unchanged through `helm.valuesObject`, so the keys follow the chart's own values file.

| Application | Source | Description |
| --- | --- | --- |
| `minidis-operator` | `config/default` of the minidis-operator repository, at the release tag `operator.version` | Installs the `Minidis` CRD, the RBAC rules and the controller Deployment in `minidis-operator-system`. The controller image is set to the same version through `kustomize.images`. The Application is in sync wave `-1`, so it is synced before the resources that need the CRD. |
| `minidis` | `deploy/minidis` of this repository | Renders the `Minidis` resource in the `minidis` namespace, with `minidis.version` as the image tag. `deploy/minidis/values.yaml` holds the other settings: storage size, resource requests and fsync policy. The `SkipDryRunOnMissingResource` sync option lets the first sync proceed before the CRD exists. |
| `sealed-secrets` | The `sealed-secrets` chart of `https://bitnami.github.io/sealed-secrets`, at the version `sealedSecrets.version` | Installs the Sealed Secrets controller in `kube-system`, which decrypts `SealedSecret` resources into Secrets. `fullnameOverride: sealed-secrets-controller` gives the controller the name that `kubeseal` looks for by default. Sync wave `-2`. |
| `kube-prometheus-stack` | The `kube-prometheus-stack` chart of `https://prometheus-community.github.io/helm-charts`, at the version `kubePrometheusStack.version` | Installs the Prometheus Operator, Prometheus, Alertmanager, Grafana, node-exporter and kube-state-metrics in the `monitoring` namespace. Sync wave `-1`. The `ServerSideApply` sync option is required, because some CRDs of the chart are too large for the annotation that client-side apply writes. |
| `monitoring-secrets` | `deploy/monitoring` of this repository | Applies the plain manifests of `deploy/monitoring` to the `monitoring` namespace. It has no Helm values. |

minidis-operator creates the StatefulSet, the Service and the headless Service of the instance, and reports its state in the `Ready` condition. Argo CD shows these objects under the `Minidis` resource in the application tree. Increasing `storage.size` in `deploy/minidis/values.yaml` grows the persistent volume claim; the default GKE StorageClass allows volume expansion.

All Applications sync automatically and correct manual changes (`selfHeal`). Pruning is turned off, so removing a resource from Git does not delete it from the cluster.

## Monitoring

`deploy/minidis` renders a `PodMonitor` that selects the minidis pod by its `app: minidis` label and scrapes its `metrics` port. minidis serves Prometheus metrics at `/metrics` from version 1.1.0, and minidis-operator exposes the named `metrics` container port from version 0.4.0. A `PodMonitor` is used instead of a `ServiceMonitor` because the Service that the operator creates has no labels to select it by. Set `podMonitor.enabled` to `false` in `deploy/minidis/values.yaml` on a cluster without the Prometheus Operator CRDs.

`deploy/minidis` also renders the `minidis` Grafana dashboard from `dashboards/minidis.json` into a ConfigMap labeled `grafana_dashboard: "1"`. The Grafana sidecar of kube-prometheus-stack watches ConfigMaps with this label in every namespace and loads them as provisioned dashboards, so the dashboard is installed together with the instance it shows. Set `dashboard.enabled` to `false` in `deploy/minidis/values.yaml` to leave it out. The dashboard shows:

- Scrape status, uptime, version and build variant, connected clients, keys and container restarts
- Commands and error replies per second, by command and error code, and the error ratio
- Open and new connections, keys over time, expired keys removed per second and the AOF size
- Memory and CPU usage of the container against its requests, from cAdvisor and kube-state-metrics

Its queries refer to the Prometheus data source by the UID `prometheus`, which kube-prometheus-stack assigns to the data source it creates. A provisioned dashboard cannot be saved from the Grafana UI. To change it, save an edited copy in Grafana, read its classic JSON model from `/api/dashboards/uid/<uid>` (the `dashboard` field), and replace `dashboards/minidis.json` with it. Remove `id` and `version`, and keep `"uid": "minidis"` so that the URL of the dashboard stays `/d/minidis`.

The values of `kubePrometheusStack` differ from the chart defaults in these points:

- Prometheus selects every `PodMonitor`, `ServiceMonitor` and `PrometheusRule` in the cluster (`*SelectorNilUsesHelmValues: false`). By default it selects only the objects that carry the Helm release label, which the `PodMonitor` of `deploy/minidis` does not.
- Prometheus keeps 15 days of data on a 10 GiB persistent volume claim. Without a claim, the data is lost when the pod restarts.
- The scrape jobs for the kube-controller-manager, kube-scheduler, kube-proxy and etcd are turned off. On k3s these components run inside the k3s server process and serve their metrics on `127.0.0.1` only, so their targets would always be down.
- Grafana reads the admin credentials from the `grafana-admin` Secret in the `monitoring` namespace (keys `admin-user` and `admin-password`). A password generated by the chart changes on every render, which Argo CD reports as a difference on every sync.

The `grafana-admin` Secret comes from the `SealedSecret` in `deploy/monitoring/grafana-admin.yaml`, which the `monitoring-secrets` Application applies. The Sealed Secrets controller decrypts it and creates the Secret, owned by the `SealedSecret`. The encrypted values can only be decrypted by the controller of this cluster, so the file is safe to commit.

To change the credentials, seal a new Secret with `kubeseal` and replace the file. The command reads the password without echoing it, so it is not stored in the shell history:

```sh
read -rs GRAFANA_PASSWORD
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin --from-literal=admin-password="$GRAFANA_PASSWORD" \
  --dry-run=client -o yaml \
| kubeseal --format yaml > deploy/monitoring/grafana-admin.yaml
unset GRAFANA_PASSWORD
```

`kubeseal` fetches the public key from the controller, so it needs access to the cluster and a `kubeseal` version that matches the controller. The sealed value is bound to the `monitoring` namespace and the `grafana-admin` name; it cannot be decrypted under another name or namespace. Grafana reads the credentials only at startup, so restart it after the new Secret is in place:

```sh
kubectl -n monitoring rollout restart deployment/kube-prometheus-stack-grafana
```

The controller does not overwrite a Secret that it did not create. A Secret created by hand under the same name must be deleted first, or annotated with `sealedsecrets.bitnami.com/managed=true` so that the controller takes it over.

Grafana and Prometheus are not exposed outside the cluster. To open them, forward their Services:

```sh
kubectl -n monitoring port-forward svc/kube-prometheus-stack-grafana 3000:80
kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090:9090
```

The minidis target appears under Status, Targets in Prometheus as `podMonitor/minidis/minidis/0`.

**Sealed Secrets key.** The controller creates its key pair on first start and stores it in `kube-system` as a Secret with the label `sealedsecrets.bitnami.com/sealed-secrets-key`. A `SealedSecret` can only be decrypted with that key, so back it up outside the cluster. A new cluster without the old key cannot decrypt the sealed secrets in Git. The controller adds a new key periodically and keeps the old ones, so take the backup again after a renewal:

```sh
kubectl -n kube-system get secret -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealed-secrets-keys.yaml
```

Store this file outside the repository; it can decrypt every sealed secret of the cluster.

## Continuous integration

The `terraform` workflow runs on every pull request and on every push to `main`. It needs no Google Cloud credentials:

- `terraform fmt -check -recursive` checks the formatting of every configuration.
- For each configuration, `terraform init -backend=false` installs the providers without reaching the state bucket, and `terraform validate` checks the syntax, the types and the references. Init runs with `-lockfile=readonly`, so the provider versions must match the committed `.terraform.lock.hcl`.

A new configuration directory must be added to the `config` matrix in `.github/workflows/terraform.yaml`. Running `terraform plan` in pull requests is planned, using Workload Identity Federation instead of a stored service account key.
