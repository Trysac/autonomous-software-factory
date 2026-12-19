# Autonomous Software Factory

Public showcase of an autonomous software factory that designs, builds, tests, audits and documents
software overnight, with a human approving what gets built and reviewing every pull request.

**Live page:** https://trysac.github.io/autonomous-software-factory/

<!-- fabrica:kpis:start -->
Figures as of 2026-12-18, read from the factory's ledger (the same numbers as [the live page](https://trysac.github.io/autonomous-software-factory/)):

- **535 projects** delivered as pull requests, **494 of them open source** under the [`autonomous-software-factory`](https://github.com/Trysac?tab=repositories&q=topic%3Aautonomous-software-factory) topic; the other 41 are multi-module SaaS products kept private.
- **84% delivered with no human fix** (696 of 831 work items: projects, relaunches, modules and later runs). Every hand fix is recorded as an intervention (137 so far) and excluded from that rate.
<!-- fabrica:kpis:end -->

All work per line, each project counted once on the line that delivered it (the lines add up to the 535):

| | Anthropic | Gemini | DeepSeek | Vertex AI | Huawei Cloud | All lines |
|---|---|---|---|---|---|---|
| Delivered of started | 180 of 181 | 109 of 110 | 100 of 100 | 116 of 121 | 30 of 30 | 535 of 542 |
| With no human fix | 169 | 92 | 98 | 84 | 11 | 454 |
| Utilities / skill packs / SaaS | 120 / 43 / 17 | 109 / 0 / 0 | 100 / 0 / 0 | 59 / 33 / 24 | 30 / 0 / 0 | 418 / 76 / 41 |
| API cost per delivered project | $1.28 | $0.56 | $0.12 | $2.52 | $1.74 | $1.21 |

Benchmark runs (like-for-like work: 100 utilities each on Anthropic, Gemini and DeepSeek, 59 in thirteen languages
on Vertex AI):

- Delivered with no human fix: 100, 84, 98 and 39; API cost per project: $0.94, $0.27, $0.12 and $1.43.
- Median time from submission to pull request, one definition for every line: 2.6 h, 0.3 h, 0.6 h and 1.6 h.
- The Vertex AI run took the factory to thirteen languages: Python, TypeScript, Go, Java, Kotlin, Scala, C#, C++,
  Rust, PHP, Ruby, Elixir and Dart (its 60th project, in Ruby, was built on the Anthropic line).
- Large systems: 10 size-L systems, from a SQL engine to a WebAssembly interpreter; the last 4 were re-planned by
  the architect into 22 modules. Unreal Engine agent toolsets: 4 of 4 delivered.
- Coming lines, built but not yet run: OpenRouter, and two self-hosted lines (a rented cloud GPU and a local
  laptop GPU).
- The page also describes the factory's roles: analyst, architect, generator, fixer, auditor, docs writer,
  security engineer and visual QA, and the deterministic planner, gates, publisher, release manager and
  maintenance.
- Every project passes lint, types, tests with at least 80% coverage, a documentation standard, a secret scan,
  a dependency audit and an independent specification audit, then CI.
- Browse them: [repositories with the `autonomous-software-factory` topic](https://github.com/Trysac?tab=repositories&q=topic%3Aautonomous-software-factory),
  or the [catalog](https://trysac.github.io/autonomous-software-factory/catalog.html).

The factory itself (source code, prompts, rules and operating data) is private. This repository holds only the
public page, generated from the factory's measured results.

Designed and operated by José Miguel Gómez ([LinkedIn](https://www.linkedin.com/in/jose-miguel-gomez-architect)).
