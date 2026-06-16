# Evaluation framework — 12 dimensions

Go through each dimension. For each: note what's present, what's missing, severity, and the concrete consequence of any gap. Severity is **relative to the stage** — the "What good looks like" column tells you what is appropriate at MVP vs growth vs scale/regulated, so you don't flag an MVP for lacking multi-region DR or wave through a regulated platform with no audit trail.

Severity guide:
- **Critical** — data loss, breach vector, compliance breach, or guaranteed outage under normal conditions. Block launch.
- **Major** — real risk to availability, security or cost that should be fixed soon, but not an immediate showstopper.
- **Minor** — hardening, polish, or future-proofing.

## Table of contents
1. Compute & hosting model
2. Networking & perimeter
3. Data layer
4. Identity & access
5. Security
6. Resilience & availability
7. Observability
8. Delivery (CI/CD & IaC)
9. Scalability & performance
10. Compliance & data governance
11. Cost & FinOps
12. Operations & lifecycle

---

## 1. Compute & hosting model
**Ask**: Where does the app actually run — static/CDN, serverless functions, containers, managed PaaS, VMs, or bare metal? Is it stateless? Is the runtime right-sized?
**What good looks like**: MVP → managed PaaS or serverless, minimal ops. Growth → containers or managed runtime with autoscaling. Scale → orchestrated containers/serverless, multi-AZ. The runtime fits the workload (don't run a static site on a VM, don't run a stateful monolith on functions).
**Common gaps**: stateful app on ephemeral compute without external state; one oversized VM doing everything; serverless for long/heavy jobs (timeouts, cold starts); compute model that can't scale horizontally.

## 2. Networking & perimeter
**Ask**: What sits in front of the app? DNS, CDN, reverse proxy / TLS termination, WAF, load balancer, DDoS protection. Is there network segmentation (VPC, private subnets, security groups)? Is the database reachable from the internet?
**What good looks like**: Public entry only through CDN/LB + reverse proxy; WAF in front of anything serving untrusted traffic; app and data tiers in private networks; DB/admin consoles never publicly exposed; least-privilege security groups. Static sites need little of this; public PII apps need all of it.
**Common gaps**: API/DB directly exposed; no WAF on a public app handling user input; flat network with no segmentation; admin endpoints reachable from the internet; no DDoS posture.

## 3. Data layer
**Ask**: What stores exist — relational, document, key-value/cache, search, object, queue/stream? Managed or self-hosted? Backups (frequency, retention, tested restores)? Migrations? Multi-tenancy isolation? Where does data physically live?
**What good looks like**: managed DB by default; backups with periodic **tested** restores; clear primary store per data shape (don't force everything into one DB); cache and queue introduced when load justifies; tenant isolation enforced in the backend (row-level security / separate schemas), not just the UI.
**Common gaps**: no tested restores ("we have backups" ≠ "we can restore"); backups in the same blast radius as primary; single DB doing search + cache + relational; multi-tenant data separated only in the UI; unbounded data growth with no retention.

## 4. Identity & access
**Ask**: How do **users** authenticate (passwords, SSO, social, OIDC/SAML)? How is **authorization** done (RBAC/ABAC)? Is there MFA for privileged accounts? How do **services/machines** authenticate? How are **secrets** managed?
**What good looks like**: a real IdP (managed auth or self-hosted Keycloak/Authentik) rather than hand-rolled auth; MFA for admins; RBAC aligned to real roles; a secrets manager (Vault, cloud secrets manager, KMS) with runtime injection and rotation — never secrets in env files, images or git.
**Common gaps**: bespoke auth in the app; no MFA on privileged/admin access; secrets committed to git or baked into images; one shared credential for everything; authorization checked only client-side.

## 5. Security
**Ask**: Is the attack surface minimized? Are dependencies and container images scanned (SCA/SAST/DAST)? Encryption at rest and in transit (incl. internal traffic)? Hardening (non-root containers, minimal base images, read-only FS)? Supply-chain integrity (SBOM, image signing)? Least privilege for machine/human access?
**What good looks like**: TLS everywhere (incl. service-to-service, mTLS for sensitive links); encryption at rest on DB, object storage and backups; dependency + image scanning wired into CI and **blocking** on critical CVEs; hardened minimal images; secrets and keys held by the owner. Sensitivity scales the bar.
**Common gaps**: internal traffic in plaintext; no dependency/image scanning; root containers and fat base images; encryption only on one store; no supply-chain provenance; over-privileged service accounts.

## 6. Resilience & availability
**Ask**: What are the single points of failure (SPOF)? Is each tier redundant (multiple instances, multi-AZ)? Is there a DR plan (cross-region/datacenter), with **defined RTO/RPO**? Are backups tested? Does the app degrade gracefully? Do the SLAs match what's actually deployed?
**What good looks like**: MVP → single region, reliable managed services, good backups (downtime acceptable). Growth → redundant stateless tiers behind a balancer, DB with standby/failover. Scale/regulated → multi-AZ HA + documented DR with tested cross-region restore, RTO/RPO chosen to match commitments. Every promised SLA is backed by deployed redundancy.
**Common gaps**: every component a single instance (SPOF); "we'll restore from backup" with no tested procedure and no RTO/RPO; DB as an unreplicated SPOF; SLAs promised that the architecture can't meet; no continuity of logging/monitoring during an incident.

## 7. Observability
**Ask**: Are there logs, metrics and traces? Healthchecks? Alerting wired to an on-call path? Dashboards and SLOs? Can you detect an incident before users report it?
**What good looks like**: centralized structured logs; key metrics (latency, error rate, saturation) with dashboards; healthchecks on the LB; alerting routed to a real responder; traces for distributed systems. Detection is the prerequisite for meeting any RTO or breach-notification deadline.
**Common gaps**: logs only on the box (lost when it dies); no alerting (you learn of outages from users); no healthchecks; metrics but nobody watching; no audit trail for sensitive-data access.

## 8. Delivery (CI/CD & IaC)
**Ask**: How does code reach production — manual or pipeline? Are there separate environments (dev/staging/prod)? Is infrastructure described as code (Terraform/Pulumi/CloudFormation)? GitOps? Release strategy (rolling/blue-green/canary) and rollback?
**What good looks like**: CI with tests + security gates; reproducible deploys; IaC so the environment is rebuildable (this is also what makes DR credible — a PRA is "replay versioned code"); separate environments with distinct credentials; easy rollback.
**Common gaps**: manual deploys (irreproducible, error-prone); no IaC (DR means hand-rebuilding); shared prod/dev credentials; no rollback path; config drift between environments.

## 9. Scalability & performance
**Ask**: Can it scale horizontally? Is there autoscaling? Caching and CDN where appropriate? Async/queues for heavy work? Has it been load-tested? Is capacity planned for the expected and peak traffic?
**What good looks like**: stateless app tier that scales out; CDN for static and cacheable responses; caching layer for hot reads; async processing for slow/spiky work; load tests validating the target RPS. Right-sized to real traffic, not hypothetical.
**Common gaps**: stateful app that can't scale out; no caching, hammering the DB; synchronous heavy work blocking requests; no load test before launch; premature scaling complexity an MVP doesn't need.

## 10. Compliance & data governance
**Ask**: Any regulatory regime (GDPR, HIPAA, PCI, sector rules)? Data-residency/sovereignty requirements? Retention and purge policy? Audit trail? PII handling and minimization? Reversibility/exit (can the customer get their data out)?
**What good looks like**: data location matches legal requirements (and contractual/sovereignty expectations — physical EU location may not satisfy a non-extraterritorial-jurisdiction requirement); retention with automated purge; immutable audit log for sensitive access; minimization by default; a documented data export / exit path.
**Common gaps**: PII in a jurisdiction the contract forbids; no retention/purge (data kept forever); no audit trail; logs/backups quietly routed outside the required region; no reversibility plan; right-to-erasure impossible because backups are immutable (resolve with crypto-shredding — destroy the per-tenant key).

## 11. Cost & FinOps
**Ask**: What's the cost model and is it understood? Right-sized resources? Managed-vs-self trade-off made deliberately? Budget alerts? Egress and storage costs accounted for? Spot/reserved where it fits?
**What good looks like**: cost roughly proportional to usage and understood per component; managed services where the ops savings beat the premium; budget alerts; awareness of egress (a classic hyperscaler surprise) and storage-class choices. At MVP, optimize for speed over cost; at scale, FinOps becomes real.
**Common gaps**: always-on oversized instances for spiky load; surprise egress bills; self-hosting things that a managed service would do cheaper once ops time is counted; no budget alerts; lock-in pricing not modeled.

## 12. Operations & lifecycle
**Ask**: Are there runbooks? Who patches the OS/runtime/dependencies? Is dependency obsolescence tracked? Is the system documented? Does the team have the ops capacity for this design? How much vendor lock-in / how portable is it?
**What good looks like**: a design the team can actually operate; patching and dependency updates owned (Dependabot/Renovate); runbooks for common incidents; portability proportional to lock-in tolerance (open formats/IaC where exit matters). Don't hand a two-person team a design that needs an SRE platform team.
**Common gaps**: design exceeds team ops capacity; dependencies rot unpatched; no runbooks; deep proprietary lock-in where the org needs an exit; tribal knowledge with no docs.

---

## Cross-cutting reminders
- Tie every gap to a **consequence**, not a "best practice".
- **Stage-calibrate**: the same missing element can be critical or irrelevant depending on stage and sensitivity.
- The most common real-world failures are mundane: untested backups, exposed databases, secrets in git, no alerting, and SLAs the architecture can't honor. Check these first.
