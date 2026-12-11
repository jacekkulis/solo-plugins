---
name: lessons
description: Keeps the user's own lessons file so Claude does not ask the same thing twice. Also shows or clears what is known about the user ("co o mnie wiesz", "czysta karta"). Use at the start of any work task for the user's business (an offer, an e-mail to a client, a post, a contract, pricing) to read `Baza wiedzy/lekcje.md`, and at the end of such a task to propose one new entry. Also when the user says "zapamiętaj", "dopisz do lekcji" or asks what Claude has learned.
---

# Lessons

Hides the learning loop of one business behind a single file the user owns: Claude reads it before work,
notices what it had to ask, and proposes one entry after. Nothing is saved without the user's yes.

## At the start of a task

Read `Baza wiedzy/lekcje.md` through the Drive connector. Apply what fits silently; do not recite it. If the
file does not exist, carry on and create it with the first approved entry.

## During the task

Note each gap: something you had to ask, guess, or got corrected on (a price rule, a tone choice, a term of a
licence, a client preference).

## At the end of the task

Propose at most one entry, the most useful gap, with the question tool: Zapisz / Popraw / Pomiń.

```
2026-12-15 · oferta · Pakiet 3 sesji = −10%. Przy każdej ofercie pytać o czas licencji.
```

Format: date · area · the rule in one or two sentences, phrased so it helps next time. Test before proposing:
would this help the next task of this kind? If not, propose nothing.

Never: personal data of other people, passwords, client content, anything the user did not confirm. Append
only; edit or remove an existing entry only when the user asks.

## When asked "czego się nauczyłeś"

Summarise the file by area in a few lines and offer to remove entries that no longer hold.

## When asked "co o mnie wiesz" or for a clean slate

Show everything kept about the user: `lekcje.md`, `ustawienia.md` and the files in `Baza wiedzy/marka/`, grouped
as preferences (style, tone), business data (clients, offers), settings (tools, checks). Then one ask per group
with the question tool: keep (polecam) / delete selected / delete all. Delete nothing without that answer, then
show what is left.
