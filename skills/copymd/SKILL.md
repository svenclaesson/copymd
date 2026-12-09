---
name: copymd
description: Copy the last answer (or the n-th latest) to the clipboard as rendered Markdown, links kept, leaving out lines addressed to you; ? lists the answers. macOS only.
argument-hint: "[n | ?]"
disable-model-invocation: true
allowed-tools: Bash("${CLAUDE_SKILL_DIR}/scripts/copymd" *)
---

This command has already run; its output is below. Nothing is on the clipboard yet.

!`"${CLAUDE_SKILL_DIR}/scripts/copymd" ${CLAUDE_SESSION_ID} "$ARGUMENTS" --preview 2>&1`

If the output above does not start with `Answer <n>, <count> lines:`, it is the list of answers or an error: reply with it verbatim, keeping its code fence if it has one, and stop.

Otherwise it is answer `<n>` with numbered lines. The user copies it to share with other people, so leave out lines at the start and at the end that are you talking to the user rather than part of the text to share:

- an intro to the text, such as "Here is a text to paste:" or "Här är en text att klistra in:"
- an offer, question or instruction to the user, such as "Tell me if you want it as a page instead." or "Säg till om du vill ha den som en delbar sida i stället."
- notes on what you did or how to use the text
- blank lines and `---` lines that only frame the text

Keep everything between the first and last line you keep, even if it addresses the reader. When nothing at the start or end is addressed to the user, keep the whole answer. Do not leave out lines because they look unimportant: only lines meant for the user, not for the people the text is shared with.

Then run this one command, with `<n>` from the first line of the output and `<first>` and `<last>` the first and last line numbers you keep:

`"${CLAUDE_SKILL_DIR}/scripts/copymd" ${CLAUDE_SESSION_ID} <n> --keep <first>-<last>`

If it prints `ok`:

- when you kept the whole answer, reply with exactly `Copied.`
- otherwise reply with `Copied lines <first>–<last>, left out:` followed by each left-out line that has text, quoted on its own line starting with `> `

If it prints anything else, reply with that output verbatim. Call no other tools.
