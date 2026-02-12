# ADR-001: Four-Lane RAG Architecture

## Context
The Iris Kade character requires distinct behavioral modes: identity responses, social greetings, factual knowledge retrieval, and flavor text. A single flat vector index treats all content identically — "who are you?" retrieves the same way as "explain zero-day exploits."

## Decision
Split retrieval into 4 lanes:
- **Persona**: Direct inject, no retrieval (identity questions)
- **Playbook**: Pattern-matched social behaviors (greetings, echoes, clarifications)
- **Knowledge**: Vector + lexical retrieval for factual content
- **Lore**: Flavor text retrieval for character depth

A state gate (`stateGate.ts`) classifies each turn's intent and selects active lanes before any retrieval happens.

## Consequences
**Easier:**
- Each lane has tuned behavior — greetings are instant, knowledge gets full retrieval
- Persona responses never accidentally mix with knowledge
- Anti-repeat works per-lane

**Harder:**
- More code to maintain (8 files in conversationPack/)
- State gate is keyword-based — may misclassify novel inputs
- Testing requires coverage across all 4 lanes

## Evidence
- Persona direct-inject: <1ms response time for "who are you?"
- Playbook pattern matching: <2ms for greetings
- Full knowledge retrieval: ~20ms (embed + search + rerank)
- Pack-only mode (no LLM): all responses <50ms

## Sessions
- S-2026-02-10-1000-four-lane-rag.md

## Commits
- Initial implementation in conversationPack/ directory
