# Patterns

## Scoring tool schema
Canonical contract lives in .claude/skills/interview-scoring/SKILL.md once
it exists — every track must follow it.

## Adding a new interview track
1. Define config in lib/tracks/<track>.ts (Interview Type, Role,
   Experience, Specialization/Industry per interview-engine.md)
2. Adjust evaluation dimension weights only if they differ from default
3. No changes needed to the turn loop itself

## Voice input state machine
idle → listening → reviewing → (submit) → idle
- listening: Web Speech API `continuous` + `interimResults` renders live captions
- reviewing: recognition stops, transcript becomes an editable textarea
- submit: the edited text is passed to onSubmit — never raw audio
Reuse this state machine for any future spoken-input surface.

## Commit convention
feat:/fix:/chore: — commit after every working vertical slice.