<div align="center">

<img src="assets/banner.svg" alt="Youssef Elnaggar, DevOps and Cloud Engineer" width="100%"/>

### Cairo, Egypt · Open to remote

I build infrastructure the way production teams do: in code, automated, observable, and reproducible.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-youssef--elnaggar-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/naggar)
[![Email](https://img.shields.io/badge/Email-get_in_touch-EA4335?style=flat-square&logo=gmail)](mailto:elnagaryoussef864@gmail.com)

</div>

---

## About

I build cloud infrastructure that is automated, observable and reproducible. I came to DevOps from software engineering (four years of Laravel and React), so I design platforms around the developers who use them. When something breaks I look for the cause, not the workaround. I practise that on real incident scenarios in [ProdBreak](https://github.com/joue-zero/ProdBreak) and on algorithmic problems on Codeforces.

## Education and credentials

| | |
|---|---|
| **Egypt** | **B.Sc. Software Engineering**, Faculty of Computers and Artificial Intelligence, Cairo University. GPA 3.68 / 4.0, **ranked 9th** in the major |
| **USA** | **Semester abroad at Temple University** (Pennsylvania) as a **USAID Scholars** scholarship recipient. Studied cloud architecture, cloud native technologies, and how processors and low-level programming work |
| **Certified** | **ISTQB** Foundation Level |
| **Training** | **[ProLUG](https://professionallinuxusersgroup.github.io/course-books)** (Professional Linux Users Group), 120 hours of enterprise Linux administration, lab-based |
| **Preparing for** | **CKA** (Certified Kubernetes Administrator) and **AWS Solutions Architect Associate** |

## Problem solving

[![Codeforces](https://img.shields.io/badge/Codeforces-Specialist-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white)](https://codeforces.com/profile/._JO_.)
![Max rating](https://img.shields.io/badge/max_rating-1424-1F8ACB?style=for-the-badge)
![Problems solved](https://img.shields.io/badge/problems_solved-1152-2EA043?style=for-the-badge)
![Rated contests](https://img.shields.io/badge/rated_contests-49-8957E5?style=for-the-badge)

Competitive programming keeps my algorithms, data structures and debugging sharp under time pressure. Profile: [`._JO_.`](https://codeforces.com/profile/._JO_.) on Codeforces.

## Experience

**DevOps Engineer · [Incorta](https://www.incorta.com)** · Full-time · Egypt

I own the internal DevOps platform that engineering teams use to provision and install Incorta environments, plus the on-prem deployment tooling around it. I started as a software engineer, so I build automation with the people shipping the code in mind.

- **Faster installs:** cut environment install time by up to 50% by optimizing the install flow and moving error checks earlier.
- **Shared deployment CLI:** built a CLI for on-prem deploy and config operations. It uses Ansible to fan out across hosts and is used by engineers over SSH, by the portal, and in Jenkins jobs across 3+ projects.
- **Internal portal:** ship new automated features, fix bugs and improve performance on the portal every team uses to spin up environments.
- **Builds and pipelines:** automated product builds, connected on-prem machines to deployment pipelines, and build the pipelines other teams ask for.
- **On-prem add-ons:** automating new customer add-ons so support teams can install them smoothly.
- **Cloud to on-prem case study:** analyzed our cloud usage, built a migration plan to physical servers, and presented it to the CTO.

Stack: AWS (Step Functions, SSM Automation, Lambda, CloudWatch) · GCP · Terraform · Ansible · Jenkins · Docker · Kubernetes · Python · Bash · Angular

My personal projects below are where I explore the same ideas in the open.

---

## Featured work

- **[ProdBreak](https://github.com/joue-zero/ProdBreak)**  
  12 hands-on incident labs (47 failure scenarios) on Killercoda: Kubernetes outages plus a ground-up Linux, networking, HTTP and proxy track (502/503/504/500, containers, zero-downtime deploys, log analysis). Every lab is replay-tested so it starts broken and is provably solvable. Shows troubleshooting depth.

- **[gitops-platform](https://github.com/joue-zero/gitops-platform)**  
  End-to-end AWS platform: modular Terraform, three-tier VPC, EKS with a hardened Helm chart, Argo CD GitOps (release = a commit, rollback = `git revert`), OIDC-authenticated GitHub Actions with three least-privilege roles (no stored keys), Ansible deploys through a bastion. Four architecture diagrams and a design-decisions doc in the repo. Observability and scanning in progress.

- **[Automated-VPS-deployment-pipeline](https://github.com/joue-zero/Automated-VPS-deployment-pipeline)**  
  Push-to-deploy pipeline with health-check rollback, Apache and Cloudflare Full (Strict) TLS, firewall locked to Cloudflare. Live at api.nagar.fun.

- **[cloud-native-patient-management-system](https://github.com/joue-zero/cloud-native-patient-management-system)**  
  Java 21 / Spring Boot microservices: Kafka, gRPC, Redis, JWT gateway, circuit breakers, Prometheus, AWS CDK on LocalStack.

<details open>
<summary><b>gitops-platform architecture</b></summary>
<br>
<img src="https://github.com/joue-zero/gitops-platform/raw/main/docs/diagrams/1-aws-architecture.svg" alt="gitops-platform AWS architecture: three-tier VPC with an EC2 path and an EKS path" width="100%"/>

CI/CD flow, GitOps with Argo CD, and the Terraform and OIDC trust model are in the [repository docs](https://github.com/joue-zero/gitops-platform/tree/main/docs).
</details>

More: [roadmap.sh projects](https://github.com/joue-zero/roadmap.sh) · [Ansible Apache role](https://github.com/joue-zero/apache-example-role) · [FastAPI computer-use backend](https://github.com/joue-zero/computer-use-agent)

---

## Tech stack

**Shipped in my projects**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)

**Currently building into gitops-platform**

![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F5A800?style=flat-square&logo=grafana&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white)
![Checkov](https://img.shields.io/badge/Checkov-4A90D9?style=flat-square&logo=bridgecrew&logoColor=white)

---

## GitHub activity

<p align="center">
  <img src="profile-summary-card-output/tokyonight/3-stats.svg" alt="GitHub stats" width="49%"/>
  <img src="profile-summary-card-output/tokyonight/2-most-commit-language.svg" alt="Most used languages" width="49%"/>
</p>

*Cards are generated daily by a GitHub Action and stored in this repo.*

---

## Now

- Growing [ProdBreak](https://github.com/joue-zero/ProdBreak): the Linux, networking and proxy fundamentals track is done, more Kubernetes and CI/CD scenarios are next
- Adding observability (Prometheus, Grafana, Loki) and security scanning (Trivy, Checkov) to `gitops-platform`

<div align="center">

*"The pipeline is the product."*

</div>
