<div align="center">

# Daniel Silva

**Senior Backend &amp; Real-Time Systems Engineer** · TypeScript/Node · Python · Rust

Industrial IoT, real-time telemetry and offline-first systems

Caracas, Venezuela · Remote, hours overlapping the Americas

[![Portfolio](https://img.shields.io/badge/Portfolio-danielsilvarojas.dev-0B7A4B?style=flat-square&logo=vercel&logoColor=white)](https://danielsilvarojas.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-daniel--alejandro--silva--rojas-0B7A4B?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/daniel-alejandro-silva-rojas/)
[![Email](https://img.shields.io/badge/Email-available%20on%20request-0B7A4B?style=flat-square&logo=maildotru&logoColor=white)](mailto:dsrglrm&#64;gmail&#46;com)
[![Open to work](https://img.shields.io/badge/open%20to-senior%20remote%20%26%20freelance-0B7A4B?style=flat-square)](https://www.linkedin.com/in/daniel-alejandro-silva-rojas/)

</div>

---

I build the software industrial operations depend on: real-time telemetry, networked hardware
control, and systems that keep working when the network does not. Five years, four production
systems, 3,000+ commits — shipped alongside my Computer Science degree, not after it.

## Read the code

My production work is private (NDA), so this section carries the proof instead: **recent, public
code in the stack I actually ship — Rust, Go, TypeScript.** Each one ships its own architecture
write-up, and seven of the eight run a green GitHub Actions pipeline on every push.

| Repository | Stack | Start at |
| :-- | :-- | :-- |
| **[syncshell](https://github.com/Dan178A/syncshell)**<br>offline-first desktop runtime in a single binary | `Rust` `Tauri 2` `SQLite WAL` `Go` `Vue 3` | [`update.rs`](https://github.com/Dan178A/syncshell/blob/main/src-tauri/src/update.rs) — atomic updater: SHA-256 checked **before** extraction, zip-slip guard, `.pending` swap for Windows-locked binaries, rollback on failed healthcheck.<br>[`db.rs`](https://github.com/Dan178A/syncshell/blob/main/src-tauri/src/db.rs) — idempotent `sync_outbox`; replaying a key never duplicates, reusing it with different content returns `conflict`. |
| **[kipugrid](https://github.com/Dan178A/kipugrid)**<br>catalog-driven multi-tenant ops workspace | `Go` `PostgreSQL 17` `Nuxt 4` | [`002_rls_app_role.sql`](https://github.com/Dan178A/kipugrid/blob/main/migrations/002_rls_app_role.sql) — tenant isolation enforced by the engine (`FORCE ROW LEVEL SECURITY`), not by application code.<br>[`query.go`](https://github.com/Dan178A/kipugrid/blob/main/api/internal/query/query.go) — one generic, catalog-typed query layer instead of a CRUD screen per module. |
| **[cloakreel](https://github.com/Dan178A/cloakreel)**<br>fail-closed leak scanner for NDA/PII/EXIF before publishing | `Rust` `Nuxt 4` | [`matcher.rs`](https://github.com/Dan178A/cloakreel/blob/main/scanner/src/matcher.rs) — `aho-corasick` term matching, Unicode-aware.<br>[`strip.rs`](https://github.com/Dan178A/cloakreel/blob/main/scanner/src/strip.rs) — exit codes `0/1/2` designed to gate a CI pipeline, not to print warnings. |
| **[pinlens](https://github.com/Dan178A/pinlens)**<br>photos anchored to 2D floor plans, live | `Go` `WebSockets` `Next.js 15` `PostgreSQL 17` | [`ingest.go`](https://github.com/Dan178A/pinlens/blob/main/server/internal/ingest/ingest.go) — uploads answer `202` and land in a worker pool; EXIF read and thumbnails generated in pure Go, no CGO.<br>[`hub.go`](https://github.com/Dan178A/pinlens/blob/main/server/internal/hub/hub.go) — WebSocket fan-out. |
| **[foliopress](https://github.com/Dan178A/foliopress)**<br>block editor that compiles to a deterministic PDF | `Go` `Typst` `Next.js 15` | [`typst.go`](https://github.com/Dan178A/foliopress/blob/main/server/internal/compiler/typst.go) — layout solved by Typst from a millimetre-based JSON contract, so nothing depends on browser zoom or DOM capture.<br>[`validate.go`](https://github.com/Dan178A/foliopress/blob/main/server/internal/contract/validate.go) — the contract is the API. |
| **[bridgemind](https://github.com/Dan178A/bridgemind)**<br>document copilot that is not allowed to write SQL | `Python` `FastAPI` `Qdrant` `PostgreSQL 17` | [`001_rpc_whitelist.sql`](https://github.com/Dan178A/bridgemind/blob/main/sql/001_rpc_whitelist.sql) — the model picks an intent and typed arguments; the database only runs pre-authorised functions. |
| **[meshpulse](https://github.com/Dan178A/meshpulse)**<br>3D mesh study in the browser | `Rust/WASM` `Three.js` `Nuxt 4` | [`decimate.rs`](https://github.com/Dan178A/meshpulse/blob/main/engine/src/decimate.rs) — geometry kernel compiled to WASM; [`wasm_api.rs`](https://github.com/Dan178A/meshpulse/blob/main/engine/src/wasm_api.rs) is the boundary. |
| **[agentdesk](https://github.com/Dan178A/agentdesk)**<br>desktop chat over local and cloud Ollama | `Tauri 2` `Rust` `React 18` `TS strict` | [`skills.rs`](https://github.com/Dan178A/agentdesk/blob/feature/agentdesk/src-tauri/src/skills.rs) — skills loaded from disk and exposed to the model; [`ContextMeter.tsx`](https://github.com/Dan178A/agentdesk/blob/feature/agentdesk/src/components/ContextMeter.tsx) — token-accurate context accounting. |

> [!TIP]
> **Got five minutes?** Read syncshell's `update.rs` and kipugrid's `002_rls_app_role.sql`. Those two
> show how I handle what actually breaks in the field: partial updates and tenant isolation.

## In production, under NDA

Four client systems, versioned and running in the field. I can describe architecture, decisions and
trade-offs — not business data. Happy to walk through any of them live, with references.

The client organisation's repositories are private by policy, so an empty org page is the expected
state, not a missing portfolio. The public code above exists precisely so nobody has to take this
section on faith.

| Result | What it means | Where |
| :-- | :-- | :-- |
| `200–500 ms` → `1–10 ms` | Replaced HTTP polling with a full-duplex WebSocket architecture; the server pushes state changes instead of the client re-asking for data that has not changed. Bandwidth down up to `95%`. | Industrial Digital Twin |
| `524 of 681` commits | Principal author and architect over five years, 398 files, version `12` in real field use. | IoT hardware control |
| `100%` offline | Plant floor runs with no internet and reconciles bidirectionally when connectivity returns. Zero field work lost. | Offline-first ecosystem |
| `20/20` + mention | Undergraduate thesis graded maximum with a Publication Mention, University of Zulia. | Video stabilization |

<details>
<summary><strong>Industrial IoT hardware control</strong> — operates inspection cameras from two networked machines, unattended in the field · <em>2022–2026</em></summary>

<br>

Desktop application that coordinates industrial inspection cameras across two machines with no
technical support present on site.

- **Dual-PC architecture** — the same executable relaunches itself and assumes its role, server or
  client, with zero manual setup by the operator.
- **Resilient transfer** — chunked image transfer with reassembly and connection-drop handling.
- **No dead UI** — explicit timeouts at every network boundary, so a powered-off camera never
  freezes the interface.
- **Refactored under delivery** — monolith to modular library without stopping shipping, with a
  pytest/pytest-qt suite and a versioned Windows installer.

`Python` · `PyQt5` · `OpenCV` · `Socket.IO` · `matplotlib` · `pytest` · `PyInstaller`

</details>

<details>
<summary><strong>Offline-first ecosystem</strong> — 100% offline on plant floors, bidirectional cloud sync · <em>2023–2026</em></summary>

<br>

Desktop client that operates with no connectivity and reconciles with the cloud once the network
returns.

- **Sync that survives the field** — per-endpoint sync state, connectivity detection and retries.
- **Self-contained delivery** — a Python orchestrator brings up a portable database, Node/TypeScript
  services and the API, packaged in an installer that resolves its own dependencies.
- **Applied AI in-product** — custom audio transcription and synthesis pipeline (FastAPI/Uvicorn).
- **CI/CD** — GitHub Actions, tests with configuration isolation and connection pooling.

`Python` · `FastAPI` · `Node/TS` · `MariaDB` · `S3` · `GitHub Actions`

</details>

<details>
<summary><strong>Industrial time-series analysis</strong> — detects thermal cycles, replaced manual spreadsheet work · <em>2024–2026</em></summary>

<br>

Finds thermal cycles and gradient key points in sensor series.

- **Detection that does not break** — peak and valley detection with SciPy over a smoothed signal,
  plus interpolation of faulty readings.
- **Format-change resilient** — Polars pipeline adapted to two source-format changes without a
  rewrite.
- **Engineering-ready outputs** — structured JSON per cycle, an Excel table and an annotated plot.

`Python` · `Polars` · `NumPy` · `SciPy` · `matplotlib`

</details>

<details>
<summary><strong>DropAudio CCS</strong> — my own e-commerce product, in production · <em>founder &amp; architect</em></summary>

<br>

Built end to end and operating today at **[dropaudioccs.com](https://dropaudioccs.com)** with 102+
verified reviews.

- **Full stack ownership** — Nuxt 3 SSR storefront on Vercel, Supabase/PostgreSQL with row-level
  security.
- **Custom multi-currency checkout** — USDT, Zinli and Pago Móvil with live rates.
- **Admin panel** — inventory, sales, deliveries, real-time orders and a PDF catalog.
- **Resilient by design** — backup catalog, automated web push via `pg_cron`, technical SEO.

`Nuxt 3` · `Vue 3` · `Supabase` · `PostgreSQL` · `Vercel`

</details>

## Research & earlier public work

| Repository | What it is |
| :-- | :-- |
| **[System_Stabilization_Interpolation](https://github.com/Dan178A/System_Stabilization_Interpolation)** | Video stabilization for mobile devices using motion meshes and interpolation, with algorithm weights predicted by a neural network. Undergraduate thesis — 20/20 with a Publication Mention. |
| **[FlowNet_Video_Stabilization](https://github.com/Dan178A/FlowNet_Video_Stabilization)** | Global camera-motion estimation distilled from a PWC-Net, QP-smoothed camera path, multi-scale photometric refinement. |
| **[extract_rif](https://github.com/Dan178A/extract_rif)** | FastAPI microservice turning Venezuelan RIF tax documents into structured JSON, with a dual-engine PaddleOCR pipeline and a fail-safe response contract. |
| **[RealtimeVoiceAssistant](https://github.com/Dan178A/RealtimeVoiceAssistant)** | Conversational voice assistant with streaming transcription and synthesis; the latency-critical audio path is written in Rust. |
| **[dropaudio-reel-studio](https://github.com/Dan178A/dropaudio-reel-studio)** | Phone footage to a finished CapCut draft with local AI: transcription, take selection, script and timeline assembly. A two-hour edit becomes fifteen unattended minutes. |
| **[my_resume_landing](https://github.com/Dan178A/my_resume_landing)** | Source of this portfolio — Vue 3 + TypeScript, i18n, structured data and the tests behind it. |

## Stack

**Languages**

![Rust](https://img.shields.io/badge/Rust-555?style=flat-square&logo=rust&logoColor=white)
![Go](https://img.shields.io/badge/Go-555?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-555?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-555?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-555?style=flat-square&logo=cplusplus&logoColor=white)

**Real-time, desktop &amp; embedded**

![Tauri](https://img.shields.io/badge/Tauri%202-555?style=flat-square&logo=tauri&logoColor=white)
![Qt](https://img.shields.io/badge/PyQt5-555?style=flat-square&logo=qt&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-555?style=flat-square&logo=socketdotio&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-555?style=flat-square&logo=grpc&logoColor=white)
![WASM](https://img.shields.io/badge/WASM-555?style=flat-square&logo=webassembly&logoColor=white)

**Data, vision &amp; applied AI**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-555?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-555?style=flat-square&logo=sqlite&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-555?style=flat-square&logo=polars&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-555?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-555?style=flat-square&logo=scipy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-555?style=flat-square&logo=opencv&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-555?style=flat-square&logo=pytorch&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-555?style=flat-square&logo=qdrant&logoColor=white)

**Web &amp; services**

![Vue 3](https://img.shields.io/badge/Vue%203-555?style=flat-square&logo=vuedotjs&logoColor=white)
![Nuxt](https://img.shields.io/badge/Nuxt-555?style=flat-square&logo=nuxtdotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-555?style=flat-square&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-555?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-555?style=flat-square&logo=nodedotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-555?style=flat-square&logo=supabase&logoColor=white)

**Infrastructure**

![AWS](https://img.shields.io/badge/AWS-555?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-555?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-555?style=flat-square&logo=vercel&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-555?style=flat-square&logo=githubactions&logoColor=white)

## How I build

- **Fail closed, not open.** A leak scanner that prints warnings is decoration; mine exits non-zero
  and stops the publish. Same rule for auth and sync conflicts.
- **Timeouts at every boundary.** A powered-off camera or a dropped link should degrade a feature,
  never freeze the UI.
- **The database enforces the invariant.** Tenant isolation lives in `ROW LEVEL SECURITY`, not in a
  `WHERE` clause someone can forget.
- **Refactor while shipping.** The camera controller went from monolith to modular library, with a
  test suite, mid-delivery and without a release pause.

---

<div align="center">

**Open to senior remote roles and freelance engagements.**

[Portfolio](https://danielsilvarojas.dev/) ·
[LinkedIn](https://www.linkedin.com/in/daniel-alejandro-silva-rojas/) ·
[Email](mailto:dsrglrm&#64;gmail&#46;com)

<sub>Fastest route: a LinkedIn message. The address above is real — I keep it out of plain text only
to stay off scraper lists.</sub>

</div>
