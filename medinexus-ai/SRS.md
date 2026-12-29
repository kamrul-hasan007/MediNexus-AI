# Software Requirements Specification

**Project:** MediNexus AI, AI-Powered Advanced Integrated Hospital Management System
**Version:** 0.2 (draft)

## 1. Introduction

### 1.1 Purpose
This document defines what MediNexus AI must do and how well it must do it. It guides design, development and testing.

### 1.2 Scope
Hospitals that rely on disconnected or manual records repeat data entry, confuse patients and give administrators little visibility. MediNexus AI is a web platform that brings these workflows together.

| Release | Content |
|---|---|
| R1 | Registration, sign-in, roles, doctor directory, schedules, appointments, basic consultation |
| Later | Laboratory, admissions and beds, billing, pharmacy, ambulance, staff administration, AI features |

**Out of scope:** autonomous diagnosis or prescription, automated triage or ambulance dispatch, video consultation, native mobile apps, live ambulance tracking, insurance claims, external hospital integration, automatic financial approval.

**Success criterion:** a registered patient can find a doctor and book an available slot in under 2 minutes.

## 2. Users and Roles

| Role | What they can do |
|---|---|
| Patient | Register, manage own profile, find doctors, book, cancel and reschedule appointments, view permitted reports and invoices |
| Doctor | View assigned appointments, record consultations and prescriptions, request lab tests, view relevant reports |
| Receptionist | Register patients, manage appointments, support check-in |
| Nurse | Support assigned patient and ward workflows |
| Laboratory technician | Manage test requests, enter and publish results |
| Pharmacist | Manage medicine stock and dispensing |
| Accountant | Prepare invoices, record payments, review financial reports |
| Ambulance staff | View assigned requests and update their status |
| Administrator | Manage users, roles, departments, doctors, schedules and settings |

## 3. Functional Requirements

| ID | The system shall | Release |
|---|---|---|
| **Accounts** | | |
| FR-1 | let authorized users sign in securely and sign out | R1 |
| FR-2 | enforce role-based permissions on the server | R1 |
| FR-3 | let administrators manage user accounts and roles | R1 |
| FR-4 | limit records to those permitted by role and assignment | R1 |
| **Patients** | | |
| FR-5 | let authorized staff register patients | R1 |
| FR-6 | let patients maintain permitted profile fields | R1 |
| FR-7 | assign a unique patient identifier | R1 |
| FR-8 | let authorized users search patient records | R1 |
| FR-38 | let patients register their own account | R1 |
| **Doctors and appointments** | | |
| FR-9 | let administrators manage doctors and departments | R1 |
| FR-10 | let authorized staff manage doctor schedules | R1 |
| FR-11 | let patients or authorized staff book an available slot | R1 |
| FR-12 | prevent two active bookings for the same doctor and slot | R1 |
| FR-13 | let permitted users cancel or reschedule appointments | R1 |
| FR-14 | maintain appointment status and queue information | R1 |
| **Consultation and laboratory** | | |
| FR-15 | let doctors create consultation records for assigned patients | R1 |
| FR-16 | let authorized doctors record prescriptions | R1 |
| FR-17 | let authorized staff create lab test requests | Later |
| FR-18 | let laboratory staff record and update results | Later |
| FR-19 | control access to clinical records and reports | R1 |
| **Admission and beds** | | |
| FR-20 | show ward, cabin and bed availability to authorized staff | Later |
| FR-21 | let authorized staff allocate an available bed | Later |
| FR-22 | prevent overlapping active allocations of a bed | Later |
| FR-23 | record transfers and discharges | Later |
| **Billing** | | |
| FR-24 | create itemized bills | Later |
| FR-25 | record payments and outstanding balances | Later |
| FR-26 | make adjustments and refunds permission-controlled and auditable | Later |
| **Advanced modules** | | |
| FR-27 | let pharmacists manage medicines, batches, expiry and stock | Later |
| FR-28 | record dispensing against prescriptions | Later |
| FR-29 | record ambulance requests and assignments | Later |
| FR-30 | let administrators manage staff information | Later |
| **AI assistance** | | |
| FR-31 | answer information questions from approved sources | Later |
| FR-32 | recommend slots and estimate no-show risk | Later |
| FR-33 | draft clinical summaries for clinician review | Later |
| FR-34 | extract lab report fields for authorized review | Later |
| FR-35 | forecast bed and pharmacy demand | Later |
| FR-36 | flag unusual billing records for human investigation | Later |
| FR-37 | label AI output and never let it take consequential action on its own | Later |

### Business rules
1. A slot is 20 minutes, generated from the doctor's schedule.
2. A patient can cancel up to 2 hours before the slot starts.
3. Only authorized clinical users can create or update clinical records.
4. Cancelled appointments are kept in history, not deleted.

## 4. Non-Functional Requirements

| ID | Area | Requirement |
|---|---|---|
| NFR-1 | Performance | Common pages load within 3 seconds with 20 concurrent users. |
| NFR-2 | Passwords | Stored only as salted hashes, using Django's password hashers. |
| NFR-3 | Transport | The deployed system uses HTTPS only. |
| NFR-4 | Access control | Every protected endpoint has a test showing that wrong roles are denied. |
| NFR-5 | Reliability | Of simultaneous requests for one slot, exactly one succeeds. |
| NFR-6 | Usability | Screens work from 360 px width upward. |
| NFR-7 | Auditability | Role changes and appointment changes record who and when. |
| NFR-8 | Backup | The database is backed up daily and a restore is tested before release. |
| NFR-9 | Maintainability | Frontend, backend and AI service are separate and communicate through documented APIs. |
| NFR-10 | Privacy | Logs contain no passwords, tokens or clinical notes. |

## 5. Constraints and Assumptions

**Stack:** React with Bootstrap; Django and Django REST Framework; PostgreSQL; Django authentication; FastAPI for the later AI service; Git and GitHub.

**Time:** the full roadmap is 14 weeks. R1 is the first target.

**Internet:** users need a connection and a modern browser. There is no offline mode.

**Assumptions**
- Development uses synthetic data only.
- One hospital and one timezone (Asia/Dhaka).
- Appointments need no online payment.
- Legal and privacy requirements are assessed before any real deployment.

## 6. Use Cases

### UC-1: Book an appointment
**Actor:** Patient
**Before:** signed in.
**After:** one active appointment exists and the slot is unavailable to others.

**Main flow**
1. The patient chooses a department.
2. The system lists active doctors.
3. The patient chooses a doctor and date.
4. The system shows free future slots.
5. The patient selects a slot and confirms.
6. The system checks the slot again inside a transaction.
7. The system saves the appointment and shows the confirmation.

**Alternative flows**
- **Slot already taken (step 6):** nothing is saved. The system says the slot has just been booked, refreshes the slot list and returns to step 4.
- **No free slots (step 4):** the patient picks another date or doctor.
- **Session expired (step 5):** the patient signs in again and reselects the slot.
- **Server error (step 7):** the transaction is rolled back and the patient is asked to retry.

### UC-2: Cancel an appointment
**Actor:** Patient
**Before:** signed in, with an upcoming active appointment.
**After:** the appointment is Cancelled and the slot is free.

**Main flow**
1. The patient opens My Appointments.
2. The patient selects an appointment and chooses Cancel.
3. The system asks for confirmation.
4. The patient confirms.
5. The system checks ownership, status and the 2-hour limit.
6. The system marks it Cancelled, frees the slot and records the change.

**Alternative flows**
- **Too late (step 5):** cancellation is refused and the patient is told to contact reception.
- **Already cancelled or completed (step 5):** the system shows the current status and changes nothing.
- **Not the patient's appointment (step 5):** access is denied.
- **Patient declines (step 4):** nothing changes.
