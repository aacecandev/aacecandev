# Hi, I'm Alejandro 👋

I'm a Senior MLOps Engineer from Madrid. Data scientists build models; I build the place where those models run, get deployed and stay up. Most days that means Kubernetes, GPUs and a lot of YAML.

I got here the long way round. I spent almost seven years in the Spanish Army, where I looked after networks and radio systems. Then I learned to code, moved into cloud engineering in 2018, and have been working in MLOps since 2021.

🟢 **I'm looking for my next role:** MLOps, ML platform or DevOps engineering, remote from Spain, with a team in Spain or elsewhere in the EU. If that sounds like your team, write to me on [LinkedIn](https://www.linkedin.com/in/aacecan/), in Spanish or English.

---

## 💼 What I've done at work

Most recently I was a Senior MLOps Engineer at VASS, mainly on projects for banking clients. Some of the things I worked on there:

- 🎮 **Sharing expensive GPUs fairly.** On-premises multi-GPU Kubernetes clusters, with NVIDIA GPU Operator, MIG and Apache YuniKorn deciding whose job runs next.
- 🤖 **Keeping a RAG system running in production.** I took care of the GPU and Kubernetes side.
- 🧱 **A feature store people can rely on.** Feast on AWS, connected to Snowflake.
- 🧑‍🏫 **Helping teams use all of it.** A platform nobody understands is a platform nobody uses, so I also trained the people who worked on it.

Before that I spent four years at Intelygenz, building EKS and GKE platforms with Terraform and Argo CD.

---

## 🚀 Things I've built

### 🧪 [ai-dev-local-infra-starter](https://github.com/aacecandev/ai-dev-local-infra-starter)

I wanted a full MLOps platform at home that I could destroy and rebuild without fear. One command creates a Talos Kubernetes cluster in a VM, and Flux deploys the rest from Git: notebooks, Prefect, MLflow, model serving, drift reports and monitoring.

The example model predicts who survived the Titanic. The model isn't the point; [everything around it](https://github.com/aacecandev/ai-dev-local-infra-starter/blob/main/docs/architecture/mlops-flow.md) is.

### ✍️ [blog](https://github.com/aacecandev/blog)

My blog, built with FastAPI and React and packaged with Helm. It's more infrastructure than a blog strictly needs. You can read the [posts on Proxmox, Packer, Vault and OPNsense](https://github.com/aacecandev/blog/tree/main/content/posts) in the repo.

### ⚡ [multi-gpu-examples](https://github.com/aacecandev/multi-gpu-examples)

Small demos of what happens when several processes share one GPU, with and without NVIDIA MPS. Tested on a GTX 980 Ti that still earns its keep.

### 🏠 [dotfiles](https://github.com/aacecandev/dotfiles)

My terminal, exactly how I like it, on any clean machine with one command. And yes, my dotfiles have tests.

---

## 🧰 What I reach for

- ☸️ **Kubernetes:** EKS, GKE, Talos, Helm, Cilium
- 🧠 **ML:** MLflow, Feast, Prefect, JupyterLab
- 🏗️ **Infrastructure:** Terraform, OpenTofu, Packer, Ansible
- 🔁 **Delivery:** Argo CD, Flux, GitHub Actions, GitLab CI/CD
- ☁️ **Cloud:** AWS most of the time, GCP when needed
- 🔭 **Observability and secrets:** Prometheus, Grafana, OpenBao, SOPS
- 🐍 **Languages:** Python and Bash

---

💬 Hiring, or just want to talk about GPU scheduling, ML platforms or a homelab that got out of hand? [Send me a message](https://www.linkedin.com/in/aacecan/).