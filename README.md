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
│   ├── app1.yaml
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
    │   │   └── app1.yaml
    │   ├── prd/
    │   │   └── app1.yaml
    │   └── qa/
    │       ├── app3.yaml
    │       └── flask-aws-monitor.yaml
    ├── team-b/
    │   ├── dev/
    │   │   └── app2.yaml
    │   ├── prd/
    │   │   └── app2.yaml
    │   └── qa/
    │       ├── app2.yaml
    │       └── app4.yaml
    └── team-c/
        └── qa/
            ├── app5.yaml
            └── app6.yaml
```

The ApplicationSet targets only the team QA directories listed below.
`manifests/` contains the original standalone lab examples. The `dev` and `prd`
directories hold reference copies for those environments. `systems/devops/`
holds the optional Ingress and Service for NGINX.

## QA Applications

Each Git Directory Generator discovers a team QA directory and passes its app
name, namespace, and filename to the shared template. The `directory.include`
filter gives each Application ownership of the resources in its own YAML file.

| Team | Argo CD Application | Namespace | Source manifest | Workload |
| --- | --- | --- | --- | --- |
| `team-a` | `flask-aws-monitor-qa` | `flask-aws-monitor-qa` | [flask-aws-monitor.yaml](systems/team-a/qa/flask-aws-monitor.yaml) | Flask monitor |
| `team-b` | `my-nginx-app-qa` | `my-nginx-app-qa` | [app2.yaml](systems/team-b/qa/app2.yaml) | NGINX welcome page |
| `team-a` | `app3` | `app3-qa` | [app3.yaml](systems/team-a/qa/app3.yaml) | Red page |
| `team-b` | `app4` | `app4-qa` | [app4.yaml](systems/team-b/qa/app4.yaml) | Yellow page |
| `team-c` | `app5` | `app5-qa` | [app5.yaml](systems/team-c/qa/app5.yaml) | Green page |
| `team-c` | `app6` | `app6-qa` | [app6.yaml](systems/team-c/qa/app6.yaml) | Blue page |

To add a QA workload, place its resources in one YAML file under
`systems/<team>/qa/` and add a Git generator entry with its `appName`,
`namespace`, and `sourceFile`. Keep Application names unique in `argocd`.
[ApplicationSet configuration](applicationsets/qa-applicationset.yaml)

### Flask

Jenkins builds and pushes the Flask image to Docker Hub, then renders the Helm
chart with the same build-number tag. Builds from the application repository's
`main` branch outside pull requests publish the result to
`systems/team-a/qa/flask-aws-monitor.yaml` on GitOps `main`.

The publish stage skips an older build or an unchanged manifest. If a competing
push advances GitOps `main`, Jenkins fetches the new head and rechecks the
published tag before retrying. The stage attempts at most three pushes.

The ConfigMap supplies Gunicorn settings. The Service routes internal traffic
to the Flask pods. The Deployment runs two replicas and uses a ConfigMap
checksum to trigger a rollout when the settings change. Jenkins replaces the
checked-in YAML with fresh Helm output when it publishes an update.

### NGINX

NGINX uses the original Deployment, including the `nginx:latest` image, two
replicas, and the `app: nginx` label.

### Color Examples

Each example uses a ConfigMap for `index.html`, a Deployment that serves the
page through NGINX, and a ClusterIP Service that sends HTTP traffic to the pod.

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

If you use an Ingress file separately in the future, deploy it in the same
namespace as NGINX, install an Ingress controller supporting the `nginx` class,
and configure the hostname to resolve to the controller. You can also check
NGINX without an Ingress or Service by forwarding a port to its Deployment.

## Deployment

### Prerequisites

- Kubernetes and Argo CD with the ApplicationSet controller in the `argocd` namespace.
- Argo CD read access to this GitOps repository.
- The `default` AppProject permits this repository and deployment to all six QA namespaces.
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

### Upgrade from directory-wide QA sources

If the existing Flask and NGINX Applications read their entire QA directories,
first publish the relocated Flask manifest and apply the updated ApplicationSet.
Wait for the two existing Applications to use their filename filters before
publishing `app3.yaml` and `app4.yaml` to `main`. This keeps each Application's
resources in its intended namespace during the upgrade.

```powershell
# Run after applying the updated ApplicationSet.
kubectl wait -n argocd --for='jsonpath={.spec.source.directory.include}=flask-aws-monitor.yaml' application/flask-aws-monitor-qa --timeout=120s
kubectl wait -n argocd --for='jsonpath={.spec.source.directory.include}=app2.yaml' application/my-nginx-app-qa --timeout=120s
```

## Verify QA

Check that the six entries in the table show `Synced` and `Healthy` after Argo CD
reconciles them. Then confirm each Deployment completes its rollout.

```powershell
# Check the generator and list its QA Applications.
kubectl get applicationsets systems-qa -n argocd
kubectl get applications -n argocd -l environment=qa -o 'custom-columns=NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status'

# Check each workload in its own QA namespace.
kubectl rollout status -n flask-aws-monitor-qa deployment/flask-aws-monitor --timeout=120s
kubectl rollout status -n my-nginx-app-qa deployment/my-nginx-app --timeout=120s
kubectl rollout status -n app3-qa deployment/app3 --timeout=120s
kubectl rollout status -n app4-qa deployment/app4 --timeout=120s
kubectl rollout status -n app5-qa deployment/app5 --timeout=120s
kubectl rollout status -n app6-qa deployment/app6 --timeout=120s
```

Run each port-forward command in its own terminal. Open the corresponding URL
while the command is running.

```powershell
# Check Flask health at http://localhost:5001/health.
kubectl port-forward -n flask-aws-monitor-qa service/flask-aws-monitor 5001:5001

# Open the NGINX welcome page at http://localhost:8080.
kubectl port-forward -n my-nginx-app-qa deployment/my-nginx-app 8080:80

# Serve the red page at http://localhost:8083.
kubectl port-forward -n app3-qa service/app3 8083:80

# Serve the yellow page at http://localhost:8084.
kubectl port-forward -n app4-qa service/app4 8084:80

# Serve the green page at http://localhost:8085.
kubectl port-forward -n app5-qa service/app5 8085:80

# Serve the blue page at http://localhost:8086.
kubectl port-forward -n app6-qa service/app6 8086:80
```

## Local Validation

- Validated 27 resources in 15 YAML files against Kubernetes v1.29.2 and Argo CD v3.3.0 schemas.
- Rendered all six Application templates locally and verified their source
  files, team labels, and destination namespaces.
- Checked Service selectors, port mappings, and ConfigMap references. A temporary
  Python HTTP server returned the HTML extracted from each color page's ConfigMap.
- Rendered the Flask Helm chart and exercised the Jenkins publish script against
  a temporary Git repository, including duplicate, stale, and concurrent builds.

Use the cluster checks to confirm deployed Applications and HTTP endpoints.
[QA verification steps](#verify-qa)

## Reference

[Argo CD Git Directory Generator documentation](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Git/)

[Argo CD directory include patterns](https://argo-cd.readthedocs.io/en/stable/user-guide/directory/#including-only-certain-files)
