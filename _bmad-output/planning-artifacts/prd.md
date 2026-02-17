---
stepsCompleted: ['step-01-init', 'step-02-discovery', 'step-03-success', 'step-04-journeys', 'step-05-domain', 'step-06-innovation', 'step-07-project-type', 'step-08-scoping', 'step-09-functional', 'step-10-nonfunctional', 'step-11-polish', 'step-12-complete']
inputDocuments: ['_bmad-output/planning-artifacts/research/clinical-trial-patients-top-problems-digital-solutions-2026-02-17.md']
workflowType: 'prd'
sourceResearch: 'clinical-trial-patients-top-problems-digital-solutions-2026-02-17.md'
---

# Product Requirements Document — Clinical Trial Participant Mobile App

**Author:** Alana  
**Date:** 2026-02-17  
**Source:** User research — Clinical trial patients: top 5 problems solvable by digital product (mobile app).

---

## Executive Summary

**Vision:** A mobile app that reduces burden and improves experience for patients participating in clinical trials at hospitals by addressing the five highest-impact problems: logistics and travel, lack of clarity and transparency, symptom reporting, missed appointments and adherence, and anxiety and lack of control.

**Target users:** Adults enrolled or considering enrollment in a clinical trial (site-based or hybrid), with primary use during the trial lifecycle (consent through follow-up). Secondary beneficiaries: site staff (fewer coordination calls, clearer participant state).

**Differentiator:** Single participant-facing app that combines scheduling, reminders, trial information, eConsent, symptom logging, and support access — aligned with the trend toward hybrid and decentralized trials and evidence that integrated digital tools improve retention and adherence.

**Out of scope for this PRD:** Sponsor/CRO back-office systems, site EMR integration, clinical outcome data warehousing, and regulatory submission workflows. The app is participant-centric; backend and site integrations are assumed as enablers.

---

## Success Criteria

| ID | Criterion | Measurement | Target |
|----|------------|-------------|--------|
| SC1 | Participant retention | % of enrolled participants still active at trial-defined retention checkpoint (e.g. 6 months) | ≥ baseline + 10% (vs. site historical or control arm) |
| SC2 | Visit adherence | % of scheduled site visits attended (no unexplained no-show) | ≥ 90% |
| SC3 | Participant-reported burden | Mean score on validated burden/experience scale (e.g. single-item or short PRO) at 3 months | Improvement vs. baseline (pre-app or paper-based cohort) |
| SC4 | Symptom reporting completeness | % of expected symptom/PRO entries submitted on time per protocol | ≥ 85% |
| SC5 | Participant understanding of trial | % passing post-consent comprehension check (e.g. 5-item quiz) | ≥ 80% |
| SC6 | Support accessibility | % of in-app support requests (chat/link) responded within 24 hours | 100% |

Success criteria trace to user research: SC1–SC2 (logistics, adherence); SC3 (burden/anxiety); SC4 (symptom reporting); SC5 (transparency/consent); SC6 (anxiety/support).

---

## Product Scope

**MVP (Phase 1):**  
- Participant onboarding and trial context (trial summary, site contact).  
- Visit scheduling (view schedule, request/cancel slots where site allows), visit and prep reminders.  
- Travel and expenses: view travel info, submit expense receipts, view reimbursement status.  
- Trial information hub: always-available trial summary, consent document access, “what’s next” and visit countdown.  
- In-app support entry point (link to 24/7 support or site contact).  
- eConsent (if applicable): interactive consent, comprehension check, digital signature, copy to participant.

**Growth (Phase 2):**  
- Symptom and PRO entry: protocol-defined questionnaires, at-home symptom logging, optional alerts to site for concerning responses.  
- Medication and task reminders with simple adherence logging.  
- Basic “my progress” (e.g. visits completed, tasks due this week).  
- Notifications and in-app messaging from site (read-only or two-way as per protocol).

**Vision (Phase 3):**  
- Deeper integration with site/CTMS (e.g. real-time schedule sync, ePRO sync).  
- Optional passive data (e.g. step count) where protocol and consent allow.  
- Localization and accessibility enhancements for underrepresented and diverse populations.  
- Optional wearables integration for protocol-defined measures.

---

## User Journeys

| ID | Journey | Summary | Primary problem addressed |
|----|---------|---------|----------------------------|
| UJ1 | Enroll and consent | Participant receives trial info, completes eConsent (if used), passes comprehension check, receives copy of consent. | Lack of clarity and transparency |
| UJ2 | Prepare for and attend visits | Participant views schedule, gets reminders, sees prep instructions, submits travel expenses and tracks reimbursement. | Logistics, travel, scheduling burden |
| UJ3 | Complete visits and tasks on time | Participant receives visit and at-home task reminders, logs medication intake (Growth), and sees a simple checklist. | Missed appointments and poor adherence |
| UJ4 | Report symptoms and PROs | Participant completes protocol-defined symptom/PRO entries at home, submits on time; severe responses trigger optional site alert (Growth). | Symptom reporting burden |
| UJ5 | Stay informed and get support | Participant checks “what’s next,” reads FAQ, accesses support (link or chat), and sees a single place for trial info and documents. | Anxiety and lack of control |

Journeys map to research: UJ1 → problem 2; UJ2 → problem 1; UJ3 → problem 4; UJ4 → problem 3; UJ5 → problem 5.

---

## Domain Requirements

**Healthcare / Clinical research context.** The app handles or displays PHI and supports human subject research. The following are required; specific regulations (FDA, ICH-GCP, HHS/OHRP) apply by jurisdiction and study type.

| ID | Requirement | Traceability |
|----|-------------|--------------|
| DR1 | PHI protection: All PHI in transit and at rest encrypted. Encryption standards and key management meet HIPAA Security Rule and organizational policy. | Healthcare / clinical trials |
| DR2 | Access control: Participant access only to own data. Authentication required for app access; session timeout after 15 minutes of inactivity. MFA or equivalent where organization policy requires. | HIPAA / access control |
| DR3 | Audit logging: Log access to and changes of consent, PRO/symptom data, and expense submissions with user ID, timestamp, and action. Retain logs per organizational and regulatory retention policy. | HIPAA / GCP / auditability |
| DR4 | eConsent compliance: eConsent flow and storage meet HHS/OHRP guidance and applicable FDA/ICH-GCP expectations (identity verification, copy to participant, re-consent when required). | HHS electronic informed consent; clinical trials |
| DR5 | Data minimization: Collect and display only data necessary for participant-facing functions and protocol compliance. No use of data for marketing or non-study purposes without separate consent. | Privacy / GCP |
| DR6 | Accessibility: Meet WCAG 2.1 Level AA for all participant-facing UI to support diverse and underserved populations. | Equity / accessibility |

---

## Innovation Analysis

**Competitive context:** Existing solutions include standalone eConsent tools, site scheduling systems, and unified trial platforms (e.g. Medable, Suvoda) with participant apps. Many trials still rely on phone, paper, and ad hoc tools.

**Differentiation:**  
- **Single app** for consent, schedule, reminders, travel/expenses, trial info, support, and (Growth) PRO/symptom and adherence — reducing “where do I look?” and fragmentation.  
- **Participant-first design** for burden reduction and clarity (e.g. “what’s next,” one-tap support), aligned with research on anxiety and control.  
- **Evidence-based feature set** derived from documented patient barriers (logistics, transparency, adherence, symptom reporting, anxiety).

**Risks:** Platform lock-in if tied to one sponsor/CRO stack; dependency on site adoption and process change. Mitigation: design for configurable branding and optional feature flags so the same app can serve multiple trials/sites.

---

## Project-Type Requirements

**Mobile app (native or cross-platform).**

| ID | Requirement | Traceability |
|----|-------------|--------------|
| PT1 | Support iOS and Android. Minimum versions: latest two major OS versions (e.g. iOS 15+, Android 12+). | Mobile reach |
| PT2 | Offline-capable views: Trial summary, schedule (cached), and consent document viewable without network. Data entry (e.g. PRO, expenses) syncs when connectivity restored. | Low connectivity / burden |
| PT3 | Push notifications for visit reminders, task reminders, and (if configured) messages from site. User can configure notification preferences (on/off, quiet hours). | Adherence / logistics |
| PT4 | Install and onboarding completable in under 5 minutes on a typical device (first launch to “ready to use” for MVP features). | Adoption / burden |

---

## Functional Requirements

**Convention:** FRs are capabilities. Each FR states who can do what and, where useful, a testable condition. Traceability to journey (UJ) and research problem (P1–P5) is noted.

### Scheduling, reminders, and logistics (P1, UJ2)

| ID | Requirement | Traceability |
|----|-------------|--------------|
| FR1 | Participants can view their trial visit schedule (date, time, location, visit type) in a dedicated schedule view. | UJ2, P1 |
| FR2 | Participants can request or cancel a visit slot when the site supports it; request/cancellation is sent to the site within 60 seconds. | UJ2, P1 |
| FR3 | Participants receive push and in-app reminders for each scheduled visit at least 24 hours and 2 hours before the visit time (configurable). | UJ2, P1 |
| FR4 | Participants can view visit-specific prep instructions (e.g. fasting, meds) for each upcoming visit. | UJ2, P1 |
| FR5 | Participants can submit expense receipts (photo or file) with amount and category; submission is confirmed within 30 seconds. | UJ2, P1 |
| FR6 | Participants can view reimbursement status (e.g. pending, approved, paid) for each submitted expense. | UJ2, P1 |
| FR7 | Participants can view travel information (e.g. link to booking, directions) when provided by the site. | UJ2, P1 |

### Clarity, transparency, and consent (P2, UJ1, UJ5)

| ID | Requirement | Traceability |
|----|-------------|--------------|
| FR8 | Participants can read a trial summary (purpose, main procedures, contacts) at any time from the app. | UJ1, UJ5, P2 |
| FR9 | Participants can access their signed consent document(s) and key trial information from a single “Documents” or “Trial info” area. | UJ5, P2 |
| FR10 | Participants can see a “What’s next” view: next visit date, next tasks due, and a simple countdown or timeline. | UJ5, P2 |
| FR11 | When eConsent is used: participants complete consent step-by-step with optional comprehension check; can sign electronically; receive a copy of the signed consent. Flow meets DR4. | UJ1, P2 |
| FR12 | Participants can reach in-app support (link or chat entry point) from at least one persistent control (e.g. header or menu). | UJ5, P5 |

### Adherence and tasks (P4, UJ3)

| ID | Requirement | Traceability |
|----|-------------|--------------|
| FR13 | Participants receive push and in-app reminders for at-home tasks (e.g. diary, lab) at protocol-defined or configured times. | UJ3, P4 |
| FR14 | (Growth) Participants can log medication intake (taken/not taken) for protocol-defined medications; log is timestamped and synced. | UJ3, P4 |
| FR15 | (Growth) Participants can view a “Tasks this week” checklist (visits, PRO windows, meds) and mark tasks complete where applicable. | UJ3, P4 |

### Symptom and PRO reporting (P3, UJ4)

| ID | Requirement | Traceability |
|----|-------------|--------------|
| FR16 | (Growth) Participants can complete protocol-defined symptom/PRO questionnaires in the app; responses are submitted by the due date/time defined by the protocol. | UJ4, P3 |
| FR17 | (Growth) When a response meets a configured severity threshold, the system notifies the site within 5 minutes (configurable); participant sees confirmation that their response was received. | UJ4, P3 |

### Support and control (P5, UJ5)

| ID | Requirement | Traceability |
|----|-------------|--------------|
| FR18 | Participants can view FAQ or help content (when provided by the site) from the app. | UJ5, P5 |
| FR19 | Participants can see site and 24/7 support contact details (phone, email, or link) in a dedicated contact/support section. | UJ5, P5 |

---

## Non-Functional Requirements

| ID | Requirement | Measurement |
|----|-------------|-------------|
| NFR1 | App launch to usable home/schedule view: ≤ 3 seconds on 4G and typical device (e.g. mid-range Android/iOS), 95th percentile. | Client-side timing / APM |
| NFR2 | Data entry (e.g. expense, PRO): submission confirmed within 5 seconds under normal load (sync or server acknowledgment). | End-to-end latency |
| NFR3 | Availability: participant-facing APIs and sync services 99.5% uptime during trial active hours (configurable window, e.g. 06:00–24:00 local). | Server/API monitoring |
| NFR4 | Concurrent users: system supports at least 1,000 concurrent active participants per trial without degradation of NFR1–NFR2. | Load test |
| NFR5 | Data at rest: PHI and consent documents encrypted per DR1; key management and algorithm meet organizational policy. | Security review / audit |
| NFR6 | Session: after 15 minutes of inactivity, re-authentication required (configurable up to 30 minutes). | Security / DR2 |

---

## Traceability Summary

- **Vision** → Success criteria SC1–SC6.  
- **Success criteria** → User journeys UJ1–UJ5 and research problems P1–P5.  
- **User journeys** → Functional requirements FR1–FR19.  
- **Domain** → DR1–DR6; **Project type** → PT1–PT4.  
- **NFRs** support security, performance, and availability for the above capabilities.

---

## Document History

| Date | Author | Change |
|------|--------|--------|
| 2026-02-17 | Alana | Initial PRD derived from user research: clinical trial patients — top 5 problems and digital solutions. |

---

*Input research: `_bmad-output/planning-artifacts/research/clinical-trial-patients-top-problems-digital-solutions-2026-02-17.md`*
