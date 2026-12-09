---
name: reincarnate
description: "Write a short continuation prompt for a new session after a long or disrupted discussion. Use when the user asks to hand off, reincarnate, or continue in a new session."
disable-model-invocation: true
---

# Reincarnate

The only deliverable is a prompt the user pastes into a new session. Do not change files, run investigations, or continue the work.

## Lead with the user's request

- The first sentence states the goal in the user's own words, taken from the `/reincarnate` arguments or the latest request.
- If the request is one or two sentences, the prompt stays that size. Do not add session history the user did not ask for.

## Include only what the next session needs

Include an item only if the new session would act wrongly, or repeat work, without it:

- Hard constraints and permissions, such as read-only or "no apply".
- Facts already verified, with the command or source that proves them, when re-checking would waste effort.
- Unverified claims, labelled as unverified, when the new session might take them as fact.
- Changes that alter behaviour: changed files, new deployment state, refreshed variables (by name only, never values).
- The exact next action.

Leave out: chronological narrative, tools already tried, reasons the user has accepted, raw logs, secrets, and personal data. Quote an error message only when the new session must match it to diagnose.

## Keep it short

- Target 150 words or fewer, unless the task cannot be restated in that space.
- Use headings only when there are several distinct parts. Omit any part with nothing to say.
- Before delivering, delete each line the new session could do without. Do not invent missing facts.

## Write for the next model

- Write in the user's language, as direct instructions.
- Name paths and commands exactly.
- Say what to do. Do not list things to avoid.

## Deliver

Output only the prompt, inside one fenced code block. Add nothing before or after it.
