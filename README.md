<h1 align="center">Hi, I'm Uche Nnodim 👋</h1>

<p align="center">
  <b>Senior Data & Cloud Engineer · PostgreSQL HA Specialist · AWS Certified</b><br/>
  Building production-grade data infrastructure for healthcare and financial systems
</p>

<p align="center">
  <a href="mailto:uchejudennodim@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <img src="https://komarev.com/ghpvc/?username=Arshavin023&style=for-the-badge&color=6366f1"/>
</p>

---

## 🧑‍💻 About Me
I build and run the data platforms businesses can’t afford to lose: high-availability PostgreSQL, data pipelines and data architecture for clinical and payment systems.

Highlights:

• Led the migration of a payment processor’s 50 TB production database from Patroni to EDB Postgres/EFM, with a tested rollback path.

• Designed and ran a clinical data warehouse for 600 health facilities, with PII encryption and masking built in

• Built the data layer for a conversational analytics (text-to-SQL) application that lets non-technical staff query clinical data in plain English

• Cut WAL generation by 25% on a database producing ~1.7 TB of WAL per day

• Sped up data ingestion ~5x and cut infrastructure overhead 33% through a migration to AWS

Currently a PostgreSQL Database Consultant at Stormatics, working on HA (high-availability) architecture, database migrations, performance tuning and access control for AI agents.

Tech Stack: PostgreSQL (Patroni, EDB/EFM, pgBackRest, PgBouncer, TimescaleDB), Python, SQL, Bash, Go, Airflow, Kafka, Spark, AWS, GCP, Docker, Kubernetes, Prometheus, Grafana

---

## 🛠️ Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-121011?style=flat-square&logo=gnubash&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)

**Databases & HA**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Patroni](https://img.shields.io/badge/Patroni-HA-blue?style=flat-square)
![pgBackRest](https://img.shields.io/badge/pgBackRest-PITR-orange?style=flat-square)
![HAProxy](https://img.shields.io/badge/HAProxy-Load%20Balancer-brightgreen?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MSSQL](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)

**Cloud & Infrastructure**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)

**Data Engineering**

![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Backend & Messaging**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

**Monitoring**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

---

## 🚀 Featured Projects

### 🍕 [Chop Now](http://github.com/Arshavin023/Microservice_API_architecture)
Event-driven microservices ecommerce backend, built to practice production backend patterns alongside infrastructure work.
- **Stack:** FastAPI · PostgreSQL (database-per-service) · RabbitMQ · JWT · AWS SES · Docker
- **Architecture:** 8 services communicate via RabbitMQ topic exchanges — payment confirmed → shipment auto-created → customer notified to confirm delivery → auto-confirmed after 2hrs if no response. Each service owns its database; no cross-database queries
- **Design:** Shared-secret JWT verification across services, public-read/staff-write authorization, decoupled migrations, relational catalog modeling with size-based pricing

### 🐘 [Patroni PostgreSQL HA Cluster](https://github.com/Arshavin023/patroni-postgres-cluster)
Production-grade PostgreSQL high-availability cluster built for clinical data infrastructure.
- **Stack:** Patroni · ETCD · HAProxy · pgBackRest · AWS NLB (af-south-1)
- **Features:** Automatic primary election, read/write splitting, S3-based WAL archiving, PITR disaster recovery
- **Design:** 3-node cluster across multiple AZs · NLB health checks on HAProxy ports 9000/9001 · Zero-downtime failover

### ⚡ [Parallel Data Ingestion Pipeline](https://github.com/Arshavin023/parallel_data_ingestion)
High-throughput parallel ingestion pipeline.
- Cross-cloud schema synchronization with automated DDL generation
- PII encryption and data validation for clinical datasets
- CI/CD via GitHub Actions

### 📊 [Parallel Report Processing](https://github.com/Arshavin023/parallel_report_processing)
Automated parallel report generation engine for high-volume stakeholder reporting, reducing processing time from **12 hours → 2.5 hours**.

---

## 🏅 Certifications

| Certification | Issuer | Year |
|---|---|---|
| EDB Postgres AI High-Availability Essentials (v6) | EnterpriseDB | August 2026 |
| EDB Postgres AI Database Advanced (v18) | EnterpriseDB | August 2026 |
| Kubernetes & Cloud Native Associate (KCNA) | The Linux Foundation | May 2026 |
| AWS Certified Data Engineer | Amazon Web Services | May 2025 |


---

## 🎓 Education

- **M.Sc. Software Engineering** — Quantic School of Business & Technology   *(August 2026)*
- **M.Eng. Chemical Engineering** — Federal University of Technology, Minna  *(October 2021)*
- **B.Eng. Chemical Engineering** — Federal University of Technology, Minna  *(November 2014)*

---

<p align="center">
  <i>Open to PostgreSQL consulting, data engineering contracts, and remote opportunities.</i><br/>
  <a href="mailto:uchejudennodim@gmail.com">uchejudennodim@gmail.com</a> ·
</p>
