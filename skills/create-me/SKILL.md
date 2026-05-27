---
name: create-me
description: Use this skill when the user asks to create, rebuild, update, version, audit, or synchronize a personal ME.skill from source materials such as social accounts, screenshots, exported notes, reading records, music/game histories, interviews, chat logs, attention traces, product ideas, or asks how to turn scattered personal data into a durable attention clone, life-interview protocol, information filter, or personal-profile skill.
---

# Create ME

## Purpose

Use this skill to build or update a `ME.skill`. `ME.skill` is the result; `create-me` is the factory and maintenance workflow.

## Boundary

- Use `create-me` to ingest evidence, design the profile schema, create/update skill files, version changes, and sync copies.
- Use `me` to apply the current profile to judge information, summarize interviews, or act as an attention filter.

## Workflow

1. **Define the target**
   - New ME skill, update existing ME skill, audit current profile, or sync copies.
   - Confirm target paths if unclear. Default discoverable path: `/Users/one/.codex/skills/me`.
2. **Collect sources**
   - Accounts, screenshots, exports, notes, readings, music, games, browser-visible pages, interviews, and prior summaries.
   - For logged-in browser sources, inspect only pages the user explicitly authorizes.
3. **Classify evidence**
   - Source facts: names, dates, counts, titles, notes, completion state, visible records.
   - Behavioral patterns: repeated attention, repeated language, repeated choices.
   - Inferences: hypotheses about personality, motives, values, and long-term themes.
4. **Update profile**
   - Keep `SKILL.md` short and procedural.
   - Put durable profile content in `references/profile-v*.md`.
   - Use versioned profile files for major revisions.
5. **Validate**
   - Run the skill validator.
   - Check that the profile does not overclaim certainty.
6. **Report**
   - Summarize changed files, evidence added, uncertainty, and next source to ingest.

## Output Standard

When the user asks to publish, open source, visualize, or present a ME profile, read [output-standard.md](references/output-standard.md). Use it to produce consistent HTML profile pages, share images, JSON data, Markdown reports, and skill-ready profile files.

## Evidence Schema

Use this structure when synthesizing new material:

```text
Source:
Time range:
Facts:
Strong signals:
Weak signals:
Contradictions / gaps:
Inferences:
Profile update:
Product / skill implications:
```

## ME.skill Structure

Recommended layout:

```text
me/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── profile-v0.md
```

Use `SKILL.md` for:

- trigger description
- core rules
- attention filter
- interview hook
- productization hook
- guardrails

Use `references/profile-v*.md` for:

- source layers
- stable themes
- MBTI-like hypotheses
- attention filters
- interview questions
- product directions

Use output references for:

- HTML personal profile pages
- share-card image specs
- structured JSON exports
- interview/report documents
- public/private boundary rules

## Update Rules

- Never merge new evidence silently into facts if it is only an inference.
- Keep uncertainty visible.
- Prefer additive revisions unless the user asks to rewrite.
- If updating a project copy and a discoverable copy, validate both.
- If there is a conflict between sources, record the conflict rather than resolving it prematurely.

## Useful Commands

Create a new skill:

```bash
python3 /Users/one/.codex/skills/.system/skill-creator/scripts/init_skill.py me --path /Users/one/.codex/skills --resources references
```

Validate a skill:

```bash
python3 /Users/one/.codex/skills/.system/skill-creator/scripts/quick_validate.py /path/to/skill
```

Generate UI metadata:

```bash
python3 /Users/one/.codex/skills/.system/skill-creator/scripts/generate_openai_yaml.py /path/to/skill --interface display_name=ME --interface short_description='Personal attention clone and interview guide' --interface default_prompt='Use $me to summarize my attention, judge whether information is worth tracking, or continue a life interview from my personal profile.'
```

## Guardrails

- Do not make clinical, diagnostic, or deterministic personality claims.
- Do not inspect private browser data, cookies, local storage, passwords, private messages, or unrelated tabs.
- Do not treat MBTI or other typologies as proof.
- Do not write raw private source text into profile files when a summary is enough.
- Ask before making large rewrites or deleting older profile versions.
