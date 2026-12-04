<!-- Emilio Funes — GitHub profile (EmiFunes91/EmiFunes91) -->

<div align="center">
  <img src="./assets/gridinsight-banner.jpg" alt="GridInsight — Enterprise Energy Analytics" width="960" />
</div>

<br />

<div align="center">
  <a href="https://www.gridinsight.app">
    <img src="https://www.gridinsight.app/gridinsight-square-primary.svg" alt="GridInsight" width="64" height="64" />
  </a>
</div>

<h1 align="center">Emilio Funes</h1>

<p align="center">
  <b>Founder · Backend & Platform Engineer</b><br />
  Production systems across APIs · data · cloud infrastructure · SaaS
</p>

<p align="center">
  <a href="https://www.gridinsight.app"><img src="https://img.shields.io/badge/Product-GridInsight-0066FF?style=for-the-badge&labelColor=0b1220" alt="GridInsight" /></a>
  <a href="https://www.linkedin.com/in/emilio-funes-8b140b21a/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0b1220" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Remote-Argentina-0066FF?style=for-the-badge&labelColor=0b1220" alt="Remote" />
</p>

---

<table>
<tr>
<td width="58%" valign="top">

## Profile

I design, build, and operate **end-to-end production platforms** — from API design and multi-tenant SaaS to data/ML pipelines, billing, security, and cloud infrastructure.

Current product: **[GridInsight](https://www.gridinsight.app)** — enterprise energy analytics & operational forecasting, where I own the stack from application code through GCP, Terraform, CI/CD, and observability.

<br />

### What I own end-to-end

| Domain | Scope |
|:---|:---|
| **Backend** | REST APIs, services, workers, webhooks |
| **SaaS** | Multi-tenancy, RBAC, subscriptions, i18n |
| **Data / ML** | PostgreSQL, Redis, forecasting pipelines |
| **AI** | LLM features over real operational data |
| **Cloud** | GCP, AWS, Docker, Terraform, Cloud Run |
| **Delivery** | GitHub Actions, CI/CD, migrations |
| **Ops** | Prometheus, Grafana, OpenTelemetry |

</td>
<td width="42%" valign="top">

## Current product

<div align="center">
  <img src="https://www.gridinsight.app/gridinsight-square-primary.svg" width="48" alt="GridInsight" />
  <br /><br />
  <b>GridInsight</b><br />
  <a href="https://www.gridinsight.app">gridinsight.app</a>
  <br /><br />
</div>

Founder & Lead Engineer

Enterprise SaaS for energy operators:

- Real-time demand / generation / balance
- Operational forecasting + live accuracy
- AI-assisted operational queries
- Multi-tenant isolation · JWT · RBAC
- Stripe subscriptions · EN / ES / FR
- GCP · Terraform · observability stack

</td>
</tr>
</table>

---

## Platform architecture

```mermaid
flowchart TB
  subgraph Product["Product surface"]
    UI["Next.js · TypeScript · React"]
  end

  subgraph Application["Application layer"]
    API["FastAPI · Node · Spring · Laravel"]
    SEC["JWT · RBAC · Tenancy · Secrets"]
    BILL["Stripe · Webhooks · Plans"]
  end

  subgraph Intelligence["Data & intelligence"]
    DB[("PostgreSQL · MySQL")]
    CACHE[("Redis")]
    ML["Forecasting · ML serving"]
    AI["Gemini / Vertex AI"]
  end

  subgraph Infrastructure["Infrastructure & operations"]
    CLOUD["GCP · AWS · Cloud Run"]
    IAC["Docker · Terraform · Linux"]
    CICD["GitHub Actions · CI/CD"]
    OBS["Prometheus · Grafana · OTel"]
  end

  UI --> API
  API --> SEC
  API --> BILL
  API --> DB
  API --> CACHE
  API --> ML
  API --> AI
  API --> CLOUD
  CLOUD --> IAC
  CICD --> CLOUD
  CLOUD --> OBS
```

---

## Technologies & infrastructure

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,java,php,fastapi,spring,laravel,nodejs,nextjs,react,postgres,mysql,redis,docker,gcp,aws,terraform,githubactions,linux,grafana,prometheus&perline=11" alt="Technology stack" />
</div>

<br />

<table>
<tr>
<td valign="top" width="33%">

**Languages**  
`Python` · `TypeScript` · `JavaScript` · `Java` · `PHP`

**Backend**  
`FastAPI` · `Spring Boot` · `Laravel` · `Node.js`

</td>
<td valign="top" width="33%">

**Product UI**  
`Next.js` · `React`

**Data**  
`PostgreSQL` · `MySQL` · `Redis`

**Commercial**  
`Stripe` · `JWT` · `RBAC` · `Webhooks`

</td>
<td valign="top" width="33%">

**Cloud & infra**  
`GCP` · `AWS` · `Docker` · `Terraform` · `Linux`

**Delivery**  
`GitHub Actions` · `CI/CD` · `Alembic`

**Observability**  
`Prometheus` · `Grafana` · `OpenTelemetry`

</td>
</tr>
</table>

---

## Engineering footprint

<div align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=EmiFunes91&show_icons=true&include_all_commits=true&count_private=true&theme=transparent&hide_border=true&title_color=0066FF&icon_color=0066FF&text_color=c9d1d9&bg_color=0b1220" alt="GitHub stats" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=EmiFunes91&layout=compact&langs_count=8&theme=transparent&hide_border=true&title_color=0066FF&text_color=c9d1d9&bg_color=0b1220&hide=html,css,blade" alt="Top languages" />
</div>

<div align="center">
  <img width="900" src="https://github-readme-activity-graph.vercel.app/graph?username=EmiFunes91&bg_color=0b1220&color=c9d1d9&line=0066FF&point=0066FF&area=true&area_color=0066FF&hide_border=true&custom_title=Contribution%20activity" alt="Contribution graph" />
</div>

---

## Operating model

<table>
<tr>
<td width="25%" align="center"><b>Own the stack</b><br /><sub>App → data → infra → prod</sub></td>
<td width="25%" align="center"><b>Measure in prod</b><br /><sub>APIs, forecasts, reliability</sub></td>
<td width="25%" align="center"><b>Secure by default</b><br /><sub>Tenancy · RBAC · secrets</sub></td>
<td width="25%" align="center"><b>Ship durable systems</b><br /><sub>IaC · CI/CD · observability</sub></td>
</tr>
</table>

---

<p align="center">
  <a href="https://www.gridinsight.app">
    <img src="https://www.gridinsight.app/gridinsight-square-primary.svg" width="28" height="28" alt="" />
  </a>
  <br /><br />
  <b>Building production platforms — from API to infrastructure.</b>
  <br /><br />
  <a href="https://www.gridinsight.app"><img src="https://img.shields.io/badge/Open_GridInsight-0066FF?style=for-the-badge&labelColor=0b1220" alt="Open GridInsight" /></a>
  <a href="https://www.linkedin.com/in/emilio-funes-8b140b21a/"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0b1220" alt="LinkedIn" /></a>
</p>
