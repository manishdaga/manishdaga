## Hi, I'm Manish Daga

**Data engineer in Bengaluru.** I build and run data pipelines: the systems that move a company's data from its apps and databases into a warehouse, ready for reporting.

For 4 years at Livspace I built and ran a company-wide analytics platform on AWS and Google Cloud. **I'm open to data engineering roles.**

[manishdaga.in](https://manishdaga.in) · [LinkedIn](https://www.linkedin.com/in/manishdaga-6b2b9a189) · manish@manishdaga.in

### What I've built at work

The Livspace code is private to the company, so here is what it did. The full stories, with diagrams, are on [manishdaga.in/work](https://manishdaga.in/work.html).

- **Moved the analytics platform from AWS to Google Cloud in two months, with zero data loss.** Core engineer. The old and new pipelines ran side by side, and the data was checked before we switched over on 2 Dec 2025.
- **Found why rows were silently going missing** in AWS DMS (query timeouts on large JSON columns), confirmed it with AWS support, and fixed it at the database.
- **Stopped recurring AWS Glue failures** on a table that grew from 20 million to 300 million rows.
- **Put every BigQuery view under code review** in Terraform, which gave the team an audit trail and rollback.
- **Kept more than 7 sources in sync** with pipelines I built and ran: change data capture from databases, a Pub/Sub delta pipeline, API ingestion from Salesforce, HubSpot, Zoho, Freshdesk and LeadSquared, and a BigQuery to WebEngage contact sync.

```mermaid
flowchart LR
    A[Databases and business apps] --> B[Ingest<br/>DMS, then Datastream and Pub/Sub]
    B --> C[Transform<br/>Glue, then Kubernetes CronJobs]
    C --> D[Store<br/>S3 + Athena, then BigQuery]
    D --> E[Reports and WebEngage]
```

### Tools I use

**Languages:** Python, SQL &nbsp;·&nbsp; **Google Cloud:** BigQuery, Datastream, Pub/Sub, GKE &nbsp;·&nbsp; **AWS:** Glue, S3, Athena, DMS &nbsp;·&nbsp; **Platform:** Kubernetes, Docker, Terraform, GitHub Actions &nbsp;·&nbsp; **Change data capture:** Datastream, DMS, Debezium with Kafka

### Now

I left Livspace in December 2026. I study every day (Python, SQL and data structures), and my new projects will appear here.
