# API Documentation Plan

**Project:** MediNexus AI  
**Status:** Initial endpoint plan; routes are proposed, not implemented.

## 1. API Conventions

- Base path: `/api/v1`
- Transport: HTTPS
- Format: JSON unless a documented file-upload endpoint is required.
- Authentication: authenticated requests for protected resources.
- Authorization: server-side role and resource-level checks.
- Validation: return structured validation errors.
- Pagination: use consistent page/size or cursor conventions.
- Dates: use ISO 8601 timestamps and document timezone handling.
- Never return secrets or unnecessary sensitive patient data.

## 2. Proposed Endpoint Groups

| Group | Example routes | Purpose |
|---|---|---|
| Authentication | `POST /auth/login`, `POST /auth/logout` | Session/authentication workflow |
| Patients | `GET /patients`, `POST /patients`, `GET /patients/{id}` | Patient records |
| Doctors | `GET /doctors`, `POST /doctors` | Doctor directory |
| Departments | `GET /departments` | Department directory |
| Schedules | `GET /doctors/{id}/schedules` | Doctor availability |
| Appointments | `POST /appointments`, `GET /appointments/{id}`, `PATCH /appointments/{id}` | Booking and status |
| Consultations | `POST /consultations`, `GET /consultations/{id}` | Consultation records |
| Prescriptions | `POST /prescriptions`, `GET /prescriptions/{id}` | Prescriptions |
| Laboratory | `POST /lab-requests`, `POST /lab-results` | Lab workflow |
| Admissions | `POST /admissions`, `PATCH /admissions/{id}` | Admission lifecycle |
| Beds | `GET /beds/availability`, `POST /bed-assignments` | Bed availability and allocation |
| Billing | `POST /invoices`, `POST /payments` | Billing workflow |
| Pharmacy | `GET /medicines`, `POST /stock-movements` | Inventory workflow |
| Ambulance | `POST /ambulance-requests`, `POST /ambulance-assignments` | Request and assignment |
| AI | `POST /ai/assistant/query`, `POST /ai/forecast/...` | Approved AI-assisted tasks |

## 3. Standard Response Expectations

Successful requests should return the relevant resource or operation result with an appropriate HTTP status.

Errors should use a consistent structure, for example:

```json
{
  "type": "validation_error",
  "title": "Request validation failed",
  "status": 400,
  "errors": {
    "fieldName": ["A clear validation message."]
  }
}
```

Do not expose stack traces, database details, tokens, or sensitive internal information in API errors.

## 4. Important Workflow Safeguards

- Appointment creation must re-check slot availability inside a transaction.
- Bed assignment must re-check bed availability inside a transaction.
- Payment and refund endpoints must be idempotent or otherwise protected against duplicate processing.
- Pharmacy stock changes must create auditable stock-movement records.
- AI endpoints must return advisory outputs and must not independently perform clinical or financial actions.

## 5. Documentation Required for Each Implemented Endpoint

For every endpoint, document:
- Method and route
- Purpose
- Authentication and required role
- Path, query, and body parameters
- Request and response examples
- Validation rules
- Possible HTTP status codes
- Business rules and audit behavior
- Related automated tests
