# Personal Operating System (Personal OS)

## Project Brief & AI-Assisted Development Learning Plan

**Status:** Revised project charter  
**Purpose:** Use a Personal Operating System project to practice thoughtful software design and effective AI-assisted development while building useful software incrementally.

---

## 1. Executive summary

The project is a **Personal Operating System (Personal OS)**: a personal application that can grow by adding useful capabilities over time.

The product is a practical setting for learning to design software with meaningful components, clear responsibilities, and changeable boundaries. The engineering learning outcome is central: become better at reasoning about systems and directing AI-assisted work while retaining understanding, judgment, and ownership.

Dart and Flutter are the current tools. The design principles and skills should transfer to other languages and platforms.

The learning approach should be deliberately incremental. **Start with one AI coding agent and a simple, understandable workflow.** Introduce more advanced techniques—such as MCP integrations, specialized agents, parallel execution, and automated workflows—only when there is a concrete use case and the fundamentals are working reliably.

The project does not require AI-powered product features, paid model APIs, or paid infrastructure. AI is primarily a development tool.

### Guiding principle

> Build the product to learn how to engineer systems with AI, not merely to have AI generate an application.

---

## 2. Product vision

### 2.1 The problem

Personal information and commitments are often fragmented across task managers, calendars, notes, documents, and spreadsheets.

Goals, projects, tasks, time, and reference information are related, but many tools treat them as separate records. The Personal OS explores whether a coherent model can make important parts of personal life easier to organize and reason about.

### 2.2 Product concept

The application should eventually let a user:

- Define goals and longer-term outcomes.
- Organize work toward those outcomes into projects.
- Break projects into actionable tasks and milestones.
- Represent dependencies between tasks.
- Schedule work and manage calendar commitments.
- Attach notes, links, and files to relevant items.
- Record completed work and, where useful, time spent.
- Review progress and identify blocked, overdue, or changing commitments.

Relationships should exist because they provide real value, not merely to make the data model more sophisticated.

### 2.3 Example scenario

A user creates a goal: **Learn backend development**.

They create a project called **Build a small backend service** and connect it to that goal. The project contains tasks and milestones. Some tasks depend on others. A task can be scheduled, have learning resources attached, and record actual time spent.

The application should make it possible to understand what is blocked, what has been completed, and how changes affect the overall project.

### 2.4 Product principles

- **Personal-first:** Optimize the first version for one person's use.
- **Start small:** Build one useful end-to-end workflow before expanding.
- **Connected, not cluttered:** Model relationships only when they provide value.
- **Explicit behavior:** Important rules and calculations should be understandable and testable.
- **User control:** The user remains in control of data and decisions.
- **Incremental complexity:** Add capabilities only when their value and requirements are understood.
- **Local-first where practical:** The application should be useful without paid services or a mandatory online account.
- **Maintainability over novelty:** Prefer understandable engineering decisions over fashionable architecture.

### 2.5 What the project is not initially

The first version is not intended to be:

- A tracker for every human activity.
- A social network or collaboration suite.
- A replacement for every specialized application.
- An AI assistant that makes decisions on the user's behalf.
- A distributed, multi-user platform.
- A showcase for every interesting technology.

Technical experiments are welcome, but they should be identified as learning experiments rather than disguised as product requirements.

---

## 3. Scope: start with one small workflow

The full Personal OS vision is intentionally broad. It is **not** the initial implementation scope.

The first feature is a deliberately small system-design exercise around two related concepts: Goals and Tasks. A Goal owns many Tasks. The initial capability is CRUD for both, with local persistence as the first implementation.

The focus is on core models, invariants, boundaries, and simple contracts—not UI or a complete product workflow. Design enough to start implementing a useful slice, then learn from the code and refine the design.

### Scope rules

Before adding a feature, ask:

1. What user problem does it solve?
2. Is it required for the current milestone?
3. Which existing concepts or rules does it affect?
4. What complexity does it introduce?
5. How will its behavior be verified?

Do not add a feature solely because it is technically interesting. If the main purpose is learning a technology, label it as an experiment and keep it separate from product scope.

---

## 4. Primary learning mission

The central objective is to become an engineer who can turn an ambiguous product problem into a maintainable software system while directing AI tools effectively.

The target is not simply to write better prompts. It is to develop judgment across the complete development lifecycle.

### 4.1 Core skills

#### Problem analysis and requirements

Practice:

- Identifying the real problem behind a request.
- Separating facts, assumptions, constraints, and open questions.
- Asking useful clarification questions.
- Identifying edge cases and failure modes.
- Writing functional and non-functional requirements.
- Defining business rules and testable acceptance criteria.

#### Task decomposition and planning

Practice breaking work into bounded tasks with:

- Clear scope and expected output.
- Known dependencies.
- Relevant context.
- Defined completion criteria.
- A practical verification approach.

#### Architecture and domain modeling

Practice:

- Identifying domain concepts and relationships.
- Defining invariants and state transitions.
- Comparing alternative designs and trade-offs.
- Separating domain behavior from UI and infrastructure.
- Considering persistence, data integrity, migrations, and testability.
- Recording important decisions and their rationale.

#### Context engineering

Learn to provide an AI agent with the right information at the right time and scope.

Start with a small set of useful project documents. As the project grows, experiment with:

- Repository-level instructions.
- Feature specifications.
- Architecture documentation and decision records.
- Coding and testing conventions.
- Module-specific guidance.
- Reusable agent skills.

The objective is useful, consistent context—not the largest possible collection of instructions.

#### Implementation supervision and code review

Practice:

- Giving the agent bounded implementation tasks.
- Reviewing plans before risky changes.
- Inspecting diffs and understanding changed files.
- Challenging assumptions and unnecessary complexity.
- Checking whether generated code fits the existing architecture.
- Verifying behavior independently.

#### Testing, debugging, and failure analysis

Practice:

- Deriving tests from requirements rather than implementation details.
- Testing boundaries, invalid states, and failure scenarios.
- Reproducing bugs from reports and logs.
- Investigating root causes instead of treating symptoms.
- Debugging integration problems.
- Reviewing agent-generated fixes critically.

#### Reflection and improvement

After meaningful work, identify:

- What the agent misunderstood.
- What context was missing or misleading.
- Whether the task was too broad.
- What caused rework.
- Which tests would have caught the problem earlier.
- What should change in the workflow.

---

## 5. AI-assisted development approach

### 5.1 Starting point: one agent

Begin with **one AI coding agent** and a straightforward collaboration model.

The agent can help with analysis, requirements, design exploration, planning, implementation, testing, and review. These are different responsibilities, but they do not require separate agents at the beginning.

A typical workflow:

1. Explain the problem and intended outcome.
2. Ask the agent to identify ambiguity and ask questions.
3. Agree on requirements and acceptance criteria.
4. Explore design options and discuss trade-offs.
5. Approve a bounded implementation plan.
6. Let the agent implement a small increment.
7. Review the diff and ask for explanations where needed.
8. Run tests and other checks.
9. Verify acceptance criteria independently.
10. Record lessons and update relevant documentation.

Use the simplest workflow that produces reliable results. Avoid introducing agent roles, automation, or orchestration for their own sake.

### 5.2 Human and agent responsibilities

The developer remains responsible for product direction and engineering decisions.

| Activity | Developer | AI agent |
|---|---|---|
| Discovery | Explains intent and constraints | Finds ambiguity and asks questions |
| Requirements | Approves expected behavior | Drafts requirements and acceptance criteria |
| Architecture | Understands trade-offs and decides | Proposes alternatives and risks |
| Planning | Approves scope and sequence | Decomposes work and identifies dependencies |
| Implementation | Sets boundaries and reviews changes | Implements bounded tasks |
| Testing | Decides what evidence is sufficient | Proposes and creates tests |
| Debugging | Validates diagnosis and fix | Investigates evidence and proposes causes |
| Review | Makes final judgment | Challenges code and assumptions |
| Retrospective | Chooses process improvements | Summarizes failure patterns and lessons |

### 5.3 Collaboration rules

1. Do not delegate a vague feature with a one-line prompt.
2. Ask the agent to expose assumptions and uncertainty.
3. Agree on acceptance criteria before substantial implementation.
4. Keep implementation tasks small enough to review.
5. Inspect changes rather than relying only on summaries.
6. Ask for changed files, decisions, tests, and remaining risks.
7. Verify important behavior independently.
8. Keep requirements and architecture decisions under human control.
9. Do not allow generated documentation to silently redefine product scope.
10. Do not accept a technical decision solely because the agent recommends it.

### 5.4 Gradual introduction of advanced capabilities

Advanced tooling should be introduced progressively, based on actual needs.

**Possible future experiments:**

- **MCP:** Connect agents to external tools or data sources when a workflow genuinely benefits from that access.
- **Specialized agents:** Separate analyst, architect, implementer, test designer, or reviewer responsibilities when one agent becomes difficult to manage.
- **Parallel execution:** Use multiple agents or isolated worktrees when tasks have clear boundaries and interfaces.
- **Agent skills:** Create reusable procedures for recurring tasks.
- **Automated workflows:** Introduce scripts, CI checks, and agent-triggered workflows when repetition justifies automation.
- **Model comparison:** Compare models on the same bounded task to understand differences in quality, speed, and cost.

These are optional learning opportunities, not commitments or prerequisites.

**Rule:** Introduce one new capability at a time, define what it is expected to improve, and evaluate whether it actually helps.

---

## 6. Development lifecycle

Use this lifecycle for meaningful features. Small changes may use a lighter version.

### Phase 1 — Discovery

**Goal:** Understand the problem and boundaries.

Activities:

- Describe the user problem.
- Identify scenarios and constraints.
- Ask the agent to find ambiguity and missing information.
- Explore alternative interpretations.
- Identify out-of-scope behavior.

**Outputs:** Problem statement, assumptions, open questions, scenarios.

### Phase 2 — Requirements

**Goal:** Define observable behavior.

Activities:

- Define functional and non-functional requirements.
- Specify business rules.
- Write acceptance criteria.
- Cover error, empty, boundary, and unusual states.
- Resolve important contradictions.

**Outputs:** Approved feature specification.

### Phase 3 — Design and architecture

**Goal:** Understand the concepts and select an appropriate approach.

Activities:

- Identify entities, relationships, and invariants.
- Consider state transitions.
- Compare alternative designs.
- Evaluate complexity, maintainability, and reversibility.
- Record important decisions.

**Outputs:** Design proposal and relevant architecture decision records.

### Phase 4 — Task decomposition

**Goal:** Create a reviewable implementation plan.

Activities:

- Break the work into small tasks.
- Identify dependencies and integration points.
- Define interfaces where necessary.
- Specify how each task will be verified.

**Outputs:** Ordered task plan with completion criteria.

### Phase 5 — Implementation

**Goal:** Implement approved behavior incrementally.

Activities:

- Supply relevant project and feature context.
- Limit the agent's scope.
- Review plans before broad or risky changes.
- Inspect diffs regularly.
- Keep tests and documentation aligned.
- Integrate small increments.

**Outputs:** Working code, tests, and updated documentation.

### Phase 6 — Verification and debugging

**Goal:** Establish evidence that the implementation works.

Activities:

- Run automated checks.
- Review acceptance criteria individually.
- Test edge cases and failure scenarios.
- Investigate defects and root causes.
- Ask for independent criticism of the change.
- Record unresolved risks.

**Outputs:** Verification results and accepted change or follow-up work.

### Phase 7 — Retrospective

**Goal:** Improve both the product and development process.

Activities:

- Compare planned and actual work.
- Identify rework and its causes.
- Assess agent instruction quality.
- Identify missing or redundant context.
- Evaluate whether decomposition was effective.
- Choose one or two specific improvements.

**Outputs:** Short retrospective and actionable process improvements.

---

## 7. Repository context and documentation

Treat agent context as maintained engineering documentation, not a prompt dump.

Start with a minimal structure. Add files when there is a clear reason to maintain them.

An illustrative future structure:

```text
project/
├── AGENTS.md
├── README.md
├── docs/
│   ├── product/
│   │   ├── vision.md
│   │   └── requirements/
│   ├── architecture/
│   │   ├── overview.md
│   │   └── decisions/
│   ├── development/
│   │   ├── workflow.md
│   │   └── testing-strategy.md
│   └── plans/
├── lib/
└── test/
```

Do not create every directory or document immediately.

### Suggested responsibilities

| Artifact | Purpose |
|---|---|
| `AGENTS.md` | Stable repository-wide instructions and essential commands |
| Product vision | Explains the product's purpose and boundaries |
| Feature requirements | Defines approved behavior and acceptance criteria |
| Architecture overview | Explains major boundaries and interactions |
| ADRs | Records important decisions, alternatives, and rationale |
| Development conventions | Captures code and contribution conventions |
| Testing strategy | Defines verification expectations |
| Task brief | Supplies the scope and context for one implementation task |

Keep instructions concise and avoid duplicating the same rules in several places.

---

## 8. Deliberate learning exercises

The project should include exercises that make learning intentional rather than incidental.

| Exercise | What to do | Skill developed |
|---|---|---|
| Ambiguous brief | Give the agent an incomplete feature description | Requirements discovery |
| Assumption audit | Ask the agent to list its assumptions | Critical thinking |
| Alternative designs | Compare multiple approaches | Architectural reasoning |
| Acceptance-first | Define criteria before implementation | Requirements quality |
| Adversarial scenarios | Search for edge cases and conflicting states | Analytical depth |
| Debugging exercise | Provide a bug report and investigate its root cause | Debugging |
| Independent review | Ask the agent to challenge a completed change | Quality control |
| Context experiment | Compare results with different relevant context | Context engineering |
| Change-impact analysis | Change a domain rule and map affected areas | Systems thinking |
| Retrospective | Analyze rework and improve the workflow | Continuous improvement |

### 8.1 Advanced exercises — introduce later

When the basic workflow is reliable, experiment with:

- MCP integrations for a specific development workflow.
- A second agent acting as an independent reviewer.
- Specialized agents with distinct responsibilities.
- Parallel implementation of tasks with agreed contracts.
- Model comparisons on identical tasks.
- Reusable agent skills and automated workflows.

Do not start these exercises simply to use more tools. Each should answer a concrete question about effectiveness.

---

## 9. Measuring learning progress

Measure engineering capability, not code volume or the number of agent calls.

After each substantial feature, record a short assessment.

### 9.1 Feature-level reflection

Ask:

- Could I explain the problem and expected behavior without the agent?
- Did I identify important edge cases?
- Could I explain why the chosen design was appropriate?
- Do I understand the important parts of the generated code?
- Could I identify defects in the implementation?
- Was the task decomposition effective?
- Did the context files help or create confusion?
- What caused rework?

### 9.2 Suggested indicators

Track these qualitatively at first. Avoid creating a complex measurement system before there is enough data.

| Indicator | What it tells you |
|---|---|
| Agent misunderstanding | Whether instructions and context were clear |
| Rework | Whether discovery, planning, or implementation was effective |
| Defects found during review | Whether verification is catching problems |
| Unexplained code | Whether you understand the generated implementation |
| Acceptance criteria coverage | Whether delivered behavior matches requirements |
| Debugging effectiveness | Whether you can investigate failures systematically |
| Independence | Whether you can reason about the system without relying on the agent |

The desired direction is fewer avoidable misunderstandings and less rework, stronger technical explanations, and increasing independence.

---

## 10. Technical learning through the product

The product should provide opportunities to expand beyond client-side Flutter development, but technical complexity should follow product needs.

Potential areas to explore progressively:

- Domain modeling and database design.
- Local persistence and data migrations.
- API design and backend development.
- Authentication and authorization.
- Transactions and data integrity.
- Background processing.
- Search and performance.
- Logging, monitoring, and error handling.
- Backup, export, and data portability.
- Synchronization and conflict resolution.

These are potential learning areas, not a required technology checklist.

Dart and Flutter are the current implementation tools. The overall architecture is intentionally undecided and will be selected in a separate scope. For the first feature, begin by designing core models, boundaries, and simple contracts without requiring a particular architecture.

Use abstractions where they create a meaningful seam. The first persistence implementation will be local; a future implementation should be able to satisfy the same contract so storage-specific changes remain localized. The contract must make behavior clear enough for implementations to be interchangeable. Combining sources of truth, backup, replication, synchronization, and conflict handling are future concerns, not current design requirements.

“Good” or “ideal” code means clear, understandable design that handles known needs and makes likely changes local. SOLID, GRASP, and GoF patterns are tools for reasoning about design problems, not a checklist or a reason to add speculative abstractions.

The project should follow a zero-budget approach where practical. Prefer local, free, or open-source tools. Do not introduce paid dependencies without understanding and approving their alternatives and ongoing costs.

---

## 11. Suggested roadmap

This roadmap describes learning stages rather than a fixed feature commitment.

### Stage 0 — Discovery and first milestone

- Refine the primary user problem.
- Select one small end-to-end workflow.
- Define what is explicitly excluded.
- Write initial acceptance criteria.
- Identify the riskiest assumptions.

**Learning emphasis:** Problem framing, clarification, scope discipline.

### Stage 1 — Minimal development foundation

- Create the repository.
- Choose the initial client and persistence approach.
- Establish basic project instructions for one agent.
- Set up formatting, analysis, and tests.
- Implement the first small workflow.

**Learning emphasis:** Working effectively with one agent, task decomposition, code review, verification.

### Stage 2 — Improve the basic AI workflow

- Refine task briefs and repository context.
- Practice design alternatives and assumption audits.
- Introduce debugging and adversarial review exercises.
- Track misunderstandings and rework.
- Improve the workflow based on evidence.

**Learning emphasis:** Context engineering, critical review, debugging, engineering independence.

### Stage 3 — Expand the product carefully

- Add another domain only when justified.
- Define cross-domain rules and relationships.
- Introduce history or dependencies where useful.
- Test the impact of changes across the system.

**Learning emphasis:** Domain modeling, integration, regression testing.

### Stage 4 — Explore advanced AI development

Select experiments based on actual needs:

- MCP integrations.
- Specialized agents.
- Parallel execution and worktrees.
- Reusable skills.
- Model comparisons.
- Automated development workflows.

Evaluate each experiment against the simpler one-agent baseline.

**Learning emphasis:** Tool selection, orchestration, automation, workflow evaluation.

### Stage 5 — Robustness and future evolution

Potential product improvements:

- Data validation and migrations.
- Error recovery.
- Accessibility and responsive UI.
- Performance.
- Backup and export.
- Accounts and synchronization, if genuinely needed.
- Conflict resolution and collaboration, only if the product evolves in that direction.

**Learning emphasis:** Quality attributes, security, distributed systems, and maintainability.

---

## 12. Risks and countermeasures

| Risk | Countermeasure |
|---|---|
| Product scope becomes enormous | Keep the first milestone to one useful workflow |
| Too much tooling too early | Start with one agent and introduce one capability at a time |
| Agent output is accepted blindly | Inspect diffs and verify behavior independently |
| Superficial understanding | Explain important code and decisions in your own words |
| Weak debugging skills | Include deliberate root-cause analysis exercises |
| Context becomes bloated or contradictory | Maintain a small, clear source of truth |
| Premature architecture | Prefer reversible decisions and concrete requirements |
| Parallel work creates integration problems | Introduce it only after contracts and boundaries are clear |
| Learning becomes difficult to assess | Use short feature retrospectives and qualitative indicators |
| Technical experiments distract from the product | Separate learning experiments from product requirements |

---

## 13. Decisions intentionally left open

These should be resolved when they become necessary for the next implementation slice:

- Exact fields and invariants for Goal and Task.
- Behavior of deleting a Goal that owns Tasks.
- The smallest useful contracts for CRUD and persistence.
- Initial local persistence implementation.
- Overall application architecture and state management.
- How future persistence implementations may work together.
- UI direction and feature interactions.
- Testing approach and distribution.
- Future AI tooling and integrations.

Do not resolve future concerns before a concrete requirement makes them relevant.

---

## 14. Immediate next steps

The next activity is to design and implement the first small Goal–Task slice.

1. Identify the minimum model rules needed for Goal and Task.
2. Propose simple contracts for CRUD and local persistence.
3. Discuss alternatives and trade-offs where a decision matters.
4. Implement a bounded slice and review the changes together.
5. Use what the implementation teaches us to choose the next slice.

Keep context and planning small enough to support implementation rather than postpone it.

---

## 15. Definition of success

### Product success

The application:

- Solves a coherent personal organization problem.
- Has understandable and consistent behavior.
- Preserves data correctly.
- Is testable and maintainable.
- Can grow without unnecessary architectural constraints.
- Does not depend on paid AI APIs or mandatory paid infrastructure.

### Learning success

The developer becomes demonstrably better at:

- Turning vague ideas into clear requirements.
- Asking high-value clarification questions.
- Modeling domains and evaluating architecture.
- Decomposing work into bounded tasks.
- Providing effective context to AI agents.
- Supervising and reviewing generated code.
- Testing and debugging systematically.
- Evaluating when advanced AI tools are genuinely useful.
- Explaining and defending the resulting system.

A successful project is not one in which AI writes the most code. It is one in which the developer can reliably direct AI-assisted work, understand the result, and make sound engineering decisions.

---

## 16. Final principle

**Start with one agent. Build one small, useful workflow. Learn to direct and verify the work. Expand the tooling only when a real need appears.**

Every meaningful feature should provide two outcomes:

1. A useful increment to the Personal Operating System.
2. A deliberate opportunity to improve engineering judgment and AI-assisted development skills.

The product is the environment in which those skills are practiced.
