# System Architecture

**Project:** MediNexus AI  
**Version:** 0.1 — Proposed architecture

## 1. Architecture Overview

MediNexus AI is planned as a modular web application with a separate AI service.

```text
Patient / Hospital Staff / Administrator
                  |
                  v
          React Web Frontend
                  |
          HTTPS / REST API
                  |
                  v
       Django REST Framework (DRF)
          |             |
          v             v
   PostgreSQL       Python FastAPI
   operational      AI service
   data                 |
                        v
               ML models / RAG /
               OCR and forecasting
```

## 2. Component Responsibilities

### React frontend
- Display role-appropriate screens and navigation.
- Collect and validate user input.
- Communicate with backend API endpoints.
- Present loading, success, and error states.
- Never rely on frontend-only checks for authorization.

### Django REST Framework (DRF)
- Authenticate users and enforce authorization.
- Apply business rules and validate requests.
- Coordinate appointments, consultations, admissions, pharmacy, and billing workflows.
- Read and write operational data through controlled data-access components.
- Call AI endpoints for approved workflows.
- Validate AI responses before returning them to users.

### PostgreSQL
- Store users and role mappings, patient profiles, doctor schedules, appointments, clinical workflow records, inventory, admissions, and billing data.
- Enforce relational integrity and suitable uniqueness constraints.
- Support transactions for conflict-sensitive operations.
- Maintain audit information where required.

### Python FastAPI AI service
- Expose narrowly scoped AI endpoints.
- Perform inference, retrieval, OCR, and forecasting using Scikit-learn, XGBoost, and LightGBM where appropriate.
- Return structured outputs with model/version metadata where practical.
- Avoid direct writes to the operational database.
- Log safely without exposing unnecessary patient information.

## 3. Suggested Backend Modules

- Identity and Access
- Patient Management
- Doctor and Department Management
- Appointment Management
- Consultation and Prescription
- Laboratory
- Admission and Bed Management
- Billing
- Pharmacy
- Ambulance
- Staff Administration
- Reporting
- AI Integration

## 4. Suggested AI Service Modules

- Approved-content retrieval assistant
- Appointment assistance
- Clinical summarization
- Laboratory document extraction
- Bed-demand forecasting
- Pharmacy-demand forecasting
- Billing anomaly detection

Each AI feature should have a defined input schema, output schema, intended use, evaluation method, and human-review step.

## 5. Key Design Decisions

1. The backend is the authority for business rules and access control.
2. AI is separated from the core transaction system.
3. AI service access is authenticated and limited to required endpoints.
4. Critical database updates use transactions and concurrency safeguards.
5. Sensitive actions should be auditable.
6. Services should use versioned API contracts.

## 6. Deployment View

Development deployment may use separate local services for the frontend, backend, database, and AI service. Production deployment decisions—including hosting, network isolation, secrets, backups, monitoring, and recovery—must be made before real patient data is processed.

## 7. Architecture Decisions to Confirm

- Django ORM and database migration strategy
- API versioning and error-response conventions
- Token/session strategy and refresh behavior
- AI model hosting and LLM provider
- Vector store for RAG, if required
- File storage and access policy for uploaded reports
- Backup, retention, and audit-log policy
