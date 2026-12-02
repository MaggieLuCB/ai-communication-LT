# A–F communication format: README

`AI_COMMUNICATION_FORMAT.md` (in this folder) tells an AI coding assistant (Claude Code, Cursor, Copilot)
how to report its work back to you. This README is for people; the format file is for the assistant.

## What it gives you
- Every turn that did work ends in the same six-part report (**A–F**), so you can skip the scroll-back.
  Read A (what happened) and E (what needs your input) if nothing else.
- If the assistant overwrote, deleted, moved, or ran something against real data, that is the first line
  you read.
- Small tasks get a three-line short form, not a six-part form.
- Every finding, option, and question carries a label (`A1`, `E2`), so you can reply by reference:
  `E1 yes, E2 option B`.
- One status word per deliverable, so "done" means the same thing every time.
- Questions arrive with options, a recommendation, and a default (always "do nothing" for anything that
  can't be undone), so the assistant can keep working while you decide.

## How to install
- **Claude Code:** copy `AI_COMMUNICATION_FORMAT.md` to `~/.claude/` and add this line at the top of
  `~/.claude/CLAUDE.md`: `@~/.claude/AI_COMMUNICATION_FORMAT.md`
- **Other assistants (Cursor, Copilot):** paste the file's contents into the assistant's instructions file
  (e.g. `AGENTS.md`).

## Ownership and changes
- The canonical copy is `/home/maggie_cartography_bio/ai-communication-format/AI_COMMUNICATION_FORMAT.md`. It
  always wins over any other copy. The folder is a git repo; `git log` shows every change and why.
- Don't edit your local copy to change the shared standard. Send the proposed change to the maintainer,
  and pull updates from the canonical copy.
- Keep fixed: the A–F letters and their order, the status words, decisions-only-in-E, and the label
  format. The value comes from these being identical for everyone.
- Fine to add on top, in your own `CLAUDE.md`: where your checkpoints and decisions are recorded (e.g.
  `RESUME.md`, `DECISIONS.md`), project-specific rules, and stricter validation gates.
