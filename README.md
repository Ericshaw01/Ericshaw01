<h1 align="center">Hi, I'm Eric Shaw 👋</h1>

<p align="center">
  <b>Senior Data Engineer</b> · Streaming Pipelines & Lakehouse Platforms<br/>
  📍 Austin, TX
</p>

<p align="center">
  <a href="https://linkedin.com/in/eric-shaw-6967b1393">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:eric.shaw564@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://github.com/Ericshaw01">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

---

## 🧭 About Me

Data engineer with **10 years** designing and operating petabyte-scale data platforms for high-growth SaaS companies. Deep experience across **streaming ingestion, lakehouse architecture, and self-serve analytics** — most recently leading the platform team at **Oznolo** through a 10x growth in event volume.

Equally effective designing system architecture, writing production code, and driving cross-team alignment on complex migrations.

```yaml
role:       Senior Data Engineer @ Oznolo
focus:      Streaming · Lakehouse · Self-serve analytics
scale:      820M events/day · 340TB lakehouse · 2,800 enterprise customers
interests:  Apache Iceberg · Flink · dbt · Developer tooling
```

---

## 🛠️ Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Scala](https://img.shields.io/badge/Scala-DC322F?style=flat-square&logo=scala&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)

**Streaming & Storage**

![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Apache Flink](https://img.shields.io/badge/Apache%20Flink-E6526F?style=flat-square&logo=apacheflink&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Apache Iceberg](https://img.shields.io/badge/Apache%20Iceberg-2E86C1?style=flat-square&logo=apache&logoColor=white)
![Debezium](https://img.shields.io/badge/Debezium-E8312F?style=flat-square&logo=debezium&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)

**Warehouses & Transform**

![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Redshift](https://img.shields.io/badge/Redshift-8C4FFF?style=flat-square&logo=amazonredshift&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Dagster](https://img.shields.io/badge/Dagster-654FF0?style=flat-square&logo=dagster&logoColor=white)

**Infrastructure**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Great Expectations](https://img.shields.io/badge/Great%20Expectations-FF6F00?style=flat-square&logo=databricks&logoColor=white)

---

## 🚀 Highlights

### 🏢 Oznolo — *Senior Data Engineer* · Apr 2022 – Present
Leading a data platform team of 4 engineers powering analytics, ML features, and finance reporting for **2,800 enterprise customers**.

- ⚡ Re-architected the event pipeline from batch Airflow → **Kafka + Flink + Iceberg** streaming stack. Event-to-query latency: **45 min → 12 sec**, while scaling through a **10x jump** in volume (80M → 820M events/day).
- 💰 Authored the lakehouse migration RFC moving **340TB** of Snowflake data to an **Iceberg-on-S3** lakehouse — cut warehouse spend by **$1.1M/yr** with no P95 regression.
- 📊 Stood up the **dbt** transformation layer now used by **70+ analysts** across 4 business units; broken dashboard incidents dropped from ~3/week → **<1/month**.
- 🔔 Owned the data-quality framework (**Great Expectations** + custom Slack escalation). MTTD on schema breaks: **6 hours → 9 minutes**.
- 👥 Mentored 2 mid-level engineers to senior — both now own critical subsystems.

### 🏢 Periscope Data — *Senior Data Engineer* · Feb 2019 – Mar 2022
- 🚀 Built the multi-tenant query cache serving **~120M dashboard queries/month** across 900 workspaces. Median load: **4.1s → 680ms**.
- 🔄 Led zero-downtime migration of 3 years of query history (**11B rows**) from Postgres → **ClickHouse**, unlocking **~$4M ARR** in usage-based billing.
- 🧩 Designed the **CDC ingestion framework** unifying 12 source systems onto a single Debezium + Kafka platform.
- 🛡️ On-call lead — cut P1 incidents from **7/quarter → 1/quarter** via SLO-driven rollout gates.

### 🏢 Stitch — *Data Engineer* · Jul 2016 – Jan 2019
- 🔌 Built and maintained **22 production connectors** (Salesforce, HubSpot, Marketo, Stripe, Shopify, …) moving ~**6B rows/day**.
- ⚙️ Rebuilt the job scheduling service orchestrating **900k nightly runs** — stuck-job incidents down **85%**.
- 🌐 Upstreamed **14 connector improvements** to Singer.io; one is still in the current Singer spec.

---

## 🌟 Open Source

- 🧊 **[ice-cli](https://github.com/Ericshaw01/ice-cli)** — Iceberg table inspector for developers · ⭐ **1.1k stars** *(maintainer)*
- 🤝 Contributor to **Apache Iceberg** and the **Singer ELT spec**

---

## 🎤 Speaking

| Event | Talk |
|---|---|
| 🗣️ Data Council 2024 | *From Airflow to Flink Without Breaking Dashboards* |
| 🗣️ Coalesce 2023 | Data platform migration patterns |

---

## 📜 Certifications

![AWS Data Analytics](https://img.shields.io/badge/AWS-Data%20Analytics%20Specialty-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Confluent Kafka](https://img.shields.io/badge/Confluent-Certified%20Developer%20(Kafka)-231F20?style=flat-square&logo=apachekafka&logoColor=white)

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Ericshaw01&show_icons=true&theme=default&hide_border=true" alt="Eric's GitHub stats" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ericshaw01&layout=compact&theme=default&hide_border=true" alt="Top languages" height="165"/>
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Ericshaw01&theme=default&hide_border=true" alt="GitHub streak"/>
</p>

---

<p align="center">
  <i>Always happy to talk streaming, Iceberg, or painful migrations. Reach out anytime.</i>
</p>
