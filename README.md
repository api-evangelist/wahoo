# Wahoo Fitness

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

Wahoo Fitness is an Atlanta, Georgia endurance-training hardware and software company building cycling and run-training products: the ELEMNT family of GPS bike computers (ACE, ROAM, BOLT), the KICKR family of smart trainers and bikes (KICKR BIKE PRO/SHIFT, KICKR MOVE, KICKR CORE, KICKR ROLLR, KICKR RUN treadmill), TICKR and TRACKR heart-rate monitors and sensors (including TRACKR RADAR rear-facing radar), and SPEEDPLAY road and power pedals. Wahoo publishes a public Cloud API at api.wahooligan.com that allows third-party applications to authenticate Wahoo users via OAuth 2.0 and read/write user profiles, workouts, workout summaries, FIT-file uploads, structured workout plans, GPS routes, and cycling power zones. The Cloud API delivers workout_summary webhook events when the offline_data scope is granted. Companion AppleHealth / native iOS and Android APIs round out the developer surface; access is gated by the Wahoo API Agreement and an app-approval workflow that promotes integrations from sandbox to production.

**Areas:** Fitness · Cycling · Endurance Training · Bike Computers · Smart Trainers · Indoor Cycling · Heart Rate · Power Meters · GPS · Wearables · Hardware · FIT Files

## Wahoo Fitness on APIs.io

Everything profiled for Wahoo Fitness is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/wahoo/](https://apis.io/providers/wahoo/)** — or go straight to one of the APIs or properties below.

### APIs (10)

- [Wahoo iOS API](https://apis.io/apis/wahoo/wahoo-ios-api/) — Native iOS SDK for interacting with Wahoo devices directly over BLE/ANT+ and integrating with the Wahoo Cloud. Documented at the Wahoo developer portal…
- [Wahoo Android API](https://apis.io/apis/wahoo/wahoo-android-api/) — Native Android SDK for interacting with Wahoo devices over BLE/ANT+ and integrating with the Wahoo Cloud. Documented at the Wahoo developer portal under the…
- [Wahoo Fitness Permissions API](https://apis.io/apis/wahoo/wahoo-permissions-api/) — Revoke OAuth app access.
- [Wahoo Fitness Plans API](https://apis.io/apis/wahoo/wahoo-plans-api/) — Structured workout plans.
- [Wahoo Fitness Power Zones API](https://apis.io/apis/wahoo/wahoo-power-zones-api/) — Cycling power training zones.
- [Wahoo Fitness Routes API](https://apis.io/apis/wahoo/wahoo-routes-api/) — Navigation / course data backed by FIT files.
- [Wahoo Fitness Users API](https://apis.io/apis/wahoo/wahoo-users-api/) — Authenticated user profile.
- [Wahoo Fitness Workout File Uploads API](https://apis.io/apis/wahoo/wahoo-workout-file-uploads-api/) — Asynchronous FIT-file ingestion.
- [Wahoo Fitness Workout Summaries API](https://apis.io/apis/wahoo/wahoo-workout-summaries-api/) — Aggregate results for a completed workout.
- [Wahoo Fitness Workouts API](https://apis.io/apis/wahoo/wahoo-workouts-api/) — Workout records (CRUD + listing).

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Wahoo Cloud Webhooks](https://apis.io/asyncapis/wahoo/wahoo-webhooks-asyncapi/)

#### Event channels (1)

Individual events and webhooks the provider emits.

- [workout_summary](https://apis.io/channels/wahoo/workout-summary/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Wahoo Fitness Agentic Access](https://apis.io/agentic-access/wahoo/wahoo-agentic-access/)

#### JSON Schema (2)

The data models the API reads and writes.

- [Wahoo Workout](https://apis.io/schemas/wahoo/wahoo-workout/)
- [Wahoo Workout Summary](https://apis.io/schemas/wahoo/wahoo-workout-summary/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Wahoo Context](https://apis.io/jsonld/wahoo/wahoo-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Wahoo Vocabulary](https://apis.io/vocabularies/wahoo/wahoo-vocabulary/)

#### Examples (2)

Example requests and responses.

- [Wahoo Fitness Power Zones Example](https://apis.io/examples/wahoo/wahoo-power-zones-example/)
- [Wahoo Fitness Workout Summary Event Example](https://apis.io/examples/wahoo/wahoo-workout-summary-event-example/)

#### Collections (9)

Postman and Open Collection request collections.

- [Wahoo Cloud API](https://apis.io/collections/wahoo/open-wahoo-cloud-api/)
- [Wahoo Cloud Permissions API](https://apis.io/collections/wahoo/open-wahoo-permissions-api/)
- [Wahoo Cloud Permissions Plans API](https://apis.io/collections/wahoo/open-wahoo-plans-api/)
- [Wahoo Cloud Permissions Power Zones API](https://apis.io/collections/wahoo/open-wahoo-power-zones-api/)
- [Wahoo Cloud Permissions Routes API](https://apis.io/collections/wahoo/open-wahoo-routes-api/)
- [Wahoo Cloud Permissions Users API](https://apis.io/collections/wahoo/open-wahoo-users-api/)
- [Wahoo Cloud Permissions Workout File Uploads API](https://apis.io/collections/wahoo/open-wahoo-workout-file-uploads-api/)
- [Wahoo Cloud Permissions Workout Summaries API](https://apis.io/collections/wahoo/open-wahoo-workout-summaries-api/)
- [Wahoo Cloud Permissions Workouts API](https://apis.io/collections/wahoo/open-wahoo-workouts-api/)

#### Overlays (8)

OpenAPI overlays, including conversational phrasing for each operation.

- [Wahoo Fitness Permissions Api Phrasing Overlay](https://apis.io/overlays/wahoo/wahoo-permissions-api-phrasing-overlay/)
- [Wahoo Fitness Plans Api Phrasing Overlay](https://apis.io/overlays/wahoo/wahoo-plans-api-phrasing-overlay/)
- [Wahoo Fitness Power Zones Api Phrasing Overlay](https://apis.io/overlays/wahoo/wahoo-power-zones-api-phrasing-overlay/)
- [Wahoo Fitness Routes Api Phrasing Overlay](https://apis.io/overlays/wahoo/wahoo-routes-api-phrasing-overlay/)
- [Wahoo Fitness Users Api Phrasing Overlay](https://apis.io/overlays/wahoo/wahoo-users-api-phrasing-overlay/)
- [Wahoo Fitness Workout File Uploads Api Phrasing Overlay](https://apis.io/overlays/wahoo/wahoo-workout-file-uploads-api-phrasing-overlay/)
- [Wahoo Fitness Workout Summaries Api Phrasing Overlay](https://apis.io/overlays/wahoo/wahoo-workout-summaries-api-phrasing-overlay/)
- [Wahoo Fitness Workouts Api Phrasing Overlay](https://apis.io/overlays/wahoo/wahoo-workouts-api-phrasing-overlay/)

#### Governance rules (3)

Spectral rulesets for the provider's contracts.

- [Wahoo Fitness — asyncapi rules](https://apis.io/rules/wahoo/wahoo-asyncapi-spectral-rules/)
- [Wahoo Fitness — jsonschema rules](https://apis.io/rules/wahoo/wahoo-jsonschema-spectral-rules/)
- [Wahoo Fitness API Rules](https://apis.io/rules/wahoo/wahoo-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Wahoo Fitness Authentication](https://apis.io/security/wahoo/wahoo-authentication/)
- [Wahoo Fitness Domain Security](https://apis.io/security/wahoo/wahoo-domain-security/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Wahoo Fitness Scopes](https://apis.io/scopes/wahoo/wahoo-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Wahoo Fitness Plans Pricing](https://apis.io/plans/wahoo/wahoo-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Wahoo Fitness Rate Limits](https://apis.io/rate-limits/wahoo/wahoo-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.wahoofitness.com/)
- [API reference](https://cloud-api.wahooligan.com/)
- [Support](https://support.wahoofitness.com/)
- [Blog](https://www.wahoofitness.com/blog)
- [Terms of service](https://www.wahoofitness.com/terms-of-service)
- [Privacy policy](https://www.wahoofitness.com/privacy-policy)

## API Evangelist rating

**Kin Score 46.6** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 57.1 |
| Contract quality | 67.6 |
| Contract governance | 27.3 |
| Operational transparency | 15.5 |
| Developer ergonomics | 39.3 |
| Access clarity | 34.0 |

**Agent readiness 27.1** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | negotiable (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | documented (partial credit) |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | documented (partial credit) |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 26.2** — Energy & Utilities

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/wahoo/](https://apis.io/providers/wahoo/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Wahoo Fitness: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/wahoo/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
