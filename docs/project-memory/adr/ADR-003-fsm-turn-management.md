# ADR-003: FSM Turn Management

## Context
The interaction loop uses a boolean `processing` flag (`main.ts:298`). New input while processing or speaking is silently dropped. There's no way to interrupt mid-response, no streaming TTS, and no adaptive behavior. With LLM mode, users stare at "..." for seconds before hearing anything.

## Decision
Replace the boolean flag with a 4-state finite state machine:
- **IDLE**: Waiting for input
- **PROCESSING**: Pipeline running (LLM generating)
- **SPEAKING**: TTS playing sentences
- **INTERRUPTED**: Canceling current turn, preparing to process queued input

Key behaviors:
- 1-slot turn queue (newest-wins) — input during PROCESSING or SPEAKING replaces queued input
- AbortController per turn — interruption cancels LLM and TTS
- SentenceBuffer accumulates streaming tokens, emits complete sentences
- SentenceSpeaker plays sentences concurrently with generation (sentence N plays while N+1 generates)

## Consequences
**Easier:**
- Users hear first sentence before full response is generated
- Mid-response interruption feels natural
- Turn queue prevents input loss

**Harder:**
- More complex state management (4 states vs 1 boolean)
- AbortController wiring through pipeline + LLM
- Edge cases: rapid input, stale queue, partial responses

## Evidence
- Pattern borrowed from browser-voice-agent-with-TTS-STT demo (8-stage FSM)
- Simplified to 4 states for this use case

## Sessions
- S-2026-02-11-1400-fsm-streaming-tts.md (created during implementation)

## Commits
- (to be linked during implementation)
