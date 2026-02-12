Session-ID: S-2026-02-11-1400-fsm-streaming-tts
Title: FSM Turn Management + Streaming TTS + Adaptive Bias
Date: 2026-02-11
Author: dmar

## Goal
Replace the boolean `processing` flag with a proper FSM, add streaming sentence-level TTS (hear first sentence before full response), support mid-response interruption, and add adaptive conversation bias.

## Context
The Iris Kade pipeline had solid 4-lane RAG but a naive interaction loop: boolean `processing` flag silently dropped input during processing/speaking, TTS waited for complete reply, no interruption handling, no adaptive behavior. Patterns borrowed from browser-voice-agent-with-TTS-STT demo.

## Plan
- Phase 0: Session tracing framework (templates, scripts, retroactive sessions, ADRs, pre-commit hook)
- Phase 1: SentenceBuffer (token accumulator) + SentenceSpeaker (concurrent generate+playback)
- Phase 2: FSM (IDLE/PROCESSING/SPEAKING/INTERRUPTED) + turn queue + AbortController
- Phase 3: ConversationBias (verbosity/depth/warmth 0-1 with decay)
- Phase 4: Filler speech, interruption UX, debug panel enhancements

## Changes Made
### New files
- `web-app/src/lib/sentenceBuffer.ts` — Accumulates streaming tokens, emits sentences at `.!?` boundaries, handles abbreviations and ellipsis
- `web-app/src/lib/conversationFSM.ts` — 4-state FSM with typed event system, 1-slot turn queue (newest-wins, 8s staleness), AbortController per turn, SentenceBuffer+SentenceSpeaker integration, filler speech on >500ms delay
- `web-app/src/lib/bias.ts` — 3-parameter adaptive bias (verbosity→max_tokens, depth→lane selection, warmth→tone), decay 10% toward 0.5 each turn
- `docs/project-memory/` — Full session tracing framework with templates, 3 retroactive sessions, 3 ADRs
- `scripts/build-index.sh` — Bash 3-compatible keyword index builder
- `scripts/setup-hooks.sh` — Pre-commit hook installer
- `scripts/test.sh` — Framework verification

### Modified files
- `web-app/src/lib/tts.ts` — Added SentenceSpeaker class (concurrent TTS generation + playback, max 2 ahead backpressure, abort support)
- `web-app/src/lib/llm.ts` — Added AbortSignal + maxTokens options to generateReply()
- `web-app/src/lib/conversationPack/pipeline.ts` — Pass-through signal + maxTokens to composeLLM
- `web-app/src/main.ts` — Replaced `handleUserInput` + `processing` boolean with FSM wiring, added bias/FSM state/queue depth to debug panel, escapeHtml on all dynamic values in debug renderer

## Decisions Made
- **FSM over boolean**: 4 states enable distinct interrupt behavior per state. See ADR-003.
- **SentenceSpeaker backpressure**: Max 2 sentences pre-generated to prevent memory bloat.
- **Bias in FSM, not pipeline**: FSM observes turns and passes `maxTokens` to pipeline. Keeps pipeline simpler.
- **Filler speech**: Random Iris-character filler plays after 500ms if no sentence yet.
- **Newest-wins queue**: 1-slot, not FIFO. If user sends 3 messages fast, only the last processes.

## Open Questions
- Should filler speech be configurable?
- Should bias.depth actually influence lane selection in the pipeline, or is max_tokens sufficient?
- Test with actual LLM loaded to verify abort propagation through web-llm streaming

## Links
- ADR-003-fsm-turn-management.md
- S-2026-02-11-1000-prompt-contract.md (previous session)
