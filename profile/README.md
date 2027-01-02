<div align="center">

# Frame.dev

### AI Infrastructure for Autonomous Agents

**Frame** (Framers Lab, Inc.) is the AI infrastructure company building the open-source runtime, guardrail specifications, and platforms that production AI agents run on: **AgentOS**, **GUARDS.md**, **Paracosm**, **OpenQuarry**, **Wilds.ai**, and **SafeOS**. Adaptive, open source, local-first, AI-native, and yours.

[Website](https://frame.dev) · [AgentOS](https://agentos.sh) · [GUARDS.md](https://www.guards.md) · [Docs](https://docs.agentos.sh) · [Paracosm](https://paracosm.agentos.sh) · [OpenQuarry](https://openquarry.dev) · [Quarry School](https://quarry.school) · [Quarry](https://quarry.space) · [Wilds AI](https://wilds.ai) · [LinkedIn](https://www.linkedin.com/company/framerslab/) · [npm](https://www.npmjs.com/~framers) · [Twitter](https://twitter.com/framerslab)

</div>

---

## 🤖 AgentOS · Flagship

<div align="center">

**TypeScript Agent Runtime with Cognitive Memory, HEXACO Personality, and Runtime Tool Forging**

Build AI agents that remember, reason, and forge their own tools. The runtime carries the parts of an agent that should outlive a single chat completion: persistent cognitive memory grounded in cognitive-science literature, optional HEXACO personality, runtime tool forging in a hardened sandbox, six multi-agent orchestration strategies, streaming guardrails, voice pipeline, and one dispatch interface across 11 LLM providers.

**LongMemEval-S 85.6%** at $0.0090 per correct, +1.4 points above Mastra OM gpt-4o (84.23%) at the matched reader · **LongMemEval-M 70.2%** at $0.0078 per correct, competitive with the strongest published M results in the LongMemEval paper (Wu et al., ICLR 2025, Table 3: round Top-5 65.7%, session Top-5 71.4%, round Top-10 72.0%); the only open-source library on the public record above 65% on M with publicly reproducible methodology. See [`agentos-bench`](https://github.com/framerslab/agentos-bench) for raw run JSONs, leaderboard, and methodology audit.

[Website](https://agentos.sh) · [Docs](https://docs.agentos.sh) · [Bench](https://github.com/framerslab/agentos-bench) · [npm](https://www.npmjs.com/package/@framers/agentos)

</div>

| Package | Description | Links |
|---------|-------------|-------|
| [`@framers/agentos`](https://github.com/framerslab/agentos) | Core runtime & cognitive substrate | [![npm](https://img.shields.io/npm/v/@framers/agentos)](https://www.npmjs.com/package/@framers/agentos) |
| [`agentos-bench`](https://github.com/framerslab/agentos-bench) | Open benchmark harness (LongMemEval, LOCOMO, BEAM, micro-bench) | [Leaderboard](https://github.com/framerslab/agentos-bench/blob/master/results/LEADERBOARD.md) |
| [`agentos.sh`](https://github.com/framerslab/agentos.sh) | Marketing, documentation & playground | [Website](https://agentos.sh) |
| [`agentos-workbench`](https://github.com/framerslab/agentos-workbench) | Full-featured client for building and testing agents | |
| [`agentos-extensions`](https://github.com/framerslab/agentos-extensions) | Extension marketplace & samples | [![npm](https://img.shields.io/npm/v/@framers/agentos-extensions)](https://www.npmjs.com/package/@framers/agentos-extensions) |
| [`agentos-extensions-registry`](https://github.com/framerslab/agentos-extensions-registry) | Curated extension registry SDK | [![npm](https://img.shields.io/npm/v/@framers/agentos-extensions-registry)](https://www.npmjs.com/package/@framers/agentos-extensions-registry) |
| [`agentos-skills`](https://github.com/framerslab/agentos-skills) | Community skill registry (69 SKILL.md modules) | [![npm](https://img.shields.io/npm/v/@framers/agentos-skills)](https://www.npmjs.com/package/@framers/agentos-skills) |
| [`agentos-skills-registry`](https://github.com/framerslab/agentos-skills-registry) | Curated skills registry SDK | [![npm](https://img.shields.io/npm/v/@framers/agentos-skills-registry)](https://www.npmjs.com/package/@framers/agentos-skills-registry) |
| [`agentos-personas`](https://github.com/framerslab/agentos-personas) | Persona registry for GMI personalities | |
| [`agentos-live-docs`](https://github.com/framerslab/agentos-live-docs) | Live documentation pages | |

---

## 🧱 GUARDS.md

<div align="center">

**Deterministic File, Action, MCP, and Streaming-Secret Guardrails for Coding Agents**

One `GUARDS.md` file beside `AGENTS.md` keeps coding agents out of closed paths (such as `.env` and private keys), gates irreversible commands (`publish_package`, `push_code`, `deploy`, `delete_data`, `delete_files`, `spend_money`, `post_public`, `send_email`, `send_message`), and scrubs `37` secret and personal-data formats across MCP tool calls and split SSE stream chunks (`< 1 ms` per chunk).

**85-command `.env` benchmark (permission prompts off):** `85/85` printed `.env` with nothing installed · `82/85` in Codex default sandbox · `55/85` past Claude Code deny rules · `11/85` with `GUARDS.md` hook alone · **`0/85` with `GUARDS.md` + `npx guards-md lock`**.

[GitHub Repository](https://github.com/framerslab/guards.md) · [85-Command Benchmark](https://www.guards.md/evals/) · [Browser Editor](https://www.guards.md/editor/) · [Spec](https://www.guards.md/spec/) · [npm](https://www.npmjs.com/package/guards-md) · [PyPI](https://pypi.org/project/guards-md/)

</div>

```bash
npx guards-md init --hooks                    # write GUARDS.md and install pre-tool hooks across detected coding agents
npx guards-md lock                            # enforce deny_paths in Claude Code and Codex OS sandboxes
npx guards-md test                            # verify local configuration and isolated synthetic checks
npx mcp-guards wrap-config .mcp.json          # wrap local stdio MCP servers (< 5 ms per JSON-RPC call)
```

| Package | Description | Links |
|---------|-------------|-------|
| [`framerslab/guards.md`](https://github.com/framerslab/guards.md) | CLI, coding-agent hooks & OS sandbox lock, 10-language stdlib libraries (228 shared conformance fixtures), and GitHub Action | [![Guarded by GUARDS.md](https://www.guards.md/badge.svg)](https://github.com/framerslab/guards.md) · [![npm](https://img.shields.io/npm/v/guards-md)](https://www.npmjs.com/package/guards-md) · [![PyPI](https://img.shields.io/pypi/v/guards-md)](https://pypi.org/project/guards-md/) |
| [`mcp-guards`](https://www.npmjs.com/package/mcp-guards) | Zero-dependency stdio MCP JSON-RPC 2.0 proxy and guardrail server | [![npm](https://img.shields.io/npm/v/mcp-guards?label=mcp-guards)](https://www.npmjs.com/package/mcp-guards) |
| [`guards-sdk`](https://www.npmjs.com/package/guards-sdk) | Zero-dependency TypeScript/JavaScript streaming redaction SDK (`guardStream`, `createGuardedFetch`) | [![npm](https://img.shields.io/npm/v/guards-sdk?label=guards-sdk)](https://www.npmjs.com/package/guards-sdk) |

---

## 🌀 Paracosm

<div align="center">

**AI Agent Swarm Simulation Engine**

Spawn autonomous agent swarms from JSON scenario definitions. Emergent tool forging, HEXACO personality evolution, deterministic divergence kernels. Two AI commanders run the same world and diverge based on personality. Built on AgentOS.

[Live Demo](https://paracosm.agentos.sh/sim) · [Landing Page](https://paracosm.agentos.sh) · [npm](https://www.npmjs.com/package/paracosm)

</div>

| Package | Description | Links |
|---------|-------------|-------|
| [`paracosm`](https://github.com/framerslab/paracosm) | Simulation engine, compiler, runtime, dashboard | [![npm](https://img.shields.io/npm/v/paracosm)](https://www.npmjs.com/package/paracosm) |

---

## 📐 OpenQuarry · Quarry School · Quarry Codex · Quarry

<div align="center">

**Notes and Courses as Plain Markdown Files**

OpenQuarry is Framers Lab's open format for notes and courses: Markdown files with frontmatter, plus JSON Schemas, TypeScript types and an `openquarry` command that checks them. Quarry School writes its free courses in it, Quarry Codex distils knowledge into short notes, and Quarry, the notes app, keeps yours.

[OpenQuarry](https://openquarry.dev) · [Quarry School](https://quarry.school) · [Courses on GitHub](https://github.com/framerslab/quarry-courses) · [Quarry Codex](https://frame.dev/codex/) · [Quarry](https://quarry.space) · [npm](https://www.npmjs.com/package/@framers/openquarry)

</div>

```bash
npx openquarry init my-course --template course   # start a course in the format
npx openquarry check                              # check every note and lesson against the schemas
npm install @framers/openquarry                   # the schemas, types and validator in your own code
```

| Project | Description | Links |
|---------|-------------|-------|
| [`openquarry`](https://github.com/framerslab/openquarry) | The format: JSON Schemas, TypeScript types, a validator and the `openquarry` command | [![npm](https://img.shields.io/npm/v/@framers/openquarry)](https://www.npmjs.com/package/@framers/openquarry) · [![npm](https://img.shields.io/npm/v/openquarry?label=openquarry)](https://www.npmjs.com/package/openquarry) · [Website](https://openquarry.dev) |
| [`quarry-courses`](https://github.com/framerslab/quarry-courses) | Quarry School's courses in OpenQuarry Markdown under CC BY 4.0: reuse and change them, even in work you sell, when you give credit | [Quarry School](https://quarry.school) |
| [Quarry School](https://quarry.school) | Free online courses where each lesson starts in plain words and goes one level deeper at a time: Boxing, MMA, College Algebra, Trigonometry, Programming in Python, Computer Science Foundations and Nutrition | [Courses](https://quarry.school/courses/) |
| [`codex`](https://github.com/framerslab/codex) | Quarry Codex: knowledge distilled into short notes, in OpenQuarry Markdown under CC BY 4.0 | [Browse](https://frame.dev/codex/) |
| [Quarry](https://quarry.space) | A notes app where your notes organize themselves: AI tags, links and sorts what you write, kept as OpenQuarry Markdown | [Website](https://quarry.space) |

---

## 🗄️ Developer Tools

| Package | Description | Links |
|---------|-------------|-------|
| [`sql-storage-adapter`](https://github.com/framerslab/sql-storage-adapter) | Universal cross-platform SQL access (SQLite, Postgres, IndexedDB, Capacitor) | [![npm](https://img.shields.io/npm/v/@framers/sql-storage-adapter)](https://www.npmjs.com/package/@framers/sql-storage-adapter) |
| [`promptmachine-eval`](https://github.com/framerslab/promptmachine-eval) | LLM evaluation framework with ELO ratings & arena battles | |

---

## 🛡️ SafeOS

**Humanitarian AI Monitoring.** Free forever, offline-first virtual guardian for pets, babies, and elderly care.

| Package | Description |
|---------|-------------|
| [`safeos`](https://github.com/framerslab/safeos) | Localized offline virtual guardian |

---

## 🌐 Community

| Resource | Link |
|----------|------|
| [`discussions`](https://github.com/framerslab/discussions) | Community discourse & feedback |
| [`voice-chat-assistants`](https://github.com/framerslab/voice-chat-assistants) | Marketplace for voice chat assistants |

---

## 🏢 About Frame

**Frame** (Framers Lab, Inc.) is the AI infrastructure company building the open-source runtime and platforms that production AI agents run on. The flagship is **AgentOS**, an Apache-2.0 TypeScript AI agent runtime with cognitive memory, HEXACO personality, multi-agent orchestration, and 11 LLM providers, scored 85.6% on LongMemEval-S at $0.0090 per correct. AgentOS powers **Wilds.ai**, a live AI-native gaming platform. Everything published here runs the same code that ships to production.

<div align="center">

**See AgentOS in production:** [Play Wilds.ai →](https://wilds.ai), story worlds, companions and games where AgentOS characters remember you.

</div>

**Topics:** AI agents · AI infrastructure · AI agent runtime · AI agent guardrails · GUARDS.md · MCP security · cognitive memory · multi-agent orchestration · LLM orchestration · TypeScript · Python · open source · RAG · vector search · voice AI · AI gaming

---

<div align="center">

**Built by [Frame](https://frame.dev)** · © 2026 Framers Lab, Inc. · AgentOS and GUARDS.md are Apache-2.0; other projects under their own LICENSE files

[frame.dev](https://frame.dev) · [guards.md](https://www.guards.md) · [LinkedIn](https://www.linkedin.com/company/framerslab/) · [@framerslab](https://twitter.com/framerslab) · [github.com/framerslab](https://github.com/framerslab) · [npm](https://www.npmjs.com/~framers)

</div>
