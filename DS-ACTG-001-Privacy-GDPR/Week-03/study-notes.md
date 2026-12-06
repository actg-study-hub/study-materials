# Privacy Governance Model — Original Study Notes

These notes summarize **concepts in independently written language**, not copied teaching materials or full ISO provisions. Refer to [public sources](references.md) and the edition of each standard applicable to your work.

## 1. Why privacy belongs in governance

A technically secure system can still process too much data, retain it too long or use it for an inappropriate purpose. Executive decisions about purposes, accountability, investment, third parties and oversight are therefore crucial.

**Governance** defines direction, oversight and accountability. **Management** executes day-to-day activities within that direction. **Compliance** provides structured ways to identify, meet and demonstrate adherence to applicable obligations. **Privacy management** puts these objectives into organizational and technical practice.

Example: leadership determines a privacy objective; management allocates staff and budgets; legal/compliance maps obligations; the product team implements retention rules; internal audit tests performance.

## 2. Four complementary ISO instruments

| Instrument | Primary contribution | Common output |
| --- | --- | --- |
| **ISO 37000:2021** | Principles and guidance for governance of organizations | Decision rights, purpose, leadership oversight and accountability |
| **ISO 37301:2021** | Requirements for a compliance management system | Obligations register, compliance risks, policies, controls and monitoring |
| **ISO/IEC 29134:2023** | Guidelines for Privacy Impact Assessment (PIA) | Privacy impact analysis, risk evaluation and treatment plan |
| **ISO/IEC 27701:2025** | Requirements and guidance for a Privacy Information Management System (PIMS) | Privacy policy, roles, risk treatment, operational controls and improvement |

These instruments cover complementary **strategic, compliance, risk and operational dimensions**. They are not interchangeable. ISO 37000 is guidance for organizations generally, **not only government agencies**.

**Version note:** The 2019 edition of ISO/IEC 27701 was designed as an extension to ISO/IEC 27001/27002. The **2025 edition has a standalone management-system structure** (clauses 4–10). An organization may still integrate PIMS with its ISMS, but the older edition's structural references should not automatically be applied to 2025.

## 3. Governance and accountability

Good privacy governance requires:
- Visible leadership ownership and privacy objectives.
- Clear responsibilities across all functions rather than delegating everything to IT.
- Transparent decisions, ethics and alignment with organizational strategy.
- Oversight of processors, vendors and subcontractors.
- Evidence of implementation and continuous review.

Accountability must reach department leaders and project owners, not only a DPO or board member. A DPO helps advise and monitor; responsibility for compliant processing remains with the relevant organization and roles.

## 4. Privacy risk is about impact on people

Privacy risk assessment considers possible negative consequences of processing personal data, **even without a breach**. Possible harms include financial loss, discrimination, unjustified surveillance, loss of autonomy, reputational damage and psychological distress.

A PIA can:
1. Determine whether the assessment is needed.
2. Describe the initiative, the personal data and processing flows.
3. Engage relevant stakeholders.
4. Identify privacy-related obligations and risk sources.
5. Evaluate likelihood, severity and potential harm to people.
6. Identify proportionate risk treatments and document decisions.
7. Review implementation and reassess after relevant changes.

**PIA vs GDPR DPIA:** ISO/IEC 29134 gives general PIA guidance. A **GDPR Data Protection Impact Assessment** is a legal duty under GDPR Article 35 for processing likely to result in **high risk** to individuals. The processes overlap, but a PIA standard is not itself a substitute for legal duties.

## 5. PIMS: Privacy Information Management System

ISO/IEC 27701:2025 describes a management system for establishing, operating, evaluating and improving personal-information protection.

A useful management-cycle view:
- **Context and leadership:** organizational scope, interested parties, policy and assigned authorities.
- **Planning:** privacy risks, treatment decisions and objectives.
- **Support:** staff competence, awareness, communication and documented information.
- **Operation:** implement processing controls, risk assessment and treatment.
- **Evaluation:** metrics, internal audit and management review.
- **Improvement:** corrective action and continuous updates.

A PIMS is not merely privacy software, a website notice or a promise to comply. Evidence matters: approved policies, processing records, responsibilities, retention schedules, risk decisions, training records and audit results.

A certificate to any management-system standard **does not automatically guarantee compliance with every privacy law**, nor does it mean future privacy assessments can be skipped.

## 6. PII controller and processor

| Role | Decision making | Key responsibility |
| --- | --- | --- |
| **PII controller / data controller** | Determines purposes and essential means | Lawfulness, purposes, rights, retention and accountability |
| **PII processor / data processor** | Processes personal data on the controller's behalf and instructions | Appropriate safeguards, contractual and documented processing obligations |

A service provider's exact legal role depends on **what it actually decides and does**, not just the label in a contract. In complex ecosystems, assess sub-processors and whether the parties have any independent purposes.

### Examples of operational controls

- **Minimization:** collect only data necessary for a defined purpose.
- **Retention:** define and implement time limits and defensible exceptions.
- **Deletion:** carry out secure disposal under a documented lifecycle.
- **Transparency:** tell individuals how their information is used.
- **Rights:** have workable procedures for access, correction and other applicable rights.
- **Third parties:** due diligence, contractual controls and monitoring.

## 7. Original applied scenario: educational portal

Hypothetical organization: **Orion Learning** operates a digital course platform with attendance logs, assignment submissions and optional engagement analytics.

**Governance decision:** leadership defines what analytics are permitted and appoints accountable owners.

**Compliance decision:** document processing purposes, legal bases, applicable rights, processor agreements and retention obligations.

**Privacy risks to investigate:** excessive behavioral tracking, student profiling with unfair consequences, broad internal permissions and unclear sub-processor access.

**Suggested controls:** granular staff permissions, separate necessary records from optional analytics, reasonable retention schedules, privacy notices, documented request-handling, PIA/DPIA screening and periodic review.

**Evidence of effectiveness:** approved policy, data maps, risk register, role allocations, retention logs, audit findings and incident metrics.

## 8. Rapid recall

- **Governance:** direction, oversight, accountability.
- **Compliance:** systematic handling of obligations.
- **ISO 37000 / 37301 / 29134 / 27701:** governance / compliance / PIA / PIMS.
- **Privacy harms:** effects on individuals, not only data breaches.
- **Controller:** purposes and means; **processor:** on-behalf processing.
- **PIMS:** sustained organizational system with measurable improvement.
- **High-risk new processing:** evaluate privacy impacts before deployment.

Read the primary documents before making legal or certification decisions.
