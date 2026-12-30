# Autonomous Software Factory

Public showcase of an autonomous software factory that designs, builds, tests, audits and documents
software overnight, with a human approving what gets built and reviewing every pull request.

**Live page:** https://trysac.github.io/autonomous-software-factory/

<!-- fabrica:kpis:start -->
Figures as of 2026-12-30, read from the factory's ledger (the same numbers as [the live page](https://trysac.github.io/autonomous-software-factory/)):

- **654 projects** delivered as pull requests, **588 of them open source** under the [`autonomous-software-factory`](https://github.com/Trysac?tab=repositories&q=topic%3Aautonomous-software-factory) topic; the other 66 are multi-module SaaS products kept private.
- **93% automatic or with a minimal correction, 7% with a deeper human review** (951 and 66 of 1,017 delivered work items: projects, relaunches, modules and later runs). Minimal means a fix that touched only tests or configuration, or at most 25 lines of code; a security or data-isolation fault always counts as deeper. Every change is reviewed before the merge, and every hand fix is recorded as an intervention (302 so far).
<!-- fabrica:kpis:end -->

The 588 are 512 utilities and 76 agent-skill packs; the other 24 `sk` repositories on the profile are not counted. For the 66 SaaS systems, delivered means that their server modules passed the gates, not that a finished product is in operation.

All work per line, each project counted once on the line that delivered it (the lines add up to the 654):

| | Anthropic | Gemini | DeepSeek | Vertex AI | Huawei Cloud | All lines |
|---|---|---|---|---|---|---|
| Delivered of started | 265 of 265 | 110 of 110 | 130 of 139 | 119 of 121 | 30 of 30 | 654 of 665 |
| Automatic or with a minimal correction | 244 | 103 | 118 | 103 | 27 | 595 |
| With no human fix | 202 | 93 | 106 | 87 | 11 | 499 |
| Utilities / skill packs / SaaS | 183 / 43 / 39 | 110 / 0 / 0 | 130 / 0 / 0 | 59 / 33 / 27 | 30 / 0 / 0 | 512 / 76 / 66 |
| API cost per delivered project | $1.25 | $0.56 | $0.16 | $2.45 | $1.74 | $1.16 |

Benchmark runs (like-for-like work: 100 utilities each on Anthropic, Gemini and DeepSeek, 59 in thirteen languages
on Vertex AI):

- Delivered with no human fix: 100, 84, 98 and 39; API cost per project: $0.94, $0.27, $0.12 and $1.43.
- Median time from submission to pull request, one definition for every line: 2.6 h, 0.3 h, 0.6 h and 1.6 h.
- The Vertex AI run took the factory to thirteen languages: Python, TypeScript, Go, Java, Kotlin, Scala, C#, C++,
  Rust, PHP, Ruby, Elixir and Dart (its 60th project, in Ruby, was built on the Anthropic line).
- Large systems: 10 size-L systems, from a SQL engine to a WebAssembly interpreter; the last 4 were re-planned by
  the architect into 22 modules. Unreal Engine agent toolsets: 4 of 4 delivered.
- Coming line, built but not yet run: OpenRouter.
- Self-hosted open-weight models were also tried, on a laptop and on a rented cloud GPU, and are not a production
  line: the page explains what was observed and where they do fit. They are not in the figures above.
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
