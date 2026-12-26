# Which technique, in which phase: TOGAF ADM techniques

*Based on Foundation Study Guide Chapter 5, ADM Techniques.*

## Quick summary — key points to remember

Practitioner scenarios on techniques almost always test one thing: **which technique, in which phase, for which problem.**

- **Stakeholder management** (Preliminary / A) — analyse stakeholders by **power and interest**; that decides how you engage each person. Who can block or bless this?
- **Business scenarios** (A / B) — a concrete, **SMART** story of the business problem, so requirements come from a real situation, not abstractions. Born in A, tested in B.
- **Architecture principles** (Preliminary) — defined with the template **name, statement, rationale, implications**. The rationale highlights the **business benefits**; implications show the cost and consequences before approval.
- **Quality of principles** — a good principle is **understandable, robust, complete, consistent and stable**. These are the test the rules must pass, not types of principles.
- **Gap analysis** (B / C / D) — baseline vs target per domain: what's missing, what's redundant, what gets eliminated. It **finds** the gaps; it does not sequence the fix.
- **Migration planning techniques** (E / F) — **sequencing** the fix: dependencies, business value, cost, risk, transition architectures. If a scenario asks "in what order", it's this, not gap analysis.
- **Business Transformation Readiness Assessment** (E / F) — can the **people and culture** absorb the change? Vision, desire, sponsorship, funding, capacity. Checked before you commit to the Roadmap.
- **Risk management** (throughout) — initial risk, mitigation, then **residual risk** reassessed. Mitigation alone is never the complete answer.
- **Capability-based planning** (B / E) — what the business must be **able to do**, independent of org chart or systems. Capability = what, never how.
- **Interoperability** (B–D, into E, enforced in G) — how well things must work together. It is a matter of **degree**; more interoperability costs more, and it must be designed in, not bolted on.
- **COTS packages** — Commercial Off-The-Shelf products (Salesforce, SAP, ServiceNow). A COTS product is a Solution Building Block; in Phase E, "buy COTS vs build" is a standard solution option.

### The three traps

**1. Gap analysis vs migration planning — find vs sequence.**
Gap analysis (B/C/D) compares baseline with target and lists what is missing, redundant or to be eliminated. It does not decide order, cost or timing. Migration planning (E/F) takes those gaps, groups the fixes into work packages, and sequences them by dependency, value, cost and risk into transition architectures and the Roadmap. Exam cue: if the question asks *"what is missing?"* it is gap analysis; if it asks *"in what order, at what cost, with what dependencies?"* it is migration planning. Example: "no single customer record exists" is a gap found in Phase C; "clean the customer data before building the portal, because the portal depends on it" is migration planning in E/F. Choosing gap analysis for a sequencing problem is the classic 1-point answer.

**2. Readiness vs risk — people and culture vs uncertainty and impact.**
Business Transformation Readiness Assessment (E/F) asks whether the organisation can absorb the change: vision, desire, sponsorship, funding, governance, capacity. Risk management (throughout) asks what might go wrong, how likely and how damaging, what mitigates it, and what residual risk remains. Exam cue: sponsorship, desire, resistance, training capacity and past change failures point to readiness; probability, impact, mitigation and residual point to risk. They interact — low readiness is itself a risk — but they are different techniques. Example: "staff have no capacity for training and resisted the last two programmes" needs a readiness assessment and Roadmap adjustment, not just a risk register entry. And strong sponsorship alone does not prove readiness; it is only one factor.

**3. Capability vs function/process — ability vs activity.**
A capability is what the business must be able to do, stated independently of how it is done, who does it, or which system supports it — for example "customer onboarding" or "claims assessment". A function or process describes activity: the steps, hand-offs and organisational units that perform it today. Capabilities are stable over time; processes and org charts change. Exam cue: if the wording contains steps, hand-offs, departments or a named system, it is process/function; if it names an enduring ability the business needs, it is a capability. Example: "the claims team manually checks documents, then a supervisor approves" is a process; "the ability to assess and settle claims" is the capability — which could later be delivered by a portal, a COTS package or a redesigned team without the capability itself changing. Capability-based planning (B/E) uses capabilities to spot investment priorities and gaps without being trapped by the current organisation design.

### Memory hooks

- **Name identifies it, Statement defines it, Rationale sells it, Implications price it.**
- **Scenarios are born in A, tested in B.**
- **B–D find the gaps, E designs the bridge, F schedules the crossing, G builds it, H maintains it.**
- **Readiness before you commit to the Roadmap — E and F.**
- **Residual is what's left after mitigation.**
- **Capability = what, never how.**
- **COTS = buy the shelf product; custom = build your own.**

## Practitioner insight

A sound design and a strong business case do not make a change deliverable. If sponsorship is enthusiastic but the affected teams have no capacity, no desire and a history of failed change, the architect's job in Phase F is not to push the Roadmap through — it is to run a readiness assessment and turn "the business can't absorb this yet" into Roadmap actions: training capacity, change support, resequencing. Low readiness does not mean the target architecture is wrong; it means the journey needs adjusting, not the destination.

## Practice questions (Chapter 5)

### 1. In stakeholder management, stakeholders are analysed mainly by which two dimensions?
A. Cost and benefit
B. Power and interest
C. Risk and impact
D. Breadth and depth

**Answer: B.** Power vs interest decides the engagement approach for each stakeholder.
*Memory hook: Power and interest — who can block, who cares.*

### 2. A good business scenario should be SMART. What does that help ensure?
A. It names the vendor product to be bought
B. It describes the business problem specifically and measurably, so requirements can be derived from it
C. It replaces the Architecture Vision
D. It sequences work packages by dependency

**Answer: B.** Scenarios make the problem concrete so requirements and validation have something real to work against.
*Memory hook: Scenarios are born in A, tested in B.*

### 3. In the template for defining an architecture principle, which part highlights the business benefits?
A. Name
B. Statement
C. Rationale
D. Implications

**Answer: C.** The rationale justifies the principle in business terms and wins stakeholder buy-in.
*Memory hook: Rationale = reason = business benefit.*

### 4. "Understandable, robust, complete, consistent, stable" describes what?
A. Types of architecture principles
B. Qualities of a good architecture principle
C. Parts of the principle template
D. Phases of the ADM

**Answer: B.** These are quality criteria — the test a principle must pass.
*Memory hook: Principles are the rules; quality criteria are the test.*

### 5. Gap analysis is performed in which phases?
A. Preliminary and Phase A
B. Phases E and F
C. Phases B, C and D
D. Phases G and H

**Answer: C.** One gap analysis per domain: business, data/application, technology.
*Memory hook: B–D find the gaps.*

### 6. Migration planning techniques are mainly used to:
A. Identify stakeholders and their concerns
B. Sequence work packages by dependency, value, cost and risk
C. Define architecture principles
D. Assess whether data is an asset

**Answer: B.** Migration planning sequences the fix; gap analysis only finds it.
*Memory hook: Find vs sequence.*

### 7. Business Transformation Readiness Assessment is used in which phases?
A. Preliminary and Phase A
B. Phases B and C
C. Phases E and F
D. Phases G and H

**Answer: C.** Readiness is assessed when shaping solutions and sequencing the Roadmap.
*Memory hook: Readiness before you commit to the Roadmap — E and F.*

### 8. After risk mitigation actions are applied, the remaining risk is called:
A. Initial risk
B. Residual risk
C. Transferred risk
D. Accepted risk

**Answer: B.** Residual risk must be reassessed and judged acceptable or not.
*Memory hook: Residual is what's left after mitigation.*

### 9. In capability-based planning, a capability describes:
A. How a business process is performed step by step
B. What the business must be able to do, independent of how it is done
C. The organisation chart and reporting lines
D. A specific software product

**Answer: B.** Capabilities are stable abilities, independent of structure and systems.
*Memory hook: Capability = what, never how.*

### 10. Which statement about interoperability is correct?
A. It is purely a technology issue addressed in Phase D
B. Maximum interoperability should always be the goal, whatever the cost
C. It is a matter of degree — the required level is decided and designed in, because more interoperability costs more
D. It is only relevant when buying COTS packages

**Answer: C.** Interoperability spans business, data, application and technology, at a deliberately chosen level.
*Memory hook: B–D design interoperability, E selects for it, G enforces it.*

## Practitioner scenario — readiness before the Roadmap

**Scenario:** In Phase F, the first work package replaces a manual claims process with a digital workflow in three months. The sponsor is enthusiastic, but claims team leaders say staff have no capacity for training, two previous change programmes failed due to resistance, and there is no change-management budget. The technology design is sound and the business case is strong.

**Best answer:** Run a Business Transformation Readiness Assessment and use its findings to adjust the Roadmap — adding readiness actions such as training capacity and change support, or resequencing — before the Roadmap is approved.

**Why the others score less:** Proceeding because sponsorship and the business case are strong ignores capacity, desire and history — only two of the readiness factors. Cancelling and restarting at Phase A is disproportionate: low readiness does not make the target architecture wrong. Adding more technology scope does not remove the people problem; it usually makes adoption harder.

*Memory hook: Readiness assessment in E/F turns "the business can't absorb this yet" into Roadmap actions, while change is still cheap.*
