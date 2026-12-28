# Software Requirements Specification (SRS)

**Project:** MediNexus AI  
**Version:** 0.1 — Initial draft

## 1. Purpose

This document defines the initial functional and non-functional requirements for MediNexus AI. It is a working specification and should be refined through stakeholder feedback.

## 2. System Scope

The system will provide a web-based interface for patient services and hospital operations. A separate AI service may support selected information and forecasting workflows. The initial implementation will prioritize the core hospital management modules.

## 3. User Classes

- Patient
- Doctor
- Receptionist
- Nurse
- Laboratory technician
- Pharmacist
- Accountant
- Ambulance staff
- Administrator

## 4. Functional Requirements

Requirement IDs are used for traceability during implementation and testing.

### Authentication and user management
- FR-001: The system shall allow authorized users to sign in securely.
- FR-002: The system shall enforce role-based permissions.
- FR-003: Administrators shall be able to manage user accounts and roles.
- FR-004: Users shall only access records permitted by their role and assignment.

### Patient management
- FR-005: Authorized staff shall be able to register patients.
- FR-006: Patients shall be able to maintain permitted profile information.
- FR-007: The system shall assign a unique patient identifier.
- FR-008: Authorized users shall be able to search for patient records.

### Doctor and appointment management
- FR-009: Administrators shall manage doctor and department records.
- FR-010: Authorized staff shall manage doctor schedules and availability.
- FR-011: Patients or authorized staff shall be able to book an available appointment.
- FR-012: The system shall prevent conflicting bookings for the same doctor and slot.
- FR-013: Permitted users shall be able to cancel or reschedule appointments.
- FR-014: The system shall maintain appointment status and queue information.

### Consultation and laboratory
- FR-015: Doctors shall be able to create consultation records for assigned patients.
- FR-016: Authorized doctors shall be able to record prescriptions.
- FR-017: Authorized staff shall create laboratory test requests.
- FR-018: Laboratory staff shall record and update test results.
- FR-019: Access to clinical records and reports shall be permission-controlled.

### Admission and bed management
- FR-020: Authorized staff shall view ward, cabin, and bed availability.
- FR-021: Authorized staff shall allocate an available bed to an admission.
- FR-022: The system shall prevent a bed from being allocated to overlapping active admissions.
- FR-023: Authorized staff shall record patient transfer and discharge events.

### Billing
- FR-024: Authorized staff shall create itemized bills.
- FR-025: The system shall record payments and outstanding balances.
- FR-026: Adjustments and refunds shall be permission-controlled and auditable.

### Advanced modules
- FR-027: Pharmacists shall manage medicine items, batches, expiry dates, and stock.
- FR-028: Authorized pharmacists shall record prescription dispensing.
- FR-029: Staff shall record ambulance requests and assignments.
- FR-030: Administrators shall manage staff and department information.

### AI-assisted features
- FR-031: The information assistant shall retrieve answers from approved content sources.
- FR-032: Appointment assistance may recommend available slots and estimate no-show risk.
- FR-033: The system may generate clinical-record summaries for clinician review.
- FR-034: The system may extract laboratory report fields for authorized review.
- FR-035: The system may generate bed-demand and pharmacy-demand forecasts.
- FR-036: The system may flag unusual billing records for human investigation.
- FR-037: AI outputs shall be clearly identified and shall not independently execute consequential actions.

## 5. Non-Functional Requirements

- NFR-001 Security: Authentication, authorization, validation, and secure secret handling shall be implemented.
- NFR-002 Privacy: The system shall limit access to sensitive records and avoid unnecessary data collection.
- NFR-003 Reliability: Critical operations such as booking and bed allocation shall use transactional safeguards.
- NFR-004 Performance: Common user workflows should respond within an agreed target under the expected test load.
- NFR-005 Usability: Interfaces should be consistent, understandable, and responsive.
- NFR-006 Maintainability: Frontend, backend, database, and AI service responsibilities should be modular.
- NFR-007 Auditability: Important changes and sensitive operations should be traceable.
- NFR-008 Availability: Deployment targets and backup procedures shall be documented before production use.
- NFR-009 Interoperability: Services shall communicate through documented API contracts.
- NFR-010 Responsible AI: AI outputs shall be evaluated, bounded by intended use, and reviewed by authorized humans.

## 6. Business Rules

1. A doctor cannot have two active appointments for the same time slot.
2. A bed cannot be assigned to more than one overlapping active admission.
3. Only authorized clinical users may create or update clinical records.
4. Only authorized pharmacy users may confirm dispensing or stock adjustments.
5. Billing adjustments and refunds must preserve a transaction history.
6. AI predictions and generated summaries are advisory and require appropriate human review.

## 7. Assumptions and Constraints

- The initial system is a web application.
- PostgreSQL is the primary relational database, accessed by the Django backend through Django ORM.
- Real patient data will not be used for development without appropriate authorization and safeguards.
- AI model quality depends on the quality, representativeness, and availability of suitable data.
- Legal, privacy, and regulatory requirements must be assessed before any real-world hospital deployment.

## 8. Acceptance Approach

Each requirement will be linked to one or more test cases. A feature will be considered complete only when its expected behavior, authorization rules, validation, and error handling have been tested and documented.
