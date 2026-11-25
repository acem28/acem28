# Fabion Minaj

### AI Engineer · Full-Stack Developer · Agentic Systems

I build AI agents and automation that do real work in a domain I know from the inside: construction and structural
engineering. My projects take engineering and site-office workflows, such as seismic design, quantity takeoff,
payment claims and daily site admin, and turn them into reproducible, testable software. Deterministic code owns
every number, and agents handle the conversation and orchestration.

Based in Tirana, Albania · Albanian / English

---

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**Director**](https://github.com/acem28/claude-director) | Orchestration layer for coding agents: a hook-based policy engine, an evidence ledger with labelled claims, plans that must state their own strongest objection, graded delivery, and owner approval for every consequential action. 73 tests. | TypeScript, React (TSX), agent mod API, git worktrees |
| [**Jarvis**](https://github.com/acem28/jarvis) | AI site-office manager on Telegram. It logs attendance, expenses and payments to Excel, drafts monthly payment claims, transcribes voice notes offline and schedules its own day. Totals come only from code. | Python, openpyxl, faster-whisper, Google Calendar API, agent runtime + subagents |
| [**Agent memory**](https://github.com/acem28/claude-brain) | Persistent long-term memory for a coding agent: a Markdown vault, lifecycle hooks, missed-session recovery and backups that pass a secret scan first. | PowerShell, Markdown/Obsidian, git |
| [**Tower 21: ETABS pipeline**](https://github.com/acem28/etabs-tower-analysis) | Python drives ETABS through its COM API to build, analyse and check a 21-storey + 4-basement RC tower to Eurocode 2/8. It compares ~9 schemes and generates the report, drawings, IFC and a 3D viewer. | Python, comtypes, ETABS OAPI, ezdxf, ifcopenshell |
| [**Rebar 3D Takeoff**](https://github.com/acem28/rebar-3d-takeoff) | Concrete, formwork and rebar takeoff from structural drawings: a bar-by-bar 3D model, Excel booklets, LP/MILP cutting-stock optimisation and a three.js viewer, with self-checks on every run. | Python, SciPy (HiGHS), shapely, three.js |
| [**Scroll-Driven Build Story**](https://github.com/acem28/scroll-build-story) | Bilingual contractor website whose hero is a scroll-driven SVG story of a building rising in seven stages. No libraries. | HTML, CSS, vanilla JS, SVG |
| [**Donchian TrendRider**](https://github.com/acem28/donchian-trendrider) | Research project: a test-driven trend-following engine with one pure strategy core shared by an IS/OOS backtester and a guarded demo-account executor. | Python, pandas, MetaTrader 5 API, pytest |

## What I work with

- **Agents and LLM systems:** agent orchestration and policies, tool design, subagents, hooks, long-term memory,
  human-in-the-loop approvals, rule design, evaluation by evidence
- **Languages:** Python, TypeScript, JavaScript, PowerShell, VBA
- **Data and automation:** pandas, NumPy, SciPy optimisation, Excel automation, COM automation (ETABS, Excel,
  AutoCAD)
- **Web:** Next.js, React, Tailwind, Supabase, vanilla JS + SVG animation, Playwright
- **Engineering domain:** Eurocode 2 / 8 structural design, ETABS, IFC/BIM, DWG/DXF processing, quantity takeoff

## How I build

- Numbers come from code and are tested. Models handle language, never arithmetic.
- Safety rails live in code: allow-lists, approvals, dry-run defaults, secret scans.
- Every project ships with its checks: unit tests, self-checks or a reproducible pipeline.
- Honest limitations are written next to every result.

---

*Most repositories are private. Access is available on request.*
