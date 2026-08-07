# Slate → Mintlify: OpenAPI migration scope

What it takes to replace the hand-written Slate reference with a spec-driven
Mintlify site, and what it buys.

## Why bother

Mintlify renders an OpenAPI spec into per-endpoint pages with an interactive
playground and **auto-generated request samples in 17+ languages** (cURL, Python,
JavaScript, Node, PHP, Go, Java, Ruby, PowerShell, Swift, C#, .NET, TypeScript,
C, C++, Kotlin, Rust, Dart), configurable per project. AsyncAPI covers the
WebSocket channels, which Slate has no answer for at all.

None of that comes from porting prose. **It comes from the spec.** There is no
spec today — `openapi`/`swagger` returns zero hits across atlas, pythia and
persona — so this is a spec-authoring project with a documentation site attached,
not a migration.

## The surface

Route counts straight from the routers:

| Service | End-user routes | Excluded |
|---|---|---|
| **atlas** | `account` 34, `public` 6, `rewards` 2 | `admin` 176, `management` 23 |
| **pythia** | `/predictions/public` 18, `/predictions` (authed) 4 | `/predictions/admin` 7 |
| **persona** | `identity` 8, `resource` 54 | `admin` 55, `management` 17, `wealth` 10, `travel_rule` 2 |
| | **≈126** | **≈290** |

Admin and management are excluded, as expected — they are operator surfaces
behind separate auth, and publishing their shapes is free reconnaissance for
anyone probing the platform.

### The bigger exclusion nobody asks about

Excluding admin is the easy half. **The end-user routers still carry
exchange-era endpoints Calibri does not offer**, and a spec generated from routes
would publish every one of them:

- atlas `account`: `/deposits`, `/deposit_address`, `/withdraws`, `/withdraws/quote`, `/withdraws/limits`, `/beneficiaries`, `/internal_transfers`, `/sub_accounts`, `/customers`, `/fees`
- persona `resource`: sub-accounts, customers, merchant, webhooks, VASP lookups

These were removed from the docs when the custodial surface was dropped. A
generated spec would silently put them back.

So the spec is **curated, not dumped**: roughly **55–60 endpoints** of the ~126
that exist. The list is the current Slate reference plus the persona
identity/profile endpoints it under-documents.

> **Open issue, unrelated to docs.** `CustodyGateMiddleware` gates
> `/deposits` and `/withdraws` on `CUSTODIAL_DEPOSITS_ENABLED` /
> `CUSTODIAL_WITHDRAWALS_ENABLED`, **both defaulting to enabled**, and neither is
> set in `atlas/.env` or `calibri-prod/service-env-templates/atlas.env`. The
> custodial funding routes are therefore live in production while the docs say
> Calibri holds no balances. Set both to `false`, or the docs overstate.

## Can it be generated? Per service

Short answer: **partially, everywhere, and never completely.**

### atlas + persona (AdonisJS / TypeScript)

- **Requests** — VineJS validators already encode body and query shapes, and VineJS can emit JSON Schema. That is the cheap half, and it stays correct because it *is* the validator.
- **Responses** — produced by hand-written serializer classes with no schema attached. Nothing to generate from; these are authored.
- **Paths and methods** — readable from the router, but the routers include everything you are excluding, so path extraction is a starting list to curate rather than an output.

### pythia (Go / fasthttp)

Yes, Go is fine — but with one real complication.

- `swaggo/swag` parses annotation comments above handlers and emits Swagger 2.0 (convert to OpenAPI 3.1). It reads **comments, not routes**, so fasthttp being non-standard does not matter.
- **Typed responses generate cleanly.** `models.Event`, `models.MarketMeta`, `SettlementPanel`, `SeriesRef`, `TagRef` are structs with json tags — exactly what swag wants.
- **`map[string]any` responses do not.** `marketPayload()` builds its result as a map by marshalling `MarketMeta` and merging engine config fields; the asset handlers build `map[string]any` inline. swag cannot infer a schema from a map, so these need response structs declared for documentation, or hand-written schemas.

That is worth doing regardless: the market payload is the single most-consumed
response on the platform and it currently has no type. Giving it one makes the
spec generate *and* stops the list/detail divergence from recurring.

### WebSocket

AsyncAPI 3, hand-authored. Six channel shapes: `{market}.ob-snap`,
`{market}.ob-inc`, `{market}.kline-{period}`, `{market}.trades`,
`crypto.{symbol}`, and the private `order` / `trade` / `balance` trio. Small, and
currently documented only as prose.

## The part that actually decides whether this is worth doing

**A spec that drifts is worse than no spec**, because it looks authoritative. The
fee curve is the precedent: three copies of one formula, all green tests, one of
them wrong for weeks.

So the spec ships with contract tests — real responses validated against the
schema in CI, per service. Without that, this is a one-off transcription that is
wrong within a month. With it, the spec is the thing that fails the build when a
serializer changes.

## Status

**Phase 1 is done.** pythia's public surface generates from handler annotations
via `swaggo/swag` v2 (`--v3.1`), 18 paths, validated by Redocly and by Mintlify,
and synced to the docs repo by CI on every master build. See
`pythia:scripts/gen-openapi.sh` and `pythia:.github/workflows/openapi.yml`.

Three things that were not obvious going in, recorded so phases 2 and 3 do not
rediscover them:

- **swag reproduced the hand-authored spec exactly** — same 18 paths, and every schema matching field for field with no type differences. It resolves shadowed json tags the way the encoder does, which is what the whole embedded-`MarketMeta` design depended on.
- **Generation was non-deterministic** until the scan was fixed. `--dir ./,./internal/api` walked the package twice under two names and map iteration decided which won, so consecutive runs differed. A drift check against a non-deterministic generator fails on every build and gets switched off within a week.
- **Two things no annotation can express**, handled in a post-processing step rather than by hand-editing an output that is regenerated: `security: []`, and stripping the Go package prefix swag puts on every schema name (`internal_api.MarketPayload` would otherwise become the class name in every generated SDK).

## Phases 2 and 3 are not a repeat of phase 1

The AdonisJS services need a tooling decision **and** a typing effort, and the
typing is the larger half.

**Tooling.** `@foadonis/openapi` (decorator-based) and `adonis-autoswagger`
(route + comment scanning) both support Adonis 6, and atlas and persona both
satisfy the peer ranges (`@adonisjs/core` ^6.18, lucid ^21.6, vine ^3.0,
luxon ^3.6). Either is a new runtime dependency in two production API services.

**The blocker is the same one pythia had, worse.** Serializers return
`const data: any = {}`, so there is no type to generate from — and the shape is
*conditional on options*:

```ts
if (options.includeTimestamps) { data.created_at = … }
if (options.includeId)         { data.id = … }
```

One serializer therefore produces several shapes, the public one being a subset
of the admin one. Fixing that is design work — a declared return type per
serializer per context — not a mechanical annotation pass. It also touches
serializers the admin surfaces depend on, so it is not scoped to the public API.

### The tooling question, answered

`@foadonis/openapi` **is** the Grape::Entity model, restored. It wraps
`@martin.xyz/openapi-decorators`, whose surface is the familiar NestJS-style set,
and it closes every gap that made the serializers a problem:

| Need | What it provides |
|---|---|
| One declaration that is the type *and* the schema *and* the docs | `@ApiProperty()` / `@ApiPropertyOptional()` on an entity class |
| Keep 176 admin + 23 management routes out of the spec | `@ApiExcludeController()` / `@ApiExcludeOperation()` |
| Paths and methods | Discovered from the Adonis router automatically |
| Request bodies | Generated from the VineJS validators already written |
| Export for CI | `openapi.buildDocument()` is exposed as a service, so a small ace command writes the file — no need to boot an HTTP server and scrape `/api.yaml` |

**What it does not do is serialize.** It documents. The serializer still builds
the object; the entity class gives that object a *type*. Which is the part worth
having: TypeScript then fails the build on a missing or misnamed field, where
Grape::Entity only ever failed at runtime.

### The shape it gives back

An entity class replaces the untyped literal:

```ts
export class AccountEntity {
  @ApiProperty({ description: 'Currency code.' })
  declare currency: string

  @ApiProperty({ description: 'Available balance — the mirror of your on-chain Safe.' })
  declare balance_safe: string

  @ApiProperty({ description: 'Reserved by resting orders and their fee reserve.' })
  declare locked_safe: string

  @ApiPropertyOptional({ description: 'On-chain balance of the linked wallet, when the scanner has seen it.' })
  declare balance_eoa?: string
}
```

and the serializer declares what it returns:

```ts
static async serialize(account: Account): Promise<AccountEntity> { … }
```

**The conditional-shape problem solves itself.** Today one serializer emits
several shapes via `options.includeTimestamps` / `includeId` / and the rest, with
the public one an accident of which flags were passed. As types that becomes
`AccountEntity` and `AdminAccountEntity extends AccountEntity` — the public shape
is a declared subset rather than a flag nobody can audit. That is Grape::Entity's
`expose … if:` replaced by something the compiler checks.

### What it costs

- A runtime dependency in two production API services.
- One entity class per exposed entity — roughly 25 across atlas and persona for the curated surface.
- Decorators on the controllers for operations and responses.
- A contract test per service, because documenting is not serialising and only a test proves the two agree.

The alternative — hand-written descriptive types with a separate hand-written
schema — costs the same authoring effort and keeps the two able to disagree.
There is no version of this where the entities do not get written; the only
question is whether writing them also produces the spec.

**Recommended sequencing:**

1. Install `@foadonis/openapi` in atlas and add the ace export command.
2. Write entity classes for the ~24 curated member endpoints, public context only, and give each serializer a declared return type. Leave the admin contexts alone — they are excluded from the spec, so they can stay untyped until someone wants them typed for their own sake.
3. Contract-test with auth, which pythia's public surface did not need.
4. persona last — same shape, smaller, and it benefits from whatever pattern atlas settles on.

Phase 1 shipped without any of this, which was the point of doing it first.

## Phases

| Phase | Work | Output |
|---|---|---|
| **1. pythia public** | Response structs for the map-built payloads; annotate; generate; contract-test | 18 endpoints, the whole unauthenticated surface — usable on its own |
| **2. atlas member** | VineJS → request schemas; author response schemas; contract-test | +24 curated endpoints incl. the CTF and session-key surface |
| **3. persona identity** | Auth, sessions, SIWE, profile, KYC | +14 curated endpoints |
| **4. AsyncAPI** | Nine channels | WebSocket reference |
| **5. Mintlify** | `docs.json` wiring, `x-codeSamples` for HMAC signing and EIP-712 order construction, port the conceptual pages as MDX | The site |

Phase 1 is the honest pilot: it is the surface most people integrate against
first, it is entirely public so it is testable without credentials, and it
contains the `map[string]any` problem — so finishing it tells you what the other
two cost.

**Hand-written samples are non-negotiable for two flows.** No generator produces
a correct HMAC signing example (nonce + key + METHOD + path + body, signed over
the exact transmitted bytes) or an EIP-712 order construction. Those stay
authored via `x-codeSamples`, and the generated samples surround them.

## Decisions needed

1. **One Mintlify project or two?** The knowledge base is at `docs.calibri.io`. Mintlify supports multiple tabs/anchors, so the API reference could be a tab on the same site rather than a second deployment at `api.calibri.io`. Cheaper to run, one search index, one nav — but it merges two audiences.
2. **Where does the spec live?** Per-service in each repo (stays close to the code, contract tests run in that repo's CI) versus one combined spec in this repo (one artefact for Mintlify). Per-service plus a build step that merges is the usual answer.
3. **Does the playground point at production?** An interactive playground against live endpoints is excellent for public market data and hazardous for order placement.

## What this does not change

The Slate site works. Nothing here is urgent, and phase 1 can ship without
committing to phases 2–5.
