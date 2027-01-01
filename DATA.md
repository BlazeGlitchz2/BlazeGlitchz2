# BlazeGlitchz2 — Verified Open-Source Data

Reference data for the profile showcase. Every PR below was checked directly against GitHub (state, title, merge timestamp) as of 2027-01-01.

## Headline Stats

| Stat | Value | Breakdown |
|---|---|---|
| Merged External PRs | **15** | orval-labs/orval ×7 · dgunning/edgartools ×2 · FalkorDB/Auryn ×2 · TanStack/virtual ×1 · ossf/cve-bin-tool ×1 · apmantza/pi-lens ×1 · honojs/middleware ×1 |
| Active Open External PRs | **32** | across 14 external repositories (see breakdown below) |
| Public Repositories | **38** | excluding the profile README repo (`BlazeGlitchz2/BlazeGlitchz2`); GitHub API `public_repos` returns 39 including it |
| Focus | — | AI Agents · Security · Dev Tools · MENA & Africa |

## Merged External PRs (15)

| # | Repository | PR | Title | Merged |
|---|---|---|---|---|
| 0 | orval-labs/orval | [#5223](https://github.com/orval-labs/orval/pull/5223) | fix(zod): render string propertyNames as record key schema | 2027-01-01 |
| 1 | orval-labs/orval | [#5198](https://github.com/orval-labs/orval/pull/5198) | fix(zod): merge renamed allOf objects with open parts | 2026-12-31 |
| 2 | orval-labs/orval | [#5190](https://github.com/orval-labs/orval/pull/5190) | fix(fetch): omit Content-Type for omitted optional JSON body | 2026-12-31 |
| 3 | orval-labs/orval | [#5105](https://github.com/orval-labs/orval/pull/5105) | fix(angular): avoid helper name collisions with imported bindings | 2026-12-29 |
| 4 | orval-labs/orval | [#5090](https://github.com/orval-labs/orval/pull/5090) | fix(core,orval): support itemSchema on ndjson streaming media types | 2026-12-29 |
| 5 | orval-labs/orval | [#5075](https://github.com/orval-labs/orval/pull/5075) | fix(core): guard binary fields from referenced schemas in url-encoded bodies | 2026-12-29 |
| 6 | orval-labs/orval | [#4957](https://github.com/orval-labs/orval/pull/4957) | fix(angular): pass responseType text to custom mutators | 2026-12-28 |
| 7 | FalkorDB/Auryn | [#1461](https://github.com/FalkorDB/Auryn/pull/1461) | fix(sha256): handle 64-char commit ids in impact, `_graph_at`, and git-info | 2027-01-01 |
| 8 | FalkorDB/Auryn | [#1427](https://github.com/FalkorDB/Auryn/pull/1427) | fix(git-source): support SHA-256 repositories via git plumbing | 2026-12-31 |
| 9 | TanStack/virtual | [#1513](https://github.com/TanStack/virtual/pull/1513) | fix(virtual-core): handle silent DOM-move resets for `anchorTo: 'end'` | 2027-01-01 |
| 10 | ossf/cve-bin-tool | [#6933](https://github.com/ossf/cve-bin-tool/pull/6933) | fix(input_engine): preserve triage fields from blank later rows | 2026-12-31 |
| 11 | apmantza/pi-lens | [#6813](https://github.com/apmantza/pi-lens/pull/6813) | fix(paths): route private extension checks through file-kinds | 2026-12-31 |
| 12 | dgunning/edgartools | [#2293](https://github.com/dgunning/edgartools/pull/2293) | fix(13f): avoid truncating leading digits when value starts left of `&lt;C&gt;` marker | 2026-12-31 |
| 13 | dgunning/edgartools | [#2273](https://github.com/dgunning/edgartools/pull/2273) | fix(proxy): pair multi-PEO names and compensation by IndividualAxis | 2026-12-28 |
| 14 | honojs/middleware | [#2425](https://github.com/honojs/middleware/pull/2425) | fix(zod-openapi): infer response types for numeric enum status keys | 2026-12-27 |

### Merged PRs by Repository

- **orval-labs/orval** — 7 (`#5223`, `#5198`, `#5190`, `#5105`, `#5090`, `#5075`, `#4957`)
- **dgunning/edgartools** — 2 (`#2293`, `#2273`)
- **FalkorDB/Auryn** — 2 (`#1461`, `#1427`)
- **TanStack/virtual** — 1 (`#1513`)
- **ossf/cve-bin-tool** — 1 (`#6933`)
- **apmantza/pi-lens** — 1 (`#6813`)
- **honojs/middleware** — 1 (`#2425`)

## Active Open External PRs (32)

Open pull requests authored by `BlazeGlitchz2` in third-party repositories, grouped by repository. Themes: security, authorization, SSRF, CSRF, PII redaction, OpenSSF, TanStack, GraphQL, and AI agent tooling.

| Repository | Open PRs | Focus examples |
|---|---|---|
| BuilderIO/agent-native | 13 | Reviewer email redaction in public shares; symlink escape blocking in ACP workspace; private file-upload URL blocking; cross-origin password sign-in rejection; CRM connection scope enforcement; scheduling ownership checks; observability trace sharing; resource-action-access docs |
| strawberry-graphql/strawberry | 3 | Value-based DataLoader cache interface for Redis/external caches; federation entity representation coercion; reject subscriptions over plain HTTP |
| TanStack/form | 3 | Normalize form-only global validation errors; svelte-form store bump; clear stale sync `onBlur` errors on field change |
| LearningCircuit/local-deep-research | 2 | Verify release assets on redispatch and PyPI on early exits; bind login/register password storage to active session |
| pgjones/hypercorn | 2 | Refuse excess HTTP/2 concurrent streams instead of closing connection; avoid crash when cancelled or reset HTTP/3 stream closes |
| ossf/cve-bin-tool | 1 | Decode packed xmlParserVersion and ignore ABI soname |
| orval-labs/orval | 1 | Prevent exponential blowup on cyclic and diamond `allOf` schemas in `mock` and `zod` |
| FalkorDB/Auryn | 1 | Resolve C#, Java, and Kotlin base types by generic arity |
| dgunning/edgartools | 1 | Exclude run-together schedule totals in BDC `PortfolioInvestments` |
| rsuite/rsuite | 1 | Pass `undefined` to dynamic bottom range shortcuts for incomplete or invalid arrays |
| vuejs/router | 1 | Skip `JSON.parse` when sessionStorage entry is missing |
| UsefulSoftwareCo/executor | 1 | Seal remote MCP session handles across worker replacements |
| githubnext/pdd-kit | 1 | Add `--format json` and `--json-out` receipt summary to trust-gate |
| sgasser/pasteguard | 1 | Keep UTF-16 surrogate pairs intact in streamed tool JSON (Anthropic) |

**Total open external PRs:** 13 + 3 + 3 + 2 + 2 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 = **32 across 14 external repositories.**

Additional open PRs exist in owned repositories (`BlazeGlitchz2/rankgun-v3` ×3, `BlazeGlitchz2/cryonex-appv2` ×2, `BlazeGlitchz2/cryonex-workspace` ×1, `BlazeGlitchz2/roblox-rank-racer` ×1) and are excluded from the external count.

## Flagship Owned Repositories

| Repository | Description | Stack / Link |
|---|---|---|
| **qalam** | Zero-dependency Python CLI & library for MENA & Africa script integrity, BiDi safety, RTL CSS auditing, localization QA, and offline Hijri/Ethiopian/Gregorian calendar conversion. | Python · [github.com/BlazeGlitchz2/qalam](https://github.com/BlazeGlitchz2/qalam) |
| **Cryonex-movie** | Cryonex: spatial smoked-glass media hub (React 19 + Tauri v2). | TypeScript · [github.com/BlazeGlitchz2/Cryonex-movie](https://github.com/BlazeGlitchz2/Cryonex-movie) · [cryonex-movie-beta.vercel.app](https://cryonex-movie-beta.vercel.app) |
| **cryonex-appv2** | Cryonex study-plan app — learn a topic from your school list, work through an example, and test yourself from memory. | TypeScript · [github.com/BlazeGlitchz2/cryonex-appv2](https://github.com/BlazeGlitchz2/cryonex-appv2) · [cryonex.app](https://www.cryonex.app) |
| **khatm-marketplace** | Khatm (خَتم) — curated Egyptian handmade craft marketplace for verified workshops in Fustat, Fayoum, Akhmim, and Assiut; all-in protected pricing with no hidden checkout fees. | Next.js / TypeScript · [github.com/BlazeGlitchz2/khatm-marketplace](https://github.com/BlazeGlitchz2/khatm-marketplace) · [khatm-marketplace.vercel.app](https://khatm-marketplace.vercel.app) |
| **forma3d** | Forma / Material World — bilingual digital material lab for 3D printing in Jubail: Three.js world, STL/3MF upload, configuration, live quotes, reservations, and upfront payment on Cloudflare D1 + R2. | React / TypeScript / Cloudflare · [github.com/BlazeGlitchz2/forma3d](https://github.com/BlazeGlitchz2/forma3d) · [forma3d-three.vercel.app](https://forma3d-three.vercel.app) |

## Showcase Cards

- `assets/oss-card-dark.svg` — 1200×220, lapis background with Egyptian gold accents, sun disk, pyramid silhouette, frieze bands.
- `assets/oss-card-light.svg` — 1200×220, sandstone/papyrus background with lapis numerals and gold accents, matching composition.
