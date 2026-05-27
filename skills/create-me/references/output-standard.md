# ME.skill Output Standard

Use this standard when creating public or private outputs from a ME profile.

## Output Types

ME.skill should support five output types:

1. **Skill**: a reusable `ME.skill` folder for AI agents.
2. **Profile Page**: an HTML personal profile / resume-like homepage.
3. **Share Image**: a static image card for social sharing or product demos.
4. **Data Export**: a structured JSON file for apps, search, and versioning.
5. **Interview Report**: a Markdown or PDF-style narrative report.

## Public vs Private Split

Always split output into public and private layers.

Public layer may include:

- self-description and broad themes
- attention filters
- interests and skill directions
- non-sensitive source categories
- confidence and limitations
- demo examples

Private layer may include:

- account URLs
- detailed notes
- raw screenshots
- private exports
- sensitive life events
- exact behavioral traces
- full personal profile details

For open source, publish only the method, schema, templates, and fictional/demo data. Do not publish a real user's private `profile-v*.md`.

## Canonical JSON Schema

Use this shape for app-friendly profile exports:

```json
{
  "profile_version": "v0",
  "updated_at": "YYYY-MM-DD",
  "visibility": "public|private|mixed",
  "identity": {
    "display_name": "",
    "headline": "",
    "one_liner": "",
    "location": "",
    "links": []
  },
  "core_summary": "",
  "confidence": {
    "high": [],
    "medium": [],
    "low": []
  },
  "themes": [
    {
      "name": "",
      "summary": "",
      "evidence": [],
      "confidence": "high|medium|low"
    }
  ],
  "attention_filters": [
    {
      "name": "",
      "description": "",
      "weight": 1
    }
  ],
  "source_layers": [
    {
      "name": "",
      "type": "account|notes|reading|music|game|interview|export|screenshot",
      "time_range": "",
      "facts": [],
      "signals": [],
      "privacy": "public|private|sensitive"
    }
  ],
  "skills": [],
  "product_directions": [],
  "interview_questions": [],
  "open_gaps": []
}
```

## HTML Profile Page

The HTML page should work as a personal profile homepage, similar to a resume page but focused on attention, thinking, sources, and productizable identity.

Recommended sections:

1. Hero
   - name / alias
   - one-liner
   - current working hypothesis
   - confidence note
2. Core Profile
   - three to five paragraphs or cards
   - separate facts, patterns, and inferences
3. Attention Filters
   - five filters with short descriptions
   - scoring guidance
4. Source Map
   - accounts, notes, books, music, games, interviews, exports
   - show visibility level: public/private/sensitive
5. Timeline
   - major phases
   - source-backed only
6. Skills / Product Directions
   - workflows, agents, products, modules, tools
7. Open Questions
   - what still needs interview evidence
8. Export Metadata
   - version, updated date, source count, confidence

Design guidance:

- Keep it evidence-first, not mystical or personality-test-heavy.
- Avoid oversized inspirational landing-page copy.
- Show uncertainty clearly.
- Use compact cards and timeline bands.
- Use a restrained palette; avoid one-note decorative gradients.
- Make the first viewport clearly communicate "this is a personal attention/profile system".

## Share Image

Use a share image when the output needs to be posted to social media or embedded in a product page.

Recommended sizes:

- 1200x630 for Open Graph.
- 1080x1350 for social feed.
- 1080x1920 for story/mobile.

Required content:

- title: `ME.skill`
- one-liner
- three to five attention filters
- profile version
- privacy note, if generated from private data

Avoid raw private source details in share images.

## Interview Report

Use this Markdown structure:

```text
Title:
Date:
Profile version:

1. Summary
2. Facts confirmed
3. Patterns observed
4. Inferences to verify
5. Source map
6. Attention filters
7. Productization opportunities
8. Open questions
9. Next evidence to ingest
```

## Skill Output

When creating a `ME.skill`, produce:

```text
me/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── profile-v0.md
    └── output-profile.json
```

Keep `SKILL.md` procedural and short. Put durable user profile details in references.

## Open Source Package

If publishing as `ME.skill`, recommended repository layout:

```text
ME.skill/
├── README.md
├── LICENSE
├── skills/
│   ├── create-me/
│   └── me-template/
├── examples/
│   └── demo-profile/
│       ├── profile-v0.md
│       ├── output-profile.json
│       └── profile.html
└── docs/
    ├── evidence-schema.md
    ├── output-standard.md
    └── privacy.md
```

The open-source `me-template` must use fictional or placeholder data.

## Quality Bar

Before delivering an output, check:

- Does it separate facts, patterns, and inferences?
- Does it hide private raw data in public outputs?
- Does it state profile version and confidence?
- Can it be regenerated after new evidence arrives?
- Is the HTML/image useful as a profile artifact, not just a summary?
