# AI-Powered Workforce Management Automation System

A modular HR/workforce analytics platform built around the supplied employee, skills, position-requirement and attrition datasets.

## What this project demonstrates

- Employee profile and department analytics
- Attendance simulation + anomaly detection
- Shift allocation and overtime calculation
- Leave workflow
- Timesheet and payroll-input preparation
- Skill-gap analysis and training recommendations
- Attrition-risk prediction
- Workforce demand forecasting
- Productivity scoring
- HR / Manager / Employee dashboards
- Role-based access-control foundation
- Audit-log foundation
- REST API with FastAPI
- Streamlit analytics UI
- SQLite persistence
- ML pipelines using scikit-learn
- Exportable CSV reports

> This is an academic/prototype system. Biometric, face-recognition, GPS, payroll and enterprise integrations are represented by service interfaces/stubs so they can be connected to real systems later.

## Architecture

```text
                    +-----------------------+
                    |     Streamlit UI      |
                    | HR | Manager | ESS    |
                    +----------+------------+
                               |
                               v
                    +-----------------------+
                    |      FastAPI API       |
                    +----+-------+-------+---+
                         |       |       |
                         v       v       v
                    Services   ML     Reports
                         |       |       |
                         +-------+-------+
                                 |
                    +------------+------------+
                    | CSV / SQLite / Models   |
                    +--------------------------+
```

## Dataset mapping

| Dataset | Purpose |
|---|---|
| Employee_Info.csv | Employee master/profile, department, compensation, attendance-related fields |
| Employee_Skills.csv | Employee-to-skill proficiency |
| Position_Skill_Requirements.csv | Required skills and proficiency by position |
| Skills.csv | Skill catalog |
| HR_Analytics.csv | Analytics-oriented employee/attrition dataset with EmpID |
| WA_Fn-UseC_-HR-Employee-Attrition.csv | Standard attrition modelling dataset |

## Main AI capabilities

1. **Attrition prediction** – Random Forest classifier trained on HR analytics data.
2. **Attendance anomaly detection** – Isolation Forest on attendance patterns.
3. **Skill-gap analysis** – Compares employee proficiency with position requirements.
4. **Workforce forecasting** – Rolling trend/linear regression baseline for future demand.
5. **Productivity scoring** – Explainable weighted score from attendance, projects, performance and engagement.
6. **Training recommendations** – Prioritizes critical missing skills.

## Run locally

### 1. Create environment

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux/macOS
source .venv/bin/activate
```

### 2. Install

```bash
pip install -r requirements.txt
```

### 3. Initialize database and train models

```bash
python scripts/setup_demo.py
```

### 4. Start API

```bash
uvicorn app.main:app --reload
```

API documentation:
- http://127.0.0.1:8000/docs

### 5. Start dashboard

From the project root:

```bash
python -m streamlit run dashboard/Home.py
```

If Windows still reports `No module named 'app'`, run:

```powershell
$env:PYTHONPATH = (Get-Location).Path
python -m streamlit run dashboard/Home.py
```

The dashboard also contains an internal bootstrap so the project-root package can be found when Streamlit executes multipage scripts.

## Demo roles

The UI includes:
- HR Admin
- Manager
- Employee

The role selector is a prototype RBAC demonstration. Production deployment should use SSO/MFA (Microsoft Entra ID/Active Directory/Okta/etc.) instead of the demo selector.

## Suggested presentation flow

1. Login / role selection
2. HR KPI dashboard
3. Employee profile
4. Attendance anomalies
5. Shift allocation
6. Leave approval workflow
7. Skill-gap matrix
8. Attrition prediction
9. Workforce forecast
10. Payroll export
11. Audit logs
12. Reports

## Future enterprise integrations

The codebase intentionally separates integration services so the following can be added without rewriting the core system:

- Biometric devices
- Face-recognition provider
- GPS/geofencing provider
- QR attendance
- SAP
- Oracle HRMS
- ERP/payroll systems
- Microsoft Teams
- Slack
- Outlook
- Google Workspace
- Active Directory

## Expected project outcomes

The supplied data supports a proof-of-concept for reducing manual HR analytics and enabling data-driven staffing decisions. Claims such as “80–90% reduction” should be treated as target business outcomes rather than measured results of this prototype.
