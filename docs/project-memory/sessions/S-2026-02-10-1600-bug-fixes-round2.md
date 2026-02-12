Session-ID: S-2026-02-10-1600-bug-fixes-round2
Title: Bug Fixes Round 2 — Greeting, Dialogue Dump, Length Budget
Date: 2026-02-10
Author: dmar

## Goal
Fix three behavioral bugs observed during testing: broken greeting detection, dialogue dump in responses, and length budget violations.

## Context
After the four-lane RAG refactor, testing revealed:
1. Greeting detection missed common patterns ("hey", "yo", "what's up")
2. Dialogue-type pack items were being dumped verbatim into responses
3. Length budget was being ignored — short queries got paragraph-length replies

## Changes Made
- Expanded greeting patterns in `stateGate.ts`
- Added dialogue-type filtering in `compose.ts` to extract only relevant lines
- Wired length budget from state gate into compose constraints

## Decisions Made
- Greetings use exact-match patterns, not fuzzy matching (faster, more predictable)
- Dialogue items use `structure_only` usage — content is paraphrased, never copied
- Length budget maps: 1line=1 sentence, short=2-3 sentences, medium=4-6 sentences

## Open Questions
- None remaining from this round

## Links
- S-2026-02-10-1000-four-lane-rag.md (parent session)
