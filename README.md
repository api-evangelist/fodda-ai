# Fodda (PSFK)

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Fodda is the agent-native research layer built by PSFK, the trend-intelligence publisher, exposing 250+ expert-curated knowledge graphs (retail, beauty, fashion, sport, food and beverage, travel, technology), named-expert "Human Agent" digital twins, earnings-call intelligence across 500+ consumer-sector companies, and 80+ live institutional data sources (FRED, BEA, BLS, Census, ONS, Eurostat, ECB and more) to AI agents. It is reachable three ways from one data core: a REST API at api.fodda.ai (OpenAPI 3.1, 157 operations, per-operation price extensions), a hosted MCP server at mcp.fodda.ai (streamable-http, SSE, a curated Copilot endpoint, OAuth via Clerk with dynamic client registration, plus a stdio package on npm), and an A2A agent at mcp.fodda.ai/a2a discovered from /.well-known/agent-card.json. Access is metered per API call ($0.50) with three rails: an X-API-Key account key with a free monthly tier, enterprise OIDC bearer tokens, and a zero-onboarding Machine Payments Protocol flow in which any unauthenticated request answers HTTP 402 with the exact price and a Stripe Shared Payment Token is presented on retry. The catalog itself is published as an Open Knowledge Format bundle, an RFC 9727 api-catalog linkset, llms.txt/agents.txt manifests, and ten MIT-licensed installable Agent Skills.

**Areas:** Market Intelligence · Trend Research · Knowledge Graph · Consumer Insights · Earnings Intelligence · Brand Intelligence · Research · Institutional Data · MCP · A2A · Agent-Native · Machine Payments

## Fodda (PSFK) on APIs.io

Everything profiled for Fodda (PSFK) is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/fodda-ai/](https://apis.io/providers/fodda-ai/)** — or go straight to one of the APIs or properties below.

### APIs (24)

- [Fodda MCP Server](https://apis.io/apis/fodda-ai/fodda-mcp-server/) — Hosted Model Context Protocol server at mcp.fodda.ai exposing 53 tools (tools-manifest.json, v1.46.79) over streamable-http (/mcp), SSE (/sse), a curated…
- [Fodda Research Agent (A2A)](https://apis.io/apis/fodda-ai/fodda-research-agent-a2a/) — Agent-to-Agent endpoint at mcp.fodda.ai/a2a (JSONRPC, A2A protocolVersion 0.3.0) discovered from https://www.fodda.ai/.well-known/agent-card.json, declaring…
- [Fodda (PSFK) Accounts API](https://apis.io/apis/fodda-ai/fodda-ai-accounts-api/) — The Accounts API from Fodda (PSFK) — 1 operation(s) for accounts.
- [Fodda (PSFK) Admin API](https://apis.io/apis/fodda-ai/fodda-ai-admin-api/) — The Admin API from Fodda (PSFK) — 1 operation(s) for admin.
- [Fodda (PSFK) Analysts API](https://apis.io/apis/fodda-ai/fodda-ai-analysts-api/) — The Analysts API from Fodda (PSFK) — 3 operation(s) for analysts.
- [Fodda (PSFK) Brand Intelligence API](https://apis.io/apis/fodda-ai/fodda-ai-brand-intelligence-api/) — The Brand Intelligence API from Fodda (PSFK) — 1 operation(s) for brand intelligence.
- [Fodda (PSFK) Context API](https://apis.io/apis/fodda-ai/fodda-ai-context-api/) — The Context API from Fodda (PSFK) — 1 operation(s) for context.
- [Fodda (PSFK) Copilot API](https://apis.io/apis/fodda-ai/fodda-ai-copilot-api/) — The Copilot API from Fodda (PSFK) — 3 operation(s) for copilot.
- [Fodda (PSFK) Health API](https://apis.io/apis/fodda-ai/fodda-ai-health-api/) — The Health API from Fodda (PSFK) — 1 operation(s) for health.
- [Fodda (PSFK) Log API](https://apis.io/apis/fodda-ai/fodda-ai-log-api/) — The Log API from Fodda (PSFK) — 1 operation(s) for log.
- [Fodda (PSFK) Offerings API](https://apis.io/apis/fodda-ai/fodda-ai-offerings-api/) — The Offerings API from Fodda (PSFK) — 1 operation(s) for offerings.
- [Fodda (PSFK) Psfk API](https://apis.io/apis/fodda-ai/fodda-ai-psfk-api/) — The Psfk API from Fodda (PSFK) — 1 operation(s) for psfk.
- [Fodda (PSFK) Research API](https://apis.io/apis/fodda-ai/fodda-ai-research-api/) — The Research API from Fodda (PSFK) — 9 operation(s) for research.
- [Fodda (PSFK) Search API](https://apis.io/apis/fodda-ai/fodda-ai-search-api/) — The Search API from Fodda (PSFK) — 5 operation(s) for search.
- [Fodda (PSFK) Sources API](https://apis.io/apis/fodda-ai/fodda-ai-sources-api/) — The Sources API from Fodda (PSFK) — 1 operation(s) for sources.
- [Fodda (PSFK) Spt API](https://apis.io/apis/fodda-ai/fodda-ai-spt-api/) — The Spt API from Fodda (PSFK) — 1 operation(s) for spt.
- [Fodda (PSFK) Supplemental API](https://apis.io/apis/fodda-ai/fodda-ai-supplemental-api/) — The Supplemental API from Fodda (PSFK) — 110 operation(s) for supplemental.
- [Fodda (PSFK) User API](https://apis.io/apis/fodda-ai/fodda-ai-user-api/) — The User API from Fodda (PSFK) — 5 operation(s) for user.
- [Fodda (PSFK) Human Agents API](https://apis.io/apis/fodda-ai/fodda-ai-human-agents-api/) — The Human Agents API from Fodda (PSFK), for human agents.
- [Fodda (PSFK) Catalog.okf API](https://apis.io/apis/fodda-ai/fodda-ai-catalog-okf-api/) — The Catalog.okf API from Fodda (PSFK), for catalog.okf.
- [Fodda (PSFK) Experts API](https://apis.io/apis/fodda-ai/fodda-ai-experts-api/) — The Experts API from Fodda (PSFK), for experts.
- [Fodda (PSFK) Intelligence API](https://apis.io/apis/fodda-ai/fodda-ai-intelligence-api/) — The Intelligence API from Fodda (PSFK), for intelligence.
- [Fodda (PSFK) Graph Slice API](https://apis.io/apis/fodda-ai/fodda-ai-graph-slice-api/) — The Graph Slice API from Fodda (PSFK), for graph slice.
- [Fodda (PSFK) Graphs API](https://apis.io/apis/fodda-ai/fodda-ai-graphs-api/) — The Graphs API from Fodda (PSFK), for graphs.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Fodda Ai Event Surface](https://apis.io/asyncapis/fodda-ai/fodda-ai-event-surface/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [Fodda](https://apis.io/servers/fodda-ai/fodda/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Fodda (PSFK) Agentic Access](https://apis.io/agentic-access/fodda-ai/fodda-ai-agentic-access/)

#### JSON Schema (3)

The data models the API reads and writes.

- [ApiResponse](https://apis.io/schemas/fodda-ai/fodda-ai-api-response/)
- [ApiResponse_2](https://apis.io/schemas/fodda-ai/fodda-ai-api-response-2/)
- [Graph](https://apis.io/schemas/fodda-ai/fodda-ai-graph/)

#### JSON-LD (2)

Linked-data contexts for the provider's vocabulary.

- [Fodda Ai Context](https://apis.io/jsonld/fodda-ai/fodda-ai-context/)
- [Fodda Ai Retail Graph Slice Context](https://apis.io/jsonld/fodda-ai/fodda-ai-retail-graph-slice/)

#### Overlays (18)

OpenAPI overlays, including conversational phrasing for each operation.

- [Fodda (PSFK) Accounts Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-accounts-api-phrasing-overlay/)
- [Fodda (PSFK) Admin Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-admin-api-phrasing-overlay/)
- [Fodda (PSFK) Analysts Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-analysts-api-phrasing-overlay/)
- [Fodda (PSFK) Brand Intelligence Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-brand-intelligence-api-phrasing-overlay/)
- [Fodda (PSFK) Context Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-context-api-phrasing-overlay/)
- [Fodda (PSFK) Copilot Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-copilot-api-phrasing-overlay/)
- [Fodda (PSFK) Graph Slice Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-graph-slice-api-phrasing-overlay/)
- [Fodda (PSFK) Graphs Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-graphs-api-phrasing-overlay/)
- [Fodda (PSFK) Health Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-health-api-phrasing-overlay/)
- [Fodda (PSFK) Log Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-log-api-phrasing-overlay/)
- [Fodda (PSFK) Offerings Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-offerings-api-phrasing-overlay/)
- [Fodda (PSFK) Psfk Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-psfk-api-phrasing-overlay/)
- [Fodda (PSFK) Research Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-research-api-phrasing-overlay/)
- [Fodda (PSFK) Search Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-search-api-phrasing-overlay/)
- [Fodda (PSFK) Sources Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-sources-api-phrasing-overlay/)
- [Fodda (PSFK) Spt Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-spt-api-phrasing-overlay/)
- [Fodda (PSFK) Tags Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-tags-overlay/)
- [Fodda (PSFK) User Api Phrasing Overlay](https://apis.io/overlays/fodda-ai/fodda-ai-user-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Fodda (PSFK) API Rules](https://apis.io/rules/fodda-ai/fodda-ai-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Fodda (PSFK) Authentication](https://apis.io/security/fodda-ai/fodda-ai-authentication/)
- [Fodda (PSFK) Domain Security](https://apis.io/security/fodda-ai/fodda-ai-domain-security/)
- [Fodda (PSFK) Trust Center](https://apis.io/security/fodda-ai/fodda-ai-trust-center/)
- [Fodda (PSFK) Vulnerability Disclosure](https://apis.io/security/fodda-ai/fodda-ai-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Fodda (PSFK) Scopes](https://apis.io/scopes/fodda-ai/fodda-ai-scopes/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [Fodda (PSFK) Plans Pricing](https://apis.io/plans/fodda-ai/fodda-ai-plans-pricing/)
- [Fodda (PSFK) Price Estimates](https://apis.io/plans/fodda-ai/fodda-ai-price-estimates/)

#### Rate limits (1)

Published request limits.

- [Fodda (PSFK) Rate Limits](https://apis.io/rate-limits/fodda-ai/fodda-ai-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Fodda (PSFK) Finops](https://apis.io/finops/fodda-ai/fodda-ai-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://fodda.ai/)
- [Documentation](https://www.fodda.ai/api)
- [Getting started](https://www.fodda.ai/connect)
- [API reference](https://www.fodda.ai/api)
- [Pricing](https://www.fodda.ai/pricing)
- [Sign up](https://app.fodda.ai/sign-up)
- [Support](https://www.fodda.ai/contact)
- [Changelog](https://github.com/piers-fawkes/fodda-mcp/blob/main/CHANGELOG.md)
- [Blog](https://www.fodda.ai/blog)
- [Terms of service](https://www.fodda.ai/terms)
- [Privacy policy](https://www.fodda.ai/privacy)
- [GitHub](https://github.com/fodda-ai)

## API Evangelist rating

**Kin Score 70.6** — exemplar · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 85.0 |
| Contract quality | 66.3 |
| Contract governance | 31.8 |
| Operational transparency | 35.7 |
| Developer ergonomics | 71.4 |
| Access clarity | 95.7 |

**Agent readiness 59.0** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | partial |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | yes |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | conformant |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | — |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | served (partial credit) |

**Regulatory alignment 48.2** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/fodda-ai/](https://apis.io/providers/fodda-ai/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Fodda (PSFK): the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/fodda-ai/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
