# GitOps - Dynamic Generator

The Argo CD ApplicationSet `systems-qa` deploys six applications from this
repository's `main` branch. Jenkins renders and publishes the Flask manifest.
The NGINX workload and four color pages use manifests maintained in this repository.

## Directory Structure

The root directories group the reference manifests, the QA generator, and each
team's environment files.

```text
gitops/
├── README.md
├── manifests/
│   └── app2.yaml
├── applicationsets/
│   └── qa-applicationset.yaml
└── systems/
    ├── devops/
    │   ├── dev/
    │   │   └── ingress.yaml
    │   └── qa/
    │       └── ingress.yaml
    ├── team-a/
    │   ├── dev/
    │   │   ├── app1.yaml
    │   │   └── app3.yaml
    │   ├── prd/
    │   │   ├── app1.yaml
    │   │   └── app3.yaml
    │   └── qa/
    │       ├── app1.yaml
    │       └── app3.yaml
    ├── team-b/
    │   ├── dev/
    │   │   ├── app2.yaml
    │   │   └── app4.yaml
    │   ├── prd/
    │   │   ├── app2.yaml
    │   │   └── app4.yaml
    │   └── qa/
    │       ├── app2.yaml
    │       └── app4.yaml
    └── team-c/
        ├── dev/
        │   ├── app5.yaml
        │   └── app6.yaml
        ├── prd/
        │   ├── app5.yaml
        │   └── app6.yaml
        └── qa/
            ├── app5.yaml
            └── app6.yaml
```

The QA file `systems/team-a/qa/app1.yaml` contains the Flask ConfigMap, Service,
and Deployment. `manifests/app2.yaml` contains the original NGINX lab example.
`systems/devops/` holds the optional Ingress and Service for NGINX.

### Environments

- `dev` holds manifests for development.
- `qa` holds manifests for integration checks. The `systems-qa` ApplicationSet
  discovers these manifests for `team-a`, `team-b`, and `team-c`.
- `prd` holds manifests for production. A separate deployment configuration
  would be needed to deploy this environment.

## QA Applications

One Git Files Generator discovers the YAML files directly inside each registered
team's QA directory. The Application name follows `<team>-<environment>-<workload>`.
The template reads `metadata.name` from the first resource and strips `-cm` or
`-content` when that resource is a ConfigMap. The team is the destination
namespace. `directory.include` uses the original filename to select the manifest.

| Team | Argo CD Application | Namespace | Source manifest | Workload |
| --- | --- | --- | --- | --- |
| `team-a` | `team-a-qa-flask-aws-monitor` | `team-a` | [app1.yaml](systems/team-a/qa/app1.yaml) | Flask monitor |
| `team-b` | `team-b-qa-my-nginx-app` | `team-b` | [app2.yaml](systems/team-b/qa/app2.yaml) | NGINX welcome page |
| `team-a` | `team-a-qa-red` | `team-a` | [app3.yaml](systems/team-a/qa/app3.yaml) | Red page |
| `team-b` | `team-b-qa-yellow` | `team-b` | [app4.yaml](systems/team-b/qa/app4.yaml) | Yellow page |
| `team-c` | `team-c-qa-green` | `team-c` | [app5.yaml](systems/team-c/qa/app5.yaml) | Green page |
| `team-c` | `team-c-qa-blue` | `team-c` | [app6.yaml](systems/team-c/qa/app6.yaml) | Blue page |

To add a QA workload, place its resources in one YAML file under
`systems/<team>/qa/`. Put the Deployment, Service, or its `<workload>-cm` or
`<workload>-content` ConfigMap first so the template resolves the workload name.
Each new file in a registered team's QA directory creates an Application
automatically. To register another team, add its QA file pattern to `git.files`.
[ApplicationSet configuration](applicationsets/qa-applicationset.yaml)

### Flask

Jenkins builds and pushes the Flask image to Docker Hub, then renders the Helm
chart with the same build-number tag. Builds from the application repository's
`main` branch outside pull requests publish the result to
`systems/team-a/qa/app1.yaml` on GitOps `main`. Argo CD syncs it to `team-a`.

The publish stage skips older build tags and unchanged manifests.

The ConfigMap supplies Gunicorn settings. The Service routes internal traffic
to the Flask pods. The QA Deployment runs two replicas and uses a ConfigMap
checksum to trigger a rollout when the settings change. Jenkins replaces the
checked-in YAML with fresh Helm output when it publishes an update.

Helm renders provide the Flask manifests for the other environments.

| Environment | Manifest | Replicas | Image tag |
| --- | --- | --- | --- |
| `dev` | [app1.yaml](systems/team-a/dev/app1.yaml) | 1 | `5` |
| `prd` | [app1.yaml](systems/team-a/prd/app1.yaml) | 2 | `5` |

Both manifests use the same Helm release name. If deploying them to the same
cluster, use separate namespaces so their resources can coexist.

### NGINX

NGINX uses the original Deployment, including the `nginx:latest` image, two
replicas, and the `app: nginx` label.

### Color Examples

Each example uses a ConfigMap for `index.html`, a Deployment that serves the
page through NGINX, and a ClusterIP Service that sends HTTP traffic to the pod.
The color names appear in the Argo CD Application names and identify their
Deployments and Services.

### Synchronization Policy

- Automated synchronization applies changes from each application's Git source.
- `prune: true` removes resources deleted from the deployment source.
- `selfHeal: true` corrects drift between the cluster state and the Git definition.
- `CreateNamespace=true` creates the destination namespace when needed.

## Ingress

To retain the layout shown in the lab reference, each
`systems/devops/{dev,qa}/ingress.yaml` contains an Ingress and a Service that
selects NGINX using its existing `app: nginx` label. These files contain no
additional Deployment and are not selected by the ApplicationSet.

For the optional QA Ingress, deploy `systems/devops/qa/ingress.yaml` in `team-b`.
It requires an Ingress controller supporting the `nginx` class and a hostname
that resolves to the controller. The port-forward below also works for a direct
check of the NGINX Deployment.

## Deployment

### Prerequisites

- Kubernetes and Argo CD with the ApplicationSet controller in the `argocd` namespace.
- Argo CD read access to this GitOps repository.
- The `default` AppProject permits this repository and deployment to `team-a`,
  `team-b`, and `team-c`.
- For automated Flask updates, use one Jenkins job to publish build-number
  tags. Give its GitOps credential permission to push to `main` under the
  repository's branch rules. Publish the matching Jenkinsfile update before
  running the next QA build. [Jenkins setup](https://github.com/DXNOAM/devops-course-app-June-2026#jenkins-setup-and-stages)

Confirm that `kubectl` targets the intended cluster and that Argo CD is installed.

```powershell
kubectl config current-context
kubectl get crd applications.argoproj.io applicationsets.argoproj.io
kubectl get appproject default -n argocd
```

### Fresh installation

Publish the GitOps changes to `main` so Argo CD can read the six QA manifests.
From the repository root, apply the ApplicationSet to generate the Applications.

```powershell
kubectl apply -f applicationsets/qa-applicationset.yaml
```

### Update an existing installation

Publish the GitOps changes and apply the updated ApplicationSet during a QA
rollout window. The default controller policy replaces Applications whose names
changed and can remove their workloads before the new Applications sync. Verify
that all six Applications are healthy before resuming QA testing.
[Argo CD ApplicationSet modification policy](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Controlling-Resource-Modification/)

## Verify QA

Check that the six entries in the table show `Synced` and `Healthy` after Argo CD
reconciles them. Then confirm each Deployment completes its rollout.

```powershell
# Check the generator and list its QA Applications.
kubectl get applicationsets systems-qa -n argocd
kubectl get applications -n argocd -l environment=qa -o 'custom-columns=NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status'

# Check each workload in its team's QA namespace.
kubectl rollout status -n team-a deployment/flask-aws-monitor --timeout=120s
kubectl rollout status -n team-b deployment/my-nginx-app --timeout=120s
kubectl rollout status -n team-a deployment/red --timeout=120s
kubectl rollout status -n team-b deployment/yellow --timeout=120s
kubectl rollout status -n team-c deployment/green --timeout=120s
kubectl rollout status -n team-c deployment/blue --timeout=120s
```

Run each port-forward command in its own terminal. Open the corresponding URL
while the command is running. Flask's `/health` endpoint returns
`{"status":"ok"}`. The color pages display their names on the backgrounds
listed in the table.

```powershell
# Check Flask health at http://localhost:5001/health.
kubectl port-forward -n team-a service/flask-aws-monitor 5001:5001

# Open the NGINX welcome page at http://localhost:8080.
kubectl port-forward -n team-b deployment/my-nginx-app 8080:80

# Serve the red page at http://localhost:8083.
kubectl port-forward -n team-a service/red 8083:80

# Serve the yellow page at http://localhost:8084.
kubectl port-forward -n team-b service/yellow 8084:80

# Serve the green page at http://localhost:8085.
kubectl port-forward -n team-c service/green 8085:80

# Serve the blue page at http://localhost:8086.
kubectl port-forward -n team-c service/blue 8086:80
```

## Local Validation

- Checked that the Git patterns discover all six QA manifests and pick up new
  files in the registered QA directories.
- Rendered the six Application templates and verified their names, source files,
  labels, and team namespaces.
- Parsed the `dev` and `prd` Flask manifests and checked their resource types,
  Service selectors, and ConfigMap references.
- Rendered the Flask Helm chart and tested the Jenkins publish stage against a
  temporary Git repository. A new build updated `systems/team-a/qa/app1.yaml`,
  and duplicate or older builds left the published version in place.

Use the cluster checks to confirm deployed Applications and HTTP endpoints.
[QA verification steps](#verify-qa)

## Reference

[Argo CD Git Files Generator documentation](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Git/#git-generator-files)

[Argo CD directory include patterns](https://argo-cd.readthedocs.io/en/stable/user-guide/directory/#including-only-certain-files)
