# App Founder Carousel

> Turn one product update into a swipe carousel that earns saves, shares and signups. 3 hook formulas first, one angle, no invented proof.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-blue.svg)](#install)
[![Stars](https://img.shields.io/github/stars/huzicuvas/app-founder-carousel?style=social)](https://github.com/huzicuvas/app-founder-carousel/stargazers)

![App Founder Carousel](docs/hero.png)

## Why this exists

Founders post feature lists and wonder why nobody saves them. A carousel is a landing page people swipe — this skill structures it like one.

## What it does

- 8-slide hook → problem → agitation → solution → how → proof → recap → CTA structure
- 3 named hook formulas generated and scored before writing
- Angle rotation: pain, curiosity, comparison, proof, objection, demo, before/after, myth-bust
- Metrics that matter: saves/shares per reach, completion, keyword comments

## Install

### Muse / Muse

```bash
git clone https://github.com/huzicuvas/app-founder-carousel.git
cp -r app-founder-carousel ~/.muse/skills/app-founder-carousel
```

Or copy this folder into your project's `.muse/skills/` directory.

### Any agent that reads SKILL.md

Copy `SKILL.md` (and `examples/`, `templates/`, `scripts/` if present) into your agent's skills folder, then restart / reload skills.

## Use

Say: **"make a launch carousel for my app"**

## Examples

See [`examples/`](examples/) for fictional, copy-ready examples.

## Requirements

- An AI agent that can read `SKILL.md`
- Your product: what it does, who it is for, one real update or feature
- Real proof only — a metric, screenshot, or user quote you actually have (or none; the skill will not invent it)
- A design tool or agent image/carousel builder to render the slides

## Install — step by step

1. Clone this repo: `git clone https://github.com/huzicuvas/app-founder-carousel.git`
2. Copy the folder into your agent's skills directory (for Muse: `cp -r app-founder-carousel ~/.muse/skills/app-founder-carousel`), or into your project's `.muse/skills/`.
3. Restart the agent / reload skills so it picks up `SKILL.md`.
4. Test it with one of the trigger phrases below. If the agent answers without following the skill's structure, the folder is in the wrong place — check the path in step 2.

## Before / after

**Before:** “We shipped v2! New dashboard, faster sync, bug fixes.” — a feature list nobody saves.

**After:** 8 slides: hook (“Your dashboard is lying to you”) → problem → solution → how it works → real proof → recap → CTA with a keyword comment prompt, built to earn saves.

## Trigger usage

Say any of these to your agent:

- "make a launch carousel for my app"
- "turn this update into a carousel"
- "write a build-in-public post"


## Star this repo

If this saved you one bad output, a star helps other builders find it. ⭐

## License

MIT — see [LICENSE](LICENSE).

## Use with any AI

This skill is AI-agnostic. The same instructions work in Muse, ChatGPT, Gemini, Cursor, Windsurf, Copilot, or any chat AI — pick your route:

### Claude Code / Claude.ai
Copy this folder into your skills directory (Claude Code: `~/.claude/skills/app-founder-carousel/`), or upload `SKILL.md` as a Claude.ai Skill / project knowledge. Trigger it by name: “app-founder-carousel”.

### ChatGPT (Custom GPT / Instructions)
Create a Custom GPT (or paste into Custom Instructions) and paste the full contents of [`PROMPT.md`](PROMPT.md) as its instructions. No code needed.

### Gemini (Gems)
Create a Gem and paste the full contents of [`PROMPT.md`](PROMPT.md) as the Gem's instructions.

### Cursor / Windsurf
Add `PROMPT.md` as a rule: Cursor → `.cursor/rules/app-founder-carousel.mdc`; Windsurf → `.windsurf/rules/app-founder-carousel.md`. Or reference it with `@PROMPT.md` in chat.

### Muse
Paste `PROMPT.md` into `.github/muse-instructions.md`, or attach it in Copilot Chat.

### Any other AI (generic system prompt)
Paste the full contents of [`PROMPT.md`](PROMPT.md) as the system prompt / first message, then give your request. Works with any model that follows instructions.

> `SKILL.md` is the canonical version (standard skill frontmatter). `PROMPT.md` is the same behaviour as a copy-paste prompt with no platform-specific wording.
