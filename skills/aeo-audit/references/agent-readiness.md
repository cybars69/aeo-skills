# Agent Readiness (companion score)

> Companion to the AEO composite. **Does not change** Extractability / Question / Schema / Evidence arithmetic. Agents still need crawl access and clean text even when they never call MCP.

**Scoring Model Version: v1.1** — AEO four-dimension scores remain comparable to v1. `agent_readiness` is new.

Authoritative check lists for Cloudflare / [Is It Agent Ready](https://isitagentready.com) style discovery. Subagent: `references/agents/aeo-agents.md`.

---

## What this score is

| Score | Question |
|-------|----------|
| **AEO (0–100)** | Can an answer engine extract a trusted passage? |
| **Agent Readiness (0–100)** | Can an *agent* discover policy, fetch a markdown variant, and find machine endpoints? |

A local bakery can be A-grade AEO and C-grade Agent Readiness. That is expected. Do not average the two into one vanity number.

Optional corroboration (not required, never the only evidence):

```
POST https://isitagentready.com/api/scan
Content-Type: application/json

{"url": "https://example.com"}
```

If the scanner responds, map its `checks.*.status` fields to the inventory table. If it fails, time out, or the URL must stay private, skip it and use first-party fetches.

Do **not** `POST` registration or auth endpoints (especially `/agent/auth`). Discovery documents only.

---

## Formula

```
Agent Readiness = Crawl Policy + Agent Content Access + Discovery Surfaces + Auth & Protocols
```

Each block is capped at its max. N/A rows award **full points** for that row (see N/A rules). Round the total to an integer 0–100.

| Grade | Range |
|-------|-------|
| A | 85–100 |
| B | 70–84 |
| C | 50–69 |
| D | 30–49 |
| F | 0–29 |

---

## N/A rules

Award the row's full points when the site **honestly has no surface** for that protocol. Missing is a real zero when the surface is expected.

| Block | Always scored (every site) | N/A unless API / agent / SaaS product is Observed |
|-------|----------------------------|---------------------------------------------------|
| Crawl Policy | All rows | — |
| Agent Content Access | Markdown negotiation | Link relation extras stay in Discovery |
| Discovery Surfaces | — | API catalog, A2A card, skills index |
| Auth & Protocols | — | auth.md, OAuth, PRM, MCP, WebMCP, DNS-AID, Web Bot Auth |

**SaaS / technology** (and any site with a public API, docs portal, or agent product): do **not** N/A Discovery or Auth rows. Missing is a gap.

**Publisher / Local / E-commerce / Agency** without an Observed public API or agent: N/A those protocol rows.

**Web Bot Auth** (JWKS at `/.well-known/http-message-signatures-directory`): N/A unless the site **sends** bot/agent HTTP to others (crawler product). Inbound Cloudflare Bot Fight is not the same check.

---

## Dimension A: Crawl Policy (30)

Aligned with [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309), [sitemaps.org](https://www.sitemaps.org/protocol.html), [AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/), [Content Signals](https://contentsignals.org/).

| Check | Points | Pass | Fail |
|-------|--------|------|------|
| `GET /robots.txt` | 8 | HTTP 200, `Content-Type` includes `text/plain`, at least one `User-agent` with `Allow` and/or `Disallow` | Missing, HTML error page, empty |
| Sitemap | 7 | Valid XML at `/sitemap.xml` **or** URL in `Sitemap:` line; `<url><loc>` canonicals; HTTP 200 | Missing, non-XML, not referenced and not at root |
| Explicit AI bot rules | 9 | Distinct `User-agent` blocks (not only `*`) for the bots below, each with Allow/Disallow matching stated policy | Only `User-agent: *` |
| Content-Signal | 6 | `Content-Signal:` under a User-agent block declaring `ai-train`, `search`, and `ai-input` as `yes` or `no` | Absent |

**AI crawlers to look for** (from [Is It Agent Ready ai-rules](https://isitagentready.com/.well-known/agent-skills/ai-rules/SKILL.md)):

`GPTBot`, `OAI-SearchBot`, `Claude-Web`, `Google-Extended`, `Amazonbot`, `anthropic-ai`, `Bytespider`, `CCBot`, `Applebot-Extended`

Scoring the 9 points: 5+ named AI agents with explicit rules = 9; 2–4 = 5; 1 = 2; 0 = 0.

**Content-Signal meanings** ([contentsignals.org](https://contentsignals.org/)):

| Signal | Means |
|--------|--------|
| `search` | Search index + short excerpts. Does **not** include AI-generated search summaries |
| `ai-input` | RAG / grounding / live taking of content for generative answers |
| `ai-train` | Training or fine-tuning models |

Example (search yes, train/input no):

```
User-agent: *
Content-Signal: ai-train=no, search=yes, ai-input=no
Allow: /
```

Path-scoped form is valid: `Content-Signal: /blog/ ai-train=no, search=yes, ai-input=no`.

Preferences are not a technical lock. Say so in the report. Do not invent a legal opinion.

Cloudflare: [AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/) can emit robots rules and Content Signals from the dashboard.

Scanner keys: `checks.discoverability.robotsTxt`, `checks.discoverability.sitemap`, `checks.botAccessControl.robotsTxtAiRules`, `checks.botAccessControl.contentSignals`.

---

## Dimension B: Agent Content Access (25)

Aligned with [Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/) and [markdown-negotiation skill](https://isitagentready.com/.well-known/agent-skills/markdown-negotiation/SKILL.md). Also [llmstxt.org](https://llmstxt.org/) as related (not a substitute for `Accept` negotiation).

| Check | Points | Pass |
|-------|--------|------|
| Markdown negotiation | 16 | Request homepage with `Accept: text/markdown`. Response `Content-Type` includes `text/markdown`, body is markdown (not the HTML document). HTML still served for normal `Accept` |
| Token header | 4 | `x-markdown-tokens` present on the markdown response (Cloudflare also may send `x-original-tokens`) |
| Cache/vary hygiene | 5 | `Vary` includes `Accept`, or equivalent evidence that HTML and markdown are different variants |

If markdown works but token headers are absent, still award 16+5 (or 16 only if Vary missing).

**How to fetch**

```
GET {url}/
Accept: text/markdown
```

Cloudflare zones can enable conversion in AI Crawl Control (`content_converter`) on Pro+ without origin changes. Origin `content-signal` headers are preserved; otherwise Cloudflare may default `Content-Signal: ai-train=yes, search=yes, ai-input=yes` on converted responses — flag a mismatch with robots.txt policy.

Limits (Cloudflare converter): HTML only, origin body ≤ 2 MB.

Scanner key: `checks.contentAccessibility.markdownNegotiation`.

---

## Dimension C: Discovery Surfaces (25)

### Link headers (8) — [RFC 8288](https://www.rfc-editor.org/rfc/rfc8288), [RFC 9727 §3](https://www.rfc-editor.org/rfc/rfc9727#section-3)

Homepage `Link` headers (multiple headers or comma-separated). Look for `rel`:

| Rel | Role |
|-----|------|
| `api-catalog` | Points at the catalog (often `/.well-known/api-catalog`) |
| `service-desc` | OpenAPI / machine description |
| `service-doc` | Human docs |
| `describedby` | Additional description |

Example: `Link: </.well-known/api-catalog>; rel="api-catalog"`

Cloudflare: [Transform Rules](https://developers.cloudflare.com/rules/transform/) or [Workers](https://developers.cloudflare.com/workers/) can add Link headers without origin edits.

Scanner: `checks.discoverability.linkHeaders`.

N/A = 8 if no public API.

### API catalog (7) — [RFC 9727](https://www.rfc-editor.org/rfc/rfc9727)

- `GET /.well-known/api-catalog`
- HTTP 200
- `Content-Type` includes `application/linkset+json` (profile `https://www.rfc-editor.org/info/rfc9727` recommended)
- JSON `linkset` array; entries with `anchor` and links `service-desc` (OpenAPI), `service-doc` (docs), optional `status` (health)

N/A = 7 if no public API. Scanner: `checks.discovery.apiCatalog`.

### A2A Agent Card (5) — [A2A discovery](https://a2a-protocol.org/latest/topics/agent-discovery/)

- `GET /.well-known/agent-card.json` (RFC 8615 well-known)
- HTTP 200 JSON
- Identity: `name`, `description` (and `version` if present)
- Service: `url` or `supportedInterfaces` with URL + transport
- `capabilities` and `skills` (`id`, `name`, `description` each)

Do not require a public card if the agent is private; then N/A = 5 and say so.

Cloudflare: [Agents SDK](https://developers.cloudflare.com/agents/). Scanner: `checks.discovery.a2aAgentCard`.

### Agent Skills index (5) — [Discovery RFC v0.2.0](https://github.com/cloudflare/agent-skills-discovery-rfc)

- `GET /.well-known/agent-skills/index.json` HTTP 200 JSON
- `$schema`: `https://schemas.agentskills.io/discovery/0.2.0/schema.json`
- `skills[]` each with `name` (Agent Skills name rules), `type` (`skill-md` or `archive`), `description`, `url`, `digest` (`sha256:` + 64 hex)

N/A = 5 if the org publishes no skills. Scanner: `checks.discovery.agentSkills`.

---

## Dimension D: Auth & Protocols (20)

### `/auth.md` (4)

From the Auth.md agent-registration skill used by Is It Agent Ready:

- `GET /auth.md` as markdown
- H1 contains `auth.md` (e.g. `# auth.md`)
- Prefer `/.well-known/oauth-protected-resource` with `resource`, `authorization_servers`, `scopes_supported`, `bearer_methods_supported` including `header`
- Each advertised AS at `/.well-known/oauth-authorization-server` with matching `issuer`
- `agent_auth` block: `skill`, `register_uri`, at least one complete registration method
- If no OAuth: self-contained audience, registration URLs, methods, credential use
- Flow extras (not required for detection): ID-JAG, verified email, anonymous identity types

**Never** probe `POST /agent/auth` during an audit.

N/A = 4 if the product has no agent login. Scanner: `checks.discovery.authMd` when present.

### OAuth / OIDC discovery (4) — [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414), [OIDC Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html)

JSON 200 at `/.well-known/openid-configuration` **or** `/.well-known/oauth-authorization-server` with `issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`, plus `grant_types_supported` and `response_types_supported`.

Cloudflare: [Access](https://developers.cloudflare.com/cloudflare-one/identity/) or Workers to proxy metadata.

Scanner: `checks.discovery.oauthDiscovery`. N/A = 4 if no API auth.

### Protected resource metadata (3) — [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728)

- `GET /.well-known/oauth-protected-resource` JSON 200
- `resource`, `authorization_servers`
- `scopes_supported` optional
- 401 `WWW-Authenticate` may include `resource_metadata` (note if seen; not required to pass)

Scanner: `checks.discovery.oauthProtectedResource`. N/A = 3 if no OAuth-protected API.

### MCP Server Card (3)

Is It Agent Ready still checks `GET /.well-known/mcp/server-card.json` ([SEP-1649](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1649) / [SEP-2127](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2127)). The experimental extension is moving single-server cards toward `GET /server-card` with `Accept: application/mcp-server-card+json`.

**Pass** if any of these is valid JSON 200:

- `/.well-known/mcp/server-card.json`
- `/server-card`
- `/.well-known/mcp.json` only if it is clearly a server card, not a registry `server.json`

Expect `serverInfo.name` + `serverInfo.version` (or top-level `name`/`version`), a transport `endpoint` (e.g. `/mcp`), and `capabilities` (tools / resources / prompts).

Label the check **experimental**. Cloudflare: Agents SDK / Workers. Scanner: `checks.discovery.mcpServerCard`. N/A = 3 if no MCP server.

### WebMCP (2) — [WebMCP](https://webmachinelearning.github.io/webmcp/), [Chrome EPP](https://developer.chrome.com/blog/webmcp-epp)

- Imperative: `navigator.modelContext.registerTool()` with `name`, `description`, `inputSchema`, `execute`; unregister via `AbortController`
- Declarative: HTML form tools (spec)

Detection: HTML/JS contains `modelContext.registerTool` **or** a real browser load shows registered tools. Static fetch miss = Needs verification, score 0 unless browser confirmed.

Scanner: `checks.discovery.webMcp`. N/A = 2 if the site is not an interactive app.

### DNS-AID (2)

- Records under `_agents.{domain}`, e.g. `_index._agents.example.com`, `_a2a._agents.example.com`
- `SVCB` or `HTTPS` with `alpn` and port/host params
- Experimental keys as `keyNNNNN` until registered
- DNSSEC recommended for public zones (Needs verification unless DoH + DS/RRSIG evidence)

Query DoH: `https://cloudflare-dns.com/dns-query` (`application/dns-json` or DNS-message), fallback `https://dns.google/resolve`.

Example:

```
_a2a._agents.example.com. 3600 IN SVCB 1 agent.example.com. alpn="a2a" port=443 mandatory=alpn,port
```

Scanner: `checks.discoverability.dnsAid`. N/A = 2 if no agent endpoints in DNS.

### Web Bot Auth directory (2) — [IETF WebBotAuth](https://datatracker.ietf.org/wg/webbotauth/about/), [Cloudflare Web Bot Auth](https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/)

For **outbound** bot identity:

- JWKS at `/.well-known/http-message-signatures-directory`
- At least one public key; Cloudflare verifies Ed25519 (`kty` OKP, `crv` Ed25519, `x`)
- Directory responses should use `Content-Type: application/http-message-signatures-directory+json` and HTTP Message Signatures (`Signature`, `Signature-Input` with `tag=http-message-signatures-directory`)
- Signed **requests** the bot sends should include `Signature-Agent`, `Signature-Input` (`tag=web-bot-auth`), `Signature`

N/A = 2 unless the audited org operates a crawler. Scanner: `checks.botAccessControl.webBotAuth`.

---

## Issue priority (Agent Readiness only)

| Priority | Typical |
|----------|---------|
| Critical | `robots.txt` missing/broken; AI bots blocked while the user wants AI answers; markdown returns HTML |
| High | No AI User-agent rules; no Content-Signal; SaaS missing API catalog or OAuth discovery |
| Medium | Missing Link headers, skills index, A2A card on an agent product |
| Low | Missing `x-markdown-tokens`, DNS-AID, WebMCP on a static brochure |

Point impact is the row's points, not AEO composite points. Tag issues `dimension: agent_readiness`.

---

## Recs to emit (copy-ready)

Always include a short **fix** that matches the failed check (robots snippet, `Accept` test, well-known JSON stub with `[TODO]`). Prefer Cloudflare dashboard paths only when the zone is Observed on Cloudflare (`cf-ray` or similar) — otherwise give origin-level recs and mention Cloudflare as optional.
