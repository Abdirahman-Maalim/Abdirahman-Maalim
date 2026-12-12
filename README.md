## Hi, I am Abdirahman 👋

I am a DevOps and Cloud Engineer. I came to infrastructure from cybersecurity, and I moved
into DevOps to build systems where less goes wrong in the first place. Security is part of my
design from the start, not a checklist at the end.

I like taking an application all the way: containers, Kubernetes, infrastructure written in
Terraform, delivery through GitOps, and monitoring so I know it's healthy. Before tech I worked as
a medical, legal and community interpreter. That taught me to explain complex things clearly, and it's
where the idea for my flagship project, job-radar, came from.

Today I am working where AI meets infrastructure, building toward AI agents that can do real
DevOps work.

### Flagship: [job-radar](https://github.com/Abdirahman-Maalim/job-radar)

Free live job alerts for translators and interpreters in every language pair. People sign up with their
language pairs, and job-radar watches company careers pages, picks out the jobs that fit their
languages, type of work, work mode and location, and emails them a digest.

- **Pipeline:** four Go services (scanner, matcher, notifier and API) around PostgreSQL. The scanner
  reads 12 careers systems (Greenhouse, Lever, Ashby, Workable, Workday, SmartRecruiters and more)
  plus the Jooble and Adzuna job boards, classifies every job and removes duplicates.
- **Product:** a lightweight website with no accounts or passwords. Every alert email carries a
  signed link for managing settings. There's a free plan and a paid plan through Paystack (card,
  plus M-Pesa for Kenya).
- **Security by design:** each service has its own database role with column-level grants,
  double opt-in sign-up, HMAC-signed one-click unsubscribe, SSRF protection, strict CSP, rate
  limits and data minimization.
- **CI:** GitHub Actions runs unit and database tests as each production role, migration round
  trips and an end-to-end email test, plus govulncheck, staticcheck, gosec, gitleaks and CodeQL.
  Actions are pinned to commit SHAs.
- **Platform:** containerised with Docker and run on k3s on Oracle Cloud. Terraform provisions the
  infrastructure, Ansible configures it, ArgoCD deploys it (GitOps), Cloudflare sits in front,
  and Prometheus and Grafana monitor it.

### Other projects

| Project | What it shows |
|---|---|
| [**student-grade-tracker**](https://github.com/Abdirahman-Maalim/student-grade-tracker) | 3-tier app taken from Docker Compose to Kubernetes, then a Jenkins + ArgoCD pipeline, then production on GKE with Terraform and Ansible. |
| [**faraja**](https://github.com/Abdirahman-Maalim/faraja) | Team app for tracking public infrastructure projects, deployed to AWS EKS with Terraform, ArgoCD, Gateway API and Prometheus/Grafana. |
| [**Linux-Project**](https://github.com/Abdirahman-Maalim/Linux-Project) | Linux admin: least-privilege users and groups, NGINX site, a health-check script and three documented troubleshooting cases. |
| [**blueorbit-networking-lab**](https://github.com/Abdirahman-Maalim/blueorbit-networking-lab) | Office network design: VLSM subnetting, NAT and traffic flow from one /24. |

### Tools I use

**Cloud:** AWS (EKS), Google Cloud (GKE) · **Containers:** Docker, Kubernetes ·
**IaC & config:** Terraform, Ansible · **CI/CD:** Jenkins, GitHub Actions, ArgoCD ·
**Monitoring:** Prometheus, Grafana · **Languages:** Go, Bash, Python · **OS:** Linux

### Right now

- Learning Go and agent tooling (MCP, evals) for DevOps AI agents

### Contact

Open to freelance and full-time DevOps / platform work.
📫 abdirahmanmaalimk@gmail.com
