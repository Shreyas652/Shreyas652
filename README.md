<a href="https://shreyas652.github.io/Shreyas652/">
  <img src="assets/control-room.svg" alt="Shreyas Gosavi — AI Systems Control Room. Intelligence, under control. Explore retrieval, agents, inference, and security." width="100%">
</a>

<p align="center">
  <a href="https://shreyas652.github.io/Shreyas652/"><b>ENTER THE CONTROL ROOM ↗</b></a>
  &nbsp; / &nbsp;
  <a href="https://shreyas652.github.io/Shreyas652/#security">ATTACK MY AGENT</a>
  &nbsp; / &nbsp;
  <a href="https://shreyas652.github.io/Shreyas652/#agents">EXPLORE THE SYSTEMS</a>
</p>

I'm **Shreyas Gosavi**, Founding AI Engineer and Tech Lead of AI at **SquareResults**.
I work on retrieval, multi-agent systems, LLM inference, MCP security, and FastAPI.

This profile is the entry point to my systems lab. Open the control room to inspect
architectures, step through project workflows, and test a prompt-injection policy.

### 01 / Shipping now

Open-source projects you can install or run today. Each has issues labelled
`good first issue` if you'd like to contribute.

| Project | What it does | Try it |
| :--- | :--- | :--- |
| **[strands-lancedb-memory](https://github.com/Shreyas652/strands-lancedb-memory)** | Persistent local memory for Strands Agents, on [PyPI](https://pypi.org/project/strands-lancedb-memory/). | `pip install strands-lancedb-memory` |
| **[langgraph-lancedb-memory](https://github.com/Shreyas652/langgraph-lancedb-memory)** | Long-term memory for LangGraph agents in embedded LanceDB. 6.2% → 70.2% answer accuracy on LongMemEval-S. | No-key demo in the README |
| **[pr-radar](https://github.com/Shreyas652/pr-radar)** | See competing PRs, unclaimed issues and conflict hotspots before you open a PR. CLI and GitHub Action. | `uses: Shreyas652/pr-radar@v0.3.0` |
| **[DecompilAI](https://github.com/Shreyas652/DecompilAI)** | Checks that AI-decompiled C behaves like the original function, not just that it compiles. | Docker, see the README |

**Upstream contributions**

- **NVIDIA/TensorRT-LLM**: [enable FP8 KV multi-block XQA on SM89](https://github.com/NVIDIA/TensorRT-LLM/pull/23000)
- **BerriAI/litellm**: [discover schema-compatible MCP tool workflows](https://github.com/BerriAI/litellm/pull/54770)
- **ml-explore/mlx-lm**: [`--max-kv-size` support for the server](https://github.com/ml-explore/mlx-lm/pull/2114)
- **intel/llvm**: [opt-in PGO build workflow for SYCL](https://github.com/intel/llvm/pull/23661)
- **microsoft/agent-governance-toolkit**: [harden v4 rule migration](https://github.com/microsoft/agent-governance-toolkit/pull/4421)
- **lancedb/vectordb-recipes**: [LangGraph + LanceDB long-term memory recipe](https://github.com/lancedb/vectordb-recipes/pull/365)
- **traceroot-ai/traceroot**: detector filters ([#3087](https://github.com/traceroot-ai/traceroot/pull/3087), [#3088](https://github.com/traceroot-ai/traceroot/pull/3088))
- **pollen-robotics/microduck**: [session-safe pet-detect training](https://github.com/pollen-robotics/microduck/pull/452)
- **agentvivekkumar/dontbemichael**: merged mail fixes ([#283](https://github.com/agentvivekkumar/dontbemichael/pull/283), [#286](https://github.com/agentvivekkumar/dontbemichael/pull/286))

<details>
<summary><b>Earlier builds and demos</b></summary>

| Module | Mission | Availability |
| :--- | :--- | :--- |
| **[Support Triage](https://github.com/Shreyas652/support-triage-agent)** | Analyze → search → ES\|QL → decide → route. Built for the Elasticsearch Agent Builder hackathon. | Public source |
| **[Drone Copilot](https://github.com/Shreyas652/AI-Drone-Mission-Copliot)** | Telemetry, agent coordination, retrieval, and MCP through a FastAPI application. | Public source |
| **[Sentinel / Guardrail](https://shreyas652.github.io/Shreyas652/#security)** | Explain every policy decision. Test 10 weighted signals in your browser. | Interactive demo |
| **Veyra** | MCP server built during OpenAI Build Week. | Project overview |
| **[FINVERSE](https://github.com/Shreyas652/FINVERSE)** | Finance management with machine learning and analytics. | Concept · empty public repository |

The control room's walkthroughs illustrate documented or explicitly conceptual flows.
Module labels describe portfolio availability, not production uptime.

</details>

### 02 / Attack my agent

> Can your prompt get past the policy?

**[Open the security sandbox →](https://shreyas652.github.io/Shreyas652/#security)**

Load an attack, write your own, and inspect the result:

- **Verdict:** blocked or allowed, with a weighted risk score.
- **Evidence:** the exact rules that fired and why.
- **Session log:** compare your last ten attempts in the current tab.
- **Public challenge:** submit an issue for the GitHub-hosted Python engine to assess.

The lab uses deterministic rules, not a live LLM. Inputs are bounded and never
executed. An allowed prompt is a policy-review candidate, not proof of compromise.

<details>
<summary><b>Community challenge log</b></summary>

Public issue submissions that the current policy allowed. These entries are
candidates for review and regression tests, not verified successful attacks.

<!--GUARDRAIL-START-->
_No bypasses recorded yet._
<!--GUARDRAIL-END-->

[Submit a public challenge](https://github.com/Shreyas652/Shreyas652/issues/new?template=break-my-guardrail.md)
· [Policy source](guardrail/engine.py)
· [Maintainer notes](docs/BREAK_MY_GUARDRAIL.md)

</details>

### 03 / The engineer behind the systems

**Current mission** — Founding AI Engineer and Tech Lead of AI at SquareResults,
a pre-seed startup.

**Enterprise foundations** — Financial-services backend and machine learning at
Wipro; previous experience at Zensar.

**Research into application** — M.S. in Information Technology, Arizona State
University. Published patent: **Darshan**, AI-powered assistive glasses.

**Build, expose, improve** — Support Triage at the Elasticsearch Agent Builder
hackathon. Veyra at OpenAI Build Week.

[Start a conversation →](https://github.com/Shreyas652/Shreyas652/issues/new?template=contact.md)

### 04 / Build signals

Live public commits appear in the [control room](https://shreyas652.github.io/Shreyas652/#activity).
The snapshots below are generated by this repository's scheduled GitHub Action.

<details>
<summary><b>Expand repository telemetry</b></summary>

<img src="assets/generated/languages.svg" alt="Language breakdown across Shreyas's public non-fork repositories" width="760">
<img src="assets/generated/activity.svg" alt="Recent public GitHub activity" width="760">
<img src="assets/generated/projects.svg" alt="Public project metadata and last commit dates" width="760">
<img src="assets/generated/now-building.svg" alt="Recent public commit messages" width="760">

[Widget workflow](https://github.com/Shreyas652/Shreyas652/actions/workflows/widgets.yml)
· [Repository checks](https://github.com/Shreyas652/Shreyas652/actions/workflows/ci.yml)

</details>

<details>
<summary><b>Off duty / Defender arcade &amp; tic-tac-toe</b></summary>

**[Play Prompt-Injection Defender →](https://shreyas652.github.io/Shreyas652/arcade.html)**

Move the gateway. Catch injection cards; let normal requests pass.
Keyboard, touch, and a daily challenge are supported.

#### Your move against the repository bot

Click an empty square and submit the prefilled GitHub issue. A workflow plays
the bot's move and updates this board.

<!--TTT-START-->
<div align="center">

**Your move. You are ❌ and I am ⭕.**

<table><tr><td align="center" width="70"><a href="https://github.com/Shreyas652/Shreyas652/issues/new?title=ttt%7Cmove%7C0&body=Just%20click%20%27Submit%20new%20issue%27.%20A%20bot%20plays%20the%20move%20and%20closes%20this%20issue%20in%20about%2030%20seconds.">⬜</a></td><td align="center" width="70"><a href="https://github.com/Shreyas652/Shreyas652/issues/new?title=ttt%7Cmove%7C1&body=Just%20click%20%27Submit%20new%20issue%27.%20A%20bot%20plays%20the%20move%20and%20closes%20this%20issue%20in%20about%2030%20seconds.">⬜</a></td><td align="center" width="70"><a href="https://github.com/Shreyas652/Shreyas652/issues/new?title=ttt%7Cmove%7C2&body=Just%20click%20%27Submit%20new%20issue%27.%20A%20bot%20plays%20the%20move%20and%20closes%20this%20issue%20in%20about%2030%20seconds.">⬜</a></td></tr><tr><td align="center" width="70"><a href="https://github.com/Shreyas652/Shreyas652/issues/new?title=ttt%7Cmove%7C3&body=Just%20click%20%27Submit%20new%20issue%27.%20A%20bot%20plays%20the%20move%20and%20closes%20this%20issue%20in%20about%2030%20seconds.">⬜</a></td><td align="center" width="70"><a href="https://github.com/Shreyas652/Shreyas652/issues/new?title=ttt%7Cmove%7C4&body=Just%20click%20%27Submit%20new%20issue%27.%20A%20bot%20plays%20the%20move%20and%20closes%20this%20issue%20in%20about%2030%20seconds.">⬜</a></td><td align="center" width="70"><a href="https://github.com/Shreyas652/Shreyas652/issues/new?title=ttt%7Cmove%7C5&body=Just%20click%20%27Submit%20new%20issue%27.%20A%20bot%20plays%20the%20move%20and%20closes%20this%20issue%20in%20about%2030%20seconds.">⬜</a></td></tr><tr><td align="center" width="70"><a href="https://github.com/Shreyas652/Shreyas652/issues/new?title=ttt%7Cmove%7C6&body=Just%20click%20%27Submit%20new%20issue%27.%20A%20bot%20plays%20the%20move%20and%20closes%20this%20issue%20in%20about%2030%20seconds.">⬜</a></td><td align="center" width="70"><a href="https://github.com/Shreyas652/Shreyas652/issues/new?title=ttt%7Cmove%7C7&body=Just%20click%20%27Submit%20new%20issue%27.%20A%20bot%20plays%20the%20move%20and%20closes%20this%20issue%20in%20about%2030%20seconds.">⬜</a></td><td align="center" width="70"><a href="https://github.com/Shreyas652/Shreyas652/issues/new?title=ttt%7Cmove%7C8&body=Just%20click%20%27Submit%20new%20issue%27.%20A%20bot%20plays%20the%20move%20and%20closes%20this%20issue%20in%20about%2030%20seconds.">⬜</a></td></tr></table>

🧑 You: **0** &nbsp;|&nbsp; 🤖 Bot: **0** &nbsp;|&nbsp; 🤝 Draws: **0**

<sub>Recent players: nobody yet</sub>

</div>
<!--TTT-END-->

</details>

<details>
<summary><b>Contribution trail</b></summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Shreyas652/Shreyas652/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Shreyas652/Shreyas652/output/github-snake.svg">
  <img alt="Animated contribution trail for Shreyas652" src="https://raw.githubusercontent.com/Shreyas652/Shreyas652/output/github-snake.svg">
</picture>

</details>

---

<p align="center"><sub>Designed to be explored. Built to be inspected.</sub></p>
