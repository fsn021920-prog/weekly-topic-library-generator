# Weekly Topic Library Generator

A weekly research skill for AI video people who know how to generate, but stall on *what* to generate.

It looks at public short-video trend write-ups from the last seven days, pulls the non-copyright bits (hook, structure, camera, visual keywords), and turns each one into a prompt pack you can paste into a text-to-video tool.

It does not download other people's videos. It does not clone a specific clip. Grades are a filter so you can sort the list — they are not a forecast.

## What you get (lite)

- **ClawHub (free)** and **小报童 (¥19.9)** ship the *same* lite skill content found in this repo: the core 5-step collect → teardown → prompt pack → grade → ship workflow, **including the complete 3-axis scoring rubric (replicability × spread-odds × compliance) with 1–5 anchors and S/A/B thresholds**, 8 rotating search templates, and source→teardown mapping examples.
- **Agensi (full version, coming soon)** adds: batch multi-week generation, cross-week trend dashboard, auto-publish API integration, A/B topic testing, and conversion attribution tracking.
- **License:** Source-available EULA v1.0 — all rights reserved. Personal non-commercial use only. Commercial use / redistribution / sublicensing PROHIBITED without written authorization. [著作权人] 占位未填 — 禁止 push.

## Install

Copy the `weekly-topic-library-generator` folder into your agent's skills directory:

- Claude Code: `~/.claude/skills/`
- Codex: `~/.codex/skills/`
- Cursor: `~/.cursor/skills/`

Then say: generate this week's topic library.

## What you get

Two files: Markdown for reading, JSON if you want to import the rows elsewhere. Each kept topic has a teardown, a prompt pack, a grade, and a risk line (copyright / platform AI label / deepfake-adjacent faces).

## What you need

An agent that can search the public web. No API key is bundled. No hosted feed.

## Try it now

Minimal call:

> "Generate this week's topic library."

Example output fragment (one topic):

```
# Weekly Topic Library — 2026 W34

Synthetic / AIGC library. Prompts are starting points, not clones.

## S1 — Looping-camera product reveal
- Hook: curiosity gap — what's inside the box
- Structure: result → process → result
- Prompt: [style] of [subject], slow orbit camera, warm key light, 1080p 9:16
- Grade: replicability 5 × spread-odds 4 × compliance 5 = 100 (S)
- Risk: none — no faces, no protected IP
```

## Rights

Outputs are AIGC starting points. Label generated video as AI-generated on the platform you post to. Do not use a real person's likeness or a protected character in the prompts.

## Full version

This repo is the free lite skill: the core 5-step workflow (collect → teardown → prompt pack → grade → ship) with the complete 3-axis scoring rubric, per-topic Quality Gate, and Markdown + JSON output.

The full version on Agensi adds:

- **Batch multi-week generation** — generate 2–4 weeks of topics in one run with cross-week deduplication
- **Cross-week trend dashboard** — track which formats persist, which fade, and emerging signals
- **Auto-publish API integration** — connect to your scheduling tool (Buffer, Hypefury, etc.) for queued posting
- **A/B topic testing** — split-test two angles of the same topic and track which performs
- **Conversion attribution** — link topics to downstream views/engagement and feed back into grading

Get it on ClawHub: https://clawhub.ai/fsn021920-prog/skills/weekly-topic-library-generator

Full version coming soon on Agensi.

## Examples

A sanitized sample library (2 topics, AI-generated): [sample-library-2026W34.md](examples/sample-library-2026W34.md)

## More from the same creator

- [ZeroUploadPDF](https://www.zerouploadpdf.dev) — private PDF upload and sharing
- [NoteSpark](https://notespark.dev) — AI note-taking
- [TokSpark](https://tokspark.dev) — content research for AI video

⭐ Star this repo if it saved you time — it helps other creators find it.

## License

- **Source-available EULA v1.0:** All rights reserved. Personal non-commercial use (read, study, run, modify for own use) is permitted. Commercial use, redistribution, and sublicensing are **PROHIBITED** without explicit written authorization from the copyright holder. See LICENSE file for full terms.
- **[著作权人] 占位未填 — 禁止 push 至实际权利主体替换。**

## Version

- **0.1.4 — 2026-08-25:** 修正 README lite/full 文案矛盾（rubric 已属 lite，不再列为付费专属）；full 版重定义。
- **0.1.2 — 2026-08-25:** Unified license wording and added lite-vs-full "what you get" note.
- **0.1.1 — 2026-08-25:** Engineering pass — version + tags, per-topic Quality Gate, privacy operationalization (blur PII in trend sources), examples with sanitized sample library, Try-it-now section.
- **0.1.0 — 2026-08-19:** Initial public lite skill (core workflow only).

## Repository Structure

```
weekly-topic-library-generator/
├── SKILL.md          # main skill definition (5-step workflow + quality gate)
├── README.md         # install + usage + examples
├── LICENSE           # Source-available EULA v1.0 (all rights reserved, commercial use prohibited)
├── .gitignore
└── examples/
    └── sample-library-2026W34.md   # sanitized AI-generated sample (2 topics)
```
