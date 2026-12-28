# Testing Plan

**Project:** MediNexus AI  
**Version:** 0.1 — Initial plan

## 1. Objectives

Verify that the system behaves correctly, protects sensitive information, prevents conflicting transactions, and provides useful and appropriately bounded AI-assisted outputs.

## 2. Testing Levels

- Unit testing: validate individual functions and business rules.
- Integration testing: verify communication between frontend, backend, database, and AI service.
- API testing: validate endpoint behavior, permissions, inputs, and responses.
- End-to-end testing: verify complete user workflows.
- Security testing: review authentication, authorization, validation, and sensitive-data handling.
- AI evaluation: measure model quality on data separated from training and model selection.

## 3. Core Test Scenarios

| ID | Scenario | Expected result |
|---|---|---|
| TC-001 | Register a patient with valid details | Patient record is created with a unique identifier |
| TC-002 | Submit invalid registration details | Validation errors are shown; no invalid record is created |
| TC-003 | Patient attempts to access an unauthorized record | Access is denied |
| TC-004 | Book an available doctor slot | Appointment is created |
| TC-005 | Two requests attempt to book the same slot | Only one valid booking succeeds |
| TC-006 | Cancel an appointment | Status is updated and slot availability is recalculated |
| TC-007 | Allocate an available bed | Admission/bed assignment is recorded |
| TC-008 | Allocate an already occupied bed | Conflicting allocation is rejected |
| TC-009 | Record a laboratory result | Result is stored and visible only to permitted users |
| TC-010 | Dispense medicine with sufficient stock | Dispensing and stock movement are recorded |
| TC-011 | Attempt dispensing beyond available stock | Operation is rejected |
| TC-012 | Record a payment | Payment and invoice balance remain consistent |
| TC-013 | Submit an invalid payment adjustment | Operation is rejected or routed for authorized review |
| TC-014 | Request an AI-generated summary | Advisory summary is returned for clinician review |
| TC-015 | Ask the assistant a question outside its approved sources | It communicates uncertainty or escalates rather than inventing an answer |

## 4. AI Evaluation

| Feature | Suggested metrics / review |
|---|---|
| No-show prediction | Precision, recall, F1-score, ROC-AUC, calibration |
| Demand forecasting | MAE, RMSE, MAPE where mathematically appropriate |
| OCR / field extraction | Field-level precision, recall, F1-score |
| RAG assistant | Answer correctness, retrieval relevance, groundedness, human review |
| Anomaly detection | Precision, recall, false-positive rate, reviewer usefulness |
| Clinical summarization | Factual consistency, omission review, clinician assessment |

Use a held-out test set. Avoid data leakage, and document class imbalance, missing data, limitations, and baseline comparisons.

## 5. Security and Privacy Checks

- Confirm role and resource-level authorization on every protected endpoint.
- Confirm secrets are not committed to source control.
- Confirm logs do not unnecessarily contain patient-identifying information.
- Confirm file uploads are validated and access-controlled.
- Confirm sensitive actions are recorded in audit logs.
- Confirm error responses do not expose internal implementation details.
- Confirm backups and retention policies are documented.

## 6. Completion Criteria

A release candidate should have:
- No unresolved critical defects.
- Passing tests for critical booking, bed, stock, and billing workflows.
- Verified access-control behavior.
- Documented AI evaluation and known limitations for any AI feature included.
- Setup and usage documentation sufficient for another developer to run the system.
