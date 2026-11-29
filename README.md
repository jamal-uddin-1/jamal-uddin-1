<!-- ═══════════════ HEADER ═══════════════ -->
<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=230&section=header&text=Jamal%20Uddin%20al%20Gilani&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Infrastructure%20as%20Code%20%E2%80%A2%20Kubernetes%20%E2%80%A2%20GitOps%20%E2%80%A2%20Observability&descSize=17&descAlignY=58" alt="header"/>
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1000&color=00E5FF&center=true&vCenter=true&width=700&lines=%24+kubectl+get+engineer+jamal+-o+wide;Automating+everything+that+can+be+automated;Shipping+via+GitOps%2C+sleeping+via+Alertmanager;%E2%9C%85+Build+%E2%86%92+Test+%E2%86%92+Scan+%E2%86%92+Deploy+%E2%86%92+Observe;%22It+works+on+my+machine%22+%E2%86%92+%22It+works+in+prod%22" alt="Typing SVG" />
</a>
<br/>
<img src="https://komarev.com/ghpvc/?username=jamal-uddin-1&label=Profile%20views&color=0e75b6&style=for-the-badge" alt="views"/>
<img src="https://img.shields.io/badge/Status-Deploying_to_Prod-brightgreen?style=for-the-badge&logo=githubactions&logoColor=white" alt="status"/>
<img src="https://img.shields.io/badge/Uptime-99.99%25-success?style=for-the-badge&logo=statuspage&logoColor=white" alt="uptime"/>
<img src="https://img.shields.io/badge/Coffee-Required-6f4e37?style=for-the-badge&logo=buymeacoffee&logoColor=white" alt="coffee"/>
</div>
---
 
## 🧬 `profile.yaml` — my identity, declared as code
 
```yaml
apiVersion: devops.jamal.dev/v1
kind: Engineer
metadata:
  name: jamal-uddin-al-gilani
  labels:
    role: devops-engineer
    mindset: automate-everything
    environment: production
spec:
  replicas: 1                      # but I perform like 3 😄
  strategy: RollingUpdate          # always learning, zero downtime
  focus:
    - Infrastructure as Code
    - CI/CD pipelines
    - Kubernetes & GitOps
    - Observability & SRE practices
  stack:
    ci:            [Jenkins, GitHub Actions]
    gitops:        [ArgoCD, Helm]
    containers:    [Docker, Kubernetes]
    monitoring:    [Prometheus, Grafana, Loki]
    messaging:     [Apache Kafka]
    data:          [PostgreSQL, Redis]
    scripting:     [Bash, Python]
    os:            [Linux]
  livenessProbe:
    exec: "git commit -m 'still shipping'"
  status:
    phase: Running
    conditions:
      - type: Learning
        status: "True"
      - type: OpenToCollaboration
        status: "True"
```
 
---
 
## 🚀 My delivery pipeline (how I think about shipping software)
 
```mermaid
flowchart LR
    A([👨‍💻 Commit]) --> B[🔨 Build<br/>Jenkins / GH Actions]
    B --> C[🧪 Test<br/>Unit + Integration]
    C --> D[🛡️ Scan<br/>Image & Deps]
    D --> E[🐳 Docker<br/>Image Push]
    E --> F[📦 Helm<br/>Chart Update]
    F --> G[🐙 ArgoCD<br/>GitOps Sync]
    G --> H[☸️ Kubernetes<br/>Rollout]
    H --> I[📈 Prometheus<br/>+ Grafana + Loki]
    I -. feedback loop .-> A
 
    style A fill:#0f2027,stroke:#00e5ff,color:#fff
    style G fill:#ef7b4d,stroke:#fff,color:#fff
    style H fill:#326ce5,stroke:#fff,color:#fff
    style I fill:#e6522c,stroke:#fff,color:#fff
```
 
---
 
## 🛠️ Arsenal
 
<div align="center">
**CI / CD & GitOps**<br/>
<img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
 
**Containers & Orchestration**<br/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white"/>
 
**Observability**<br/>
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"/>
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white"/>
<img src="https://img.shields.io/badge/Loki-F5A800?style=for-the-badge&logo=grafana&logoColor=white"/>
 
**Data & Streaming**<br/>
<img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
 
**Scripting & OS**<br/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
 
</div>
---
 
## 📟 Live terminal
 
```console
jamal@prod-cluster:~$ kubectl get skills
NAME              READY   STATUS      LEVEL        AGE
kubernetes        1/1     Running     🔥🔥🔥🔥      ∞
docker            1/1     Running     🔥🔥🔥🔥      ∞
argocd            1/1     Running     🔥🔥🔥🔥      ∞
prometheus        1/1     Running     🔥🔥🔥🔥      ∞
grafana-loki      1/1     Running     🔥🔥🔥🔥      ∞
kafka             1/1     Running     🔥🔥🔥        ∞
helm              1/1     Running     🔥🔥🔥🔥      ∞
jenkins           1/1     Running     🔥🔥🔥🔥      ∞
curiosity         1/1     Running     🔥🔥🔥🔥🔥    ∞
 
jamal@prod-cluster:~$ kubectl describe engineer jamal | grep -i "motto"
Motto:  If you do it twice, automate it.
 
jamal@prod-cluster:~$ █
```
 
---
 
## 🏗️ Observability stack I love building
 
```mermaid
flowchart TB
    subgraph K8s["☸️ Kubernetes Cluster"]
        APP1[Service A] --> |logs| PT[Promtail]
        APP2[Service B] --> |logs| PT
        APP1 --> |/metrics| PROM
        APP2 --> |/metrics| PROM
        KAFKA[(Kafka)] --> |events| APP1
    end
    PT --> LOKI[(Loki)]
    PROM[(Prometheus)] --> AM[Alertmanager]
    PROM --> GRAF
    LOKI --> GRAF[📊 Grafana]
    AM --> |🚨 alerts| SLACK[Slack / Email / PagerDuty]
 
    style GRAF fill:#f46800,stroke:#fff,color:#fff
    style PROM fill:#e6522c,stroke:#fff,color:#fff
    style LOKI fill:#f5a800,stroke:#fff,color:#000
```
 
---
 
## 📜 Principles I ship by
 
| # | Principle | In practice |
|---|-----------|-------------|
| 1 | **Everything is code** | Infra, pipelines, dashboards, alerts, all in Git |
| 2 | **Git is the source of truth** | ArgoCD reconciles; no `kubectl apply` from laptops |
| 3 | **Shift left** | Lint, test and scan before it ever reaches a cluster |
| 4 | **If you can't measure it, you can't fix it** | Metrics, logs and alerts from day one |
| 5 | **Automate the toil** | Repetitive task? Bash or Python script by lunch |
| 6 | **Fail fast, recover faster** | Small deploys, quick rollbacks, blameless postmortems |
 
---
 
## 🧪 A taste of my work
 
<details>
<summary><b>🐙 ArgoCD Application (GitOps)</b></summary>
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-service
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/jamal-uddin-1/gitops-repo
    targetRevision: main
    path: charts/my-service
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```
</details>
<details>
<summary><b>🚨 Prometheus alert rule</b></summary>
```yaml
groups:
  - name: availability
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
            / sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Error rate above 5% for 5 minutes"
```
</details>
<details>
<summary><b>⚙️ GitHub Actions: build, scan, push</b></summary>
```yaml
name: ci
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - name: Build image
        run: docker build -t app:${{ github.sha }} .
      - name: Scan image
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: app:${{ github.sha }}
          severity: CRITICAL,HIGH
          exit-code: 1
```
</details>
<details>
<summary><b>🐍 Bash one-liner I actually use</b></summary>
```bash
# Find pods that are not healthy, across all namespaces
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded
```
</details>
---
 
## 📊 GitHub stats
 
<div align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=jamal-uddin-1&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=jamal-uddin-1&layout=compact&theme=tokyonight&hide_border=true" alt="langs"/>
<br/>
<img src="https://streak-stats.demolab.com?user=jamal-uddin-1&theme=tokyonight&hide_border=true" alt="streak"/>
<br/>
<img src="https://github-profile-trophy.vercel.app/?username=jamal-uddin-1&theme=onedark&no-frame=true&no-bg=true&column=7&margin-w=10" alt="trophies"/>
</div>
---
 
## 🐍 Contribution snake
 
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jamal-uddin-1/jamal-uddin-1/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/jamal-uddin-1/jamal-uddin-1/output/github-snake.svg" />
    <img alt="snake eating my contributions" src="https://raw.githubusercontent.com/jamal-uddin-1/jamal-uddin-1/output/github-snake.svg" />
  </picture>
</div>
---
 
## 🎯 Currently
 
- 🔭 Building production-grade GitOps workflows with **ArgoCD + Helm**
- 🌱 Going deeper on **Kubernetes internals, SRE and platform engineering**
- 📡 Designing observability that actually tells you *why*, not just *what*
- 🤝 Open to collaborating on **DevOps, automation and cloud-native** projects
---
 
<div align="center">
### 📫 Let's connect
 
<a href="mailto:jamalalsyed786@gmail.com"><img src="https://img.shields.io/badge/Email-jamalalsyed786@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://github.com/jamal-uddin-1"><img src="https://img.shields.io/badge/GitHub-jamal--uddin--1-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
 
<br/><br/>
 
```text
$ echo "Thanks for visiting. Now go automate something." && exit 0
```
 
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" alt="footer"/>
</div>
 
