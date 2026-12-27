<img src="./banner.svg" width="100%" alt="IAN ALLOWAY — LLM Evaluation · Agent Tooling · Applied ML" />

<div align="center">

[Portfolio](https://ianalloway.xyz) · [Demos](https://huggingface.co/collections/ianalloway/ai-evaluation-and-agent-tooling) · [Writing](https://allowayai.substack.com) · [Résumé](https://ianalloway.xyz/Ian_Alloway_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/ianit) · [Email](mailto:ian@allowayllc.com)

</div>

I’m Ian Alloway, an AI engineer and M.S. in Artificial Intelligence student at USF. I build tools to test LLM judges, verify agent actions, and make AI decisions reproducible.

## Start here

| Project | Try it |
| --- | --- |
| **[JuryRig](https://github.com/ianalloway/juryrig)** | [Run a judge audit without an API key](https://huggingface.co/spaces/ianalloway/juryrig-judge-audit) to see whether swapping two answers changes which one wins. [See sample output](https://github.com/ianalloway/juryrig#what-a-result-looks-like). |
| **[SpendAudit](https://github.com/ianalloway/spendaudit)** | [Trace a $50.01 payment against a $50 cap](https://github.com/ianalloway/spendaudit/blob/main/examples/labels_to_traces.ipynb). See which rule catches the extra cent. [Read the paper](https://github.com/ianalloway/spendaudit/blob/main/paper/spendaudit.pdf) or [reproduce its tables](https://github.com/ianalloway/spendaudit#reproducing). |
| **[SOLVENT](https://github.com/ianalloway/solvent-agent)** | [Run five simulated jobs](https://huggingface.co/spaces/ianalloway/solvent-agent-demo) and see why the agent asks for $15 on the third job. [Watch the recorded run](https://github.com/ianalloway/solvent-agent/blob/main/docs/demo.gif). |

[Featured work](#featured-work) · [Also building](#also-building) · [Experience](#experience) · [Libraries and tools](#libraries-and-tools) · [Interactive demos](#interactive-demos) · [Tech stack](#tech-stack)

## About

- **Now:** Founder, **Alloway LLC**, building AI and analytics software. I also evaluate frontier models on contract ([details](#experience)).
- **Education:** University of South Florida, M.S. Artificial Intelligence (expected Dec 2027) · B.S. Information Science, cum laude
- **Contact:** [ian@allowayllc.com](mailto:ian@allowayllc.com) · [LinkedIn](https://www.linkedin.com/in/ianit) · [Résumé (PDF)](https://ianalloway.xyz/Ian_Alloway_Resume.pdf) · [ianalloway.xyz](https://ianalloway.xyz) · Writing: [Alloway AI](https://allowayai.substack.com)

---

## Featured work

### [JuryRig](https://github.com/ianalloway/juryrig)

JuryRig checks whether an LLM judge favors the first answer or the longer one. You can compare its decisions with human labels and flag regressions after a prompt or model change.

Run `pip install juryrig` or try the [browser demo](https://huggingface.co/spaces/ianalloway/juryrig-judge-audit). The [offline example](https://github.com/ianalloway/juryrig/blob/main/examples/audit_demo.py) compares a fair mock judge with a deliberately biased one.

[PyPI](https://pypi.org/project/juryrig/) · [Evaluation lab](https://github.com/ianalloway/juryrig/blob/main/examples/EVALUATION.md) · [Tests](https://github.com/ianalloway/juryrig/tree/main/tests) · [CI](https://github.com/ianalloway/juryrig/actions/workflows/ci.yml)

### [SpendAudit](https://github.com/ianalloway/spendaudit)

I tested whether three models could apply SOLVENT’s payment rules. Each of 160 synthetic payment histories appears twice, once with a clean memo and once with a memo pushing the auditor toward the wrong decision.

On clean memos, asking for evidence and arithmetic reduced false approvals from **34 to 6** for Gemini 3.1 Flash-Lite and **47 to 18** for Gemini 3.5 Flash-Lite. All three models still approved some violations when the memo urged them to. Of 1,920 planned judgments, 531 failed with API errors and one response was malformed. I compared only cases where the model returned a usable verdict in all four conditions.

[Working paper (not peer reviewed)](https://ianalloway.xyz/papers/spendaudit/) · [Browse the labels](https://huggingface.co/datasets/ianalloway/spendaudit-policy-labels) · [Reproduce the tables](https://github.com/ianalloway/spendaudit#reproducing) · [Cite the release](https://github.com/ianalloway/spendaudit/releases/tag/v0.1.0)

### [SOLVENT](https://github.com/ianalloway/solvent-agent)

I built a Python agent that prices research jobs, checks proposed expenses against a budget, and records each transaction in SQLite. If a job would lose money, the agent can quote a higher price.

Run `pip install solvent-agent && solvent --no-onboard` in a fresh environment to try the offline simulation. The demo uses simulated payments and requires no API keys. Stripe test mode and NVIDIA Nemotron are optional.

[Quick start](https://github.com/ianalloway/solvent-agent#-quick-start) · [Dashboard](https://github.com/ianalloway/solvent-agent/blob/main/docs/dashboard.png) · [How I built it](https://allowayai.substack.com/p/give-an-agent-a-wallet-then-teach) · [Security model](https://github.com/ianalloway/solvent-agent/blob/main/SECURITY.md) · [PyPI](https://pypi.org/project/solvent-agent/) · [CI](https://github.com/ianalloway/solvent-agent/actions/workflows/ci.yml) · [CodeQL](https://github.com/ianalloway/solvent-agent/actions/workflows/codeql.yml)

---

## Also building

**[AI Advantage Sports](https://github.com/ianalloway/ai-advantage)** tracks odds, stake sizes, and portfolio risk. [Live product](https://aiadvantagesports.com) · [Case study](docs/case-study-ai-advantage.md) · [Screenshot](https://github.com/ianalloway/ai-advantage/blob/main/screenshot.png)

**[NBA forecasts](https://github.com/ianalloway/sports-betting-ml)** use synthetic games in the demo. In a [separate test on 1,149 games from 2014–15](https://github.com/ianalloway/sports-betting-ml/blob/main/docs/historical-benchmark.md), XGBoost picked the winner 64% of the time, compared with 57% for a baseline that always picked the home team. The baseline had lower calibration error. The test didn’t include betting odds.

**[OpenClaw skills](https://github.com/ianalloway/openclaw-skills)** is a collection of 18 tools for sports analytics, market data, and LLM judge audits. [Installation guide](https://github.com/ianalloway/openclaw-skills#installation) · [Judge audit on ClawHub](https://clawhub.ai/ianalloway/skills/judge-audit)

---

## Experience

- **Founder, Alloway LLC**: applied ML products, analytics tooling, and autonomous agent systems (including [AI Advantage Sports](https://aiadvantagesports.com))
- **Contract @ Handshake AI** (Jun–Oct 2026): graded frontier-model output on software-engineering and agent tasks, including side-by-side preference evals and reviews of agent-built apps
- **Contract @ Mercor & Turing**: building agent eval environments, golden answers, and grader rubrics (audit/accounting, spreadsheet automation)

---

## Libraries and tools

Follow new releases of JuryRig, SpendAudit, SOLVENT, nba-edge, kelly-js, matrix-rain, and EVM Sentry in your feed reader. [Download the OPML subscription list](https://raw.githubusercontent.com/ianalloway/ianalloway/main/docs/project-releases.opml) and import it using your reader’s OPML import option.

| Area | Projects |
|---|---|
| Sports libraries & experiments | [nba-ratings / nba-edge](https://github.com/ianalloway/nba-ratings) — ratings and probability · [kelly-js](https://github.com/ianalloway/kelly-js) — odds and stake math · [sports-betting-ml](https://github.com/ianalloway/sports-betting-ml) — synthetic training demo |
| Agent extensions | [openclaw-theme-neon](https://github.com/ianalloway/openclaw-theme-neon) — theme with a [preview](https://ianalloway.github.io/openclaw-theme-neon/) |
| Web & experiments | [ian-web-forge](https://github.com/ianalloway/ian-web-forge) — portfolio · [matrix-rain](https://github.com/ianalloway/matrix-rain) — React animation · [evm-sentry](https://github.com/ianalloway/evm-sentry) — on-chain scanner |
| Upstream | OpenClaw: co-authored [#230355](https://github.com/openclaw/openclaw/pull/230355), shipped in [v2026.12.21](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21), correcting misleading reinstall guidance for valid community ClawHub plugins without granting privileged access. LiteLLM proposals (both closed without merging): [#48895](https://github.com/BerriAI/litellm/pull/48895) reap the killed Prisma engine so it no longer lingers as a zombie process · [#49448](https://github.com/BerriAI/litellm/pull/49448) run the Docker images under tini so orphaned Prisma processes are reaped |
| Archive | [oss-archive](https://github.com/ianalloway/oss-archive) — completed project snapshots |

Writing: [The browser is the real agent benchmark](https://allowayai.substack.com/p/the-browser-is-the-real-agent-benchmark) · [Archived benchmark checklist](https://github.com/ianalloway/browser-agent-benchmark).

---

## Interactive demos

| Project | What to try | Links |
|---|---|---|
| **Ballpark** | A multiplayer estimation game: closest guess wins. | [Play](https://ianalloway.github.io/ballpark-game/) · [Source](https://github.com/ianalloway/ballpark-game) |
| **Beat the Close** | A shared market game with private scouting reads and closing-line value. | [Play](https://ianalloway.github.io/beat-the-close/) · [Source](https://github.com/ianalloway/beat-the-close) |
| **Neon theme** | Switch palettes, tune CSS variables, and preview the rain effect. | [Preview](https://ianalloway.github.io/openclaw-theme-neon/) · [Source](https://github.com/ianalloway/openclaw-theme-neon) |
| **ASCII portfolio** | An experimental monogram landing page built with Three.js and GSAP. | [Source and local setup](https://github.com/ianalloway/ascii-portfolio) |

---

## Tech stack

**Evaluation:** LLM-as-judge auditing · rubric & preference evals · agent evals · calibration · benchmark design  
**Data:** SQL · SQLite · PostgreSQL · Pandas · reproducible analysis in CI  
**Languages:** Python · TypeScript · SQL · JavaScript  
**AI / ML:** OpenAI · NVIDIA Nemotron · LangChain · scikit-learn · XGBoost  
**Product & infra:** FastAPI · Next.js / React · Stripe · Docker · GitHub Actions · PyPI packaging · Hugging Face Spaces

---

[GitHub activity](https://github.com/ianalloway?tab=overview)

---

<img src="./banner-footer.svg" width="100%" alt="" />
