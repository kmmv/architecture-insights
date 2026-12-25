# Governance before products: TOGAF ADM foundations

*Based on Foundation Study Guide Chapter 4, Introduction to the ADM (§4.2–§4.9).*

## Quick summary — key points to remember

- **The ADM is iterative, not a waterfall.** Phases Preliminary → A → B → C → D → E → F → G → H can be revisited as understanding improves. Requirements are never frozen after Phase A.
- **Requirements Management sits in the centre** of the ADM, interacting with every phase continuously. It is not a phase you finish — it manages requirements through the whole cycle.
- **Preliminary Phase = set up the capability.** Establish the architecture framework, principles, governance process and stakeholder engagement *before* any specific architecture work. Architecture Principles are defined here.
- **Phase A = agree the work.** Triggered by a Request for Architecture Work. Identify stakeholders and their concerns, create the Architecture Vision (high-level, aspirational, business value), and agree the Statement of Architecture Work — the contract for the work.
- **Preliminary vs Phase A:** Preliminary builds the *practice* (once, then maintained); Phase A starts a *specific piece of work* (every cycle).
- **Scoping an architecture** has four dimensions: breadth, depth, time period and architecture domains.
- **Deliverables** are drafted, reviewed, then approved before they are relied on. A deliverable is not the same as an artifact (artifacts are the building materials; deliverables are the contracted outputs).
- **Alternatives and trade-offs** are evaluated explicitly — the ADM expects options to be compared, not a single solution assumed.
- **Governance** runs through the ADM; deviations are handled through governance (dispensation or change request), not by ignoring the architecture or by blanket refusal.

### The ADM phases at a glance

- **Preliminary:** Establish the architecture capability, framework, principles and governance.
- **Phase A — Architecture Vision:** Agree stakeholders, concerns, Vision, scope and the Statement of Architecture Work.
- **Phase B — Business Architecture:** Develop baseline and target business architecture; gap analysis.
- **Phase C — Information Systems Architectures:** Develop Data and Application Architectures.
- **Phase D — Technology Architecture:** Develop the target technology architecture.
- **Phase E — Opportunities and Solutions:** Identify solutions, work packages and transition architectures.
- **Phase F — Migration Planning:** Plan migration, costs, priorities and the Architecture Roadmap.
- **Phase G — Implementation Governance:** Govern implementation; ensure projects comply with the architecture.
- **Phase H — Architecture Change Management:** Manage ongoing architecture changes and start a new cycle when needed.
- **Requirements Management (centre):** Manage requirements continuously across all phases.

*Memory hook for E–H: **E**xplore solutions → **F**inance and sequence the migration → **G**overn delivery → **H**andle change.*

### The ADM as a story — one process, from gap to closed

Imagine a retailer whose customer onboarding process is slow and manual. Follow that one process through the ADM:

1. **Preliminary — set up the workshop.** Before touching onboarding, the organisation agrees its architecture principles, governance and who decides what. *Nothing about the process changes yet; the practice is established.*
2. **Phase A — agree the assignment.** A Request for Architecture Work arrives: "modernise customer onboarding." Stakeholders and concerns are identified, the Vision is agreed ("onboard a customer in one day, digitally"), and the Statement of Architecture Work is signed off. *The problem and the prize are established.*
3. **Phase B — see the business gap.** Baseline: onboarding takes 10 days, three hand-offs, paper forms. Target: same-day digital onboarding with automated checks. Gap analysis shows what is missing — a digital identity-check capability and a redesigned process. *The gap is established here.*
4. **Phase C — see the systems gap.** Baseline data is duplicated across CRM and billing; no single customer record. Target: one customer data model and an onboarding application. *The data/application gaps are established.*
5. **Phase D — see the technology gap.** Baseline: no API platform, no identity-verification service. Target: integration platform and cloud hosting. *The technology gaps are established.*
6. **Phase E — turn gaps into solutions.** This is where gaps start to close *on paper*: solution options are identified (buy identity service vs build), grouped into work packages ("customer data clean-up", "onboarding portal", "identity integration"), and transition architectures are defined — what the world looks like halfway. *Phase E does not close gaps itself; it designs how they will be closed.*
7. **Phase F — sequence and fund the closing.** Work packages are prioritised, costed and ordered into a Roadmap: data clean-up first (everything depends on it), portal second, legacy forms retired last. *The plan to close the gaps is established.*
8. **Phase G — close the gaps for real, under governance.** Projects build the portal and integrations. Architecture governance checks compliance: is the project using the agreed customer data model, or inventing its own? Deviations go through dispensation or change request. *The gaps are actually closed here, during implementation.*
9. **Phase H — keep it closed.** Onboarding is live. New regulation arrives, volumes grow, a new channel is requested. Change management decides: small adjustment, or a new ADM cycle back to Phase A? *The architecture stays fit for purpose.*
10. **Requirements Management — throughout.** At every step, requirements ("identity check under 5 minutes", "GDPR consent captured") are added, changed and traced. It never switches off.

**So where is a gap established, and where does it close?**
- *Established (found):* Phases B, C and D, through gap analysis between baseline and target.
- *Solution designed:* Phase E (options, work packages, transition architectures).
- *Sequenced and funded:* Phase F (Roadmap, costs, priorities).
- *Actually closed:* Phase G, when projects implement under governance.
- *Kept closed:* Phase H, through change management.

*Memory hook: **B–D find the gaps, E designs the bridge, F schedules the crossing, G builds it, H maintains it.***

### Memory hooks

- **"Preliminary = Prepare the practice; Phase A = Agree the assignment."**
- **"Requirements in the middle, always moving."** If a question puts Requirements Management in one phase, it is wrong.
- **"Vision = value, not vendor."** The Architecture Vision describes the target and its business value — never a product or detailed design.
- **"Scope = Breadth, Depth, Time, Domains"** (B-D-T-D).
- **"Draft → Review → Approve"** for every deliverable.
- **"Sequence and proportionality."** Establish just enough governance, agree Vision and scope, *then* select solutions. Both extremes lose marks: jumping straight to products, and demanding perfect governance before any work.

## Practitioner insight

A common failure pattern: a business deadline pushes a team to evaluate products before principles, stakeholders or scope exist. The TOGAF answer is neither "just buy it" nor "build the full governance framework first" — it is a lightweight Preliminary Phase, then Phase A to agree the Vision and Statement of Architecture Work, and only then product selection. Practitioner questions reward this proportionality: the best answer addresses the stated risk, uses the authority actually available, and leaves a verifiable decision.

## Practice questions (Chapter 4)

### 1. What is the main purpose of the Preliminary Phase?
A. Develop the target Business Architecture
B. Establish the architecture capability, framework and principles
C. Approve the Architecture Vision
D. Plan migration projects

**Answer: B.** Preliminary sets up the capability before specific work begins. Approving the Vision is Phase A; migration planning is Phase F.
*Memory hook: Preliminary = Prepare the practice.*

### 2. Which document is a key output of Phase A and acts as the contract for the architecture work?
A. Architecture Roadmap
B. Transition Architecture
C. Statement of Architecture Work
D. Architecture Compliance report

**Answer: C.** The Statement of Architecture Work defines scope, approach and deliverables for the cycle and is approved by the sponsor.
*Memory hook: Phase A ends with a signed-off Statement — the contract.*

### 3. Where does Requirements Management sit in the ADM?
A. In the centre, interacting with all phases
B. Only in Phase A
C. After Phase H
D. Only during implementation governance

**Answer: A.** It is continuous and central; every phase can add, change or retire requirements.
*Memory hook: Requirements in the middle, always moving.*

### 4. What typically triggers a new cycle of architecture work in Phase A?
A. A completed gap analysis
B. An Architecture Contract
C. A dispensation
D. A Request for Architecture Work

**Answer: D.** The Request for Architecture Work is the trigger input to Phase A.
*Memory hook: Request in → Vision and Statement out.*

### 5. Architecture Principles are mainly defined in which phase?
A. Phase B
B. Preliminary Phase
C. Phase F
D. Phase H

**Answer: B.** Principles are part of establishing the architecture capability.
*Memory hook: Principles before projects — Preliminary.*

### 6. When scoping an architecture, which set is correct?
A. Cost, vendor, contract, licence
B. Servers, databases, networks, applications
C. Breadth, depth, time period and architecture domains
D. Risks, issues, assumptions, dependencies only

**Answer: C.**
*Memory hook: Scope = B-D-T-D (Breadth, Depth, Time, Domains).*

### 7. In the ADM, a deliverable is normally:
A. Drafted, reviewed, then approved before it is relied on
B. Approved before it is written
C. Only produced in Phase G
D. The same as an artifact

**Answer: A.** Deliverables follow a draft → review → approve lifecycle and are distinct from artifacts.
*Memory hook: Draft → Review → Approve.*

### 8. Iteration in the ADM means:
A. Every phase must be repeated exactly twice
B. The ADM can only move forwards
C. Requirements are frozen after Phase A
D. Phases can be revisited as understanding improves

**Answer: D.** The ADM is explicitly iterative.
*Memory hook: ADM = loop, not ladder.*

### 9. Identifying stakeholders and their concerns is a key activity in:
A. Phase E
B. Phase A
C. Phase G
D. Phase H

**Answer: B.** Stakeholder identification and concern analysis happen when framing the work in Phase A.
*Memory hook: Stakeholders first — Phase A.*

### 10. The Architecture Vision is best described as:
A. A detailed technical design
B. A project plan with costs
C. A high-level aspirational view of the target and its business value
D. A list of solution building blocks

**Answer: C.** The Vision sells the target and its value; detail comes in Phases B–D.
*Memory hook: Vision = value, not vendor.*

## Practitioner scenario

**Scenario:** A retail company has no enterprise architecture capability. The CIO has appointed a lead architect and issued a Request for Architecture Work to modernise customer systems. The sales director wants to skip the formalities and immediately evaluate three CRM products; a vendor decision is needed within a month. No principles, governance process or stakeholder map exists.

**Best answer:** Run a lightweight Preliminary Phase to establish principles, governance and stakeholder engagement, then Phase A to agree the Vision and Statement of Architecture Work before product selection.

**Why the others score less:** Refusing all work until complete governance exists is right in instinct but too rigid (proportionate beats perfect). Starting product evaluation meets the deadline but selects a solution with no agreed scope or principles. Jumping to Technology Architecture design puts technology before business need.

*Memory hook: Sequence and proportionality — just enough governance, agree the Vision, then select.*
