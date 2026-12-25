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

## Practice questions — Phases B to H (§4.10–§4.13)

### 1. In Phase B, gap analysis compares which two things?
A. Baseline Business Architecture and target Business Architecture
B. Architecture Vision and Statement of Architecture Work
C. Work packages and the Architecture Roadmap
D. Baseline Technology Architecture and target Technology Architecture

**Answer: A.** Gap analysis always compares baseline (current) with target (future) for that domain.
*Memory hook: Gap = baseline → target, in every domain.*

### 2. Phase C develops which two architectures?
A. Business and Technology
B. Data and Application
C. Application and Technology
D. Business and Data

**Answer: B.** Phase C is Information Systems Architectures: Data Architecture and Application Architecture.
*Memory hook: C = Data + Applications (the information systems).*

### 3. What is the main purpose of Phase D?
A. Prioritise migration projects by cost and value
B. Govern implementation projects for compliance
C. Develop the target Technology Architecture that supports the Business, Data and Application Architectures
D. Identify stakeholders and their concerns

**Answer: C.** Technology Architecture exists to support the architectures above it — never technology for its own sake.
*Memory hook: D supports B and C.*

### 4. Which set of outputs belongs to Phase E?
A. Architecture Vision, Statement of Architecture Work
B. Baseline and target Business Architecture
C. Architecture Roadmap with costs and priorities
D. Work packages, transition architectures and solution options

**Answer: D.** Phase E turns gaps into solution options grouped as work packages, with transition architectures for intermediate states.
*Memory hook: E designs the bridge — options, work packages, transitions.*

### 5. A transition architecture is best described as:
A. An intermediate architecture state on the way from baseline to target
B. The final target architecture
C. A temporary dispensation from governance
D. The architecture of a single project

**Answer: A.** Large changes are delivered through intermediate states, each a coherent architecture in its own right.
*Memory hook: Transition = stepping stone, not the destination.*

### 6. Phase F, Migration Planning, mainly produces:
A. The Architecture Vision
B. Compliance assessments of implementation projects
C. A prioritised, costed Architecture Roadmap and implementation plan
D. Baseline and target Data Architecture

**Answer: C.** Phase F sequences work packages by value, cost, risk and dependency.
*Memory hook: F schedules the crossing — Roadmap, costs, priorities.*

### 7. What is the main purpose of Phase G?
A. Develop the target Application Architecture
B. Ensure implementation projects comply with the architecture, through governance
C. Identify solution options and work packages
D. Establish architecture principles

**Answer: B.** Implementation Governance: compliance reviews, dispensations and change requests while projects build.
*Memory hook: G builds it — under governance.*

### 8. Phase H, Architecture Change Management, may trigger what?
A. A new ADM cycle, starting again at Phase A
B. Immediate selection of a vendor product
C. Cancellation of all architecture governance
D. Freezing of requirements

**Answer: A.** When change is significant enough, Phase H starts a new cycle; small changes are handled within change management.
*Memory hook: H maintains it — or restarts the loop.*

### 9. Requirements Management in the ADM is responsible for:
A. Writing all requirements in Phase A, then freezing them
B. Managing requirements continuously — adding, changing and tracing them across all phases
C. Approving the Architecture Roadmap
D. Selecting solution building blocks

**Answer: B.** Requirements evolve throughout the cycle; traceability links them to architecture decisions.
*Memory hook: Requirements in the middle, always moving.*

### 10. A gap identified in Phase B is actually closed when?
A. Phase E identifies solution options
B. Phase F prioritises the Roadmap
C. Phase G implementation projects deliver the change under governance
D. Phase A agrees the Architecture Vision

**Answer: C.** Designing and scheduling the closure is not closing it — delivery in Phase G is.
*Memory hook: B–D find the gaps, E designs the bridge, F schedules the crossing, G builds it, H maintains it.*

## Practitioner scenario — dependencies versus visible value

**Scenario:** The target architecture for customer onboarding is approved. Phase E identified three work packages: (1) customer data clean-up, (2) digital onboarding portal, (3) retirement of legacy paper forms. The portal depends on clean customer data. In Phase F, the sponsor wants the portal delivered first because it has the visible business value, and asks to drop the data clean-up to save cost. The Roadmap is not yet approved.

**Best answer:** Keep the dependency sequence in the Roadmap — data clean-up first as an enabling work package — and show the sponsor the cost/risk trade-off of reversing it, so the prioritisation decision is made with the dependency impact visible before Roadmap approval.

**Why the others score less:** Delivering the portal first and dropping clean-up moves cost and risk into the portal project, where it surfaces late. Refusing any change is too rigid — Phase F exists to prioritise, and the sponsor is entitled to decide with the trade-off visible. Restarting at Phase A is disproportionate; a prioritisation disagreement does not invalidate the Vision.

*Memory hook: Phase E finds the dependencies, Phase F makes the trade-off visible. The architect does not veto the sponsor — the architect ensures the decision is informed.*
