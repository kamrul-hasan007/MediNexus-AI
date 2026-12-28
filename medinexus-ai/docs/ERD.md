# Database and ERD Planning

**Project:** MediNexus AI  
**Status:** Conceptual planning — not a finalized database schema

## 1. Design Principles

- Use primary keys and foreign keys to preserve referential integrity.
- Normalize operational data where practical.
- Store timestamps consistently and define the application's timezone policy.
- Use status fields with documented allowed values.
- Add indexes for common search and relationship paths.
- Use transactions for appointment booking, bed allocation, dispensing, and payment operations.
- Separate authentication identities from domain-specific patient and staff profiles where appropriate.
- Protect clinical and personal data with strict access controls.

## 2. Candidate Entities

| Entity | Purpose | Example relationships |
|---|---|---|
| User | Login identity and account status | Has roles; may link to a patient or staff profile |
| Role | Permission grouping | Many-to-many with User |
| Patient | Patient demographic/profile record | Has appointments, admissions, bills |
| Staff | Staff profile | May be linked to a User |
| Doctor | Doctor-specific profile | Belongs to department; has schedules |
| Department | Hospital department | Has doctors and staff |
| DoctorSchedule | Doctor availability | Belongs to a doctor |
| Appointment | Patient booking | References patient, doctor, schedule |
| Consultation | Visit documentation | References appointment and doctor |
| Prescription | Medication instructions recorded by an authorized clinician | Belongs to consultation |
| PrescriptionItem | Individual prescribed item | Belongs to prescription |
| LabTest | Test catalogue | Referenced by lab requests |
| LabRequest | Requested laboratory work | References patient and ordering clinician |
| LabResult | Recorded test result | Belongs to lab request |
| Ward | Inpatient care area | Contains beds |
| Bed | Bed or cabin resource | Belongs to a ward |
| Admission | Inpatient stay | References patient and assigned bed |
| BedTransfer | Movement between beds | References admission and source/destination beds |
| Invoice | Itemized financial record | References patient |
| InvoiceItem | Individual billable item | Belongs to invoice |
| Payment | Payment transaction | References invoice |
| Medicine | Medicine catalogue item | Has batches and stock movements |
| MedicineBatch | Batch, expiry, and quantity information | Belongs to medicine |
| StockMovement | Auditable stock change | References medicine/batch and actor |
| Dispensing | Dispensing event | References prescription and pharmacist |
| Ambulance | Vehicle record | Has assignments |
| AmbulanceRequest | Request for ambulance service | References patient/requesting user |
| AmbulanceAssignment | Vehicle and staff assignment | References request, vehicle, driver |
| AuditLog | Important system activity | References actor and target record |

## 3. Relationship Notes

- A patient can have many appointments.
- A doctor can have many schedules and appointments.
- An appointment may lead to a consultation.
- A consultation may have prescriptions and laboratory requests.
- A ward contains multiple beds.
- A patient may have multiple admissions over time.
- An admission may have multiple bed-transfer records.
- An invoice contains one or more invoice items and may have multiple payment records.
- A medicine may have multiple batches and stock movements.

## 4. Constraints to Design

- Prevent overlapping active appointments for the same doctor and slot.
- Prevent overlapping active bed assignments for the same bed.
- Ensure quantities cannot become negative through invalid stock operations.
- Ensure payment totals and outstanding balances are calculated consistently.
- Preserve historical records instead of silently overwriting important transactions.
- Apply soft deletion only where appropriate and document retention rules.

## 5. Next Steps

1. Confirm business workflows and required fields.
2. Draw the conceptual ER diagram.
3. Convert it into a logical relational model.
4. Review normalization and constraints.
5. Define SQL data types, indexes, and migrations.
6. Review access requirements for sensitive tables.
7. Create Django models and migrations, then test the PostgreSQL schema.
