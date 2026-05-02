Hermes Agent source facts from https://github.com/NousResearch/hermes-agent README:

Title/tagline: Hermes Agent — The agent that grows with you. Built by Nous Research. MIT licensed.

Core positioning:
- The self-improving AI agent built by Nous Research.
- Built-in learning loop: creates skills from experience, improves skills during use, nudges itself to persist knowledge, searches its own past conversations, builds a deepening model of who you are across sessions.
- Runs on a $5 VPS, GPU cluster, or serverless infrastructure that costs nearly nothing when idle.
- Not tied to your laptop: talk from Telegram while it works on a cloud VM.
- Model/provider agnostic: Nous Portal, OpenRouter, NVIDIA NIM/Nemotron, Xiaomi MiMo, z.ai/GLM, Kimi/Moonshot, MiniMax, Hugging Face, OpenAI, custom endpoints. Switch with `hermes model`.

Key features:
- Real terminal interface: TUI, multiline editing, slash-command autocomplete, history, interrupt-and-redirect, streaming tool output.
- Lives where you do: Telegram, Discord, Slack, WhatsApp, Signal, CLI; single gateway process; voice memo transcription; cross-platform continuity.
- Closed learning loop: agent-curated memory, autonomous skill creation, self-improving skills, FTS5 session search with LLM summarization, Honcho dialectic user modeling, compatible with agentskills.io.
- Scheduled automations: built-in cron scheduler with delivery to any platform. Daily reports, nightly backups, weekly audits in natural language.
- Delegates and parallelizes: isolated subagents for parallel workstreams; Python scripts that call tools via RPC.
- Runs anywhere: local, Docker, SSH, Daytona, Singularity, Modal terminal backends; serverless persistence; hibernates when idle.
- Research-ready: batch trajectory generation, Atropos RL environments, trajectory compression for training tool-calling models.

Quick install:
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
source ~/.bashrc
hermes

Getting started commands:
hermes
hermes model
hermes tools
hermes config set
hermes gateway
hermes setup
hermes update
hermes doctor

Use cases to include:
- Telegram personal assistant that reads calendar/email, runs terminal tasks, and sends results.
- Daily brief and scheduled automations with cron.
- Coding assistant with repo edits, tests, PRs, Vercel deployment.
- Research/news monitoring, summaries, document extraction.
- Multi-agent parallel work and subagents.
- Persistent memory and skills that improve over time.

Design request:
Create a visually rich single-page static website, not text-only. Dark premium modern style. Use animated diagrams, cards, gradients, particles, scroll reveal, interactive tabs, timeline, code terminal mockup, tool orbit around Hermes core, setup steps, and use-case cards. No external dependencies. Single index.html with inline CSS/JS. Responsive and accessible.