# Git Commit Skill

Create well-formatted git commits for a learning journal.

## Usage

```
/commit
```

## Behavior

1. Analyze staged changes with `git diff --staged`
2. Infer the type from file paths:
   - `modules/` → `study`
   - `exercises/` → `exercise`
   - `progress/` or `notes/` → `reflect`
   - `me.md`, `plan/`, config files → `setup`
3. Write the message in **past simple tense** with today's date

## Commit Format

```
<type>(<module>): YYYY-MM-DD — <past-simple description>

[optional body — bullet points, past tense]
```

## Types

| Type | When to use |
|------|-------------|
| `study` | Read, watched, or discussed a concept |
| `exercise` | Completed a hands-on exercise or lab |
| `hw` | Submitted or revised homework |
| `vocab` | Added new terms or glossary entries |
| `notes` | Wrote or updated study notes / summaries |
| `setup` | Installed tools, configured environment |
| `fix` | Corrected a misconception or wrong note |
| `reflect` | Wrote a retrospective or journal entry |

## Example Output

```
study(03-distributed): 2026-06-12 — understood eventual consistency vs strong consistency

- Read module 3.1 and completed comparison table
- Noted real-world example: DynamoDB default mode
```
