# CampusCare

Serverless campus facility issue reporting and maintenance triage platform built on **Amazon S3**, **Amazon API Gateway**, **AWS Lambda**, **Amazon DynamoDB**, and **AWS IAM**.

<p>
  <img src="https://img.shields.io/badge/Hosting-Amazon_S3-569A31?style=flat-square&logo=amazons3&logoColor=white" alt="Amazon S3" />
  <img src="https://img.shields.io/badge/API-Amazon_API_Gateway-FF4F8B?style=flat-square&logo=amazonapigateway&logoColor=white" alt="API Gateway" />
  <img src="https://img.shields.io/badge/Compute-AWS_Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white" alt="AWS Lambda" />
  <img src="https://img.shields.io/badge/Database-Amazon_DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white" alt="DynamoDB" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square" alt="MIT License" /></a>
</p>

---

## Problem & Workflow

Campus infrastructure faults (Wi-Fi outages, broken fans, lighting, smartboards, power sockets) are frequently reported through informal chats, leaving students without visibility and maintenance teams without centralized triage.

CampusCare replaces ad-hoc messages with a structured two-portal lifecycle:

```text
Pending  ──▶  In Progress  ──▶  Cleared
```

- **Student Portal (`student.html`, `student.js`):** Captures categorized issue reports (location, building, room, description), dispatches `POST` requests to API Gateway, caches client-side submission history in `localStorage`, and renders XSS-escaped report cards.
- **Admin Triage Portal (`admin.html`, `admin.js`):** Fetches persisted issues from DynamoDB via API Gateway (`GET`), computes live status summary counters (`Total`, `Pending`, `In Progress`, `Cleared`), filters by status, and persists status transitions + admin remarks via `PUT`.

---

## Serverless AWS Architecture

```mermaid
flowchart LR
    Student["Student Portal<br/>(Amazon S3 Static Hosting)"] -- "POST /CampusCareIssueHandler" --> APIGW["Amazon API Gateway<br/>(CORS + REST Routing)"]
    Admin["Admin Dashboard<br/>(Amazon S3 Static Hosting)"] -- "GET & PUT /CampusCareIssueHandler" --> APIGW
    APIGW -- "Invoke Event" --> Lambda["AWS Lambda<br/>(CampusCareIssueHandler)"]
    IAM["AWS IAM<br/>Execution Role"] -. "Scoped Read/Write Policy" .-> Lambda
    Lambda -- "PutItem / Scan / UpdateItem" --> DDB[("Amazon DynamoDB<br/>Issues Table")]
```

### API Contract (`CampusCareIssueHandler`)

| Method | Caller | Purpose |
|---|---|---|
| `POST` | `student.js` (`submitIssue`) | Submits a new campus issue (`studentName`, `studentEmail`, `category`, `building`, `room`, `description`) |
| `GET` | `admin.js` (`loadReports`) | Retrieves all persisted issues (`data.issues`) for dashboard triage and metrics |
| `PUT` | `admin.js` (`saveUpdate`) | Updates `status` (`Pending` / `In Progress` / `Cleared`) and `adminMessage` by `issueId` |

---

## Project Structure

```text
CampusCare/
├── student.html      # Student issue reporting portal UI
├── student.js        # Form validation, POST dispatch, XSS escaping & local history
├── admin.html        # Admin triage dashboard UI & status update modal
├── admin.js          # Issue loading (GET), filtering, metrics & status updates (PUT)
├── .gitignore
├── LICENSE           # MIT License
└── README.md
```

---

## Running Locally

Because `student.html` and `admin.html` are static frontend portals backed by Amazon API Gateway, open either file directly or serve the folder via a lightweight static server:

```bash
# Using Python's built-in HTTP server
python -m http.server 8080
```

Then visit:
- Student Portal: `http://localhost:8080/student.html`
- Admin Portal: `http://localhost:8080/admin.html`

> **Note:** Live `GET`/`POST`/`PUT` persistence depends on the deployed AWS API Gateway + Lambda + DynamoDB stack (`ap-south-1`) and configured CORS headers.

---

## Team & Attribution

- **Team:** CloudPulse · Ship It Track
- **Author:** Chandrika A Ganiger

---

## Future Roadmap

- Cognito / campus SSO authentication for student and admin portals
- S3 presigned URL image attachments on issue reports
- Automated duplicate issue detection and priority routing
