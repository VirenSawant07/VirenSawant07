<h1 align="center">Hi, I'm Viren Sawant 👋</h1>
<h3 align="center">DevOps / SRE / Cloud engineer in training · I build delivery pipelines that are automated, secure and measured</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/virensawant07/"><img src="https://img.shields.io/badge/LinkedIn-virensawant07-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:viren25.sawant@gmail.com"><img src="https://img.shields.io/badge/Email-viren25.sawant%40gmail.com-D14836?logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open%20to-DevOps%20%7C%20SRE%20%7C%20Cloud%20internships-2ea44f" alt="Open to internships">
</p>

Final-year B.Tech Computer Science student at JSPM's RSCOE, Pune (2023–2027). I like the part of software that happens after `git push`: CI/CD, containers, Kubernetes, GitOps and monitoring. Every number below was measured, on my own projects or on team projects I worked on.

**Available now** for a DevOps / SRE / Cloud internship (on-site or remote, Pune or Bangalore).

---

### ⭐ Flagship project: GitOps Delivery Platform on Kubernetes

[**gitops-delivery-app**](https://github.com/VirenSawant07/gitops-delivery-app) · [**gitops-delivery-config**](https://github.com/VirenSawant07/gitops-delivery-config)

Pull-based continuous delivery for two FastAPI microservices on a 3-node Kind cluster. A developer only pushes code; everything after that is automated and recorded in Git.

- **CI (GitHub Actions):** lint → test → multi-stage Docker build → **Trivy gate** (fails on fixable CRITICAL CVEs) → push to GHCR → commit the new image tag to the config repo, in **~66 s**
- **CD (ArgoCD, app-of-apps + ApplicationSet):** staging auto-syncs (**merge → live in ~3 min**), prod is promoted by pull request (**~65 s** rollout), rollback is a `git revert`, manual drift is undone in **2 s**
- **Hardening:** non-root read-only containers, SHA-pinned actions, digest-pinned images; image size **1.67 GB → 207 MB**, fixable HIGH/CRITICAL CVEs **4 → 0**; NetworkPolicy and **Sealed Secrets**
- **Observability as code:** kube-prometheus-stack, Grafana dashboards from Git, 5 promtool-tested alerts routed to Discord, each with a runbook
- **Rebuild from scratch:** the whole platform comes back from Git with one command in **~6 min**

`Kubernetes` `Helm` `ArgoCD` `GitHub Actions` `Docker` `Trivy` `Prometheus` `Grafana` `Sealed Secrets` `FastAPI`

---

### 🚀 Other projects

| Project | What it is | Highlights |
|---|---|---|
| [**Secure CI/CD Pipeline**](https://github.com/VirenSawant07/secure-cicd-pipeline) | DevSecOps pipeline for a Node.js API | 6-stage GitHub Actions pipeline · Trivy dependency, secret, IaC and container scans · CodeQL SAST · CycloneDX SBOM · Terraform for AWS ECS Fargate |
| [**Flask DevSecOps App**](https://github.com/VirenSawant07/flask-app-pipeline) | Same pipeline pattern for a Python Flask app | flake8 + pytest · CodeQL · Trivy · Terraform (ECS Fargate, ECR, ALB, IAM) |
| [**PetSecure**](https://github.com/VirenSawant07/petsecure) | Final-year project, team of 4: web app that reads a dog's emotion from a photo or a bark | EfficientNetB0 83.1% / CRNN 71.4% (repeated 5-fold CV) · Docker with health check · CI: ruff, 19 pytest tests, pip-audit · two papers, listed below |
| [**BillWise**](https://github.com/VirenSawant07/BillWise-Hackathon) | Hackathon (WeMakeDevs × AWS), team of 4: checks medical bills against government price ceilings | I built the React + TypeScript frontend with AI-assisted development · teammates built the serverless AWS backend (API Gateway, Lambda, Textract, Bedrock) |

---

### 🛠️ Tech stack

- **Containers & orchestration:** Docker · Kubernetes · Helm · Kind
- **CI/CD & GitOps:** GitHub Actions · ArgoCD · GHCR
- **Cloud & IaC:** AWS (ECS Fargate, ECR, ALB, IAM, Lambda, API Gateway, CloudWatch) · Terraform
- **Observability:** Prometheus · Grafana · Alertmanager
- **Security:** Trivy · CodeQL · Sealed Secrets · CycloneDX SBOM
- **Languages:** Python · Bash · Java · JavaScript / TypeScript · SQL
- **OS & tools:** Linux · Git

---

### 📈 Right now

- Preparing for **AWS Certified Cloud Practitioner**
- Next on the GitOps platform: canary releases with Argo Rollouts and admission policies with Kyverno
- Certifications: [GitHub Foundations (GH-900)](https://learn.microsoft.com/api/credentials/share/en-us/VirenSawant-3184/9C8056A259F4657?sharingId=BD68FF402D0F9D7C), Dec 2026 · NPTEL Network Security (IIT Bombay, 2026)

### 📄 Research

- *Pet Emotion Recognition from Images and Vocalizations: Implementation, Cross-Validation and Deployment* (first author). Presented at MCT4SD 2026, Manila; to appear in the proceedings.
- *A Comprehensive Survey of Multimodal Emotion Recognition for Dogs: Vision, Audio, Wearables* (co-author). Presented at ISBM 2026, Bangkok; accepted in Springer LNNS (in press).
