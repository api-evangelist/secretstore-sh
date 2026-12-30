# Secret Store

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

Secret Store is a secret manager for .env files and project credentials, built for developers and the AI coding agents they work with. Each project gets its own derived encryption key (HKDF-SHA256 wrapping an AES-256-GCM data key), accounts use a password plus passkey second factor, and agents reach secrets through a scoped MCP server and CLI: they request access to individual keys, a human approves a time-limited grant, and single-use pull tickets write approved values to a local .env without exposing them in the conversation. Every read is recorded in an audit log.

**Areas:** Company · Secrets Management · Security · Environment Variables · AI Agents · MCP · CLI · Encryption · Developer Tools

## Secret Store on APIs.io

Everything profiled for Secret Store is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/secretstore-sh/](https://apis.io/providers/secretstore-sh/)** — or go straight to one of the APIs or properties below.

### APIs (33)

- [Secret Store Account API](https://apis.io/apis/secretstore-sh/secretstore-sh-account-api/) — Account deletion.
- [Secret Store Admin API](https://apis.io/apis/secretstore-sh/secretstore-sh-admin-api/) — Administrator only: key rotation, the audit chain check, audit retention and the desktop and CLI release feeds.
- [Secret Store Agents API](https://apis.io/apis/secretstore-sh/secretstore-sh-agents-api/) — Personal agent tokens, connected OAuth clients, and the access requests and grants for agents.
- [Secret Store Approvals API](https://apis.io/apis/secretstore-sh/secretstore-sh-approvals-api/) — Sign-ins from a new browser that a signed-in device has to approve, and the trusted devices.
- [Secret Store Audit API](https://apis.io/apis/secretstore-sh/secretstore-sh-audit-api/) — Export the audit log as JSON or CSV with the fields of its hash chain.
- [Secret Store Auth API](https://apis.io/apis/secretstore-sh/secretstore-sh-auth-api/) — Sign up, sign in, passkeys, second factors, sessions and the short-lived session token.
- [Secret Store Billing API](https://apis.io/apis/secretstore-sh/secretstore-sh-billing-api/) — Hand-off to the payment provider: start a Pro or Starter checkout or open the billing portal.
- [Secret Store Cli API](https://apis.io/apis/secretstore-sh/secretstore-sh-cli-api/) — The CLI's update feed and downloads.
- [Secret Store Cron API](https://apis.io/apis/secretstore-sh/secretstore-sh-cron-api/) — Scheduled jobs, called by the host's scheduler with a shared secret.
- [Secret Store Desktop API](https://apis.io/apis/secretstore-sh/secretstore-sh-desktop-api/) — The desktop app's update feed and installer download.
- [Secret Store Desktop Auth API](https://apis.io/apis/secretstore-sh/secretstore-sh-desktop-auth-api/) — The desktop app's sign-in handoff through the system browser.
- [Secret Store Fields API](https://apis.io/apis/secretstore-sh/secretstore-sh-fields-api/) — Key and value fields on a project, such as an owner contact or a region.
- [Secret Store Files API](https://apis.io/apis/secretstore-sh/secretstore-sh-files-api/) — Files and attachments on a project.
- [Secret Store Health API](https://apis.io/apis/secretstore-sh/secretstore-sh-health-api/) — Liveness check.
- [Secret Store Integrations API](https://apis.io/apis/secretstore-sh/secretstore-sh-integrations-api/) — Vercel connections and the syncs that push an environment's values to a Vercel project's environment variables.
- [Secret Store Invites API](https://apis.io/apis/secretstore-sh/secretstore-sh-invites-api/) — Invite links that create an account or add someone to a project.
- [Secret Store Keys API](https://apis.io/apis/secretstore-sh/secretstore-sh-keys-api/) — The signed-in user's sealed-item keys and the ways to unlock them.
- [Secret Store Logins API](https://apis.io/apis/secretstore-sh/secretstore-sh-logins-api/) — Saved logins (URL, username, password, notes) on a project.
- [Secret Store Machine Identities API](https://apis.io/apis/secretstore-sh/secretstore-sh-machine-identities-api/) — CI identities that trade a provider's ID token for a short-lived agent token: list, register and revoke.
- [Secret Store Machine Keys API](https://apis.io/apis/secretstore-sh/secretstore-sh-machine-keys-api/) — Decryption keys of the account's own machines (CLI, GitHub Action): register, trust and revoke them.
- [Secret Store MCP API](https://apis.io/apis/secretstore-sh/secretstore-sh-mcp-api/) — The MCP endpoint. The tools are listed in the MCP reference, not here.
- [Secret Store Members API](https://apis.io/apis/secretstore-sh/secretstore-sh-members-api/) — Project members, their roles, the items shared with them and invites.
- [Secret Store Notifications API](https://apis.io/apis/secretstore-sh/secretstore-sh-notifications-api/) — The pending items shown in the notification tray and Web Push subscriptions.
- [Secret Store OAuth API](https://apis.io/apis/secretstore-sh/secretstore-sh-oauth-api/) — The OAuth 2.1 server for coding agents and the CLI: client registration, token and revoke.
- [Secret Store Projects API](https://apis.io/apis/secretstore-sh/secretstore-sh-projects-api/) — Create, read, update, archive and delete projects, and rotate a project's encryption key.
- [Secret Store Protection API](https://apis.io/apis/secretstore-sh/secretstore-sh-protection-api/) — Protect a project, a secret or a login behind a fresh second factor and an unlock list.
- [Secret Store Pull API](https://apis.io/apis/secretstore-sh/secretstore-sh-pull-api/) — Redeem a one-time pull ticket for an environment file.
- [Secret Store Seal API](https://apis.io/apis/secretstore-sh/secretstore-sh-seal-api/) — Items sealed in the browser: the project's sealed key and the wraps for each member.
- [Secret Store Secrets API](https://apis.io/apis/secretstore-sh/secretstore-sh-secrets-api/) — Secrets of one environment: list, create, change, reveal, version history, import, export and copy.
- [Secret Store Security API](https://apis.io/apis/secretstore-sh/secretstore-sh-security-api/) — Browsers' Content-Security-Policy violation reports.
- [Secret Store Share Links API](https://apis.io/apis/secretstore-sh/secretstore-sh-share-links-api/) — One-time links that hand one sealed item to someone without an account: create, list, unlock, revoke, and the recipient's reveal.
- [Secret Store Status API](https://apis.io/apis/secretstore-sh/secretstore-sh-status-api/) — Administrator only: the service status graph built from Sentry.
- [Secret Store Zero Knowledge API](https://apis.io/apis/secretstore-sh/secretstore-sh-zero-knowledge-api/) — Turn a project zero-knowledge (every value sealed in the browser) or back: the pending list, the switch and the attachment key hand-over.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Secret Store Agentic Access](https://apis.io/agentic-access/secretstore-sh/secretstore-sh-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [changePassword](https://apis.io/schemas/secretstore-sh/secretstore-sh-change-password/)
- [desktopLoopback](https://apis.io/schemas/secretstore-sh/secretstore-sh-desktop-loopback/)
- [passkeyRegister](https://apis.io/schemas/secretstore-sh/secretstore-sh-passkey-register/)
- [passkeyResponse](https://apis.io/schemas/secretstore-sh/secretstore-sh-passkey-response/)
- [passwordResetConfirm](https://apis.io/schemas/secretstore-sh/secretstore-sh-password-reset-confirm/)
- [signUp](https://apis.io/schemas/secretstore-sh/secretstore-sh-sign-up/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Secretstore Sh Context](https://apis.io/jsonld/secretstore-sh/secretstore-sh-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Secret Store Openapi Overlay](https://apis.io/overlays/secretstore-sh/secretstore-sh-openapi-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Secret Store API Rules](https://apis.io/rules/secretstore-sh/secretstore-sh-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Secret Store Authentication](https://apis.io/security/secretstore-sh/secretstore-sh-authentication/)
- [Secret Store Domain Security](https://apis.io/security/secretstore-sh/secretstore-sh-domain-security/)
- [Secret Store Vulnerability Disclosure](https://apis.io/security/secretstore-sh/secretstore-sh-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Secret Store Scopes](https://apis.io/scopes/secretstore-sh/secretstore-sh-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Secret Store Plans Pricing](https://apis.io/plans/secretstore-sh/secretstore-sh-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Secret Store Rate Limits](https://apis.io/rate-limits/secretstore-sh/secretstore-sh-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://secretstore.sh/)
- [Documentation](https://secretstore.sh/docs)
- [Getting started](https://secretstore.sh/docs/quick-start)
- [API reference](https://secretstore.sh/docs/api)
- [Pricing](https://secretstore.sh/pricing)
- [Sign up](https://secretstore.sh/sign-up)
- [Support](https://secretstore.sh/docs/support)
- [Security](https://secretstore.sh/security)
- [Terms of service](https://secretstore.sh/terms)
- [Privacy policy](https://secretstore.sh/privacy)

## API Evangelist rating

**Kin Score 65.9** — strong · rubric 0.43.0 · scored 2026-12-30

| Facet | Score |
|---|---|
| Discoverability | 81.7 |
| Contract quality | 54.5 |
| Contract governance | 79.1 |
| Operational transparency | 42.4 |
| Developer ergonomics | 66.7 |
| Access clarity | 59.1 |

**Agent readiness 54.9** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | served (partial credit) |
| Oss Agent Tooling | na |
| Cli | half (partial credit) |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |
| Per Operation Cost Declared | na |
| Ratelimit Headers Declared | na |

**Regulatory alignment 41.3** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/secretstore-sh/](https://apis.io/providers/secretstore-sh/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Secret Store: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/secretstore-sh/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
