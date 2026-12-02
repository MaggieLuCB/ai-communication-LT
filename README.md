# A–F communication format: README

`AI_COMMUNICATION_FORMAT_LT.md` (in this folder) tells an AI coding assistant (Claude Code, Cursor, Copilot)
how to report its work back to you. This README is for people; the format file is for the assistant.

## What it gives you
- Every turn that did work ends in the same six-part report (**A–F**), so you can skip the scroll-back.
  Read A (what happened) and E (what needs your input) if feel lazy.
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
  `Read AI_COMMUNICATION_FORMAT_LT.md (full path to your copy) and follow it for the rest of this session.`
  This works the same in Claude Code, Cursor and Copilot.
- **Quick demo (5 minutes, made-up data):** open Claude Code in the folder that holds
  `AI_COMMUNICATION_FORMAT_LT.md` and paste this exactly. It writes only inside a new `af_demo/` folder.
  ```
  Read AI_COMMUNICATION_FORMAT_LT.md and follow it. Then write a file party.txt listing snacks for a party of 8, and report back. Don't ask me first; put anything you'd want me to decide under E.
  ```
  Then answer by label (for example `E1 B`) to see how a follow-up works. Delete `af_demo/` when done.
- **Claude desktop app only (no GitHub, no Claude Code):** get `AI_COMMUNICATION_FORMAT_LT.md` from the
  maintainer (e.g. as a Slack attachment).
  - **5-minute trial (one chat):** open a new chat, attach the file, and send:
    `Follow the attached file for the rest of this chat. Then make a snack list for a party of 8 and report back. Don't ask me first; put anything you'd want me to decide under E.`
    Reply by label (`E1 A, E2 C`) to see a follow-up. The trial ends with the chat.
  - **Longer trial:** create a Project, click **Set project instructions**, and paste the file's full
    text. It applies only to chats in that Project. (Project instructions may need a paid plan.)
  - **Adopt everywhere:** click your initials (bottom left) → **Settings → Your Claude** (**Account** in
    the older layout) → **Instructions**, and paste the file's full text. Delete it there to turn it off.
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
- **Claude Code:** copy `AI_COMMUNICATION_FORMAT_LT.md` to `~/.claude/` and add this line at the top of
  `~/.claude/CLAUDE.md`: `@~/.claude/AI_COMMUNICATION_FORMAT_LT.md`
- **Other assistants (Cursor, Copilot):** paste the file's contents into the assistant's instructions file
  (e.g. `AGENTS.md`).

## Ownership and changes
## Copyright (c) 2026 Maggie Lu. All rights reserved.

Permission is granted to download, copy, and use the original, unmodified materials in this repository for personal evaluation and internal, non-commercial use.

You may use the communication format with AI coding assistants, including Claude Code, Cursor, and GitHub Copilot.

You may not, without prior written permission:

- Publish or redistribute modified versions of these materials.
- Republish or commercially distribute the materials as a standalone product.
- Present modified or derivative versions as the official release of this project.

The author retains all copyright and ownership rights. The official version is maintained exclusively in this repository.

For other permissions, contact the repository maintainer.

THE MATERIALS ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
