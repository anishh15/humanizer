<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="humanizer: the humanizer built for Claude's writing" src="assets/banner-light.svg" width="100%">
</picture>

<br>

[![License: MIT](https://img.shields.io/badge/license-MIT-E8553A?style=for-the-badge&labelColor=14120F)](LICENSE) [![Version](https://img.shields.io/badge/version-1.1.0-E8553A?style=for-the-badge&labelColor=14120F)](#news) [![Agent Skill](https://img.shields.io/badge/agent_skill-Claude_Code_%C2%B7_Codex_%C2%B7_Cursor_%C2%B7_Gemini-E8553A?style=for-the-badge&labelColor=14120F)](#install)

[**Install**](#install) &nbsp;·&nbsp; [**Before and after**](#before-and-after) &nbsp;·&nbsp; [**Why Claude**](#why-a-claude-specific-humanizer) &nbsp;·&nbsp; [**What it never does**](#what-it-never-does) &nbsp;·&nbsp; [**How it works**](#how-it-works) &nbsp;·&nbsp; [**Research**](docs/research.md)

</div>

<br>

**TL;DR** An Agent Skill that edits Claude's writing habits out of a draft: "headline result", "load-bearing", "X, not Y" tails, em-dash reveals, quotable closers. Every fact, quote and hedge stays. It was built from counts of Claude's own output, so it fixes what Claude actually does and leaves human writing alone.

## Before and after

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/demo-dark.svg">
  <img alt="Before: 'Done. The headline result is simple: isolation is the load-bearing fix — the fixture was shared across tests, not reset. One thing worth flagging: the suite is ~40% slower now. That's the real cost.' After: 'The fixture was shared across tests instead of being reset for each one, so isolating it was the fix. The suite is now about 40% slower.' 4 of 4 facts kept, 0 added, 33 words down to 26." src="assets/demo-light.svg" width="100%">
</picture>

Give it something a person wrote and it says so:

| You paste | You get |
|---|---|
| Hi all — the offsite moves to Thursday because the venue double-booked us. Bring a laptop, your Q3 numbers and something warm; the room gets cold. | No changes needed. The dash, the semicolon and the list of three are ordinary here, and none of the Claude patterns appear. |

## Install

**Claude Code**

```text
/plugin marketplace add anishh15/humanizer
/plugin install humanizer@anishh15-humanizer
```

Then run `/humanizer` with your draft, or ask Claude to humanize a file.

<details>
<summary><b>Codex, Cursor, Gemini CLI, Copilot, OpenCode and other agents</b></summary>

<br>

With the [skills CLI](https://github.com/vercel-labs/skills) (Node 22.20+):

```bash
npx skills add anishh15/humanizer -g -a '*'
```

Leave out `-a '*'` to pick agents from a list. Gemini CLI also has its own installer:

```bash
gemini skills install https://github.com/anishh15/humanizer.git --path skills/humanizer
```

</details>

<details>
<summary><b>claude.ai, Claude desktop and Cowork</b></summary>

<br>

As a plugin: **Customize → Plugins → Add → Add marketplace**, then enter `anishh15/humanizer`. It syncs to Cowork and Claude Code too.

As a skill:

1. Turn on **Settings → Capabilities → Code execution and file creation**.
2. Download [`humanizer.zip`](https://github.com/anishh15/humanizer/releases/latest/download/humanizer.zip) from the latest release.
3. Go to **Customize → Skills → + → Upload a skill** and pick the zip.

GitHub's "Download ZIP" button won't work here; the upload needs the release zip.

</details>

<details>
<summary><b>Manual copy</b></summary>

<br>

These two folders cover Claude Code, Codex, Cursor, Gemini CLI, Copilot and OpenCode:

```bash
git clone --depth 1 https://github.com/anishh15/humanizer.git /tmp/humanizer
mkdir -p ~/.claude/skills ~/.agents/skills
cp -R /tmp/humanizer/skills/humanizer ~/.claude/skills/
cp -R /tmp/humanizer/skills/humanizer ~/.agents/skills/
```

</details>

## Usage

| Ask for | You get |
|---|---|
| `/humanizer` and a draft, or "make this sound less like AI" | The rewrite, then a short note on what changed, the length change and any question for you |
| "Just the text" | The rewrite with no note |
| "What reads as AI here?" | Each flagged phrase with its fix, and no rewrite |
| A file: README, PR description, docs | Only the prose changes. Code, links, quotes and markup stay as they are |

When a claim is vague and the draft has nothing concrete to put there, the skill leaves it alone and asks you in the note. It won't make up the missing number.

## Why a Claude-specific humanizer

Most humanizers hunt for the words ChatGPT overused in 2023: delve, tapestry, crucial, robust. Claude doesn't write like that. In a count of 88,000 words of Claude Code output (Opus 5) against 6.76 million words of human writing from before ChatGPT, Claude's habits looked like this:

| Claude overuses | Rate against human writing |
|---|---|
| "headline" for the main result ("the headline number") | 1,409× |
| Label-colon reveals ("Short answer:") | 230× |
| "Let me…" narration | 166× |
| "by hand" where people write "manually" | 74× |
| "genuinely" as an intensifier | 54× |
| "load-bearing" for a claim or step | never used this way in 6.76M human words |
| Em dashes | 17.4 per 1,000 words, against 0.1 to 3.5 |

Generic humanizers also delete things Claude already writes far less often than people do:

| Generic humanizers remove | Claude's rate against human writing |
|---|---|
| "however" | 0.03× |
| "I think" | 0.07× |
| Hedges such as "might", "seems", "perhaps" | 0.07× to 0.18× |
| delve, tapestry, crucial, robust | at or below the human rate |

Deleting hedges and "however" from Claude's text makes it sound more like Claude. This skill puts them back where the logic needs them.

Habits shift between releases, and the skill keeps notes per model. In separate counts, Opus 5.5 used 95 to 99% fewer em dashes than Opus 5 and far more "In short," recaps. Fable 5.1 writes dense, under-formatted text, so the skill keeps structure there instead of stripping it.

## What it never does

- Invents a fact, number, name, date, quote or citation
- Paraphrases a quote, or touches code, URLs and terms of art
- Strips hedges, "however", passive voice or questions
- Adds typos, slang or forced personality to seem human
- Rewrites text that doesn't need it
- Chases AI-detector scores

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/workflow-dark.svg">
  <img alt="Five steps: read the text, list the facts, find tells by the job each sentence does, rewrite structure first, then check facts, new tics and paragraph shape." src="assets/workflow-light.svg" width="100%">
</picture>

- It sorts tells by the job a sentence is doing (announcing a result, marking importance, staging candor, closing a paragraph), so it fixes the move instead of swapping one word for its synonym.
- It rewrites the structure first, then sentences, then words.
- It checks its own output for facts lost or added and for tics that came back in a new form, such as "the crux" where "load-bearing" was or a colon where a dash was.

The skill is one `SKILL.md` plus four reference files it reads only when needed: a pattern catalog in 14 families, notes for 10 genres and each Claude generation, worked examples, and a short list of generic AI patterns for text from other models.

## Research

The rules come from 153 public sources (papers, field guides, experiments, datasets and reports on Claude's own habits), the count above and 137 human quotes showing how people do each job Claude overdoes. [docs/research.md](docs/research.md) has the findings and the numbers behind them.

## Limits

- English only.
- It makes prose better without hiding that AI helped. Careful readers may still notice.
- In fiction it fixes sentences and flags plot problems for you to decide.
- The Claude counts come from one developer's research and coding sessions, so treat them as signs of what to look for.

## News

| Date | Update |
|---|---|
| 2026-11-30 | First public release (v1.1.0), with Opus 5.5 patterns and install support for most agents. |

## License

[MIT](LICENSE)

<div align="center">
<br>
<img src=".claude-plugin/icon.png" width="44" alt="">
<br>
<sub>Built by <a href="https://github.com/anishh15">Anish Laddha</a></sub>
</div>
