# Interview Engine

## Purpose
Core adaptive logic for PracticeView. Conducts realistic interviews across
professions by continuously evaluating answers and adjusting question
difficulty/topic, rather than asking a fixed list.

## Configuration (per interview)
- Interview Type (Technical / Behavioral / Professional)
- Role
- Experience Level
- Specialization (optional)
- Industry (optional)
- Language

A "track" (e.g. Technical + Frontend Developer + Junior + React) is just
one instance of this generic config.

## Evaluation dimensions
- Accuracy
- Communication
- Problem Solving
- Practical Knowledge
- Confidence
- Completeness

Scores per dimension feed the final report, not shown mid-interview.

## Adaptive strategy
| Answer quality | Behavior |
|---|---|
| Weak | Stay on topic, ask an easier/clarifying question, verify basics |
| Partial | Ask a deeper follow-up, verify practical understanding |
| Strong | Increase difficulty, move to a related topic, probe real experience |

## Candidate answer capture (Tier 1 voice — see decisions.md)
1. **Listening** — candidate speaks, words appear live on screen
2. **Reviewing** — recognition stops, transcript becomes an editable textarea
3. **Submit** — edited text (not audio) is sent to the scoring engine

Implemented in `components/VoiceAnswerInput.tsx`. See patterns.md for the
state machine.

## Topic progression
Logical depth-first within a track, e.g.:
React Fundamentals → State & Props → Hooks → useEffect → Custom Hooks → Performance
No unrelated jumps (React → Docker is wrong; React → Hooks → Performance is right).

## Interview principles
- One question at a time
- Never reveal correctness or the ideal answer mid-interview
- No random topic switching — explore in logical depth
- Difficulty moves up/down naturally based on the adaptive strategy above

## Completion rules
- Minimum 5 questions, target 7–8, hard max 10
- Ends when topic coverage + answer consistency + confidence in the
  assessment are sufficient — never runs indefinitely

## Final report
Overall Score, Technical Assessment, Communication Assessment, Strengths,
Weaknesses, Topics to Improve, Personalized Study Plan, Hiring Recommendation

## Non-goals (MVP)
Video/facial/emotion analysis, resume parsing, company-specific datasets,
live coding editor, and true real-time/continuous AI voice conversation
(interruptible "barge-in" style — Tier 3, see decisions.md).

Note: live word-by-word captioning of the candidate's spoken answer, with
an editable review step before submit, IS in MVP (Tier 1) — this is not
the real-time conversation the non-goal above refers to.