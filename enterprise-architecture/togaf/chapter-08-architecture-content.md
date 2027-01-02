# Job spec, not the hire: TOGAF architecture content

*Based on Foundation Study Guide Chapter 8, Architecture Content.*

## Quick summary — key points to remember

The one idea this chapter tests: **architecture content is organised for reuse — deliverables contain artifacts, artifacts describe building blocks.**

- **Architecture Content Framework** — a structured model for architecture content: metamodel, artifacts and deliverables, so content is consistent and reusable. It supports the ADM; it does not replace it.
- **Metamodel** — defines the types of architecture entities and the relationships between them.
- **Architecture Building Block (ABB)** — what is needed: required functionality, interfaces and interoperability, technology-aware but **no product or vendor named**. ABBs direct and guide SBBs, and are mainly shaped in Phases B–D.
- **Solution Building Block (SBB)** — with what: the actual product, component or **custom build** that implements an ABB. Product/vendor-aware, procured or developed, selected around Phases E–F and built under Phase G.
- **Deliverable** — a formal, contractually specified work product, agreed and signed off by stakeholders.
- **Artifact** — a catalog, matrix or diagram describing one aspect of the architecture, inside a deliverable.
- **Enterprise Continuum** — a classification scheme from generic to organisation-specific. The Architecture Continuum holds ABBs; the Solutions Continuum holds SBBs.
- **Architecture Repository** — where architecture assets are stored and governed, including the Governance Log.

## ABB vs SBB — in detail

### Architecture Building Block (ABB)
The job spec. It states required functionality and interfaces without naming who or what fills the role. Example: "Customer identity service: must authenticate customers, support MFA, expose standard APIs, handle 10,000 concurrent users." No product named — that is an ABB, even though it is detailed and measurable. Trap: a specification without a product is still an ABB, not an SBB.

### Solution Building Block (SBB)
The hire. The actual implementation chosen to realise an ABB: a named product such as Salesforce Sales Cloud configured for the sales process, a component, or a custom-built in-house application. Trap: SBBs are not off-the-shelf only — custom builds count. A COTS product is one kind of SBB, not the definition of one.

### The relationship
Many-to-many: one ABB can be realised by several SBBs, and one SBB can realise several ABBs. ABBs guide SBBs, never the reverse. Building blocks earn their keep through **reuse** of architecture and solution components across the enterprise.

## Viewpoint, view and model kind

- **Viewpoint** — a specification of the conventions for constructing and using a view: the perspective, concerns and notation to use. The template.
- **View** — a representation of the architecture from the perspective of a related set of concerns: what a stakeholder actually sees. The picture produced.
- **Model kind** — a type of model, defined by its conventions, for representing an aspect of the architecture, such as a process model or data model type.
- A viewpoint specifies how to construct a view and may use one or more model kinds. Different stakeholders have different concerns, so the architecture is presented through views tailored to those concerns.

## Deliverables by phase — which deliverable, from which phase, for what decision

- **Phase A:** Architecture Vision (the aspirational picture) and the approved **Statement of Architecture Work** (scope, approach, schedule — the permission to proceed).
- **Phases B–D:** **Architecture Definition Document** (baseline to target, domain by domain, with gap analysis), **Architecture Requirements Specification** (what the implementation must satisfy), and candidate **Architecture Roadmap** components.
- **Phases E–F:** the Roadmap becomes complete — work packages, Transition Architectures, sequencing — plus the Implementation and Migration Plan in F. The Roadmap is built incrementally from B onwards, not invented in E.
- **Phase G:** **Architecture Contract** governs implementation; compliance is assessed against it.
- **Phase H:** change is managed — Architecture Change Requests and compliance assessments feed the next cycle.

### The two traps
- **Deliverable vs artifact:** the signed-off pack is the deliverable; a catalog, matrix or diagram inside it is an artifact.
- **Statement vs Contract:** the Statement of Architecture Work (Phase A) starts the architecture work; the Architecture Contract (Phase G) controls building it.
- **Definition vs Requirements Specification:** the Definition Document describes the architecture; the Requirements Specification states what must be satisfied.

## Memory hooks

- **ABB is the job spec, SBB is who or what you hire to do the job.**
- **Signed-off pack = deliverable; a diagram inside it = artifact.**
- **Continuum = how it's classified; Repository = where it lives.**
- **Viewpoint is the camera settings, view is the photo, model kind is the type of photo.**
- **Vision = where, Statement = the agreed job. Statement starts it, Contract controls building it.**

## Practitioner insight

Naming a product too early collapses architecture into procurement. Keeping the ABB product-free through Phases B–D preserves genuine choice in E–F — buy, build or reuse — and makes the eventual SBB selection defensible against stated requirements rather than vendor preference. The discipline is sequence: specify the capability, then select the implementation, then govern it under contract in Phase G.
