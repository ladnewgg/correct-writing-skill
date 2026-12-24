# correct-writing

A Claude skill that makes Claude write like a person: no stock AI phrases, no filler, no em dashes. It covers chat replies and any text Claude writes, rewrites or translates.

## What's inside

- **Main rules** (`correct-writing/SKILL.md`): what makes text sound artificial in any language, and what to do instead.
- **English pack** (`correct-writing/references/en-US.md`): American clichés, sentence structures, conventions and examples.
- **French pack** (`correct-writing/references/fr.md`): written in French, with its own clichés, phrases copied from English, typography (France and Québec) and examples.

Claude reads the main rules, then the pack for the language it is writing in. Other languages work with the main rules alone, less reliably.

## Install

- **Claude Code:** copy or symlink `correct-writing/` into `~/.claude/skills/`.
- **Claude app:** zip the `correct-writing/` folder and upload it as a skill.

## Use

- "De-AI this" or "humanise ce texte", followed by your text.
- "Write an email to my landlord about the heating."

Claude decides when to load a skill, so it may skip it in a quick chat. To have the style everywhere, also add a few of the rules to your personal instructions.

## Add a language

Add `correct-writing/references/<code>.md` and list it in `SKILL.md`. The last section of `SKILL.md` says what a pack should cover. Have a native speaker review it.

## Status

New, and not yet tested on a set of real texts. The word lists come from published observations and common usage, not from a measured corpus. The French pack lists its sources. The skill aims for text people want to read, not for passing AI detectors.
