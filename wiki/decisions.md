# Decisions

## Voice interaction: turn-based, not real-time
Serverless Next.js can't hold persistent WebSocket connections easily.
Turn-based (capture answer → score → next question → TTS) is simpler and
matches how most interview-practice products work today. True real-time
voice (Tier 3, see below) is a v2 stretch goal.

## One LLM call per turn, structured output
Score the last answer AND generate the next question in a single forced
tool-call (record_evaluation_and_next_question). Cheaper than two calls,
no free-text JSON parsing.

## Adaptive strategy: superseded by interview-engine.md
Originally "always probe the weakest topic." Replaced by the 3-way
weak/partial/strong branching logic defined in interview-engine.md.

## Free-tier stack for the demo
LLM: Groq (Llama 3.3 70B) — free, fast, tool-calling support.
Voice: Browser Web Speech API — zero cost, zero setup, client-side only.
DB: Neon/Supabase free tier + Prisma. Hosting: Vercel free tier.
Swap to paid providers later (Claude/Gemini, ElevenLabs, Deepgram).

## Voice scope: resolved — live captioning + editable review, IN MVP
"Live voice conversation with AI" in the Interview Engine spec's
non-goals refers to Tier 3 (true real-time, interruptible, continuous
bidirectional voice) — NOT the feature below.

- Live word-by-word captioning while the candidate speaks IS in MVP
  (Web Speech API `continuous` + `interimResults`).
- Transcript becomes an editable textarea before submit, so a
  mis-transcribed technical term doesn't silently corrupt scoring.
- True real-time/continuous AI voice (Tier 3) stays a v2 stretch goal —
  that's the actual non-goal the spec meant.

## Voice feature tiers (roadmap)
| Tier | What | Status |
|---|---|---|
| 1 | Auto turn-taking + live captioning + editable review | MVP (current) |
| 2 | Streaming LLM response, TTS starts before full answer ready | Stretch |
| 3 | True real-time, interruptible (barge-in) voice | v2, out of MVP |

## STT moves client-side
Because captioning happens live in the browser, Web Speech API produces
the transcript directly — no audio is ever sent to the server. The API
route receives only the (candidate-edited) text. This removes the need
for server-side STT (Groq Whisper) and audio storage in MVP.