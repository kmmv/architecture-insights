# Guidance plus control: TOGAF architecture governance

*Based on Foundation Study Guide Chapter 7, Architecture Governance.*

## Quick summary — key points to remember

The one idea this chapter tests: **governance keeps implementation true to the architecture without turning into project management.**

- **Architecture governance** — the practice of monitoring and controlling architecture work so implementation stays true to the approved architecture. It provides **guidance and support as well as control**; policing alone is the trap answer.
- **Architecture Board** — the decision body. It approves architectures, grants dispensations and owns compliance. Exam cue: *who decides?* The Board — not the project manager, not the lead architect alone, not the vendor.
- **Compliance reviews** — formal checks at project milestones, especially in **Phase G**, that what is being built matches the architecture. Findings are recorded in the **governance log**.
- **Governance log** — the record of architecture decisions, compliance assessments, dispensations and governance activities. If a deviation is not in the log, governance did not happen.
- **Dispensation** — a formal, **temporary** permission to deviate, granted by the Board with conditions and an expiry. Never a permanent exemption, never assumed, never informal.
- **Architecture Contract** — the agreement between architecture and implementation teams on deliverables, quality and compliance, agreed **before** implementation begins (Phase G entry). Not a vendor sales agreement.

## The compliance levels — in detail

Compliance is assessed as a ladder, from no relationship with the architecture to complete adherence. This ladder is heavily tested because the names sound similar. Learn the discriminator in each definition.

### Irrelevant
The implementation has **no overlap** with the architecture specification at all — there is nothing to assess. Example: a standalone office-printing refresh assessed against a customer-data architecture. Irrelevant is not a failure; it simply means the architecture does not apply. Trap: do not call this Consistent — Consistent means it *was* assessed and did not conflict.

### Consistent
The implementation **does not conflict** with the architecture, but does not necessarily implement any of its specified features. Example: a new reporting tool that uses approved data sources and breaks no rules, but delivers none of the target architecture's specified capabilities. Consistent is the weakest positive assessment: *no harm, no contribution.* Trap: no conflict is not the same as implemented — that is Conformant.

### Compliant
**Some** of the specified features are implemented in accordance with the specification. Example: a portal that implements the specified customer-login and profile features, but not yet the specified payments feature. The word to spot is *some*.

### Conformant
**All** specified features are implemented in accordance with the specification. Example: the portal now implements login, profile and payments exactly as specified. The word to spot is *all features*. Note what is missing: principles. A solution can be Conformant on features while still bending an architecture principle — for example, implementing every specified feature but on a non-standard platform.

### Fully Conformant
All specified features are implemented **and** the implementation adheres to **all architecture principles**. Example: the portal implements every specified feature, on the approved platform, using approved integration patterns, in line with principles such as "data is an asset" and "buy before build". The discriminator is *features + principles*. If a question mentions principles, the answer is Fully Conformant; if it mentions only features, it is Conformant.

### Non-conformant
The implementation **fails** to conform — it conflicts with the specification or principles. Example: a project builds its own customer database in direct conflict with the single-customer-record architecture. Non-conformant is where governance acts: assess impact, log it, and either remediate or seek a time-limited dispensation from the Architecture Board.

### The ladder in one line

**Irrelevant** (no overlap) → **Consistent** (no conflict) → **Compliant** (some features) → **Conformant** (all features) → **Fully Conformant** (all features + all principles). **Non-conformant** = fails.

### Exam cues

- "No overlap / nothing to assess" → **Irrelevant**
- "Does not conflict, but does not implement" → **Consistent**
- "Some features implemented per specification" → **Compliant**
- "All features implemented per specification" → **Conformant**
- "All features **and principles**" → **Fully Conformant**
- "Conflicts with the specification" → **Non-conformant**

### Memory hooks

- **Consistent = doesn't conflict. Conformant = all features. Fully = features + principles.**
- **Some = Compliant; all = Conformant; all + principles = Fully Conformant.**
- **The Board decides; the log remembers; the dispensation expires.**
- **Governance = guidance plus control, never policing only.**

## Practitioner insight

Governance earns its keep when delivery pressure collides with architecture integrity — for example, a project that used a non-standard database to meet a regulatory deadline. Stopping the project regardless of cost is rigid policing; letting it continue unrecorded makes the exception invisible precedent; rewriting the target architecture to legitimise the shortcut bends strategy to fit one project. The professional answer: assess the deviation's impact, record it in the governance log, and take it to the Architecture Board for a **time-limited dispensation** with conditions — including a migration commitment and a compliance review at expiry.

## Practice questions (Chapter 7)

### 1. Architecture governance is best described as:
A. Project management of implementation teams
B. The practice of monitoring and controlling architecture work so implementation stays true to the approved architecture
C. Writing architecture documentation
D. Selecting vendors and negotiating contracts

**Answer: B.** Governance controls architecture integrity; it is not project management.
*Memory hook: Governance keeps build true to architecture.*

### 2. Who approves architectures and grants dispensations?
A. The project manager
B. The lead solution architect alone
C. The Architecture Board
D. The vendor

**Answer: C.** The Board is the decision body.
*Memory hook: The Board decides.*

### 3. A solution that does not conflict with the architecture, but does not necessarily implement its features, is:
A. Conformant
B. Fully Conformant
C. Consistent
D. Non-conformant

**Answer: C.** No conflict without implementation is Consistent.
*Memory hook: Consistent = doesn't conflict.*

### 4. A solution implementing all specified features *and* adhering to all architecture principles is:
A. Compliant
B. Conformant
C. Fully Conformant
D. Consistent

**Answer: C.** Features plus principles is Fully Conformant.
*Memory hook: Fully = features + principles.*

### 5. A dispensation is:
A. A permanent exemption from the architecture
B. A formal, temporary permission to deviate, with conditions and an expiry
C. An informal agreement between architects
D. A change to the target architecture

**Answer: B.** Dispensations are temporary, conditional and granted by the Board.
*Memory hook: The dispensation expires.*

### 6. The Architecture Contract is:
A. A vendor sales agreement
B. The agreement between architecture and implementation teams on deliverables, quality and compliance, agreed before implementation
C. The Architecture Vision document
D. A contract signed only after implementation completes

**Answer: B.** It binds architecture and implementation before build begins.
*Memory hook: Contract before construction.*

### 7. Architecture compliance reviews are typically held:
A. Only in the Preliminary Phase
B. At project milestones during implementation, especially Phase G, to check what's being built matches the architecture
C. After the system is retired
D. Only when a vendor requests one

**Answer: B.** Compliance is checked while there is still time to correct course.
*Memory hook: Review in G, while correction is cheap.*

### 8. The governance log records:
A. Project budgets and timesheets
B. Architecture decisions, compliance assessments, dispensations and governance activities
C. Vendor invoices
D. Employee performance reviews

**Answer: B.** The log is governance's memory.
*Memory hook: The log remembers.*

### 9. A project with no overlap with the architecture specification at all is assessed as:
A. Consistent
B. Compliant
C. Irrelevant
D. Fully Conformant

**Answer: C.** No overlap means nothing to assess.
*Memory hook: Irrelevant = no overlap.*

### 10. Effective architecture governance should:
A. Only police projects and block deviations
B. Provide guidance and support as well as control, so projects can comply successfully
C. Replace project governance entirely
D. Be avoided because it slows delivery

**Answer: B.** Guidance plus control helps projects succeed compliantly.
*Memory hook: Guidance plus control, never policing only.*

## Practitioner scenario — dispensation under deadline pressure

**Scenario:** During Phase G, a compliance review finds a project used a non-standard database instead of the approved platform to meet a regulatory deadline in six weeks. Rebuilding would miss the deadline and incur a fine. The deviation is documented, the data model follows the architecture, and the project proposes migrating to the approved platform within nine months.

**Best answer:** Assess the deviation's impact, record it in the governance log, and take it to the Architecture Board for a time-limited dispensation with conditions, including the migration commitment and a compliance review at expiry.

**Why the others score less:** Stopping the project regardless of cost is rigid policing that ignores the business outcome. Continuing unrecorded makes the exception invisible precedent and the migration never happens. Rewriting the target architecture to legitimise the shortcut bends strategy to fit one project; architecture changes go through change management with impact assessment.

*Memory hook: Assess, log, Board, time-limited dispensation, review at expiry.*
