# Business Process Management Platform - case study

> Multi-module platform that runs the day-to-day operations of shopping-mall management companies: tasks, documents, HR, finance, purchasing, tenants and tickets.
> **Code is private** (commercial product); this repository documents the scope, architecture and engineering decisions.

**In production at three shopping malls**, with a web platform and a companion mobile app
**Role:** one of four core developers (about half of all commits): account and access, finance, 1C integration, HR, tasks and documents modules, plus server-rendered UI
**Stack:** Python, Django 4.2, Django REST Framework, SimpleJWT, drf-spectacular (OpenAPI), PostgreSQL, Celery + Celery Beat, Redis, Daphne, Gunicorn, Docker Compose, Nginx

---

## Problem

Management companies of shopping malls ran operations across spreadsheets, messengers and the accounting system. Responsibilities between management, operations, accounting, HR and finance were unclear, and nothing was auditable.

## Modules

| Module | Purpose |
|---|---|
| Accounts & roles | Employees, departments, role-based responsibilities and permissions |
| Tasks | Assignment, deadlines and status flow between departments |
| Documents | Document workflow with approvals |
| Requisitions & purchases | Purchase requests through approval to execution |
| Finances | Payments, budgets, financial operations |
| 1C integration | Data exchange with the 1C accounting system |
| HR | Staff records and HR processes |
| Tenants | Tenant records and tenant-facing processes |
| Tickets | Service requests and their resolution |
| Reports & dashboard | Operational reports and KPIs |
| Audit | Change history for accountability |

## Architecture

```mermaid
flowchart LR
    WEB[Web UI] --> NG[Nginx]
    MOB[Mobile app] --> NG
    NG --> API[Django + DRF<br/>JWT, OpenAPI]
    API --> DB[(PostgreSQL)]
    API --> Q[Celery workers<br/>+ Beat schedules]
    Q --> R[(Redis)]
    Q --> ONEC[1C accounting]
```

## Engineering decisions

- **Modular monolith.** Each business area is a separate Django app with its own models and API, which kept a four-person team working in parallel without stepping on each other.
- **Role-based responsibilities** across management, operations, accounting, HR and finance, so every task and document has a clear owner.
- **Background jobs** (Celery + Beat) for integrations, scheduled reports and notifications, keeping API responses fast.
- **Documented API** with OpenAPI (drf-spectacular), shared by the web frontend and the mobile app.
- **Audit trail** for changes, which management required for accountability.
- **Containerised deployment** with Docker Compose and Nginx; separate development and production configurations.

## Contact

Happy to walk through the system in an interview - GitHub: [@salomat423](https://github.com/salomat423)
