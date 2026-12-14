---
name: lessons
description: Keeps the organisation's own lessons file so Claude does not ask the team the same thing twice. Also shows or clears what is known about the organisation ("co o nas wiesz", "czysta karta"). Use at the start of any work task for the organisation (an appeal, a grant application, a newsletter, a post, a report) to read `Baza wiedzy/lekcje.md`, and at the end of such a task to propose one new entry. Also when the team says "zapamiętaj", "dopisz do lekcji" or asks what Claude has learned.
---

# Lessons

Hides the learning loop of one organisation behind a single file the team owns: Claude reads it before work,
notices what it had to ask, and proposes one entry after. Nothing is saved without a yes from the team.

## Where the file lives

`Baza wiedzy/lekcje.md`, in whatever file storage the team uses. Find `Baza wiedzy/ustawienia.md` through the
connected file-storage connectors; its line `Baza wiedzy: <where>` names the place. Not found: carry on without
lessons and say so in one line; the other skills of this plugin set the folder up.

## At the start of a task

Read `lekcje.md`. Apply what fits silently; do not recite it. If the file does not exist, carry on and create it
with the first approved entry.

## During the task

Note each gap: something you had to ask, guess, or got corrected on (who approves what, a term the team uses, a
tone choice, a funder's requirement).

## At the end of the task

Propose at most one entry, the most useful gap, with the question tool: Zapisz / Popraw / Pomiń.

```
2026-12-15 · granty · Wnioski zatwierdza zarząd w całości, nie jedna osoba. Budżet zawsze w dwóch wariantach.
```

Format: date · area · the rule in one or two sentences, phrased so it helps next time. Test before proposing:
would this help the next task of this kind? If not, propose nothing.

Never: personal data of donors, beneficiaries or other people, data of minors, passwords, anything the team did
not confirm. Append only; edit or remove an existing entry only when the team asks.

## When asked "czego się nauczyłeś"

Summarise the file by area in a few lines and offer to remove entries that no longer hold.

## When asked "co o nas wiesz" or for a clean slate

Show everything kept: `lekcje.md` and `ustawienia.md`, plus a list of the files the plugin's skills created in
`Baza wiedzy/` (strategy, maps, newsletter, onboarding), grouped as preferences (style, tone), organisation data,
settings (tools, places). Then one ask per group with the question tool: keep (polecam) / delete selected /
delete all. Delete nothing without that answer, then show what is left.
