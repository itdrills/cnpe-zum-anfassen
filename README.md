# CNPE hands-on – companion repository

Manifests and files for the course **CNPE hands-on** (German: *CNPE zum Anfassen*), a hands-on
preparation for the CNCF **Certified Cloud Native Platform Engineer** exam.

- Course (English): https://itdrills.com
- Course (German): https://it-trainingslager.de

The course builds an internal developer platform on a three-node kubeadm cluster (Kubernetes 1.37):
tenants with quotas and policies, GitOps with Argo CD and ApplicationSets, progressive delivery with
Argo Rollouts, CI with Tekton, platform APIs with CRDs and Crossplane, self-service with Kyverno,
observability with Prometheus and OpenCost, a signed supply chain with Trivy, syft and cosign, and mTLS
with Linkerd.

## Layout

| Folder | Day | Topic |
|---|---|---|
| `tag00` | 0 | Gitea Helm values |
| `tag01` | 1 | Tenants: quota, limit range, network policies |
| `tag02` | 2 | Topology spread, HPA |
| `tag03`–`tag04` | 3–4 | Argo CD, AppProject, ApplicationSet |
| `tag05` | 5 | Argo Rollouts: canary with analysis, blue-green |
| `tag06` | 6 | Tekton tasks and pipeline, sample app |
| `tag07`–`tag08` | 7–8 | CRD design, Crossplane XRD and composition |
| `tag09` | 9 | Kyverno GeneratingPolicy, golden-path template |
| `tag10`–`tag12` | 10–12 | Prometheus, alerting, Grafana, OpenCost |
| `tag13`–`tag14` | 13–14 | Kyverno CEL policies, supply chain in the pipeline |
| `tag15` | 15 | Linkerd mTLS and authorization |
| `tag16` | 16 | Exam training tasks |
| `appendix-b` | – | Practice exam solutions |

The course text explains every file step by step; the files alone are not meant as a ready-made
platform. Addresses (`172.16.0.126`) and lab passwords are examples – replace them with your own.

## Versions (checked 2026-11-27)

Kubernetes 1.37.3 · Cilium 1.20.5 · Gitea 1.27 (chart 12.7.0) · Argo CD 3.6.3 · Argo Rollouts 1.10.2 ·
Tekton Pipelines 1.18.0 · Crossplane 2.5.0 · Kyverno 1.20.0 · kube-prometheus-stack 94.2.0 ·
OpenCost 1.121.5 · Linkerd edge-26.11.3 · Trivy 0.76.2 · cosign 3.1.6 · syft 1.57.2

## License

MIT
