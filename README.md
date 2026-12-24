# Staffing MSP 101 — What It Is & Where It Fits

A plain-English cheat sheet on **Managed Service Providers (MSPs)** in recruiting and staffing — what an MSP does, what an **MSP Admin** actually handles day to day, and how it fits inside all the recruiting jargon.

---

## The 30-Second Gist

Big companies hire hundreds or thousands of **contractors** (temp workers, consultants, freelancers) through dozens of different staffing agencies. Managing all those agencies, rates, contracts, and timesheets directly is chaos.

A **Staffing MSP (Managed Service Provider)** sits in the middle as the neutral traffic controller:
- It runs the **VMS** (the software portal where jobs, candidates, rates, and timesheets live).
- It coordinates between the **client's hiring managers** and the **approved staffing agencies (suppliers)**.
- It enforces rules on **pay rates, markups, compliance, and contract renewals**.

> Think of the **MSP** as the air-traffic controller, the **VMS** as the radar screen, **staffing agencies** as the airlines, and **contractors** as the flights.

---

## Where It Fits in the Ecosystem

```mermaid
flowchart LR
    HM["Client / Hiring Manager<br/>(Needs a contractor)"] --> MSP["Staffing MSP<br/>& MSP Admin"]
    MSP <--> VMS["VMS Software<br/>(Workday VNDLY, Fieldglass, Beeline)"]
    VMS <--> SUP["Staffing Agencies / Suppliers<br/>(Find & submit candidates)"]
    SUP --> CW["Contingent Worker<br/>(Contractor doing the work)"]
    CW -. "Works with" .-> HM
```

**Important distinction:** A Staffing MSP is **not** an IT MSP (which fixes laptops and cloud servers), and it is usually **not** the agency directly sourcing candidates (that's the suppliers' job). A Staffing MSP manages the *program, process, compliance, and vendors*.

---

## What an MSP Admin Actually Does Day to Day

An **MSP Admin** (often titled *MSP Program Coordinator*, *VMS Admin*, or *Program Specialist*) is the hands-on operator keeping the portal moving:

- **Requisition Intake:** Reviews new job requests from hiring managers, checks rate cards, and releases them to approved staffing agencies.
- **Submission Screening / Shortlisting:** Routes supplier-submitted candidates to hiring managers and tracks interview scheduling.
- **Work Orders & Onboarding:** Generates contracts/work orders once selected and ensures background checks and onboarding tasks clear on time.
- **Extensions:** Tracks expiring assignments and processes contract extensions before start/end dates lapse.
- **Rate Changes:** Audits pay-rate and bill-rate update requests against approved rate cards and markup caps.
- **Timesheets & Offboarding:** Chases unapproved timesheets, updates budgets/POs, and closes assignments cleanly when workers roll off.
- **Reporting:** Pulls weekly/monthly headcount, spend, tenure, expiry, and supplier-performance reports out of the VMS.

---

## Recruiting & Staffing Jargon — Decoded

| Term | Plain-English Meaning |
| --- | --- |
| **Contingent Worker (CW)** | Anyone working for a company who isn't a full-time salaried employee (temp, contractor, freelancer, consultant). |
| **MSP** | Managed Service Provider — the team running the client's contingent workforce program. |
| **VMS** | Vendor Management System — the portal where everything is logged (e.g., **Workday VNDLY**, **SAP Fieldglass**, **Beeline**, **Magnit**). |
| **ATS** | Applicant Tracking System — used for **full-time** hiring (e.g., Workday Recruiting, Greenhouse, iCIMS). Different from a VMS! |
| **Supplier / Vendor** | An outside staffing agency that recruits and submits candidates for open contractor roles. |
| **Req (Requisition)** | An open job order approved for contractors. |
| **Work Order (WO)** | The official digital contract tying one contractor to a role, dates, budget/PO, and rate. |
| **Pay Rate vs. Bill Rate** | **Pay rate** is what the contractor earns per hour. **Bill rate** is what the client pays the agency (includes taxes, insurance, and agency profit). |
| **Markup** | The percentage added on top of pay rate to reach bill rate (e.g., `$50` pay + `40%` markup = `$70` bill rate). |
| **Rate Card** | The pre-approved min/max hourly rate range for a specific job title and location. |
| **W-2 / 1099 / C2C** | **W-2**: agency employs and taxes the worker. **1099**: independent contractor handling own taxes. **C2C (Corp-to-Corp)**: contracted through the worker's own business entity. |
| **SOW** | Statement of Work — project-based outsourcing (paid for *deliverables*, not just hourly time). |
| **EOR / Payrolling** | Employer of Record — handles payroll/taxes for a worker the client already found on their own. |
| **Tenure Cap / Cooldown** | Max time a contractor can stay (often 18–24 months) before taking a mandatory break to avoid co-employment risk. |
| **RPO** | Recruitment Process Outsourcing — same idea as MSP, except for **full-time (FTE)** employees instead of contractors. |
| **Neutral vs. Master Vendor** | **Neutral MSP** treats all agencies fairly and does not fill roles itself. **Master Vendor / Hybrid** fills some roles directly and sends the rest to other agencies. |

---

## Quick Mental Map: FTE vs. Contractor Hiring

| | Full-Time (FTE) | Contingent / Contractor |
| --- | --- | --- |
| **Outsourced Manager** | **RPO** | **MSP** |
| **Core Software** | **ATS** | **VMS** |
| **Who Finds Talent** | Internal Recruiters / Search Firms | Staffing Agencies (**Suppliers**) |
| **Worker Type** | Salaried Employee | Contractor (**W-2 / 1099 / C2C**) |
| **Ongoing Ops** | HR / Payroll | **MSP Admin** (Extensions, Rates, Timesheets, Offboarding) |

---

## License

[MIT](./LICENSE)
