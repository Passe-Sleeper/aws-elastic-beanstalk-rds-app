# ☁️ Gold Reserve Dashboard — AWS Elastic Beanstalk & RDS

A two-part cloud deployment project: a PHP-rendered gold reserve dashboard on **AWS Elastic Beanstalk** (Part 1), followed by **Amazon RDS** MySQL integration with full CRUD operations via a PHP backend (Part 2).

Built during a university module on cloud infrastructure. The environment was decommissioned after the 90-day free tier to avoid ongoing costs.

---

## 🎯 Objective

Design, deploy, and manage a web application on AWS using **Elastic Beanstalk** (PaaS) for compute and **Amazon RDS** for persistent data storage. The project is split into two milestones:

1. **Part 1 — Deployment:** Get a PHP application live on Elastic Beanstalk with a working domain.
2. **Part 2 — Database Integration:** Connect the application to a managed RDS MySQL instance and implement full CRUD operations.

---

## 🏗️ Architecture

| Layer | Service | Detail |
|-------|---------|--------|
| Compute | AWS Elastic Beanstalk | PHP 8.2 on 64-bit Amazon Linux 2023, eu-west-1 |
| Data | Amazon RDS | MySQL 8.0.33, `db.t2.micro`, 5 GB storage |
| Application | PHP | Dashboard (Part 1), CRUD backend + helpers (Part 2) |
| Local Dev | XAMPP | Environment parity before cloud deployment |

The RDS instance is coupled to the EB environment. Security groups restrict database port access to the EB instance only — the database is not publicly reachable.

> 📸 **RDS Configuration**
> *MySQL 8.0.33, db.t2.micro, 5 GB, deletion policy = false.*
>
> ![RDS Configuration](screenshots/rds-config.png)

---

## 🚀 What Was Built

### Part 1 — Dashboard (Deployment Milestone)

A PHP-rendered page displaying a gold reserve graph by country, with a refresh button that regenerates the data client-side and re-renders the chart.

- Graph data was **client-side generated** (random values) for demonstration purposes — the focus of this part was the deployment pipeline, not the data.
- Deployed to Elastic Beanstalk via the AWS Console.
- Environment: `FormSubmission-env` (named after the original concept before pivoting to gold reserves).
- Domain: `phpbasedformsubmission.eu-west-1.elasticbeanstalk.com`

> 📸 **Deployed Dashboard**
> *The gold reserve graph as it appeared on the live EB domain.*
>
> ![Gold Dashboard](screenshots/gold-dashboard.png)

### Part 2 — Database Integration & CRUD

Added a PHP backend to connect to RDS MySQL and manage records:

- **`fetch.php`** — Table view of all database records (view all gold reserve entries).
- **Add helper** — PHP script to insert a new record into RDS.
- **Remove helper** — PHP script to delete a record from RDS.
- Security groups updated to allow traffic from the EB security group to the RDS endpoint on port 3306.

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|-----------|
| Cloud Provider | Amazon Web Services (AWS) |
| Compute | Elastic Beanstalk (PHP 8.2, Amazon Linux 2023) |
| Database | Amazon RDS — MySQL 8.0.33 |
| Backend | PHP |
| Frontend | HTML, CSS, JavaScript (graph rendering) |
| Local Dev | XAMPP |
| CLI | `awsebcli` (`eb init`, `eb deploy`) |

---

## 🔧 Deployment Workflow

The project used **both** the AWS Console and the EB CLI:

### Via Console
1. Create EB environment → PHP 8.2 platform → eu-west-1
2. Configure service role and EC2 instance profile
3. Set up networking (VPC, subnets) and couple RDS database
4. Upload application zip → deploy

### Via EB CLI

The CLI was used for all subsequent deployments after console uploads proved unreliable (see Issues below). Files were written in VS Code and pushed to the environment using `awsebcli`, which packages and uploads them cleanly — similar to a git commit/push workflow.

```
pip install awsebcli
eb init FormSubmission --platform="PHP 8.2 running on 64bit Amazon Linux 2023" --region eu-west-1
eb deploy
```

> 📸 **`eb init` — Region, Credentials & Platform Selection**
> *Single terminal capture showing the full `eb init` interactive flow.*
>
> ![EB Init](screenshots/eb-init.png)

---

## 🐛 Issues Encountered & Resolved

| # | Issue | Cause | Resolution |
|---|-------|-------|-----------|
| 1 | Environment went **Degraded** after editing the default sample PHP file and re-uploading via the EB Console | The console zip-upload method corrupted the modified file, causing the health check to fail | Recreated the environment and uploaded a custom file instead of the provided sample |
| 2 | Environment showed **Warning** status and the site returned "connection refused" | The console upload method still failed to serve the application correctly, even with a fresh file | Switched entirely to CLI-based deployment (`eb deploy` via `awsebcli` in VS Code terminal), which packages and pushes files cleanly without corruption |
| 3 | RDS connectivity from EB instance | Security groups did not allow inbound traffic on port 3306 | Configured security groups to allow inbound 3306 from the EB security group only (not 0.0.0.0/0) |

> 📸 **Degraded Health State**
> *Environment showing "Degraded - View causes" before resolution.*
>
> ![Degraded Health](screenshots/degraded-health.png)

---

## 📁 Project Structure (inside of GoldReserve)

```
/
├── index.php          # Dashboard (Part 1) — gold reserve graph
├── fetch.php          # Database table view (Part 2)
├── add.php            # Helper: insert record
├── remove.php         # Helper: delete record
├── config.php (N/A)   # DB connection credentials at the top of index.php file
```

---

## 📝 Notes

- Environment was decommissioned after the 90-day free tier. The domain is no longer active.
- The environment name "FormSubmission-env" is a leftover from the original plan (a form-submission app) before pivoting to the gold reserve concept.
- Part 1 graph data was intentionally static/random — the learning objective was the deployment pipeline, not data visualisation.
- All final deployments were done via `awsebcli` in the VS Code terminal. The EB Console upload method was abandoned after it proved unreliable for modified files.

---

## 📝 Conclusion

This project demonstrates the full cycle of taking a PHP application from local development (XAMPP) through cloud deployment (Elastic Beanstalk) to managed database integration (RDS MySQL), including the infrastructure configuration (VPC, security groups, IAM) and CLI-based deployment workflows that underpin real-world data engineering and backend roles.   
