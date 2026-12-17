# AI agents and automation

Copyright (c) 2026 Mohammad Shafee.

Use for agents, research, RAG, workflows, multi-agent tasks, LLM selection and evaluation.

Workflow: define the outcome, inputs, allowed tools, limits and stop condition before building. One agent with clear tools beats many vague agents. Split roles only when work is truly parallel or needs a critic. Retrieval answers cite sources and say when the answer is not in the documents. Structured outputs are validated, not guessed from free text. Every loop has a maximum step count, budget and human approval point for publishing, sending, spending or deleting.

Tools: search for current facts, browser for live sites, code execution for data, documents for sources, evaluation set for quality. Prefer the smallest model that passes the evaluation.

Verify: run golden test cases, check citations against sources, test refusal and missing-data paths, log steps, latency and cost. No evaluation means it is a demo, not a finished agent.
