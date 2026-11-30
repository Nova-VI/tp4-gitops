# TP4 ? GitOps continuous deployment and observability

Two Argo CD Applications pull from the private GitHub repository. The workload Application renders the Kustomize lab overlay and reconciles NGINX in the tp4-demo namespace. The monitoring Application renders a pinned kube-prometheus-stack Helm chart with values from Git plus the lab's monitoring resources. Both Applications use automated sync, pruning, and self-healing.

| Directory | Role |
| --- | --- |
| bootstrap/argocd | Pinned Argo CD install and a 15-second reconciliation interval with up to 5 seconds of jitter |
| bootstrap/applications | Argo CD Application definitions |
| workloads/nginx | NGINX base, exporter sidecar, and lab overlay with the desired replica count and image tag |
| observability | Helm values, four ServiceMonitors, the PrometheusRule, and the provisioned Grafana dashboard JSON |

The NGINX stub-status listener stays on pod loopback. The sidecar exports its metrics on the Service's metrics port. Prometheus scrapes the Argo CD controller and API server metrics Services plus the metrics port of argocd-repo-server. It also scrapes kube-state-metrics and kubelet/cAdvisor for the Kubernetes and container panels. The stack uses a 2 GiB volume for Prometheus and retains one day of history. Alertmanager uses the chart's local receiver configuration.

## Bootstrap

Use a disposable Linux Kubernetes cluster with a default StorageClass. The lab uses kind with Docker Desktop. The first command below creates a new cluster named tp4.

~~~powershell
$tools = 'C:/DevOps/.tp4-tools'
New-Item -ItemType Directory -Force -Path $tools | Out-Null
$env:Path = "$tools;$env:Path"
$env:KUBECONFIG = "$tools/kubeconfig"
kind create cluster --name tp4 --image kindest/node:v1.37.0 --wait 5m --kubeconfig $env:KUBECONFIG
kubectl config current-context
kubectl create namespace argocd
kubectl apply --server-side -n argocd -k bootstrap/argocd
kubectl -n argocd wait --for=condition=Available deployment/argocd-server --timeout=5m
~~~

Before applying the Applications, add a read-only deploy key to the GitHub repository and register the private key with Argo CD. Keep the key outside this repo. The repository URL in Argo CD must be ssh://git@ssh.github.com:443/Nova-VI/tp4-gitops.git and SSH host verification must be enabled. The existing lab cluster already has the repository credential.

~~~powershell
kubectl create namespace tp4-monitoring
$bytes = New-Object byte[] 24
$rng = [Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
$rng.Dispose()
$password = [Convert]::ToBase64String($bytes)
kubectl -n tp4-monitoring create secret generic tp4-grafana-admin --from-literal=admin-user=admin "--from-literal=admin-password=$password"
Remove-Variable password
kubectl apply -k bootstrap/applications
kubectl -n argocd get applications -w
~~~

The Grafana Secret keeps the admin credential stable across Helm renders and stays outside Git. Run the namespace and Secret creation commands only on a fresh cluster.

Both Applications should settle at Synced and Healthy. Run each port-forward in its own terminal with the same kubeconfig.

| Interface | PowerShell command | Local address |
| --- | --- | --- |
| Argo CD | kubectl -n argocd port-forward svc/argocd-server 8080:443 | https://localhost:8080 |
| Grafana | kubectl -n tp4-monitoring port-forward svc/tp4-monitoring-grafana 3000:80 | http://localhost:3000/d/tp4-gitops/tp4-7c-gitops-and-workload-observability |
| Prometheus | kubectl -n tp4-monitoring port-forward svc/tp4-monitoring-prometheus 9090:9090 | http://localhost:9090/alerts |
| Alertmanager | kubectl -n tp4-monitoring port-forward svc/tp4-monitoring-alertmanager 9093:9093 | http://localhost:9093 |
| NGINX | kubectl -n tp4-demo port-forward svc/tp4-nginx 8081:80 | http://localhost:8081 |

Argo CD serves its self-signed lab certificate over the local port-forward. Both UIs start with the admin username. Retrieve the generated passwords locally when needed.

~~~powershell
argocd admin initial-password -n argocd
$encoded = kubectl -n tp4-monitoring get secret tp4-grafana-admin -o 'jsonpath={.data.admin-password}'
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($encoded))
~~~

## Five live scenarios

Watch tp4-workload in Argo CD and open the TP4 dashboard in Grafana with a 10-second refresh. Run these watches in separate terminals during the demo.

~~~powershell
kubectl -n argocd get application tp4-workload -w
kubectl -n tp4-demo get pods -w
~~~

1. **Automatic deployment.** Change the overlay replica count from 2 to 3, commit, and push. Argo CD pulls the commit. Watch the desired and available replica counts rise to 3 and the sync counter increase.
2. **Self-healing.** Run kubectl -n tp4-demo scale deployment/tp4-nginx --replicas=4. The terminal watch can catch the brief OutOfSync state. Argo CD restores the Git value of 3 replicas without a new commit.
3. **Sync versus health.** Set the overlay's NGINX newTag to tp4-intentionally-missing, commit, and push. The cluster receives the new manifest and Argo CD shows Synced. The new pod cannot pull the image. The Deployment becomes Degraded after its 60-second progress deadline. The rolling update keeps the previously ready pods serving.
4. **History rollback.** In the Argo CD UI, use App Details to disable auto-sync on tp4-workload. In History and Rollback, choose the last healthy revision and select Rollback. Watch the app recover. It stays OutOfSync while main still points to the bad manifest. Revert the bad commit in Git and push the revert. Keep auto-sync paused until Argo CD shows the revert commit as Synced and Healthy. This prevents Argo CD from reapplying the invalid image while it still sees the previous Git revision. Then re-enable auto-sync with prune and self-heal by applying bootstrap/applications/workload.yaml.
5. **Metrics and alert recovery.** Push the invalid tag again. In Grafana, follow sync, health, replica, and startup alert panels on the same time axis. Watch the current replica count include the extra failed pod while the two or three previously healthy replicas keep serving. Wait for TP4NginxContainerBlocked to reach Firing, which takes two minutes after Prometheus detects the failed pod. Revert and push the bad commit. Watch Argo CD restore health and verify that the alert returns to Normal.

## Dashboard and PromQL

The JSON export lives in [observability/resources/tp4-gitops.json](observability/resources/tp4-gitops.json) and Grafana provisions it from Git. It uses the Prometheus data source provisioned by the chart.

| Signal | PromQL used |
| --- | --- |
| Application sync and health | argocd_app_info{name="tp4-workload"} filtered by sync_status and health_status. The dashboard encodes each state as an exclusive numeric value for its timeline. |
| Sync history | sum by (phase) (argocd_app_sync_total{name="tp4-workload"}) |
| Git operations | sum by (request_type) (rate(argocd_git_request_total[2m])) |
| Desired, current, available, unavailable | kube_deployment_spec_replicas, kube_deployment_status_replicas, kube_deployment_status_replicas_available, and kube_deployment_status_replicas_unavailable filtered by namespace="tp4-demo" and deployment="tp4-nginx". An absent unavailable series is displayed as zero when the Deployment exists. |
| CPU and memory | rate(container_cpu_usage_seconds_total[2m]) and container_memory_working_set_bytes, filtered to the NGINX pods and summed by container |
| Restarts and startup failures | increase(kube_pod_container_status_restarts_total[5m]) for restarts and kube_pod_container_status_waiting_reason for failed starts |
| Application traffic | sum(rate(nginx_http_requests_total{namespace="tp4-demo"}[2m])) |
| Alert state | ALERTS filtered to TP4NginxContainerBlocked, with firing taking priority over pending and zero displayed as Normal |
| Scrape targets | up filtered to the four lab Services and summed by service |

The alert groups waiting samples by pod and container so a transition between ErrImagePull and ImagePullBackOff preserves the same alert identity. NGINX stub status gives a request counter and basic connection metrics. The dashboard uses container restart and waiting metrics to show workload failures.

[Argo CD automated sync and rollback](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/) ? [Argo CD metrics](https://argo-cd.readthedocs.io/en/stable/operator-manual/metrics/) ? [NGINX exporter metrics](https://github.com/nginx/nginx-prometheus-exporter#exported-metrics)
