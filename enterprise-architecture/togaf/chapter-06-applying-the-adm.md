# Tailored, not waterfall: applying the TOGAF ADM

*Based on Foundation Study Guide Chapter 6, Applying the ADM.*

## Quick summary — key points to remember

The one idea this chapter tests: **the ADM is tailored and iterative, not a waterfall you run once, in order, at full depth.**

- **Tailoring** — adapt the depth, detail and emphasis of phases to fit the organisation and the assignment, while keeping the method's intent. Tailoring is not removing governance, and it is not letting each project invent its own method.
- **Iteration** — cycle through phases repeatedly, adding detail each time. The iteration cycles are **Capability** (Preliminary/A: set up the practice and vision), **Development** (B–D: build the architectures), **Transition Planning** (E/F: sequence the journey) and **Governance** (G/H: govern delivery and change). When new detail emerges mid-phase, iterate and refine through Requirements Management — do not restart the ADM.
- **Architecture levels** — **Strategic**: long-term, high-level direction for the whole enterprise. **Segment**: one division or programme, such as retail banking within a bank. **Capability**: one business ability, such as customer onboarding — the smallest unit. The scope in the question tells you the level.
- **Partitioning** — divide the architecture into manageable parts (by organisation, subject matter or level) so different teams can work in parallel without collisions. Partitioning splits the architecture, not the method.
- **Security** — not a separate phase and not only a Phase G compliance activity. Security is woven through every phase: principles in Preliminary, requirements in Phase A, controls designed in B–D, compliance governed in G.
- **SOA** — service-oriented architecture uses the **same ADM**; the style of solution changes, not the method. Services are identified from business capabilities in **Phase B**, defined in **Phase C**, with infrastructure in **Phase D**.

### The three traps

**1. Iteration cycles vs architecture levels.**
Capability / Development / Transition Planning / Governance are iteration cycles — how work loops. Strategic / Segment / Capability are levels — how wide the architecture reaches. The word "capability" appears in both lists, which is exactly why examiners use it as a distractor. Exam cue: if the options describe looping and refining, think cycles; if they describe scope (enterprise, division, single ability), think levels.

**2. Segment vs capability.**
A segment is a part of the organisation — a division, business unit or programme. A capability is a single ability the business needs, independent of who performs it. "Retail banking" is a segment; "customer onboarding" is a capability that may span several segments. Exam cue: named organisational unit = segment; named ability = capability.

**3. Security as a phase.**
Any answer that parks security in one phase — after D, or only in G — is wrong. Security requirements, principles and controls are addressed throughout, and compliance is governed during implementation. Exam cue: "security is handled in Phase X" is almost always the distractor; "security is woven through every phase" is the TOGAF position. The same logic applies to SOA: there is no separate ADM for it.

### Memory hooks

- **Tailored and iterative, never waterfall.**
- **Cycles loop, levels scope** — Capability/Development/Transition/Governance loop; Strategic/Segment/Capability scope.
- **Segment = slice of the org; capability = single ability.**
- **Security is everywhere, never a phase.**
- **SOA: B identifies, C defines, D provides infrastructure — same ADM.**
- **Refine, don't redo** — new detail means iterate, not restart.

## Practitioner insight

"Full TOGAF, every phase, full documentation" is not best practice — it is a category error. For a 200-person company architecting one capability against a four-month deadline, the professional answer is a capability-level architecture with a lightweight Preliminary Phase and Phase A, focused B–D work, security woven through, and iteration as detail emerges. Rigid full-depth compliance and skipping architecture entirely both fail; proportionate tailoring is the skill being tested.

## Practice questions (Chapter 6)

### 1. Which statement best describes how the ADM should be applied?
A. As a rigid waterfall: every phase once, in order, at full depth
B. Tailored to the organisation and iterated, adding detail over successive cycles
C. Only the phases the sponsor asks for, in any order, with no governance
D. Starting from Phase G, because implementation is what matters

**Answer: B.** The ADM is a framework to tailor, not a rigid method.
*Memory hook: Tailored and iterative, never waterfall.*

### 2. The ADM iteration cycles are:
A. Capability, Development, Transition Planning, Governance
B. Vision, Design, Build, Run
C. Preliminary, Phase A, Phases B–D, Phases E–H
D. Strategic, Segment, Capability

**Answer: A.** D lists the architecture levels, not the iteration cycles.
*Memory hook: Cycles loop, levels scope.*

### 3. An architecture covering one division of the enterprise, such as retail banking within a bank, is at which level?
A. Strategic
B. Segment
C. Capability
D. Solution

**Answer: B.** A division or programme is a segment.
*Memory hook: Segment = slice of the org.*

### 4. A strategic architecture is best described as:
A. Detailed design for one business capability
B. Long-term, high-level direction for the whole enterprise
C. The architecture of one programme
D. A vendor product blueprint

**Answer: B.** Strategic means enterprise-wide and long-term.
*Memory hook: Strategic = whole enterprise, long horizon.*

### 5. Architecture partitioning is used to:
A. Divide the architecture into manageable parts so different teams can work in parallel
B. Split the ADM into separate, unrelated methods
C. Remove security concerns from the architecture
D. Replace governance with project management

**Answer: A.** Partitioning splits the architecture for parallel work, not the method.
*Memory hook: Partition the architecture, not the ADM.*

### 6. In TOGAF, security architecture is:
A. A separate phase after Phase D
B. Only a Phase G compliance activity
C. Woven through every ADM phase, from principles to implementation governance
D. Handled entirely by the technology team outside the ADM

**Answer: C.** Security is addressed throughout the ADM.
*Memory hook: Security is everywhere, never a phase.*

### 7. When applying the ADM to a service-oriented architecture (SOA):
A. A completely different ADM is required
B. Services are identified from business capabilities in Phase B, defined in Phase C, with infrastructure in Phase D
C. SOA is addressed only in Phase G during implementation
D. Business architecture is skipped because services are technical

**Answer: B.** Same ADM; the solution style changes.
*Memory hook: SOA — B identifies, C defines, D provides infrastructure.*

### 8. Midway through Phase C, significant new detail emerges about application requirements. The best response is to:
A. Restart the whole ADM from the Preliminary Phase
B. Ignore it until Phase H
C. Iterate — revisit and refine the affected architecture work, managing the new requirements through Requirements Management
D. Cancel the architecture and hand over to the project team

**Answer: C.** Iteration refines; restarting wastes the work already done.
*Memory hook: Refine, don't redo.*

### 9. An architecture for the single ability "customer onboarding" is at which level?
A. Strategic
B. Segment
C. Capability
D. Enterprise

**Answer: C.** One ability is capability level.
*Memory hook: Capability = single ability.*

### 10. Tailoring the ADM means:
A. Removing governance to move faster
B. Adapting the depth, detail and emphasis of phases to fit the organisation and the assignment, while keeping the method's intent
C. Using only Phase A and Phase G
D. Letting each project invent its own architecture method

**Answer: B.** Tailoring adjusts depth and emphasis; it does not remove governance or the method.
*Memory hook: Tailor the depth, keep the intent.*

## Practitioner scenario — proportionate tailoring

**Scenario:** A 200-person company with no EA practice needs a new customer onboarding capability delivered in four months. The CEO wants "full TOGAF, every phase, full documentation" because a consultant called it best practice. Onboarding handles identity documents, so security and regulatory compliance matter.

**Best answer:** Tailor the ADM to a capability-level architecture — lightweight Preliminary Phase and Phase A, focused B–D work on onboarding only, security woven through each phase, iterating as detail emerges — proportionate to the company's size and deadline.

**Why the others score less:** Running every phase at full depth regardless of deadline is rigid compliance, not best practice. Skipping architecture entirely leaves identity-document compliance ungoverned. Architecting the whole enterprise strategically first is the wrong level for the assignment and knowingly misses the deadline.

*Memory hook: Match the level to the assignment, tailor the depth, weave security through, iterate.*
