# Development Roadmap

**Project:** MediNexus AI  
**Planning baseline:** 14 weeks; adjust to actual availability and course deadlines.

## Phase 1 — Planning and Requirements (Week 1)

- [ ] Confirm project scope and success criteria
- [ ] Identify user roles and permissions
- [ ] Complete initial SRS
- [ ] Prepare use-case diagrams
- [ ] Review proposed technology stack
- [ ] Create GitHub repository and project board

## Phase 2 — Database and System Design (Week 2)

- [ ] Confirm core workflows
- [ ] Create conceptual ER diagram
- [ ] Create logical database model
- [ ] Define PostgreSQL tables and constraints
- [ ] Draft API contracts
- [ ] Prepare frontend wireframes
- [ ] Review architecture

## Phase 3 — Core Hospital Management (Weeks 3–5)

- [ ] Set up React frontend
- [ ] Set up Django REST Framework (DRF)
- [ ] Configure PostgreSQL and Django migrations
- [ ] Implement authentication and role-based access
- [ ] Implement patient registration and profiles
- [ ] Implement doctor and department management
- [ ] Implement doctor schedules
- [ ] Implement appointment booking and cancellation
- [ ] Implement queue management
- [ ] Implement consultations and prescriptions
- [ ] Implement laboratory requests and reports
- [ ] Implement admissions and bed management
- [ ] Implement transfers and discharge
- [ ] Implement basic billing
- [ ] Build administrator dashboard

## Phase 4 — Advanced Hospital Management (Weeks 6–7)

- [ ] Implement pharmacy catalogue and inventory
- [ ] Add batch and expiry tracking
- [ ] Implement dispensing records
- [ ] Implement detailed invoices and payments
- [ ] Implement refunds and outstanding balances
- [ ] Implement ambulance requests and assignments
- [ ] Implement vehicle and driver records
- [ ] Implement staff administration
- [ ] Add operational reports

## Phase 5 — AI Integration (Weeks 8–10)

- [ ] Create separate Python FastAPI AI service
- [ ] Define secured backend-to-AI-service communication
- [ ] Prepare approved content for the information assistant
- [ ] Implement and evaluate RAG retrieval
- [ ] Prototype appointment assistance
- [ ] Prototype clinical-record summarization
- [ ] Prototype laboratory report extraction
- [ ] Prototype bed-demand forecasting
- [ ] Prototype pharmacy-demand forecasting
- [ ] Prototype billing anomaly detection
- [ ] Document human-review requirements and limitations

## Phase 6 — Testing and Security (Weeks 11–12)

- [ ] Test authentication and role permissions
- [ ] Test appointment conflict prevention
- [ ] Test bed allocation conflict prevention
- [ ] Test clinical record access restrictions
- [ ] Test pharmacy stock calculations
- [ ] Test invoice and payment calculations
- [ ] Test API validation and error handling
- [ ] Test frontend/backend integration
- [ ] Evaluate AI features on held-out data
- [ ] Review privacy, logging, and secret handling
- [ ] Fix defects and run regression tests

## Phase 7 — Deployment and Documentation (Weeks 13–14)

- [ ] Prepare deployment configuration
- [ ] Configure production secrets securely
- [ ] Deploy backend and frontend
- [ ] Configure database backups
- [ ] Deploy AI service if included in the release
- [ ] Complete technical documentation
- [ ] Prepare user guide
- [ ] Prepare test report and limitations
- [ ] Prepare presentation and demonstration

## First Milestone

Complete Phase 1 and Phase 2 before implementing the main application workflows. Do not begin AI integration until the core data structures and relevant workflows are stable.
