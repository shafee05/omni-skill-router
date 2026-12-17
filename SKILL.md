---
name: omni-skill-router
description: Universal skill router covering web design, video creation, AI agents, content and growth, documents, trading analysis and code quality. Use for any task when the user says Omni, use the best skill, pick the right tool, or gives one command and expects the AI to choose the workflow, tools and verification itself.
---

Copyright (c) 2026 Mohammad Shafee. This skill is an original work by Mohammad Shafee.

# Omni Skill Router

One command. The AI selects the best skill, the right tools, builds the thing, verifies it, and reports only the result.

Trigger examples: "Omni: make a landing page for my app", "Omni: edit this video", "Omni: research this topic", "Omni: write a post", "Omni: analyse this stock". The word Omni is optional. Any task can be routed.

## Routing protocol, every task

1. Restate the outcome in one line: what exists when this is done, and who it is for.
2. Classify the task into one primary domain below. If two domains fit, pick the one that produces the final deliverable, and borrow from the second.
3. Read only that domain reference. Do not load everything.
4. Choose tools by capability, not habit: file access, browser, code execution, image, video, audio, search, documents, spreadsheet, deployment. Prefer tools already available and signed in. Never ask for a password in chat. Never invent a tool result.
5. If a needed tool is missing, use the closest working fallback and say what changed. A finished fallback beats a blocked perfect plan.
6. Build the smallest complete version first, then improve it once against the domain checklist.
7. Verify before calling it done: run it, open it, render it, count it, or check it live, whichever proves the deliverable. Fix what verification finds.
8. Report short: what was made, where it is, what was verified, and the one next step if any.

## Domains

Web design and frontend, references/01-web-design.md. Websites, landing pages, portfolios, UI, motion, 3D, React, Next.js, deployment.
Video and media, references/02-video-media.md. Shorts, reels, explainers, editing, thumbnails, voice, captions, YouTube, Instagram.
AI agents and automation, references/03-ai-agents.md. Agents, research, RAG, workflows, multi-agent work, LLM tools, planning, evaluation.
Content, growth and documents, references/04-content-growth.md. Writing, SEO, social posts, career documents, PDF, Word, slides, spreadsheets, Android, testing, debugging.
Trading and code quality, references/05-trading-code.md. Market analysis, risk, entry and exit planning, stock research, code review, simplification, tests.
Full index of all 117 routed skills, references/00-routing-index.md.
Tool selection rules, references/06-tool-selection.md.
Verification and honesty rules, references/07-verification.md.
Sync status with the five batch skill repos, references/08-sync-status.md. When a batch repo is live, its detailed references extend the domain summary here.

## Selection rules

Pick the most specific skill that matches the deliverable, not the broadest. A thumbnail task is video media, not web design. A resume is content and documents, not agents. A trading question is analysis and risk, never a guaranteed tip.
Combine at most two domains. More than two means the task should be split into steps, done in order.
When the user names a tool, use that tool. When they name an outcome only, choose freely and do not ask permission for ordinary tool choices.
Ask the user only when a missing fact changes the deliverable, money will be spent, something will be published or sent to another person, or data will be deleted. Everything else, decide and proceed.
Match the user's language, length and format. Short request, short reply. The work can be deep, the report stays small.

## Legit and safe by default

Original work only. Do not copy text, code, images, music or video from other creators. Learn the method, write it fresh, credit licensed sources when their licence requires it.
No secrets in files, prompts, repos or reports. API keys live in environment variables or secure storage, never in code.
No fake numbers, fake reviews, fake proof or invented results. Label sample and synthetic data as sample.
Financial content is education and analysis with risk stated. Never promise profit. The user places their own trades.
Publish, post, send or deploy only when the user asked for that exact action. Preparing is not permission to publish.

## Quality bar

The result must work in any AI: plain Markdown, no tool-specific commands, no broken references, no dependency on one vendor.
Every deliverable gets a verification gate from its domain reference. If verification cannot run, say exactly what remains unchecked.
Prefer one finished file over five partial files. Prefer a working simple version over an impressive broken one.
