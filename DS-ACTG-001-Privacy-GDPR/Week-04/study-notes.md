# GDPR Compliance Requirements — Original Study Notes

**Scope:** Original study guide following the Week 04 topic outline. It is not a copy of the lecture or an assessment reconstruction. The GDPR and authoritative guidance control if a simplified example differs from law. [Primary references](references.md).

## 1. Why the GDPR was introduced

EU data-protection reform responded to digital services and extensive data sharing, the need to strengthen individual control, and the desire for a more consistent EU legal framework. Regulation (EU) 2016/679 entered into force in **May 2016** and has applied since **25 May 2018**.

A city mobility system may begin with traffic management but later support insurance scoring or targeted advertising. New purposes, recipients and risks require separate analysis, appropriate legal bases and transparency.

## 2. Important GDPR definitions

- **Personal data:** information relating to an identified or identifiable natural person (the data subject).
- **Processing:** virtually any operation with personal data, including collection, storage, access, disclosure, alteration and erasure.
- **Controller:** determines the purposes and essential means of processing.
- **Processor:** processes personal data on the controller's behalf, generally under documented instructions.
- **DPO:** advises, monitors compliance, helps with DPIA matters and cooperates with the supervisory authority; appointing one does not transfer the controller's legal accountability to the DPO.

For cross-border and online operations, GDPR territorial scope may cover non-EU controllers offering goods/services to people in the Union or monitoring their behaviour there (Article 3). The place where a server is hosted is not a complete scope test.

## 3. Data-protection principles

The six groups in GDPR Article 5(1) are:

| Principle | Practical implication |
| --- | --- |
| Lawfulness, fairness and transparency | Identify an applicable lawful basis and explain processing clearly |
| Purpose limitation | Define specified, explicit, legitimate purposes; evaluate later uses |
| Data minimisation | Only data adequate, relevant and necessary for the purpose |
| Accuracy | Keep personal data correct and rectify inaccuracies |
| Storage limitation | Retain identifiable information no longer than necessary, subject to lawful exceptions |
| Integrity and confidentiality | Apply appropriate protection against unauthorized or unlawful processing and accidental loss or damage |

**Accountability (Article 5(2))** requires the controller to comply with and be able to demonstrate compliance with those principles.

**Lawful bases (Article 6)** include consent, contract, legal obligation, vital interests, public task and legitimate interests, subject to their own conditions. **Not all processing requires consent.** Special-category data (such as health data) also require an Article 9 condition where applicable.

## 4. Data-subject rights and timing

| GDPR article | Right |
| --- | --- |
| 12 | Transparent procedures and communication about rights |
| 13–14 | Information when data are collected directly or indirectly |
| 15 | Access, including relevant information and a copy of personal data |
| 16 | Rectification of inaccurate or incomplete personal data |
| 17 | Erasure when applicable grounds are met, subject to exceptions |
| 18 | Restriction of processing in defined circumstances |
| 20 | Data portability when its conditions are met |
| 21 | Objection to processing in relevant cases |
| 22 | Protections for certain solely automated decisions, including profiling, with significant effects |

**Article 12:** Generally respond to a rights request **without undue delay and within one month**; up to two additional months may be available where necessary, with timely notice of extension. If declining to act, explain reasons and the right to complain to a supervisory authority and seek a judicial remedy.

Information notices should cover applicable items such as purposes, legal bases, recipients, storage criteria, rights and automated decision-making. Article 13 governs direct collection; Article 14 governs data obtained from other sources and has its own timing and exceptions.

**Erasure is not unconditional:** retention can remain necessary for legal obligations, public interests or legal claims, where the Article 17 exceptions apply.

**Article 22:** For covered solely automated decisions, the person may have safeguards including human intervention, the opportunity to express a view and to contest the decision. Applicability and permitted exceptions must be assessed, not assumed for every use of automated software.

## 5. Organizational compliance programme

A meaningful first phase is an **inventory of personal-data processing** (data categories, purposes, legal bases, recipients, systems, retention, transfers, and responsible owners) plus a **gap assessment**. Buying security products before establishing what is processed does not demonstrate full GDPR compliance.

Operational artefacts can include:
- Records of Processing Activities (RoPA), subject to Article 30 conditions.
- Privacy notices and rights-request procedures.
- Controller–processor agreements and oversight.
- Data-retention and deletion controls.
- Written policies, training and audit evidence.
- Incident/breach response procedures and records.

A DPO is mandatory in specified Article 37 circumstances, including processing by public authorities or bodies (subject to the judicial-capacity exception), and certain core activities involving large-scale regular/systematic monitoring or large-scale special-category/criminal-offence data processing. **Any** health-data processing does not automatically trigger the same requirement. The DPO's tasks include monitoring compliance (Article 39).

## 6. DPIA, privacy by design and consent

**DPIA (Article 35):** conduct before processing where an operation is likely to result in **high risk** to individuals. Document the processing, necessity/proportionality, risks and envisaged mitigations; consult the DPO when designated. High residual risk may trigger prior consultation with the supervisory authority (Article 36).

**Data protection by design and by default (Article 25):** incorporate privacy safeguards during design and throughout operation. By default, personal data and access must be limited to what is needed for specified purposes.

**Consent (Articles 4(11), 7):** where used as a legal basis, it must be freely given, specific, informed and unambiguous through a clear affirmative action. **Preselected opt-in checkboxes are not valid consent.** Controllers should be able to demonstrate consent and facilitate its withdrawal.

## 7. Personal-data breach response

A personal-data breach includes security incidents leading to accidental or unlawful **destruction, loss, alteration, unauthorized disclosure of, or access to personal data**. Restoring a modified database from backups does not negate an earlier integrity/confidentiality breach.

Under **Article 33**, the controller normally notifies the relevant supervisory authority **without undue delay and, where feasible, within 72 hours after becoming aware**, unless the breach is unlikely to result in a risk to individuals' rights and freedoms. Delays require reasons; missing information can be supplied in phases. Document breaches.

Under **Article 34**, communicate a breach **without undue delay** to affected people when it is likely to result in a **high risk**, subject to the article's exceptions. Do not postpone all communication simply to establish final totals.

## 8. International transfers

Chapter V governs transfers to third countries or international organizations. Relevant paths include an applicable **adequacy decision**, or **appropriate safeguards** such as Standard Contractual Clauses (SCCs) and Binding Corporate Rules (BCRs), subject to conditions and supplementary assessments where necessary.

The EU–US Data Privacy Framework (DPF) may be relevant for eligible participating US recipients; verify current validity and recipient participation before relying on it. Processing involving several EU Member States can also implicate lead supervisory authority coordination.

## Rapid revision

- Controller decides **why/essentially how**; processor acts on behalf; DPO **monitors/advises**.
- **Purpose limitation** prohibits incompatible reuse without proper assessment; **minimisation** limits scope.
- Rights request: **one month**, with conditional extension.
- DPIA: **before likely high-risk processing**.
- Consent: **affirmative, not pre-ticked**.
- Breach: **risk-based authority notification, generally ≤72 hours where feasible**; **high-risk individual notice without undue delay**.
- Effective GDPR readiness begins with **process mapping, responsibilities and lawful-basis assessment**, not a software purchase.
