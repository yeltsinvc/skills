---
name: infra-architect
description: >-
  Evaluate and recommend the best-fit infrastructure for ANY application,
  whether greenfield (before launch) or already in development/production.
  Provider-agnostic: matches the architecture to the app's type, stage, scale,
  data sensitivity and constraints instead of prescribing one fixed stack.
  Use this skill whenever the user asks "what infrastructure / hosting / cloud
  should I use", wants an architecture or infra review, shares an architecture
  diagram (draw.io, mermaid, boxes-and-arrows) for evaluation, is preparing to
  deploy or launch an app, asks whether their setup is production-ready, or
  raises infra concerns like scalability, high availability, disaster recovery,
  security hardening, CI/CD, observability, cost, data residency or vendor
  lock-in — even if they never say the word "infrastructure". Trigger it for
  "is this ready for production", "how should I host this", "review my
  architecture", "what's missing in my setup", or "design the infra for X".
---

# Infra Architect

Evaluate an application's infrastructure and recommend the best-fit setup for **its** type, stage and constraints — not a one-size-fits-all stack. The same method works two ways:

- **Greenfield (design mode)** — there is no infra yet. Output a recommended target architecture, hosting choice and build order.
- **Existing (review mode)** — there is a diagram, a running system, or a description. Output strengths, prioritized gaps, a target architecture and a roadmap.

The core idea: **right-size to the app**. A marketing site, a SaaS API, a regulated health platform and an ML inference service need very different infrastructure. Over-engineering an MVP wastes money and time; under-engineering a scaling product causes outages and breaches. Your job is to find the appropriate point on that spectrum and justify it.

## Process

Work through these five steps. Don't skip profiling — every recommendation depends on it.

### 1. Profile the application

Gather (from the user, the codebase, or the diagram) enough to classify the app. If something critical is unknown, ask — but infer sensible defaults rather than blocking. Capture:

- **What it does** and its **archetype** (see `references/archetypes.md`).
- **Stage**: prototype/MVP, growth, scale, or enterprise/regulated. This sets how much infrastructure is *appropriate*.
- **Scale signals**: expected users/RPS, data volume, traffic shape (steady, spiky, batch), geography of users.
- **Data sensitivity**: PII, health/financial, regulated, or public. Drives security, compliance and residency.
- **Constraints**: budget, team ops capacity, existing contracts/clouds, latency needs, compliance regime, data-residency/sovereignty requirements, lock-in tolerance.
- **Tech**: languages, frameworks, statefulness, existing dependencies (a DB, a queue, etc.).

When reviewing a diagram or repo, read it first and restate what you see before judging it — this catches misreadings and shows the user you understood their system.

### 2. Classify the archetype

Match the app to one or more archetypes in `references/archetypes.md` (static site, SPA+API, server-rendered monolith, microservices, realtime, mobile/BaaS backend, data/analytics, ML/AI, batch/jobs, internal tool, regulated platform). The archetype + stage together point to a small set of appropriate infrastructure patterns. **Read `references/archetypes.md`** for the recommended patterns and hosting families per archetype.

### 3. Evaluate across the dimensions

Go through the evaluation framework in `references/dimensions.md` — twelve dimensions from compute and networking to compliance and cost. For each, note what's present, what's missing, and the severity of any gap. **Read `references/dimensions.md`** for the full checklist, the "what good looks like" signals per stage, and common gaps to look for.

Calibrate severity to the stage: a missing WAF is critical for a public PII platform but irrelevant for a static docs site; no multi-region DR is fine for an MVP but a real gap at scale. Always tie a gap to a concrete consequence (an outage mode, a breach vector, a compliance breach, a runaway bill), not to a generic "best practice".

### 4. Map to best-fit infrastructure

Combine archetype + stage + constraints into a concrete recommendation:

- **Hosting family**: hyperscaler (AWS/GCP/Azure), sovereign/regional (OVH, Scaleway, Hetzner, Outscale…), app platform/PaaS (Vercel, Netlify, Render, Fly.io, Railway, Cloudflare…), or self-managed/on-prem. Decision drivers and trade-offs are in `references/archetypes.md`.
- **Target components by zone**: edge/perimeter, application, data, delivery, observability, security-transverse.
- **Managed vs self-hosted** for each stateful component — default to managed unless scale/cost/control/compliance justifies self-hosting, and say why.

Bias toward the **simplest setup that meets the requirements**, and call out explicitly what you are deliberately *not* adding yet and at what trigger it becomes worthwhile (e.g., "single region until you have paying EU customers; add a second region for DR when revenue justifies the cost"). This honesty is more valuable than a maximal architecture.

### 5. Produce the deliverable

Write the report using the structure in `references/output-template.md`. **Read `references/output-template.md`** for the exact template (it differs slightly for greenfield vs review). The deliverable always ends with **prioritized, actionable** items and the **open decisions** the user still needs to make — never a vague wall of advice.

For substantial or high-stakes reviews, consider fanning out: evaluate several dimensions in parallel (e.g., security, resilience, data/compliance, delivery/cost) with independent agents, then synthesize and de-duplicate. This catches more and reduces single-pass blind spots. See `references/deep-review.md` for the fan-out pattern.

## What good output looks like

- **Specific to this app**, not a generic checklist. The reader should feel you understood their system.
- **Prioritized**: critical gaps (security/compliance/data-loss/outage) first, then majeur, then nice-to-have.
- **Justified**: every recommendation names the consequence it prevents or the requirement it meets.
- **Honest about trade-offs**: cost vs resilience, managed vs control, simplicity vs flexibility, lock-in vs convenience.
- **Right-sized**: appropriate to the stage. Don't prescribe Kubernetes for a three-user internal tool, or a single VM for a regulated platform.
- **Actionable**: ends with a build order (greenfield) or a roadmap in horizons (review), plus the decisions the user must still make.

## Reference files

- `references/archetypes.md` — app archetype → recommended infra patterns, plus hosting families and how to choose between them. Read in step 2 and 4.
- `references/dimensions.md` — the 12-dimension evaluation framework with per-stage "good" signals and common gaps. Read in step 3.
- `references/output-template.md` — report templates for greenfield (design) and existing (review) modes. Read in step 5.
- `references/deep-review.md` — optional multi-agent fan-out pattern for thorough/high-stakes reviews.
