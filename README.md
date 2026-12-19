# Omni Skill Router

One universal skill. One command. Your AI selects the best skill and tools itself, builds the thing, verifies it, and reports the result.

By **Mohammad Shafee**. Covers 123 routed skills across five domains: web design and frontend, video and media, AI agents and automation, content, growth and documents, and trading analysis and code quality.

## Use it

Say one command:

```text
Omni: make a landing page for my app
Omni: edit this video into a 30 second reel
Omni: research this topic with sources
Omni: write a LinkedIn post about my project
Omni: analyse this stock with risk levels
```

The word Omni is optional. The router classifies the task, reads only the matching domain reference, chooses tools by capability, builds the smallest complete version, verifies it, and reports short.

## Install in any AI

Works with any AI because it is plain Markdown with standard skill frontmatter, no dependencies and no tool-specific commands.

Skills-folder tools (Claude Code, Cursor, Windsurf and similar):

```bash
git clone https://github.com/shafee05/omni-skill-router.git
cp -r omni-skill-router ~/.claude/skills/omni-skill-router
```

Adjust the destination to your tool's skills folder. Or download the ZIP from GitHub, unzip it, and place the folder in the skills directory.

Any other AI (ChatGPT, Gemini, Copilot and similar): paste the contents of SKILL.md into the system prompt, custom instructions or project knowledge, and add the reference file for the domain you need.

## What is inside

- SKILL.md: the router. Classification, selection rules, safety rules, quality bar.
- references/00-routing-index.md: all 123 skills mapped to their domain.
- references/01-web-design.md: websites, UI, motion, 3D, React, deployment.
- references/02-video-media.md: shorts, reels, explainers, thumbnails, voice, captions.
- references/03-ai-agents.md: agents, research, RAG, workflows, evaluation.
- references/04-content-growth.md: writing, SEO, documents, spreadsheets, debugging.
- references/05-trading-code.md: market analysis, risk, code review, tests.
- references/06-tool-selection.md: choosing tools by capability, fallbacks, sign-in safety.
- references/07-verification.md: done means verified, honest reporting.
- references/08-sync-status.md: which batch skill repos are live, and the rule that this router updates with every batch upload.

## Rules built in

Original work only, no copied text, code or media. No secrets in files or repos. No fake numbers or proof. Sample data is labelled. Financial content is analysis with risk, never a guaranteed tip. Publishing, sending, spending and deleting need the user's explicit ask.

## Version

1.2.1, 18 December 2026. Webcraft Atelier complete: references 01-25 polished and verified live at https://github.com/shafee05/skill-webcraft-atelier, web domain summary updated.
1.3.2, 19 December 2026. Added explainer-video-templates (cleaned adaptation of doorlessai/explainer-video concept; sponsor/referral promo and channel replication removed, authored originals, SkillSpector SAFE, 20s test render verified).
1.3.1, 18 December 2026. Added reel-studio-kit (free MIT one-line reel kit, demo render verified).
1.3.0, 18 December 2026. Added gsap-official (official GSAP 8-skill pack, authored equivalent) + motion-explainer-reels (Motion Skills explainer/reels/kinetic packs, authored equivalent). SkillSpector SAFE both.
1.2.0, 17 December 2026. Added skill-spector: NVIDIA SkillSpector scan before installing any skill, static --no-llm first.
1.1.0, 17 December 2026. Added minimal-premium-animations-50: 50 minimal elegant premium motion animations, real 3D maths, physics and occlusion, crisp text, no AI slop. Synced with Webcraft Atelier references 01-25 live. Reelforge Studio, Agentcore Nexus, Growthkit Compass and Traderlab Quant join on their scheduled weeks, and this repo updates the same day each one uploads.

## Author

Mohammad Shafee, Gen AI Engineer and Data Scientist, Hyderabad, India.
GitHub: https://github.com/shafee05

## Licence

Copyright (c) 2026 Mohammad Shafee. All rights reserved. Personal install and use with any AI is permitted. Copying, modifying, redistributing or commercial use needs prior written permission. See LICENSE.
