Session-ID: S-2026-02-11-1000-prompt-contract
Title: LLM Prompt Contract — Memory Notes Framing
Date: 2026-02-11
Author: dmar

## Goal
Fix LLM parroting of RAG context by rewriting the system prompt to frame retrieval results as optional background rather than instructions.

## Context
When the LLM received context snippets labeled "Reference snippets", it would copy them nearly verbatim. The model treated the snippets as authoritative text to reproduce rather than background to draw from.

## Plan
1. Rename "Reference snippets" to "Memory notes (optional background)"
2. Add explicit RAG rules to system prompt
3. Instruct model to: answer in own words, treat notes as optional, ignore irrelevant notes, prefer short replies, ask clarifying questions

## Changes Made
- `llm.ts`: Added RAG rules section to IRIS_SYSTEM_PROMPT
- `llm.ts`: Changed context label from "Reference snippets" to "Memory notes (optional background — use only if relevant, never copy verbatim)"

## Decisions Made
- **"Memory notes" framing**: Makes retrieval feel like the character's memory, not instructions. See ADR-002.
- **Explicit anti-copy rule**: "never copy verbatim" in both system prompt and context label.
- **Clarify-over-guess**: When unsure, Iris asks a question instead of hallucinating.

## Open Questions
- Should temperature be raised to further reduce verbatim copying?
- Could few-shot examples in the system prompt help?

## Links
- ADR-002-prompt-contract.md
