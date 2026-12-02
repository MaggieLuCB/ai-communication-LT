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

## Try it before you adopt it
Trial it for a session or two before installing it, so you can see whether it suits how you work. Nothing
to undo afterwards: the trial lasts only for that session.
- **Start a trial:** open a new session and make this your first message:
  `Read AI_COMMUNICATION_FORMAT.md (full path to your copy) and follow it for the rest of this session.`
  This works the same in Claude Code, Cursor and Copilot.
- **Quick demo (5 minutes, made-up data):** open Claude Code in the folder that holds
  `AI_COMMUNICATION_FORMAT.md` and paste this exactly. It writes only inside a new `af_demo/` folder.
  ```
  Read AI_COMMUNICATION_FORMAT.md and follow it for the rest of this session. Then: in a new folder
  af_demo/, make a small CSV of made-up expression values (6 genes x 4 samples, 2 control and
  2 treated, with one obvious outlier sample), write a short script that normalizes the values
  and flags outlier samples, run it, and report back. Don't ask me anything before starting:
  choose sensible defaults, and put anything you'd want me to decide under E.
  ```
  Then answer by label (for example `E1 B`) to see how a follow-up works. Delete `af_demo/` when done.
- **Use it on real work:** pick two or three ordinary tasks, at least one that touches real data or
  files, and one where the assistant has to ask you something.
- **Check:**
  - Can you tell what happened and what needs your input from A and E alone?
  - Is the short form short enough on small tasks?
  - Is it easy to answer by label (`E1 A`)?
  - Do the reports feel too long for the way you work?
- **Then decide:** if it helps, install it (below). If not, start a new session; it's gone. Either way,
  feedback to the maintainer is welcome.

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
