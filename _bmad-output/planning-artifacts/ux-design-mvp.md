# UX Design Specification — Clinical Trial Participant App (MVP)

**Author:** Alana  
**Date:** 2026-02-17  
**PRD Source:** `prd.md`  
**UI System:** [Material Design 3 (M3)](https://m3.material.io/components)

---

## 1. Design principles

- **Participant-first:** One place for trial info, schedule, documents, and support. Reduce “where do I look?”
- **Burden reduction:** Clear “what’s next,” minimal steps for scheduling and expenses, always-visible support.
- **Trust and clarity:** Trial summary and consent always available; transparent reimbursement and visit status.
- **Accessibility:** WCAG 2.1 AA throughout; M3 components used with sufficient contrast and touch targets (min 44dp).

---

## 2. MVP scope (from PRD)

| PRD area | MVP features |
|----------|---------------|
| Onboarding & context | Trial summary, site contact |
| Scheduling | View schedule, request/cancel slots, visit + prep reminders |
| Travel & expenses | View travel info, submit receipts, view reimbursement status |
| Trial info hub | Trial summary, consent docs, “what’s next,” visit countdown |
| Support | In-app support entry (link/chat), persistent access |
| eConsent | Step-by-step consent, comprehension check, e-signature, copy to participant |

---

## 3. Information architecture

### 3.1 Primary navigation (M3 Navigation bar)

**Bottom navigation bar** ([M3 Navigation bar](https://m3.material.io/components/navigation-bar/overview)) with **4 destinations** (no more than 5 per M3 guidance):

| Destination | Icon (M3) | Label | Content |
|-------------|-----------|--------|---------|
| Home | `Home` | Home | What’s next, next visit countdown, quick actions (FR10, UJ5) |
| Schedule | `Event` / `CalendarToday` | Schedule | Visit list, request/cancel, prep instructions (FR1–FR4, UJ2) |
| Documents | `Description` / `FolderOpen` | Trial info | Trial summary, consent docs, “Trial info” hub (FR8, FR9, UJ1, UJ5) |
| More | `Menu` / `MoreVert` | More | Expenses, travel, support, FAQ, settings (FR5–FR7, FR12, FR18, FR19) |

**Rationale:** Home = control and “what’s next”; Schedule = logistics; Documents = clarity and consent; More = expenses, travel, support, and secondary items without crowding the bar.

### 3.2 Global chrome

- **Top app bar** ([M3 Top app bar](https://m3.material.io/components/app-bars/xr)) on every screen:
  - **Leading:** Optional back when in a sub-flow; otherwise trial/site short name or “Trial participant.”
  - **Title:** Screen title (e.g. “Schedule,” “Trial info”).
  - **Trailing:** **Support** action (icon + “Support” or icon only) — **persistent** (FR12). Opens support entry (link or chat).
- **Support** must be reachable from every screen in one tap.

---

## 4. Screen-by-screen specification (M3 components)

### 4.1 Pre-auth / onboarding

| Screen | Purpose | M3 components | PRD ref |
|--------|---------|----------------|---------|
| **Splash / loading** | Brand, then auto-navigate to login or onboarding | Full-screen with optional **Progress indicator** (linear, indeterminate) | PT4 |
| **Login** | Email + password (or SSO if configured); optional “Forgot password” | **Top app bar**, **Filled text fields** (email, password), **Filled button** (primary: “Sign in”), **Text button** (“Forgot password?”) | DR2 |
| **Onboarding – Trial context** | Short “You’re in Trial [Name]” and site contact | **Top app bar**, **Cards** (elevated or filled) for trial name + site contact, **Filled button** (“Continue”) | MVP onboarding |
| **Onboarding – Notifications** | Request push permission for reminders | **Top app bar**, short copy, **Filled button** (“Enable reminders”), **Text button** (“Maybe later”) | PT3, FR3 |

**Flow:** Splash → Login → Onboarding (trial context → notifications) → Home. Completable in &lt; 5 minutes (PT4).

---

### 4.2 Home (What’s next)

| Element | Description | M3 components | PRD ref |
|---------|-------------|----------------|---------|
| **Top app bar** | Title “Home”; trailing **Support** icon | Top app bar, Icon button | FR12 |
| **Next visit card** | Single prominent card: next visit date, time, location, visit type; “X days left” or countdown | **Elevated card** or **Filled card**; **Headline small** + **Body large**; optional **Chip** (“Next visit”) | FR10, UJ2 |
| **Prep for next visit** | One-line prep (e.g. “Fasting required”) + “View prep” link | **Outlined card** or list row; **Text button** (“View prep”) → Schedule visit detail | FR4 |
| **Quick actions** | “View full schedule” / “Trial info” / “Documents” | **Filled tonal buttons** or **Outlined buttons** in a horizontal row or short list | FR10 |
| **Trial summary teaser** | One sentence + “Read trial summary” | **Text button** or small card | FR8 |

**Empty state:** If no upcoming visit: “No visits scheduled. Check back or contact site.” + Support action.

---

### 4.3 Schedule

| Screen / Section | Description | M3 components | PRD ref |
|------------------|-------------|----------------|---------|
| **Schedule list** | List of upcoming (and optionally past) visits; date, time, location, visit type | **Top app bar** (“Schedule”), **Support**; **List** (M3 list with **List items**); **Divider** between groups by date | FR1 |
| **Visit list item** | Date, time, location, visit type; tap → visit detail | **List item** (one-line or two-line); **Leading**: icon or date chip; **Trailing**: **Icon button** (chevron) | FR1 |
| **Visit detail** | Full details for one visit: date, time, location, type, prep instructions, travel link (if any), request/cancel if supported | **Top app bar** (back + “Visit” or visit type); **Filled card** for main info; **Body** for prep (FR4); **Filled button** / **Outlined button** for “Request slot” / “Cancel slot” when allowed (FR2); **Link** or **Text button** for travel (FR7) | FR2, FR4, FR7 |
| **Request / Cancel slot** | Confirm request or cancel; success feedback | **Dialog** (M3); **Filled button** (“Confirm”), **Text button** (“Cancel”) | FR2 |
| **Reminders** | Reminders are configured in settings; no separate “Reminders” screen required for MVP; in-app reminder copy can appear on visit detail (e.g. “We’ll remind you 24h and 2h before”) | **Body** text; settings for push (see More) | FR3 |

---

### 4.4 Documents / Trial info

| Screen / Section | Description | M3 components | PRD ref |
|------------------|-------------|----------------|---------|
| **Trial info hub** | Single scrollable view: trial summary, documents, “what’s next” link | **Top app bar** (“Trial info”); **Support**; **Filled card** or **Outlined card** per section | FR8, FR9, UJ5 |
| **Trial summary** | Purpose, main procedures, contacts (always available) | **Card** with **Title medium**, **Body**; “Trial summary” as first section | FR8 |
| **Documents list** | Signed consent, other key docs; tap to view | **List** with **List items**; **Leading** icon (e.g. description); **Trailing** chevron; open in-app viewer or external viewer per policy | FR9 |
| **Consent viewer** | Read-only consent PDF/document | **Top app bar** (back + “Consent”); **Full-screen** document viewer (WebView or native); optional **FAB** “Download / Save copy” (copy to participant per DR4) | FR9, DR4 |

---

### 4.5 eConsent flow (when used)

| Step | Description | M3 components | PRD ref |
|------|-------------|----------------|---------|
| **Consent intro** | Short explanation of eConsent and steps | **Top app bar**, **Body** copy, **Filled button** (“Start”) | UJ1 |
| **Step-by-step consent** | One section per screen; “Next” / “Back” | **Top app bar** (step X of Y); **Body**; **Filled button** (“Next”), **Text button** (“Back”) | FR11, DR4 |
| **Comprehension check** | 5-item quiz (or protocol-defined); pass/fail | **Radio button** or **Checkbox** group per question; **Filled button** (“Submit”); fail → retry or contact site | FR11, SC5 |
| **Signature** | Full name + e-signature; consent to terms | **Filled text field** (name); signature capture (native or canvas); **Filled button** (“Sign and submit”) | FR11 |
| **Confirmation + copy** | “You’ll receive a copy”; optional “Email my copy” | **Dialog** or **Snackbar**; **Filled button** (“Done”) → Home or Documents | FR11, DR4 |

---

### 4.6 More (expenses, travel, support, settings)

| Section / Screen | Description | M3 components | PRD ref |
|------------------|-------------|----------------|---------|
| **More menu** | List: Expenses, Travel, Support & FAQ, Settings | **Top app bar** (“More”); **List** with **List items**; **Leading** icons; **Trailing** chevrons | — |
| **Expenses – List** | My expense submissions; status (pending, approved, paid) | **List**; each row: amount, category, date, **Chip** (status) | FR5, FR6 |
| **Expenses – Submit** | Add receipt (photo or file), amount, category | **Filled text fields** (amount, category dropdown or **Dropdown menu**); **Icon button** or **Filled button** (“Add receipt”) → image/file picker; **Filled button** (“Submit”); **Snackbar** on success (“Submitted”) | FR5 |
| **Expense detail** | Single expense: receipt thumbnail, amount, category, status, submitted date | **Top app bar** (back); **Card**; **Body**; status **Chip** | FR6 |
| **Travel** | Travel info when provided by site (e.g. link to booking, directions) | **Top app bar** (“Travel”); **Card** or **List** with **Text button** / **Link** to external link or in-app map | FR7 |
| **Support & contact** | Site and 24/7 support (phone, email, link); FAQ link if provided | **Top app bar** (“Support”); **List** or **Cards** for each contact type; **Filled button** or **Text button** (call, email, open chat); **Expandable** or separate screen for FAQ (FR18) | FR12, FR18, FR19 |
| **Settings** | Notification on/off, quiet hours (if MVP), session timeout info, logout | **Top app bar** (“Settings”); **List** with **Switch** (notifications), **Clickable** rows (quiet hours, about); **Text button** (“Sign out”) | PT3, DR2, NFR6 |

---

## 5. Component summary (Material Design 3)

Use M3 components as below. All from [M3 Components](https://m3.material.io/components):

| Use case | M3 component |
|----------|----------------|
| Main nav | **Navigation bar** (bottom), 4 destinations |
| Page chrome | **Top app bar** (center title, trailing Support) |
| Primary actions | **Filled button** |
| Secondary actions | **Outlined button**, **Text button** |
| Content blocks | **Filled card**, **Elevated card**, **Outlined card** |
| Forms | **Filled text field**; **Dropdown menu** / **Exposed dropdown** for category |
| Lists | **List**, **List items** (one-line, two-line, with leading/trailing) |
| Status | **Chip** (e.g. visit type, reimbursement status) |
| Dialogs | **Dialog** (request/cancel, confirmations) |
| Feedback | **Snackbar** (submit confirmations); **Progress indicator** (loading) |
| On/off | **Switch** (notifications, quiet hours) |
| eConsent | **Radio button** / **Checkbox** (comprehension); custom signature capture |

---

## 6. Key user flows (MVP)

1. **Enroll and consent (UJ1):** Login → Onboarding (trial context, notifications) → eConsent flow (steps → comprehension → sign → copy) → Home.
2. **Prepare and attend visit (UJ2):** Home (next visit) → Schedule → Visit detail (prep, travel link) → optional Request/Cancel; submit expense from More → Expenses.
3. **Stay informed and get support (UJ5):** Home (“what’s next”) ↔ Trial info (summary, documents) ↔ Support from Top app bar or More.

---

## 7. Offline and performance (PRD)

- **Offline:** Trial summary, schedule (cached), and consent document viewable without network (PT2). Show **Snackbar** or inline message when offline; queue expense submission and sync when back online.
- **Performance:** App launch to Home/Schedule ≤ 3s on 4G (NFR1). Use lazy loading for lists and cached content for above-the-fold Home and Schedule.

---

## 8. Accessibility and compliance

- **WCAG 2.1 AA:** Sufficient contrast (M3 theme), focus order, labels for all interactive elements, touch targets ≥ 44dp (DR6).
- **Session:** After 15 min inactivity, re-auth required; show **Dialog** or redirect to Login (NFR6, DR2).

---

## 9. Traceability (MVP)

| PRD FR / NFR | Covered in UX |
|--------------|----------------|
| FR1–FR4 (schedule, request/cancel, reminders, prep) | Schedule + Visit detail; reminders in settings and visit copy |
| FR5–FR7 (expenses, reimbursement, travel) | More → Expenses (submit, list, detail); More → Travel |
| FR8–FR10 (trial summary, documents, what’s next) | Trial info hub; Home (next visit, countdown, quick actions) |
| FR11 (eConsent) | eConsent flow (steps, comprehension, sign, copy) |
| FR12, FR18, FR19 (support, FAQ, contact) | Top app bar Support; More → Support & contact |
| DR2, DR4, DR6, NFR6 | Login, session timeout, eConsent copy, WCAG and M3 usage |

---

*UI system: [Material Design 3 — Components](https://m3.material.io/components).*
