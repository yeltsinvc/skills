# Deep review — optional multi-agent fan-out

For substantial or high-stakes evaluations (a production-bound platform, a regulated system, a tender deliverable), a single pass has blind spots. Fanning out independent reviewers per group of dimensions and then synthesizing catches more and produces a more defensible report. Use this only when the stakes justify the extra cost — a quick "what should I host this on" doesn't need it.

## When to fan out
- The app handles sensitive/regulated data or is going to real production traffic.
- The user explicitly wants a thorough/exhaustive review, or it's a formal deliverable.
- The system is large enough that one reviewer would skim.

For a quick recommendation or an MVP, just do the five-step process inline.

## Pattern

Group the 12 dimensions into ~4 independent lenses so each reviewer goes deep without overlapping too much:

1. **Security & identity** — perimeter, security, identity & access (dimensions 2, 4, 5).
2. **Resilience & operations** — resilience/DR, observability, operations/lifecycle (6, 7, 12).
3. **Data & compliance** — data layer, compliance/governance (3, 10).
4. **Delivery, scale & cost** — compute, delivery/CI-CD, scalability, cost (1, 8, 9, 11).

Give each lens the same inputs: the app profile, the diagram/description, and any constraint documents to read. Ask each for structured findings: `strengths`, `gaps` (with `title`, `severity` critical/major/minor, `detail`, `recommendation`), and `answers` to any explicit open questions in its domain.

Run the four lenses **in parallel**, then a **synthesis** step that consolidates: de-duplicate gaps that several lenses raise, sort by severity, reconcile any conflicting advice, and write the final report using `output-template.md`.

If orchestration tooling is available (e.g., a Workflow tool or parallel subagents), use it: a `parallel` barrier over the four lenses, then one synthesis agent. Pass each lens a schema so findings come back structured and mergeable. If a lens fails, note it explicitly in the report and ensure its dimensions are covered by an adjacent lens rather than silently dropped.

## Quality bar for the synthesis
- One consolidated **prioritized gap table**, de-duplicated across lenses.
- Explicit **answers** to every open question the user posed (e.g., annotations on a diagram).
- A **target architecture** and a **roadmap** in horizons.
- Honest notes on any lens that failed or any dimension left uncertain — never present partial coverage as complete.

This mirrors the broader principle: independent perspectives plus an adversarial/synthesis pass beat a single confident draft.
