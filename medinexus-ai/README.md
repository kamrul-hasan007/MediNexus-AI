# MediNexus AI

**AI-Powered Advanced Integrated Hospital Management System**

> One Platform. Connected Care. Intelligent Healthcare.

MediNexus AI is a modular hospital management system designed to organize core hospital operations in one platform. It aims to connect patient services, clinical workflows, hospital administration, and carefully supervised AI-powered decision support.

## Project objectives

- Make patient registration and appointment booking straightforward.
- Help hospital staff manage doctors, departments, schedules, consultations, laboratory requests, admissions, beds, and billing.
- Extend the system with pharmacy, ambulance, and staff-management capabilities.
- Add AI features that assist authorized users while keeping clinical and operational decisions under human control.
- Apply secure authentication, role-based access, validation, auditability, and maintainable software architecture.

## Planned technology stack

| Layer | Planned technology |
|---|---|
| Frontend | React + Bootstrap |
| Main backend | Python, Django, Django REST Framework |
| Database | PostgreSQL |
| Authentication | Django authentication |
| AI service | Python, FastAPI |
| Machine learning | Scikit-learn, XGBoost, LightGBM |
| LLM features | LLM API with retrieval-augmented generation (RAG) |
| Testing | Postman, automated tests |
| Version control | Git and GitHub |

Technology choices may be refined during implementation and documented in `docs/architecture.md`.

## Main modules

### Core hospital management
- Patient registration and profile management
- Doctor, department, and schedule management
- Appointment booking, cancellation, and queue management
- Consultation records and prescriptions
- Laboratory test requests and reports
- Admission, ward, cabin, bed allocation, transfer, and discharge
- Basic billing and administration dashboard

### Advanced hospital management
- Pharmacy inventory, batch, and expiry management
- Prescription-based medicine dispensing
- Invoices, payments, refunds, and financial reports
- Ambulance requests, vehicles, drivers, and assignment
- Staff and department management

### AI-assisted features
- Patient information assistant grounded in approved hospital information
- Appointment slot recommendations and no-show risk estimation
- Clinical-record summarization for clinician review
- OCR-assisted laboratory report extraction
- Bed-demand forecasting
- Pharmacy demand forecasting and stock alerts
- Billing anomaly flags and financial summaries

AI outputs are decision-support suggestions only. They must not independently diagnose, prescribe, determine treatment, prioritize emergencies, or approve financial transactions.

## Repository structure

```text
medinexus-ai/
├── README.md
├── .gitignore
├── docs/
│   ├── proposal.md
│   ├── SRS.md
│   ├── architecture.md
│   ├── ERD.md
│   ├── API_Documentation.md
│   ├── development-roadmap.md
│   └── testing-plan.md
├── frontend/
├── backend/
├── ai-service/
├── database/
└── tests/
```

The application folders are planned locations. Add their implementation files as development progresses.

## Getting started

This repository currently contains the project documentation and initial planning files. Application setup instructions will be added when the frontend, backend, database, and AI service are implemented.

1. Clone the repository.
2. Read `docs/proposal.md` for the project scope.
3. Review `docs/SRS.md` and `docs/architecture.md`.
4. Follow `docs/development-roadmap.md` to implement the project in phases.

## Project documentation

- [Project proposal](docs/proposal.md)
- [Software Requirements Specification](docs/SRS.md)
- [System architecture](docs/architecture.md)
- [Database / ERD planning](docs/ERD.md)
- [API documentation plan](docs/API_Documentation.md)
- [Development roadmap](docs/development-roadmap.md)
- [Testing plan](docs/testing-plan.md)

## Development principles

- Build and verify the core workflows before adding advanced modules.
- Enforce authorization on the server, not only in the user interface.
- Use database transactions and constraints for operations such as appointment booking and bed allocation.
- Never commit credentials, API keys, real patient records, or other secrets.
- Use synthetic or properly authorized data during development.
- Keep audit trails for sensitive and important actions.
- Validate AI features and require human review for consequential outputs.

## Status

**Current stage:** Planning and repository setup.

This README describes the intended project. It does not imply that the application modules have already been implemented or deployed.
