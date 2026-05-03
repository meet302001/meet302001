# Hi, I'm Meet Bhanushali

**DevOps / SRE Engineer** building toward **AI Infrastructure**. Based in New York City, NY.

I run production infra for a financial trading platform — 30+ EC2 nodes, 10+ microservices, EKS, Prometheus/Grafana/Loki, Vault, APISIX. Lately I've been going deep on **GPU serving, LLM inference, and Kubernetes at scale** because that's where the interesting problems are.

```yaml
current_role:    DevOps/MLOps @ Traderware Inc.
focus:           LLM inference infra · GPU workload scheduling · EKS at scale
learning:        CKA · KV-cache-aware autoscaling · vLLM internals
open_to:         AI Infrastructure roles (Anthropic, CoreWeave, Together AI, Baseten, Replicate)
```

---

## Stack I Run in Production

**Orchestration & Compute**
`EKS` `Kubernetes` `Helm` `Karpenter` `EC2` `g5.xlarge (A10G)` `GPU Operator`

**LLM & GPU Infra**
`vLLM` `Mistral 7B` `Flash Attention v2` `CUDA Graphs` `DCGM Exporter` `NVIDIA NCA-AIIO`

**Observability**
`Prometheus` `Grafana` `Loki` `Vector.dev` `Wazuh HIDS` `cAdvisor` `Node Exporter`

**Data & Storage**
`Qdrant` `QuestDB` `Redis` `S3` `EBS`

**Security & Platform**
`HashiCorp Vault` `Keycloak` `APISIX` `cert-manager` `Semgrep` `Trivy`

**CI/CD & IaC**
`GitHub Actions` `Terraform` `ArgoCD` `Self-hosted runners` `OIDC federation`

---

## What I'm Building

### KV-Cache-Aware Pod Autoscaler for LLMs
Standard HPA scales on CPU/memory — useless for LLM inference where **KV-cache pressure** is the real bottleneck. Building a custom autoscaler that scales vLLM replicas based on cache hit rate, GPU memory utilization, and queued requests. Cuts cold-start cost while protecting tail latency.
`vLLM` `Custom Metrics API` `Prometheus Adapter` `EKS`

### GPU Workload Manager
Priority-based job queueing + cost-aware scheduling for mixed inference/training workloads on a shared GPU fleet. Spot-aware fallback. Per-team quota enforcement.
`Kubernetes` `Karpenter` `DCGM` `Custom Scheduler`

### LLM Inference & Eval Platform on EKS
End-to-end: vLLM serving Mistral 7B → RAGAS evaluation → MLflow tracking → ArgoCD GitOps. Models ship the same way services do.
`vLLM` `RAGAS` `MLflow` `ArgoCD` `EKS`

> Repos go live as I finish each milestone. Pinned below as they ship.

---

## Certifications

![AWS SAA](https://img.shields.io/badge/AWS-Solutions_Architect_Associate-FF9900?style=flat-square&logo=amazon-aws)
![AWS MLS](https://img.shields.io/badge/AWS-Machine_Learning_Specialty-FF9900?style=flat-square&logo=amazon-aws)
![AWS DEA](https://img.shields.io/badge/AWS-Data_Engineer_Associate-FF9900?style=flat-square&logo=amazon-aws)
![Databricks](https://img.shields.io/badge/Databricks-Data_Engineer_Associate-FF3621?style=flat-square&logo=databricks)
![NVIDIA](https://img.shields.io/badge/NVIDIA-NCA--AIIO-76B900?style=flat-square&logo=nvidia)
![CKA](https://img.shields.io/badge/CKA-In_Progress-326CE5?style=flat-square&logo=kubernetes)

---

## GitHub

![Meet's GitHub stats](https://github-readme-stats.vercel.app/api?username=meet302001&show_icons=true&theme=tokyonight&hide_border=true&count_private=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=meet302001&layout=compact&theme=tokyonight&hide_border=true)

---

## Reach Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bhanushalimeet/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:bhanushalimeet302001@gmail.com)

> Always down to talk GPU schedulers, inference serving, or why your Prometheus is OOMing again.
