# Hrijul Dey

![Python](https://img.shields.io/badge/Python-production%20daily-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-4%20merged%20%C2%B7%209%20in%20review-3178C6?logo=typescript&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-in%20production-8A2BE2)
![LLM systems](https://img.shields.io/badge/LLM%20systems-agent%20infra-FF6F00)
![Location](https://img.shields.io/badge/location-Thane%2C%20India%20%C2%B7%20remote-success)

I build agent infrastructure and run it in production. Day job: the agent platform a 500-person organization runs daily — an MCP gateway over ~480 tool servers. Routing, token budgets, failure isolation, evaluation on real traffic. Developer adoption is the KPI I report against: token cost went down ~93% (15×) while usage went org-wide. Worst-case path: 3 minutes → 30-40 seconds; a later regression went back under 1.5s in ten days.

The rest of this page is my own work. Everything linked is public and runnable.

## Personal projects

| Project | What it is | Status |
|---|---|---|
| [Chintak](https://github.com/hr1juldey/Chintak) | Code-editing model built on next concept modeling. A frozen Qwen2.5-Coder-1.5B reads the code; a 306M-parameter codebook I trained turns each 1,024-token page into 21,493 codes in 48 levels and reads it back at **99.30 / 98.69 / 99.67% token-exact** (Python / C / Rust; whole-page exact 35.2%) — **2.26B tokens in 58 hours on one RTX 3060 12GB**, runs tracked in MLflow, weights and held-out eval on [Hugging Face](https://huggingface.co/riju279/chintak), every failure dated in the repo. A writer that emits the edited page's codes one level at a time, graded by running the project's own tests, is in its first training nights. | active — codebook v2.0 released, writer iterating |
| [HistoGate](https://github.com/hr1juldey/histogate) | Stain-invariant 9-class colorectal H&E tissue classifier that refuses unfamiliar input instead of guessing — Beer-Lambert stain physics baked into training, k-NN familiarity gate, conformal prediction sets. The live demo runs on an on-demand GPU backend that wakes itself when someone lands on the page — try it. 2.5-min narrated walkthrough, and the three failed training runs are published in the repo. | shipped — [live demo](https://histogate.vercel.app) |
| [drishyam-1](https://github.com/hr1juldey/drishyam-1) | Small-model decision engine on T5Gemma-2-270M: **look once, decide many.** One cached pass over the state; every question after that is a short parallel decode off the cache. v5-A shipped — receipt verification at **95.89% / AUC 0.9878 / ECE 0.020** ([Skt. *drishyam*: "that which is seen"]). Model live on [Hugging Face](https://huggingface.co/riju279/drishyam-vision-decision-270m), failure log in the repo. | active — v5-A live on HF |
| [ctx-gateway](https://github.com/hr1juldey/ctx-gateway) | The gateway pattern from my day job, rebuilt clean-room in public. Capability registry, per-task tool-subgraph routing, token budgets, failure isolation. Benchmark anyone can run: tool-definition payload, task success rate, p95 latency. Build log records what broke. | active — benchmark live, eval dataset in progress |
| [VerifAI](https://github.com/hr1juldey/VerifAI) | Fraud detection with self-supervised representation learning (JEPA-class). Precision/recall gates, not vibes. | active |
| [openpencil](https://github.com/hr1juldey/openpencil) | Open-source AI-native vector design tool — concurrent agent teams drawing on one live canvas. Design-as-code. | prototype |
| [Wapi_bot](https://github.com/hr1juldey/Wapi_bot) | WhatsApp booking assistant — FastAPI backend, rule-based workflows plus learned planning. | shipped |
| [FairWorks_FairDOC](https://github.com/hr1juldey/FairWorks_FairDOC) | Healthcare documentation workflows for medical professionals. | 90+ commits |

Older and smaller experiments — AgentX, omen, mimicus, the DSPy compounding agent — stay public too. Work is work.

## Upstream contributions

I run these tools daily. When they break, I fix them where they live. Since mid-Nov 2026: **9 merged PRs across 5 repos**, more in review.

- **trailhq/Trail-Code** (shared code memory for Claude Code, Cursor and Codex) — four **merged** on 15 Dec: [PR #850](https://github.com/trailhq/Trail-Code/pull/850) the Claude hook that counts token savings never matched MCP tool calls; [PR #852](https://github.com/trailhq/Trail-Code/pull/852) the repo map labeled a repository by the wrong language when its main language sits in the generic tree-sitter tier; [PR #858](https://github.com/trailhq/Trail-Code/pull/858) a workspace-mode build wrote an empty stats.json for the parent; [PR #862](https://github.com/trailhq/Trail-Code/pull/862) `grep` and `callers` returned test files as if they were source. Each closed its filed issue.
- **huggingface/smolagents** — [PR #3206](https://github.com/huggingface/smolagents/pull/3206) **merged**: token accounting was skipping PlanningStep tokens; [parser PR #3227](https://github.com/huggingface/smolagents/pull/3227) open.
- **huggingface/hf-mcp-server** — [PR #290](https://github.com/huggingface/hf-mcp-server/pull/290) **merged**: path-traversal hardening and upstream-failure classification.
- **svs/compos** — [PR #19](https://github.com/svs/compos/pull/19), [PR #20](https://github.com/svs/compos/pull/20) **merged**: connector reporting, hotload daemon stability.
- **CharMorph** (Blender) — [PR #2](https://github.com/seenbuklee/CharMorph/pull/2) **merged**: hair-fitting crash on Blender 5.x from NumPy 2's NEP-50 uint8 wraparound. Found it rigging characters on 5.2 daily, fixed it in the library.
- **In review:** 9 more Trail-Code PRs (upkeep, lock expiry, savings accounting, graph freshness — each tied to a filed issue), 5 [hermes-agent](https://github.com/NousResearch/hermes-agent) PRs (credential redaction, safety floor, caching — found by running the agent on itself daily), [tau #817](https://github.com/huggingface/tau/pull/817).

<!--ACTIVITY:START-->
_Recent pull requests in other people's repositories (auto-updated daily):_

| Repo | Pull request | State | Updated |
|---|---|---|---|
| Trail-Code | [fix(claude): tool-savings PostToolUse matcher never matches MCP tools](https://github.com/trailhq/Trail-Code/pull/850) | **merged** | 2026-12-15 |
| Trail-Code | [fix(search): grep and callers get the test handling #37 gave ask (#425](https://github.com/trailhq/Trail-Code/pull/862) | **merged** | 2026-12-15 |
| Trail-Code | [fix(graph): repo map language label covers the generic tree-sitter tie](https://github.com/trailhq/Trail-Code/pull/852) | **merged** | 2026-12-15 |
| Trail-Code | [fix(workspace): the parent stats.json carries the children totals (#43](https://github.com/trailhq/Trail-Code/pull/858) | **merged** | 2026-12-15 |
| hermes-agent | [fix(desktop): idle-exit and supersede honor live background processes](https://github.com/NousResearch/hermes-agent/pull/162684) | open | 2026-12-07 |
| hermes-agent | [fix(caching): family-match @preset models on their resolved head model](https://github.com/NousResearch/hermes-agent/pull/158147) | open | 2026-12-07 |
| hermes-agent | [fix(vision): read host files for plugin backends that declare uses_hos](https://github.com/NousResearch/hermes-agent/pull/158144) | open | 2026-12-07 |
| hermes-agent | [fix(redact): treat Hermes-home credential stores as secret-file reads](https://github.com/NousResearch/hermes-agent/pull/158145) | open | 2026-12-07 |
| hermes-agent | [fix(redact): mask credential-shaped output regardless of producing com](https://github.com/NousResearch/hermes-agent/pull/162246) | open | 2026-12-07 |
| smolagents | [DuckDuckGo parser: discard incomplete record when a new result starts](https://github.com/huggingface/smolagents/pull/3227) | open | 2026-12-04 |
| hermes-agent | [fix(redact): honor backslash escapes in netrc credential tokens](https://github.com/NousResearch/hermes-agent/pull/159288) | closed | 2026-12-02 |
| hermes-agent | [docs(cron): correct the interrupted-run recovery paragraph](https://github.com/NousResearch/hermes-agent/pull/158146) | closed | 2026-12-01 |
<!--ACTIVITY:END-->

## Background

Medical and motion AI since 2019 — posture detection, gait analysis, joint loading on CMU motion-capture data. Agents and LLM systems since 2025. Along the way I trained small models (16–200 MB) for tool selection: shipped, measured, rolled back — below ~500 tools, deterministic routing wins on reward-to-effort. The rollback stays in the story because it was the measurement that mattered.

**Currently:** training Chintak's writer (the codebook is done for this stage: 99.2% token-exact on 2.26B tokens, one RTX 3060), scaling drishyam-1, and keeping the upstream PR queue moving (Trail-Code, hermes-agent, HF).

**How I work:** every system gets a gate that can fail and a number that can be read. Measured, not felt.

I do this work either way. If it is useful to you: **phant0mhriju@gmail.com** · [LinkedIn](https://www.linkedin.com/in/dey-h-ml972) · [GitHub](https://github.com/hr1juldey)
