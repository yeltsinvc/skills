# Output templates

Two modes. Pick by situation. Both are Markdown, both end with prioritized actions and the open decisions the user still owns. Keep prose tight — tables and bullets over paragraphs. Write in the user's working language.

---

## Mode A — Review (an existing diagram, system, or description)

```markdown
# Infrastructure evaluation — <app / project name>

## 1. App profile
- **Archetype**: <primary, + secondary if any>
- **Stage**: <MVP / growth / scale / enterprise-regulated>
- **Scale & data**: <users/RPS, data volume, sensitivity, geography>
- **Key constraints**: <budget, ops capacity, residency/compliance, existing cloud/contracts, lock-in tolerance>

## 2. Verdict
<2-4 sentences. Honest and nuanced: solid base but incomplete / production-ready / over-engineered for the stage / etc. Name the single biggest thing to address.>

## 3. Strengths
- <what's genuinely good — don't pad, but acknowledge sound choices>

## 4. Prioritized gaps
| Priority | Gap | Dimension | Consequence | Recommendation |
|---|---|---|---|---|
| Critical | … | … | <outage/breach/compliance/cost> | … |
| Major | … | … | … | … |
| Minor | … | … | … | … |
<Sort critical → major → minor. De-duplicate gaps that span dimensions. Every row ties to a consequence, not a generic best practice.>

## 5. Recommended target architecture
Describe the components to add/change, grouped by zone:
- **Edge / perimeter**: <CDN, WAF, reverse proxy, LB, DNS>
- **Application**: <runtime, redundancy, auth, secrets>
- **Data**: <DB + replication, cache, object storage, tenancy/anonymization>
- **Delivery**: <CI/CD, IaC, environments>
- **Observability**: <logs, metrics, alerting, on-call>
- **Security-transverse**: <encryption, mTLS, audit, access model>
<Right-size to the stage. Explicitly note what you are NOT adding yet and the trigger that would change that.>

## 6. Hosting recommendation
<Which family/provider mix and why, driven by the constraints. If sovereignty/residency is in play, address it head-on. Note hybrid splits per component.>

## 7. Roadmap
- **Now (0–3 mo)**: <fix criticals, unblock launch>
- **Next (3–9 mo)**: <resilience, industrialization>
- **Later (9–24 mo)**: <scale, compliance maturity, optimization>

## 8. Open decisions
<The choices the user must still make — each with your recommendation and the trade-off. These are the things that genuinely depend on business context you can't decide for them.>
```

---

## Mode B — Greenfield (design from scratch, before any infra exists)

```markdown
# Infrastructure blueprint — <app / project name>

## 1. App profile
<same as Mode A: archetype, stage, scale & data, constraints>

## 2. Recommended architecture
Components by zone (edge / app / data / delivery / observability / security), each with a concrete suggested technology AND a portable alternative. Right-sized to the stage — start minimal.
<A simple boxes-and-arrows or mermaid sketch helps; offer to produce a diagram.>

## 3. Hosting recommendation
<Family/provider mix + rationale from the constraints. Address residency/compliance if relevant. Hybrid where it fits.>

## 4. Why this and not more (or less)
<Justify the sizing. What you deliberately left out for now and the trigger to add it (e.g., "single region until paying EU customers; add DR region when revenue > X"). This honesty is the point.>

## 5. Build order
1. <what to stand up first to ship — usually app + managed DB + CI + basic observability>
2. <next: auth, secrets, perimeter>
3. <later: redundancy, scaling, DR, compliance hardening>

## 6. Estimated cost shape
<Rough order-of-magnitude and what drives it (compute, egress, data). Not a precise quote — a sense of scale and the main cost levers.>

## 7. Open decisions
<Choices that need business input — provider, residency, build-vs-buy, lock-in tolerance — each with your recommendation and the trade-off.>
```

---

## Style reminders
- **Specific to this app.** Generic checklists are worthless; the reader must feel understood.
- **Prioritized and justified.** Lead with what matters; tie each item to a consequence.
- **Right-sized.** State the stage and let it calibrate everything.
- **Trade-offs named.** Cost vs resilience, managed vs control, simplicity vs flexibility, lock-in vs speed.
- **Ends in decisions and actions**, never a vague wall of advice.
- Offer to produce a **target diagram** (draw.io/mermaid) as a follow-up when a visual would help.
