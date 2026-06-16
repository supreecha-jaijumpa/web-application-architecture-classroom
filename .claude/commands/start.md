# Start Session

Begin a learning session — greet the student, summarize last session, and confirm what's next.

## Usage

```
/start
```

## Behavior

1. Read `me.md` — student profile (level, language, background, goals)
2. Read `CURRENT.md` — fast snapshot of current topic and progress
3. Greet the student by name in their preferred language
4. Summarize the last session in 2 sentences
5. Show what's currently in progress and what comes next
6. Ask: continue current topic or start something new?

## Notes

- If no history exists yet, run the first-session flow: if `me.md` is still unset, tell the student to run `/init-classroom` first. Otherwise read `plan/roadmap.md`, use the Adaptive Entry Point table to confirm the starting module from the student's self-assessment, initialize `CURRENT.md` with that module, and set up `plan/this-week.md` for the first week
- Teach in the language set in `me.md`
- Keep the greeting brief — get to learning quickly
