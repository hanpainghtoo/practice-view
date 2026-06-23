# Architecture

## One-turn flow (Tier 1 voice)
Browser: live captioning while candidate speaks (Web Speech API,
client-side STT) → candidate edits transcript → Submit
→ /api/interview/turn: LLM scores answer + generates next question
(single tool-call) → TTS (client-side, Web Speech API) plays the question
→ loop until interview_complete

STT is client-side only — no audio is sent to or stored on the server,
only the final (candidate-edited) transcript text.

## Data model
- Session: { id, userId, track, status, createdAt }
- Turn: { id, sessionId, question, answer, score, criteriaScores, weakness }
  (answer is text only — no raw audio stored)
- WeaknessProfile: { sessionId, topic, score, attempts }

## Components
- components/VoiceAnswerInput.tsx — idle/listening/reviewing state machine
  for live-captioned, editable voice answers (see patterns.md)

## Routes
/api/interview/start, /api/interview/turn, /api/interview/[id]/feedback

## External services
LLM: Groq · Voice (STT+TTS): Web Speech API (client, free) · DB: Postgres via Prisma