# BMad Agile Workflow Guide for the Homelab

This guide applies the installed BMad Method workflow to a personal homelab IaC hub covering infrastructure definitions, image pipelines, networking, hardware inventory, resource allocation, and GitOps.

## Operating rules

- **Use the lowest altitude that contains the blast radius.** Do not create an epic merely because several sessions are needed.
- **Use a fresh chat for each specialist and each story.** Sofia coordinates; she does not replace John, Sally, or Winston in their specialist roles.
- **Refine just in time.** Create thin epics first, then refine one epic and its stories when it is ready to start.
- **Keep infrastructure state in the repository.** Agent memory is not the source of truth for hardware or allocations.
- **Prefer deterministic checks over prose.** Validate schemas, inventory completeness, allocation invariants, and rollback requirements automatically.
- **Stop when intent, verification, and review are settled.** The optional steps below are not mandatory gates.
- Replace placeholders such as `<epic-name>` and `<story-id>` with actual ticket names or IDs.

### Choose the right entry point

| Work | Entry point |
|---|---|
| Typo, small configuration correction, or line edit | Direct edit; no skill |
| One bounded fix or feature | Amelia directly, or Sofia for a standalone backlog story |
| One cohesive multi-story capability | John (`prd-epic`), then Sofia |
| Two or more coupled capabilities, such as this homelab hub | John (`prd`) plus Winston (`arch-spine`), then Sofia |
| Multiple coupled initiatives | John (`prd-program`) plus Winston (`arch-enterprise`) |

The default initiative flow is:

```text
Project Context → Initiative PRD → Architecture Spine → Ticket Tree
→ Epic Inception → Refined Stories → Build → Review → Human Acceptance
→ Retrospective → Epic Closure
```

A requirement change loops back through **Sofia REPLAN**, not informal edits to future stories.

## 1. Establish repository context

- **Recommended agent:** BMad Project Context
- **Recommended skill:** `bmad-project-context`
- **Purpose:** Create a lean, verified `AGENTS.md` that gives every session the same rules and pointers.

**Example prompt**

> Set up AGENTS.md for this homelab. Keep it lean and verified. Cover read-only-by-default infrastructure work, authoritative inventory/network/allocation sources, required probe formats, validation commands, and pointers to repository standards. Show me the exact diff before writing.

**Done when:** `AGENTS.md` contains always-on policies and trigger-gated pointers, not copied documentation or a hardware inventory.

## 2. Clarify uncertain requirements or current state — optional

Skip this when the initiative's goals and constraints are already clear.

- **Recommended agent:** Mary, Business Analyst
- **Recommended skill:** `bmad-agent-analyst` for a brief; `bmad-deep-recon` for cited repository or technical research

**Example prompt**

> Create a concise brief for my homelab IaC hub. Clarify goals, non-goals, current constraints, operational risks, and the capabilities that need planning. Do not design the implementation.

For factual research instead:

> Research this repository and produce a cited summary of existing infrastructure definitions, validation gaps, and cross-component dependencies. Do not prescribe changes.

**Done when:** Open discovery questions are answered or explicitly recorded for the PRD.

## 3. Write the initiative PRD

- **Recommended agent:** John, Product Manager
- **Recommended skill:** `bmad-agent-pm` using `prd`
- **Purpose:** Define the product contract and cross-epic capabilities without specifying implementation details.

**Example prompt**

> Create an initiative PRD for the homelab IaC hub. Cover IaC, image pipelines, networking, hardware inventory, resource allocation and reallocation, and GitOps. Define non-goals, shared vocabulary, measurable OKRs, binary invariants, and a Capabilities Matrix mapped to cohesive epics. Defer implementation details.

**Done when:** The PRD defines the problem, outcomes, non-goals, shared rules, and an Epic Map with traceable `CAP-N`, `OKR-N`, and `INV-N` identifiers.

## 4. Define the architecture spine

- **Recommended agent:** Winston, System Architect
- **Recommended skill:** `bmad-agent-architect` using `arch-spine`
- **Purpose:** Settle system-wide ownership and contracts before slicing tickets.

**Example prompt**

> Create an architecture spine for the homelab PRD. Define source-of-truth boundaries for observed hardware, desired allocations, networking, IaC, and GitOps. Define cross-epic contracts, safety invariants, validation strategy, and ADRs for hard-to-reverse choices. Defer node-level implementation details.

**Done when:** Shared ownership, contracts, invariants, and validation seams are settled and linked to the PRD.

**UI exception:** Skip Sally for backend-only infrastructure. If a real dashboard or UI is introduced, use `bmad-agent-ux-designer` before slicing the relevant UI work.

## 5. Adopt the plan and create thin epics

- **Recommended agent:** Sofia, Product Owner
- **Recommended skill:** `bmad-agent-po`
- **Purpose:** Establish the ticket tree and preserve traceability from planning artifacts to work items.

**Example prompt**

> Adopt the initiative PRD and architecture spine. Set up the ticket tree, preserve CAP, OKR, and INV traceability, and split the initiative into thin cohesive epics with refined: false. Do not write detailed stories yet.

**Done when:** The initiative and epic containers exist, companion documents are adopted, and each epic represents a cohesive capability rather than a rollout phase.

## 6. Refine one epic just in time

- **Recommended agent:** Sofia, Product Owner
- **Recommended skill:** `bmad-agent-po`
- **Purpose:** Resolve epic-level product and technical questions before story slicing.

**Example prompt**

> Refine the hardware-inventory epic using the parent PRD and architecture spine. Identify any open product or architecture questions and pause for the required fresh specialist sessions before story slicing.

### Conditional specialist passes

Use John only when product questions remain:

- **Agent/skill:** John, `bmad-agent-pm` using `prd-epic`

> Create an epic PRD for hardware inventory. Preserve the parent requirements and define atomic EARS requirements, invariants, acceptance boundaries, and a chunky story map. Record any required parent changes.

Use Winston for shared contracts, migrations, or risky infrastructure changes:

- **Agent/skill:** Winston, `bmad-agent-architect` using `arch-epic` or `migration-plan`

> Create the technical design for GPU reallocation between nodes. Define state transitions, dependencies, validation, failure handling, rollback, and verification against the parent architecture.

**Done when:** The epic has settled requirements, relevant companions are linked, and no material product or architecture question remains open.

## 7. Slice and refine stories

- **Recommended agent:** Sofia, Product Owner
- **Recommended skill:** `bmad-agent-po`
- **Purpose:** Create verifiable, end-to-end story contracts.

**Example prompt**

> Plan the hardware-inventory epic's stories. Create chunky end-to-end stories with traceable requirements, invariants, and context paths. Write Refined Stories with atomic acceptance criteria and verification, including schema validation and failure cases.

**Done when:** Each ready story has a clear outcome, requirement coverage, binding invariants, context, and acceptance verification. Ticket summaries remain short; detailed acceptance criteria live in the Refined Story.

## 8. Check readiness before building

- **Recommended agent:** Sofia, Product Owner
- **Recommended skill:** `bmad-agent-po`
- **Purpose:** Select only refined, unblocked work.

**Example prompt**

> What's ready in the hardware-inventory epic? Show refined stories that are ready to start and list any blockers.

**Done when:** One story is selected for implementation, or an orchestration scope is explicitly selected.

## 9. Implement one story

- **Recommended agent:** Amelia, Developer
- **Recommended skill:** `bmad-agent-dev`
- **Session:** Start a fresh chat for the story.

**Example prompt**

> Build story 1.2. Follow its acceptance criteria, invariants, and linked architecture context. Keep infrastructure access read-only unless the story explicitly approves changes. Run all relevant validation, record acceptance proof and any NOT VERIFIED checks, and advance the story to built.

For several ready stories, use Amelia's orchestration instead of manually coordinating parallel edits:

> Orchestrate this epic. Build only ready stories, isolate independent workers, run integration verification and review, and report blocked items.

**Done when:** Implementation and verification evidence are recorded in the story result file and the ticket is `built`, not yet accepted as `done`.

## 10. Run independent review and address findings

- **Recommended agent:** Code Reviewer
- **Recommended skill:** `bmad-code-review` at `medium` depth by default

**Example prompt**

> Review story 1.2 and its result file at medium depth. Focus on schema compliance, allocation invariants, unsafe side effects, rollback coverage, and missing behavior tests. Report verified findings without changing ticket status.

If verified fixes are needed, return them to Amelia:

> Address the verified review findings for story 1.2, rerun the relevant checks, and update its result and review evidence.

Use `bmad-walkthrough` instead when the primary need is guided human understanding and sign-off rather than an automated defect review.

**Done when:** Required checks pass, review findings are resolved or explicitly deferred, and unrun checks are visibly marked `NOT VERIFIED`.

## 11. Accept the story and mark it done

- **Recommended agent:** Sofia, Product Owner
- **Recommended skill:** `bmad-agent-po`
- **Required actor:** Human acceptance or an authorized orchestrator

**Example prompt**

> Mark story 1.2 done. I have reviewed the implementation and accept its verification evidence.

**Done when:** The accepted story is marked `done`. Repeat steps 9–11 for the remaining ready stories.

## 12. Replan when requirements or constraints change — conditional

- **Recommended agent:** Sofia, Product Owner
- **Recommended skill:** `bmad-agent-po` using `REPLAN`

**Example prompt**

> REPLAN: the GPU is moving from server-a to server-b. Map the blast radius across the PRD, architecture, epics, and unstarted stories. Identify required specialist updates and re-slice only affected work.

**Done when:** Impacted specifications and tickets are reconciled, a dated decision is recorded, and invalidated work is refined, replaced, or dropped.

## 13. Retrospect and close the epic

Run the retrospective once all epic stories are built, done, or dropped.

- **Recommended agent:** Retrospective facilitator
- **Recommended skill:** `bmad-retrospective`

**Example prompt**

> Run an epic retrospective for hardware inventory. Use story results, reviews, and encountered friction to propose improvements to validation, AGENTS.md, and repository standards. Record the epic verdict and apply only approved changes.

Then let Sofia close the epic after acceptance is complete:

- **Recommended agent:** Sofia, Product Owner
- **Recommended skill:** `bmad-agent-po`

> Close the hardware-inventory epic now that its stories are done or dropped and its retrospective verdict is recorded.

**Done when:** The verdict is recorded, approved process improvements are applied, and Sofia closes the epic.

## 14. Continue with the next epic

- **Recommended agent:** Sofia, Product Owner
- **Recommended skill:** `bmad-agent-po`

**Example prompt**

> What's next? Show the next ready epic or story and any blockers.

Return to step 6 for the next thin epic. Do not refine every epic up front.

## 15. Add a custom skill or agent only after a proven recurring gap — optional

This is not part of the default delivery flow.

- **Recommended agent:** Smithy, Toolsmith
- **Recommended skill:** `bmad-toolsmith`, followed by `bmad-eval`

**Example prompt**

> A repeated hardware-probing workflow still produces inconsistent results despite AGENTS.md and automated validation. Assess whether a plain skill is sufficient and build the smallest solution with deterministic scripts and tests. Do not create a memory agent for shared hardware state.

Then evaluate it:

> Design and run evals comparing this skill with the existing workflow for probe completeness, schema compliance, consistency, and safety.

**Done when:** Evidence shows the customization improves a repeated workflow without replacing repository-owned state or deterministic validation.

## Homelab-specific definition of done

For infrastructure stories, acceptance evidence should normally demonstrate:

- Required hardware or network fields are present and schema-valid.
- Observed state and desired state remain distinguishable.
- Node, device, address, and allocation references are unambiguous.
- Resource-capacity and duplicate-allocation checks pass.
- Cross-file and cross-epic invariants remain intact.
- Changes have appropriate dry-run, migration, and rollback evidence.
- No real infrastructure mutation occurred without explicit story authorization.
- Every unrun external or destructive check is marked `NOT VERIFIED`.
