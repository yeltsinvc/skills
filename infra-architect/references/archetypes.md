# App archetypes → best-fit infrastructure

Match the app to one or more archetypes, then read its row. The patterns are **starting points calibrated by stage** — combine with the constraints (data sensitivity, residency, team capacity, budget) to land the final recommendation. Most real apps are a primary archetype plus elements of others (e.g., a SaaS API that also runs nightly batch jobs).

## Table of contents
- Archetype catalogue (11 types)
- Stage modifier (MVP → enterprise)
- Hosting families and how to choose
- Managed vs self-hosted heuristic

---

## Archetype catalogue

### 1. Static site / marketing / docs / blog
No backend, or only build-time. **Best fit**: CDN + object storage / static host (Netlify, Vercel, Cloudflare Pages, GitHub Pages, S3+CloudFront). HTTPS auto, global edge, near-zero ops and cost.
**Don't**: put it on a VM or a container — pure waste. **Watch**: form handling and search need a small serverless function or third-party service.

### 2. SPA + API (the most common SaaS shape)
React/Vue/Svelte front + REST/GraphQL backend + database. **Best fit**: SPA on CDN; API on managed containers or serverless (Cloud Run, ECS/Fargate, App Runner, Render, Fly.io, Lambda); managed relational DB (RDS, Cloud SQL, Neon, Supabase, managed Postgres); object storage; managed auth or Keycloak. Add WAF + reverse proxy in front; cache (Redis) and CDN for read-heavy paths as traffic grows.
**Watch**: keep the API stateless so it scales out; don't expose the DB; cloister multi-tenant data in the backend.

### 3. Server-rendered monolith
Rails / Django / Laravel / Spring / Next.js SSR. Stateful-ish, session-based. **Best fit**: a PaaS (Render, Railway, Fly.io, Heroku, App Service, App Runner) or containers; managed DB; CDN for assets; background job runner (Sidekiq/Celery/queues). Simplest path to production for a small team.
**Watch**: sessions need shared state (Redis) once you run >1 instance; long requests belong in background jobs.

### 4. Microservices
Many independently deployed services. **Best fit**: container orchestration (Kubernetes, ECS, Cloud Run), an API gateway, service-to-service auth (mTLS/service mesh), managed data stores per service, centralized observability (traces matter a lot here).
**Caution**: only justified when org/team maturity and scale demand it. For most products a well-structured monolith is cheaper, faster and more reliable. Recommend microservices only when you see real drivers (independent scaling, team boundaries, polyglot needs) — otherwise flag it as premature.

### 5. Realtime (chat, collaboration, presence, multiplayer)
Websockets / WebRTC / SSE, low latency, stateful connections. **Best fit**: a websocket-capable runtime (managed realtime like Ably/Pusher/Supabase Realtime, or self-run on Fly.io/containers near users), pub/sub or a shared state store (Redis) for fan-out, sticky sessions or stateless workers backed by shared state, edge presence close to users.
**Watch**: serverless functions are usually a poor fit for long-lived connections; plan connection-count scaling and reconnection.

### 6. Mobile / web backend (BaaS-style)
Backend for mobile or thin clients: auth, data sync, push, storage. **Best fit**: a managed BaaS (Firebase, Supabase, Amplify, Appwrite) for speed, OR a custom API + managed DB + push service + object storage + managed auth. Offline sync and push are the differentiators.
**Watch**: BaaS speed vs lock-in; model the migration cost early if portability matters.

### 7. Data / analytics / ETL / warehouse
Pipelines, dashboards, large-scale aggregation. **Best fit**: a warehouse (BigQuery, Snowflake, Redshift, ClickHouse, DuckDB for small), an object-storage data lake, orchestration (Airflow, Dagster, dbt), and streaming (Kafka, Kinesis, Pub/Sub) if near-real-time. Separate OLTP (app DB) from OLAP (warehouse).
**Watch**: don't run analytics on the production OLTP DB; cost scales with scanned data — partition and right-size.

### 8. ML / AI inference or training
Model serving and/or training. **Best fit**: GPU compute (managed endpoints — SageMaker, Vertex, Bedrock, Replicate, Modal — or GPU instances), a vector DB (pgvector, Pinecone, Qdrant, Weaviate) for RAG, a feature/artifact store, and a clear split between **batch** (cheaper, queued) and **real-time** (autoscaled, latency-bound) inference. For LLM apps specifically, consult provider docs for model/cost choices.
**Watch**: GPU cost and cold-starts dominate; cache embeddings/results; right-size batch vs realtime.

### 9. Batch / scheduled jobs / workers
Cron-style or queue-driven processing. **Best fit**: serverless functions + scheduler for light/periodic work; managed batch compute (AWS Batch, Cloud Run Jobs, Nomad) for heavy work; a durable queue (SQS, Pub/Sub, RabbitMQ) for fan-out and retries; idempotency and dead-letter handling.
**Watch**: function timeouts for long jobs; ensure retries are safe (idempotent).

### 10. Internal tool / low-traffic line-of-business app
Few users, modest load, often behind SSO. **Best fit**: the **simplest** thing that works — a single PaaS app + managed DB, or even a low-code/internal-tool platform (Retool, Appsmith). Put it behind the org IdP/VPN. Do **not** over-engineer: no Kubernetes, no multi-region, no autoscaling fleet.
**Watch**: the main risk is over-building; match effort to the handful of users.

### 11. Regulated / high-compliance platform (health, finance, public sector, PII at scale)
Strong legal and contractual constraints. **Best fit**: residency-locked hosting (region-pinned or sovereign provider; consider SecNumCloud / HDS / sector certifications), encryption at rest + in transit + often field-level for the most identifying data, immutable audit logging, strict tenant isolation, documented DR with tested restores, data export/reversibility, and a privacy-by-design data lifecycle (retention + automated purge). The bar on every dimension is high regardless of stage.
**Watch**: physical location may not satisfy a *jurisdiction* requirement (extraterritorial-law exposure); right-to-erasure vs immutable backups → crypto-shredding.

---

## Stage modifier

The archetype sets the shape; the stage sets how much to build now.

- **Prototype / MVP** — optimize for speed and low cost. Managed everything, single region, one environment, backups but downtime tolerable. Skip HA, multi-region, heavy CI/CD. Goal: ship and learn.
- **Growth** — add what protects real users and revenue: redundant stateless tiers, DB failover, CI/CD with tests + security gates, real observability and alerting, staging environment, secrets management.
- **Scale** — multi-AZ HA, autoscaling, caching/CDN, performance budgets and load tests, FinOps (cost is now material), DR with tested cross-region restore and chosen RTO/RPO.
- **Enterprise / regulated** — compliance certifications, immutable audit, data residency, formal DR drills, access reviews, reversibility, change management. Treat the regulated archetype's bar as the floor.

State the stage explicitly in the report — it's the main reason a recommendation is or isn't "enough".

---

## Hosting families and how to choose

| Family | Examples | Strengths | Trade-offs | Pick when |
|---|---|---|---|---|
| **Hyperscaler** | AWS, GCP, Azure | Breadth of managed services, global regions, scale, mature security tooling | Cost (esp. egress), lock-in, sovereignty concerns for non-EU providers, complexity | You need many managed services, global scale, or enterprise procurement; team can handle the breadth |
| **Sovereign / regional** | OVHcloud, Scaleway, Hetzner, Outscale, IONOS | Data residency, no extraterritorial-law exposure (EU), lower cost, certifications (SecNumCloud) | Fewer managed services, smaller ecosystem, less global reach | Data residency/sovereignty matters (public sector, EU PII), cost-sensitive, EU-centric users |
| **App platform / PaaS** | Vercel, Netlify, Render, Fly.io, Railway, Cloudflare, Heroku | Fastest to ship, great DX, minimal ops, sane defaults | Less control, can get expensive at scale, some lock-in, limited compliance options | MVP/growth, small team, want to focus on product not ops |
| **Self-managed / on-prem / bare metal** | Hetzner bare metal, on-prem, colo, k8s-on-VMs | Maximum control, cheapest at large steady scale, full data control | Heavy ops burden, you own everything (patching, HA, security) | Strong compliance/control needs, large predictable scale, or a capable ops/SRE team |

**Decision drivers** (weight by the app's constraints):
1. **Data residency / sovereignty / compliance** — often the hardest constraint; can rule out a whole family. Note: physical region ≠ legal jurisdiction.
2. **Team ops capacity** — don't recommend self-managed Kubernetes to a two-person team. Match the design to who operates it.
3. **Scale & traffic shape** — spiky/low → serverless/PaaS; large steady → reserved/self-managed becomes cheaper.
4. **Budget** — managed costs more per unit but less in ops time; model both.
5. **Latency / geography** — users' location drives region/edge choice.
6. **Lock-in tolerance** — favor portable/open components (PostgreSQL, OCI containers, IaC) where exit matters; a portable stack is itself a strategic asset.

Often the answer is **hybrid**: e.g., SPA on a CDN/PaaS, API + DB on a sovereign cloud, object storage region-pinned. Recommend the mix that fits each component, not one provider for everything.

---

## Managed vs self-hosted heuristic

Default to **managed** for stateful and security-sensitive components (DB, auth, secrets, queues) — the operational savings and reliability usually beat the premium, and you offload patching and HA. Choose **self-hosted** only when one of these clearly applies, and say which:
- **Cost** at large steady scale where the managed premium is no longer justified.
- **Control / customization** the managed offering can't provide.
- **Compliance / data control** requiring you to hold the keys and the boxes.
- **Avoiding lock-in** where portability is a hard requirement.

For an MVP, managed almost always wins — engineering time is the scarce resource.
