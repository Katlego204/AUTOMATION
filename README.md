# 8-Week Software Engineering & Automation Roadmap

An intensive, project-driven curriculum designed to transition Python fundamentals into a production-grade, enterprise-ready **Business Operations Automation Platform**.

---

##  Executive Summary

This repository tracks progress through an 8-week software engineering roadmap focused on backend systems, data engineering, business automation, cloud deployment, and business intelligence. 

Rather than isolated theoretical exercises, each week culminates in a reusable, production-ready deliverable that incrementally builds toward a **Flagship Commercial Platform** targeted at SMEs (Small and Medium Enterprises).

```
 ┌────────────────┐     ┌────────────────┐     ┌────────────────┐     ┌────────────────┐
 │ Week 1: Python │ ──> │  Week 2: SQL   │ ──> │ Week 3: REST   │ ──> │  Week 4: n8n   │
 │ Data Engine    │     │  PostgreSQL    │     │ FastAPI Backend│     │ Automation     │
 └────────────────┘     └────────────────┘     └────────────────┘     └────────────────┘
                                                                               │
 ┌────────────────┐     ┌────────────────┐     ┌────────────────┐              │
 │ Week 8: CRM    │ <── │ Week 7: AWS &  │ <── │ Week 6: PowerBI│ <── Week 5:  │
 │ Flagship Platform    │ Containerisation     │ Dashboards     │     ETL Pipeline
 └────────────────┘     └────────────────┘     └────────────────┘
```

---

## 🗺️ 8-Week Curriculum Breakdown

### 🔷 Week 1: Professional Python Engineering
**Goal:** Shift from writing simple scripts to engineering structured, robust Python applications.

| Day | Focus Topic |
|---|---|
| **Day 1** | Python environment, project structure, virtual environments (`venv`), Git workflows |
| **Day 2** | Functions, modular architecture, OOP, type hints (`typing`), clean code principles |
| **Day 3** | Exception handling, custom exceptions, `logging`, environment configuration (`python-dotenv`) |
| **Day 4** | File handling (CSV, JSON, Excel parsing via `pandas` & `openpyxl`) |
| **Day 5** | HTTP requests, authentication methods, external API consumption (`requests`) |
| **Day 6** | Unit testing (`pytest`), test coverage (`pytest-cov`), debugging, code quality (`flake8`, `black`) |

* **Weekly Project:** **Business Data Processing Engine**
  * *Capabilities:* Ingests raw CSV/Excel files, validates schemas, cleans duplicates/nulls, computes business metrics, logs anomalies, and exports automated reports.
* **Resources:** [Official Python Tutorial](https://docs.python.org/3/tutorial/), [Real Python](https://realpython.com/), [pytest Docs](https://docs.pytest.org/), [Pro Git Book](https://git-scm.com/book/en/v2)

---

### 🔷 Week 2: SQL & Database Engineering
**Goal:** Master relational database design, data normalization, complex queries, and ORM integration.

| Day | Focus Topic |
|---|---|
| **Day 1** | Relational databases, table creation, primary keys, foreign keys, integrity constraints |
| **Day 2** | Data querying: `SELECT`, `WHERE`, `JOIN` (INNER, LEFT, RIGHT), `GROUP BY`, aggregate functions |
| **Day 3** | Advanced SQL: Subqueries, Common Table Expressions (CTEs), Window Functions |
| **Day 4** | Database design, 3NF normalization, Entity-Relationship Diagram (ERD) modelling |
| **Day 5** | PostgreSQL administration, indexing strategies, ACID transactions, performance constraints |
| **Day 6** | Python integration: Programmatic database interactions using `SQLAlchemy` ORM |

* **Weekly Project:** **Business Operations Database**
  * *Capabilities:* Normalized schema managing Customers, Employees, Products, Orders, Invoices, and Payments. Includes an analytical query suite answering high-value business questions (e.g., LTV, overdue balances, churn risk).
* **Resources:** [PostgreSQL Tutorial](https://www.postgresqltutorial.com/), [SQLBolt](https://sqlbolt.com/), [Use The Index, Luke](https://use-the-index-luke.com/)

---

### 🔷 Week 3: REST APIs & Backend Development
**Goal:** Transition from standalone programs to scalable, web-accessible backend API services.

| Day | Focus Topic |
|---|---|
| **Day 1** | HTTP protocol fundamentals, REST principles, request/response cycles, status codes |
| **Day 2** | Data formats (JSON), headers, authorization schemas, API key validation |
| **Day 3** | FastAPI fundamentals, path parameters, query parameters, router organization |
| **Day 4** | Data validation with `Pydantic`, custom error handlers, response models |
| **Day 5** | Complete CRUD implementation wired to PostgreSQL via SQLAlchemy |
| **Day 6** | API Security (JWT authentication), automated testing, pagination, OpenAPI documentation |

* **Weekly Project:** **Business Management API**
  * *Capabilities:* Production-ready REST backend allowing CRUD operations for customer lifecycle management, order processing, and business reporting endpoints.
* **Resources:** [FastAPI Documentation](https://fastapi.tiangolo.com/), [MDN HTTP Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP), [Postman Learning Center](https://learning.postman.com/)

---

### 🔷 Week 4: Business Process Automation
**Goal:** Combine custom code logic with workflow orchestration tools (`n8n`) for event-driven automation.

| Day | Focus Topic |
|---|---|
| **Day 1** | Automation architecture, n8n deployment, core workflow constructs |
| **Day 2** | Event triggers, conditional routing, data transformation nodes, loops |
| **Day 3** | Webhooks integration: Bi-directional communication between n8n and FastAPI |
| **Day 4** | Notification engine: Automated email delivery (SMTP/SendGrid) and alerts |
| **Day 5** | Scheduled Cron jobs, automated retries, failure notification handlers |
| **Day 6** | End-to-end workflow monitoring, centralized audit logging |

* **Weekly Project:** **Automated Business Enquiry System**
  * *Capabilities:* Event-driven pipeline that captures web form submissions, validates payloads, saves records to PostgreSQL, sends custom acknowledgments, alerts internal teams, and logs complete audit trails.
* **Resources:** [n8n Official Documentation](https://docs.n8n.io/), [FastAPI Docs](https://fastapi.tiangolo.com/)

---

### 🔷 Week 5: Data Engineering & ETL Pipelines
**Goal:** Engineer robust data pipelines to extract, transform, and load multi-source data safely into data warehouses.

| Day | Focus Topic |
|---|---|
| **Day 1** | ETL vs. ELT architectures, data pipeline reliability patterns |
| **Day 2** | Extraction strategies: Multi-source ingestion (REST APIs, flat files, databases) |
| **Day 3** | Transformation logic: Schema enforcement, data cleansing, outlier detection |
| **Day 4** | Loading strategies: Full refresh vs. incremental loading (upserts/SCD) |
| **Day 5** | Task scheduling, pipeline orchestration, graceful recovery mechanisms |
| **Day 6** | Data quality checks, unit tests for pipelines, performance tuning |

* **Weekly Project:** **Automated Business Intelligence Pipeline**
  * *Capabilities:* Multi-source ETL engine collecting external market data and internal transaction logs, performing transformations, and populating relational data warehouses for analytics.
* **Resources:** [Pandas Documentation](https://pandas.pydata.org/), [SQLAlchemy Docs](https://docs.sqlalchemy.org/)

---

### 🔷 Week 6: Dashboards & Business Intelligence
**Goal:** Translate raw relational data into interactive, actionable executive dashboards.

| Day | Focus Topic |
|---|---|
| **Day 1** | BI fundamentals, defining Key Performance Indicators (KPIs) for SMEs |
| **Day 2** | Power BI connection setup, data source configuration |
| **Day 3** | Data modeling: Star schema design, facts, dimensions, relationship cardinality |
| **Day 4** | DAX (Data Analysis Expressions): Measures, calculated columns, time-intelligence functions |
| **Day 5** | UI/UX dashboard design principles, visual hierarchy, layout optimization |
| **Day 6** | Live connection: Binding Power BI visual reports directly to the PostgreSQL pipeline |

* **Weekly Project:** **Business Performance Dashboard**
  * *Capabilities:* Interactive dashboard reporting on sales growth, customer retention metrics, operational performance, and outstanding receivables directly fed from the database.
* **Resources:** [Microsoft Power BI Guidance](https://learn.microsoft.com/en-us/power-bi/), [DAX Reference Guide](https://dax.guide/)

---

### 🔷 Week 7: Deployment, Cloud & Security
**Goal:** Containerize, deploy, secure, and monitor applications in cloud environments.

| Day | Focus Topic |
|---|---|
| **Day 1** | Linux environment administration, CLI navigation, process monitoring, bash scripting |
| **Day 2** | Containerization: Writing production `Dockerfile`s and `docker-compose.yml` multi-container setups |
| **Day 3** | Environment configuration, secrets management, non-root application execution |
| **Day 4** | Cloud Infrastructure: AWS fundamentals (EC2, RDS, VPC network safety, IAM security policies) |
| **Day 5** | Production setup: Nginx reverse proxy, HTTPS/SSL certificates (Let's Encrypt), domain management |
| **Day 6** | Backup automation, disaster recovery plans, system metrics, error alerting |

* **Weekly Project:** **Cloud-Deployed Automation Platform**
  * *Capabilities:* Complete containerized stack (FastAPI, PostgreSQL, n8n) live-deployed on AWS behind Nginx with automated SSL encryption and secret management.
* **Resources:** [Docker Documentation](https://docs.docker.com/), [AWS Skill Builder](https://explore.skillbuilder.aws/), [Linux Journey](https://linuxjourney.com/)

---

### 🏆 Week 8: Flagship Commercial Solution
**Goal:** Synthesize all technical competencies into a marketable, production-grade business product.

#### 📌 Flagship Project: **Business Operations Automation Platform**
* **Context / Persona:** Initially configured for a **Tutoring Centre**, with a modular architecture built to scale to real estate, legal, and SME operations.
* **Core Modules:**
  1. **Lead Management:** Multi-channel inquiry capture (web, forms) with scoring.
  2. **Automated Engagement:** Immediate confirmation emails & staff alert tasks via n8n.
  3. **Backend API:** FastAPI application controlling student/client data, scheduling, and invoicing.
  4. **Data Warehouse & ETL:** Nightly pipeline aggregating revenue, attendance, and unpaid balances.
  5. **Executive Dashboard:** Live Power BI reports for management decision-making.
  6. **Cloud Deployment:** Fully containerized AWS setup with SSL, database backups, and health monitoring.

* **Final Deliverables:**
  - [x] Production code base with unit/integration test suite.
  - [x] Full technical architecture documentation and ER diagrams.
  - [x] Live cloud instance accessible via secure HTTPS endpoints.
  - [x] Recorded demonstration video detailing business ROI and technical features.

---

## 🛠️ Tech Stack & Ecosystem

* **Languages:** Python 3.12, SQL, DAX
* **Backend:** FastAPI, Pydantic, SQLAlchemy, Uvicorn
* **Database & Warehousing:** PostgreSQL, SQLite (testing)
* **Automation:** n8n, Webhooks
* **Data & BI:** Pandas, OpenPyXL, Microsoft Power BI
* **DevOps & Cloud:** Docker, Docker Compose, AWS (EC2/RDS), Nginx, Git, Linux
* **Testing & Quality:** pytest, pytest-cov, Flake8, Black

---

## 📂 Repository Structure

```text
.
├── week-01-python-engine/      # Business Data Processing Engine
├── week-02-sql-database/       # Business Operations Database & ERDs
├── week-03-fastapi-backend/    # Business Management REST API
├── week-04-n8n-automation/     # Automated Business Enquiry Workflows
├── week-05-etl-pipeline/       # Automated Business Intelligence Pipeline
├── week-06-bi-dashboard/       # Power BI Data Models & Report Files
├── week-07-cloud-deployment/   # Docker, Nginx, & Infrastructure Configuration
└── week-08-flagship-platform/  # Production Business Operations Automation Platform
```

---

## ⚡ Quick Start (Local Setup)

```bash
# Clone the repository
git clone https://github.com/your-username/business-automation-platform.git
cd business-automation-platform

# Setup virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch docker environment (PostgreSQL + n8n + FastAPI)
docker-compose up -d --build
```

---

## 📄 License
This repository is open-source and available under the [MIT License](LICENSE).