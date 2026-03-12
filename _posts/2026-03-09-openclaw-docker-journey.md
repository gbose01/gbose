---
layout: post
title: "Building My Personal AI Assistant: OpenClaw on Docker"
date: 2026-03-09
---

# Building My Personal AI Assistant: OpenClaw on Docker

I've always been curious about self-hosted AI assistants. As a PM at Google working on Search AI Mode, I spend my days thinking about how people interact with AI. But I wanted something for *my* personal use. Something that lived on my machine, connected to the apps I already use.

That's where OpenClaw comes in.

For those who haven't seen it — OpenClaw is a self-hosted gateway that bridges chat apps (Discord, Telegram, WhatsApp, iMessage) to AI agents. You message an AI from anywhere and it actually *does* things. Runs code. Checks calendar. Controls smart home devices.

This is how I got it running on Windows via Docker, and the decisions I made along the way.

## The Setup

OpenClaw on Windows + Docker. The docs are solid, and they recommend `openclaw onboard` for guided setup. But I wanted something more interactive.

So I used Claude Code (Anthropic's CLI agent) to help spin up the Docker Compose environment. Honestly? Game-changer. Instead of manually editing YAML and hoping for the best, I just talked through what I wanted with an AI that could actually execute commands.

**Why Docker Compose?** Portability and isolation. If something breaks, I nuke the container and start fresh without touching my system. Plus, all the config stays in one place.

## Security and File Isolation

One thing that made me pause early on: OpenClaw needs a workspace directory for config, memory, sessions. By default this lives inside the container. But I wanted it on my host so I could actually read and edit the files.

The solution was volume mounting the workspace:

```yaml
volumes:
  - ./workspace:/home/node/.openclaw/workspace
```

Here's the thing — if you're mounting volumes, know what you're exposing. The workspace can contain API keys and session history. I set up a separate `.env` file outside the repo (added to `.gitignore`) and passed secrets via environment variables, not hardcoded in config.

OpenClaw supports this natively via `OPENCLAW_` prefixed env vars. Use that pattern.

## The Gateway UI

First time I started the gateway, I had no idea what was going on. Logs streaming, processes running, but no visible feedback.

Then I discovered the Control UI. Run `openclaw web` and it spins up a local dashboard at `http://localhost:8080`. This is where you can:

➡ See active sessions  
➡ Chat directly with your agent  
➡ Edit config in real-time  
➡ Check what's running

Sounds small, but it was crucial for debugging. I could see which channels were connected, what models were being used, and — importantly — whether my messages were actually getting through.

## The Agent Architecture Question

This is where I spent the most time thinking.

OpenClaw supports multiple patterns:
- **Single agent** — one "Jeeves" handling everything
- **Multiple agents** — different agents for different purposes
- **Sub-agents** — spawning isolated sessions for specific tasks

For my use case (personal assistant for coding, writing, random tasks), I went with a single main agent with sub-agent capability for heavy-lifting tasks. Why?

➡ **Simplicity** — One agent that knows my preferences, my context, my memory  
➡ **Cost** — Spawning new agents each time burns context window fast  
➡ **Continuity** — I want Jeeves to actually *remember* things between conversations

The sub-agent feature is there for when I need dedicated focus (like running a complex code refactor or deep research). But the main agent is my day-to-day interface.

## Model Selection: The Cost/Quality Tradeoff

OpenClaw is model-agnostic. You pick what you want to use. This sounds liberating but... it's actually overwhelming.

Here's my breakdown:

| Model | Quality | Speed | Cost | When to use |
|-------|---------|-------|------|-------------|
| **Haiku 3.5** (claude-3-haiku-20240307) | Good enough | 🔥 Fast | 🟢 Cheap | Simple queries, heartbeat checks |
| **Sonnet 4** (claude-sonnet-4-6-20250514) | Solid | Moderate | 🟡 Moderate | Daily driver, most tasks |
| **Opus 4** (claude-opus-4-5-20231122) | Best | Slower | 🔴 Expensive | Complex reasoning, writing |
| **Minimax** (MiniMax-M2.1) | Good | Fast | 🟢 Cheap | Budget option, surprisingly capable |

**My setup:** Default to Sonnet 4 for daily use. Switch to Opus 4 for anything involving writing or multi-step reasoning. Use Haiku for periodic background checks.

## Context Window: The Silent Cost Killer

This is the part nobody talks about.

Every message with an AI agent consumes tokens. Every. Message. And if you're running an agent with memory (which is the whole point), those tokens add up fast.

A few things I learned:

➡ **Be intentional about memory.** OpenClaw has memory management — use it. Don't let every random thought get stored in long-term context.  
➡ **Session boundaries matter.** I set up my agent to summarize and close sessions after 30 minutes of inactivity. Keeps the window clean.  
➡ **Use cheaper models for simple tasks.** If I'm just asking "what's the weather," I don't need Opus. Haiku is fine.

My first week, I burned through $40 in API calls without realizing it. After optimizing context handling? Down to about $12/week.

The difference was being more deliberate about what stayed in context.

## What I Learned

Looking back at this setup:

➡ **The tools are ready.** Self-hosted AI assistants aren't science fiction anymore. OpenClaw works — it's just not plug-and-play.  
➡ **The real work is configuration.** Getting the AI running took maybe 10% of the time. The other 90% was deciding *how* I wanted it to behave, what it should remember, which models to use when.  
➡ **Context is everything.** The difference between a helpful assistant and a confused one is mostly about what you put in (and leave out of) the context window.  
➡ **Windows + Docker is fine.** Yes, there are some path quirks. Yes, you need WSL2. But once it's running, it Just Works™.

*Next up: actually using this thing. I've got Jeeves (my OpenClaw agent) helping me write this blog, manage my tasks, and handle the occasional 2am debugging session. More on that soon.*

— Gaurab
