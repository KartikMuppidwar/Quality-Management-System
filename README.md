# Quality Management System — QA Testing Assignment

> **AIVOA | Junior Test Engineer Assignment**
> Manual QA testing of a Life Sciences Quality Management System (QMS) built for Active Pharmaceutical Ingredient (API) manufacturers.

---

## Repository Overview

This repository contains the complete QA testing documentation for the **AIVOA QMS Deviation / Non-Conformance module** — a digital system used by pharmaceutical manufacturers to record, investigate, and resolve quality events in compliance with GMP regulations (FDA 21 CFR 211, ICH Q10).

The assignment covers:
- Understanding of 7 core QMS modules from an API manufacturer's perspective
- Manual testing of the `/deviation` (New Deviation / Non-Conformance) form
- Real-world scenario simulation for API manufacturing and raw material handling
- Bug identification, field validation, UI testing, and logical gap analysis

---

## Repository Structure

```
quality-management-system/
│
├── README.md                          ← You are here
│
├── section-1-qms-understanding/
│   ├── QMS_Module_Explanations.md     ← All 7 modules explained
│   ├── Role_Based_Workflows.md        ← QA Executive vs Production Manager
│   └── AIVOA_QMS_Presentation.pptx   ← Video presentation slides (11 slides)
│
├── section-2-manual-testing/
│   ├── test-cases/
│   │   ├── AIVOA_RealWorld_TestCases_V3.xlsx   ← Main test case file (34 TCs)
│   │   ├── AIVOA_Deviation_TestCases_V2.xlsx   ← Extended test cases (28 TCs)
│   │   └── AIVOA_QA_TestCases.xlsx             ← Initial test cases
│   │
│   ├── screenshots/
│   │   ├── deviation-form-section-1.1.png      ← EVENT BASICS fields
│   │   ├── deviation-form-section-1.2.png      ← SCOPE & DETAILS fields
│   │   ├── deviation-form-section-1.3.png      ← EVENT CONTEXT DETAILS
│   │   └── deviation-type-dropdown.png         ← All 5 deviation types
│   │
│   ├── scenarios/
│   │   ├── scenario-A-equipment-malfunction.md
│   │   ├── scenario-B-temperature-deviation.md
│   │   ├── scenario-C-raw-material-contamination.md
│   │   └── scenario-D-batch-failure.md
│   │
│   └── bugs/
│       └── Bug_Report.md                       ← 10 bugs identified
│
└── docs/
    ├── Form_Field_Map.md              ← All fields across Sections 1.1, 1.2, 1.3
    └── Improvement_Suggestions.md    ← UX and compliance suggestions
```

---

## Section 1 — QMS Module Understanding

### Modules Covered

| # | Module | Business Purpose | Real-World Example |
|---|--------|-----------------|-------------------|
| 01 | In-Process Quality | Monitor CQAs during active manufacturing | Metformin moisture check during granulation |
| 02 | Deviation Management | Record & investigate unplanned events | HPLC pump failure during synthesis |
| 03 | CAPA | Permanently fix root causes | Thermocouple recalibration schedule |
| 04 | In-Product Quality | Final batch release decision | Metformin assay 99.2% — batch released |
| 05 | Product Complaints | Handle post-market quality complaints | Unusual odour in Metformin tablets |
| 06 | Recall Management | Market withdrawal of unsafe product | NDMA impurity above daily limit |
| 07 | Adverse Event Reporting | Report patient safety events to regulator | Lactic acidosis — CDSCO 15-day report |

### Role-Based Responsibilities

**QA Executive / Quality Officer**
- Reviews and approves results, records, and investigations
- Makes batch disposition decisions (release / reject)
- Signs Certificate of Analysis (CoA)
- Files regulatory reports (CDSCO / FDA)
- Approves CAPA closure

**Production Manager**
- Executes sampling, IPC testing, and process steps per SOP
- Reports deviations immediately — never delays
- Quarantines affected batches and equipment
- Implements corrective actions
- Provides batch records and traceability data

---

## Section 2 — Manual Testing

### Application Under Test

| Detail | Value |
|--------|-------|
| URL | `http://216.48.184.249:5289/login` |
| Module tested | `/deviation` → New Deviation / Non-Conformance |
| Stage tested | EVENT & SCOPE (Stage 1 of 5) |
| Test account | `testing@aivoa.net` |
| Test date | 26–27 March 2026 |
| Record observed | DEV-0071 — Equipment malfunction |

### Form Fields Tested

**Section 1.1 — EVENT BASICS**
| Field | Type | Mandatory |
|-------|------|-----------|
| Short Description | Text input | YES * |
| Date of Discovery | Date picker (DD-MM-YYYY) | YES * |
| Detected By | User search tag | YES * |
| Deviation Type | Dropdown (5 options) | YES * |
| Source of Event | Dropdown | YES * |
| Department Owner | Search/lookup | YES * |
| Preliminary Criticality | Dropdown | YES * |

**Section 1.2 — INITIAL SCOPE & DETAILS**
| Field | Type | Mandatory |
|-------|------|-----------|
| Impacted Items (Unified Scope) | Table: Impact Type / Item ID / Description | YES * |
| Detailed Description of Event | Rich-text editor | YES * |
| Immediate Actions / Containment | Rich-text editor | YES * |
| Material Disposition Strategy | Dropdown | YES * |
| Attachments | Drag & drop (max 10 files) | Optional |

**Section 1.3 — EVENT CONTEXT DETAILS**
| Field | Type | Mandatory |
|-------|------|-----------|
| Equipment / Instrument ID | Text input | YES * |
| Specific Issue Description / Reason | Text input | YES * |

### Deviation Type Options (confirmed)
- Process Deviation
- Quality System Deviation
- Equipment / Facility Deviation ✓ *(selected in DEV-0071)*
- External Deviation
- Compliance Deviation

### Workflow Stages
```
1. EVENT & SCOPE  →  2. TRIAGE  →  3. INVESTIGATION  →  4. ACTIONS  →  5. CLOSURE
```

---

## Real-World Scenarios Tested

### Scenario A — Equipment Malfunction
**Scenario:** HPLC pump (Agilent 1260 Infinity II) not dispensing HCl in correct quantity during Metformin synthesis.

```
Short Description : Agilent HPLC 1260 not dispensing HCl in M2
Deviation Type    : Equipment / Facility Deviation
Department        : Engineering & Maintenance
Criticality       : Critical - Stop Operations
Equipment ID      : HPLC-AGILENT-1260-M2
Specific Issue    : MCB failure for HCL dispense unit storage
Batch Affected    : API-2026-B012 (Metformin HCl 500mg)
Immediate Action  : Production halted. Batch quarantined. Maintenance notified.
```

### Scenario B — Temperature Deviation in Reactor
**Scenario:** Reactor R-04 temperature exceeded SOP limit of 85°C during granulation step.

```
Short Description : Reactor R-04 Temp Exceeded 85°C Limit During Granulation
Deviation Type    : Process Deviation
Source of Event   : In-Process Monitoring
Criticality       : Critical - Stop Operations
Equipment ID      : REACTOR-R04-BLOCK-A
SOP Limit         : ≤85°C
Actual Temp       : 92°C (excursion: +7°C for 8 minutes)
Root Cause        : Thermocouple sensor drift — calibration overdue since 15-02-2026
Batch Affected    : API-2026-B022 (Metformin HCl 500mg)
```

### Scenario C — Raw Material Contamination
**Scenario A:** Incoming Maize Starch moisture OOS (17.2% vs ≤14% spec).
**Scenario B:** Black particulate contamination in Lactose Monohydrate lot.

```
Scenario A:
  Material         : Maize Starch USP/NF
  Lot              : STR-2026-L008 (ChemSupplies Pvt Ltd)
  Test Method      : Karl Fischer Titration
  Spec             : ≤14.0% moisture
  Result           : 17.2% — FAIL
  Disposition      : Quarantine → Supplier notification

Scenario B:
  Material         : Lactose Monohydrate Ph.Eur
  Lot              : LAC-2026-L014 (PharmaChem Ltd)
  Finding          : Black particles (~2mm) in 3/10 sampled bags
  Criticality      : Critical - Stop Operations
```

### Scenario D — Batch Failure
**Scenario A:** Metformin HCl batch yield 91.2% vs minimum 95% spec.
**Scenario B:** Ciprofloxacin HCl assay OOS — purity 96.1% vs ≥99.0% spec.

```
Scenario A:
  Batch            : API-2026-B025 (Metformin HCl 500mg API)
  Theoretical      : 250 kg
  Actual           : 228 kg (91.2%)
  Min Spec         : 95.0%
  Root Cause       : Crystallization step — supersaturation temperature too high

Scenario B:
  Batch            : CIP-2026-B007 (Ciprofloxacin HCl API)
  Test             : HPLC Assay
  Spec             : ≥99.0% purity
  Result           : 96.1% — FAIL (retest: 96.3%)
  Related Substance B: 2.1% (limit ≤0.5%)
```

---

## Bugs Identified

| Bug ID | Severity | Field / Area | Description |
|--------|----------|-------------|-------------|
| BUG-001 | High | Date of Discovery | Future dates likely accepted — logical error for discovery date |
| BUG-002 | High | Short Description | Whitespace-only input may pass required field validation |
| BUG-003 | Critical | All text fields | XSS / SQL injection not tested — potential stored XSS vulnerability |
| BUG-004 | Critical | Header — NO DEADLINE | DEV-0071 shows Critical criticality + NO DEADLINE — GMP SLA compliance gap |
| BUG-005 | Critical | Detected By (X button) | X button clears mandatory field — empty state not re-validated on submit |
| BUG-006 | High | Impacted Items | No dedicated Batch Number field — must be typed in Impact Description |
| BUG-007 | Medium | Source of Event | Dropdown options not confirmed — may miss pharma-specific options |
| BUG-008 | Medium | Department Owner | No smart routing — Equipment deviation doesn't suggest Engineering dept |
| BUG-009 | Critical | Stage locking | Unclear if Stage 1 locks after TRIAGE — 21 CFR Part 11 compliance risk |
| BUG-010 | High | Equipment ID (Sec 1.3) | Free-text field accepts '123' — no validation against equipment master |

---

## Key Improvement Suggestions

1. **Auto-assign SLA deadlines** — Critical = 24h, Major = 72h, Minor = 30 days (currently NO DEADLINE shown for Critical deviation)
2. **Equipment master lookup** — Equipment/Instrument ID field should autocomplete from equipment master, not accept arbitrary free text
3. **Smart department routing** — Auto-suggest Department Owner based on Deviation Type selection
4. **Batch Number dedicated field** — Add structured Batch Number field to Impacted Items table
5. **Stage locking with audit trail** — Lock Stage 1 fields after TRIAGE begins; require QA approval to re-open
6. **Structured Immediate Actions template** — Guide users: Was batch quarantined? Was equipment stopped? Who was notified?
7. **File upload restrictions** — State accepted file types; validate MIME type server-side; reject .exe, .bat, .js files
8. **Character counter on text fields** — Show 0/255 real-time counter on Short Description
9. **Mandatory field scroll-to-error** — On failed submit, scroll to first invalid field and focus it
10. **Color-coded criticality** — Critical = Red badge, Major = Orange, Minor = Yellow, Observation = Blue

---

## Test Coverage Summary

| Category | Test Cases | Key Fields Covered |
|----------|-----------|-------------------|
| Functional (positive) | 6 | All 14 mandatory fields, full form submit |
| Functional (negative) | 8 | Each mandatory field empty, file type security |
| Field validation | 7 | XSS, SQL injection, whitespace, max length, special chars |
| UI validation | 5 | Stage bar, DEV ID, rich text, attachments UI, responsiveness |
| Logical gaps | 5 | NO DEADLINE, stage locking, duplicate detection, field overlap |
| Real-world scenarios | 8 | Equipment malfunction, temp deviation, RM contamination, batch failure |
| **Total** | **39** | **All 17 fields across Sections 1.1, 1.2, 1.3** |

---

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| AIVOA QMS (live app) | Application under test |
| Manual testing | Primary testing method |
| Microsoft Excel / Google Sheets | Test case documentation |
| Microsoft PowerPoint | Section 1 video presentation |
| Chrome DevTools | UI inspection, network requests |
| AI tools (Claude, ChatGPT) | Scenario generation, domain research |

---

## Regulatory Context

This testing was performed with awareness of the following pharmaceutical quality regulations:

- **FDA 21 CFR Part 211** — Current Good Manufacturing Practice for Finished Pharmaceuticals
- **FDA 21 CFR Part 11** — Electronic Records and Signatures (audit trail, stage locking)
- **ICH Q10** — Pharmaceutical Quality System (CAPA, deviation management)
- **ICH Q3C** — Impurities: Residual Solvents (referenced in complaint scenario)
- **Schedule Y (India)** — Adverse event reporting requirements (CDSCO)
- **ALCOA+ principles** — Attributable, Legible, Contemporaneous, Original, Accurate (data integrity)

---

## Author

**QA Assignment Candidate**
Role applied: Junior Test Engineer
Company: AIVOA
Assignment deadline: 24 hours
Submission: [Google Form](https://forms.gle/5icsZmab6RJSXDZS6)

---

*This repository was created as part of the AIVOA Round 1 QA Assignment. All test scenarios are simulated using realistic pharmaceutical manufacturing data for educational and testing purposes.*
