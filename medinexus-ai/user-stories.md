# User Stories

**Project:** MediNexus AI
**Scope:** First release slice (accounts, doctors, schedules, appointments, basic consultation)

**Priority:** Must = the release fails without it. Should = important, but the release can ship without it. Could = only if time remains.

## Patient

| ID | User story | Accepted when | Priority | SRS |
|---|---|---|---|---|
| US-01 | As a patient, I want to register an account, so that I can book appointments online. | Valid details create one account with a unique patient ID; a duplicate email is rejected with a clear message. | Must | FR-7, FR-38 |
| US-02 | As a patient, I want to sign in and out securely, so that only I can see my information. | Correct credentials open my dashboard; wrong ones show a generic error; after sign-out, protected pages are blocked. | Must | FR-1, FR-4 |
| US-03 | As a patient, I want to find doctors by department, so that I can choose the right one. | Selecting a department lists only its active doctors and their available slots. | Must | FR-9, FR-10 |
| US-04 | As a patient, I want to book an available slot, so that I can see a doctor without queuing to book. | The appointment appears in my list and the slot is no longer offered; if two people book it together, only one succeeds. | Must | FR-11, FR-12 |
| US-05 | As a patient, I want to cancel an appointment, so that the slot is free for someone else. | The appointment shows as Cancelled and the slot can be booked again. | Must | FR-13 |
| US-06 | As a patient, I want to reschedule an appointment, so that I can change the time without losing my booking. | The new slot is reserved and the old one released together; if the new slot is taken, the old booking stays. | Should | FR-13 |
| US-07 | As a patient, I want to update my profile, so that the hospital has correct contact details. | Valid changes are saved and still shown after signing in again; invalid ones are rejected. | Could | FR-6 |

## Doctor

| ID | User story | Accepted when | Priority | SRS |
|---|---|---|---|---|
| US-08 | As a doctor, I want to see my appointments for a chosen day, so that I can prepare for my patients. | Only my own appointments appear, sorted by time, with their status. | Must | FR-4, FR-14 |
| US-09 | As a doctor, I want to record consultation notes, so that the visit is documented. | Notes are saved against my assigned appointment; other doctors and patients cannot create or edit them. | Should | FR-15 |
| US-10 | As a doctor, I want to add a prescription to a consultation, so that the patient's medicines are recorded. | Each item has a medicine, dose and duration, and is linked to that consultation. | Could | FR-16 |

## Administrator

| ID | User story | Accepted when | Priority | SRS |
|---|---|---|---|---|
| US-11 | As an administrator, I want to manage user accounts and roles, so that each person has only the access they need. | A role change applies on the user's next request; a deactivated user cannot sign in; non-admins are denied. | Must | FR-2, FR-3 |
| US-12 | As an administrator, I want to manage departments and doctors, so that the directory stays correct. | Added or edited records appear in the directory; deactivated doctors cannot be booked, and their history is kept. | Must | FR-9 |
| US-13 | As an administrator, I want to set doctor schedules, so that patients see only real slots. | Saved schedules produce bookable slots; overlapping schedules for one doctor are rejected. | Must | FR-10 |
| US-14 | As an administrator, I want to see today's appointments on a dashboard, so that I can follow daily activity. | Counts by status match the appointment records for today. | Could | FR-14 |
