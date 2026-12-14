---
name: newsletter-ideas
description: Idea pool for a foundation's or association's newsletter - each issue is a small project, ideas are notes attached to the nearest issue, and Claude proposes the line-up for a person to approve. Use when the team mentions "pomysł na newsletter", "do newslettera", "następne wydanie", "skład wydania" or when a conversation surfaces something worth telling donors or subscribers.
---

# Newsletter ideas

Hides the bookkeeping of a newsletter: ideas land next to the issue they are meant for, and when the issue is due
Claude proposes its line-up from them. An issue is one thing with a start and an end, not a funnel and not a
ticket queue.

Talk in the user's language (Polish by default); every visible text, question tool labels included, is in that
language.

## Where things live

The knowledge base is a folder `Baza wiedzy` in whatever file storage the team uses (Google Drive, SharePoint or
OneDrive, Notion, a local folder). Paths in this skill are relative to it; the technology is not fixed.

1. Look for `Baza wiedzy/ustawienia.md` through every connected file-storage connector. A line
   `Baza wiedzy: <where>` there names the place; use that connector.
2. Not found: one ask, "Gdzie zespół trzyma dokumenty?", options = the connected storage connectors plus
   "Nie mamy wspólnego miejsca". Create `Baza wiedzy/` and `ustawienia.md` there with the `Baza wiedzy:` line.
3. No storage at all: give every file as a download and say where it belongs.

**Where issues live.** Default: one file per issue, `Baza wiedzy/newsletter/<RRRR-MM>.md`. When the team keeps
issues elsewhere (a spreadsheet, their CRM), `ustawienia.md` has a line `Newsletter: <where and how>`; follow it
with the matching connector and keep the same fields. The first time, propose the default in one ask:
"Plik na wydanie w Bazie wiedzy (polecam)" / "Mamy na to miejsce (arkusz, CRM)".

Never reach a missing or blocked connector through another service. Say which one and stop that step.

## Rules for every turn

- One ask per turn, through the question tool when present, the recommended option first and marked
  "(polecam)". Each question names the step and the proposal on its own.
- Every message ends with "Twój ruch:" and one concrete action.
- Personal data stays in the organisation's systems: no names or contacts of donors or beneficiaries in an idea.
  A person who can tell more is named by role.
- Minors: no names, images or contacts.
- Fundraising content speaks of impact and specifics; never plays on fear or guilt.
- Everything that leaves the team is a draft for a person to approve.

## An issue

Stages: **planowanie** (collecting ideas) → **realizacja** (line-up and draft) → **zakończone** (sent). The
issue file starts with:

```
# Newsletter <RRRR-MM>
Etap: planowanie | realizacja | zakończone
Wysyłka: <RRRR-MM-DD> · Skompletuj do: <RRRR-MM-DD>
```

The nearest issue is the earliest one in "planowanie". None: propose creating the next one with a send date.

## An idea

A note under the nearest issue:

```
## <temat>
Typ: historia | wynik programu | wydarzenie | porada | podziękowanie | apel
Segment: darczyńca | subskrybent | lead | wszyscy
Dlaczego teraz: <one sentence>
Materiał: <link or "brak">
Więcej informacji: <role>
Zgłasza: <who> · <RRRR-MM-DD>
```

When a conversation surfaces something worth telling, propose it in one sentence ("To może być historia do
newslettera dla darczyńców – dopisać do wydania <RRRR-MM>?") and save only after "tak". Fill the fields from the
conversation; ask only for what is missing.

## Line-up

When the user asks, or the issue is within about two weeks of sending:

1. Group the ideas by segment.
2. Propose one main topic and 2–3 shorter ones, each with one sentence why.
3. One ask: "Zatwierdzam skład (polecam)" / "Zmieniam" / "Na później". A person approves the line-up.
4. Set the stage to "realizacja" and propose a task "Skompletuj wydanie" due a few days before sending (in the
   team's task tool if connected; otherwise as a line in the issue file).
5. Ideas left out move to the next issue, marked "przeniesione z <RRRR-MM>".

The draft of the issue is a draft: the team sends it; set "zakończone" when they say it went out.

## Do not

- Save an idea without the user's yes.
- Pick the line-up alone.
- Put personal data or a minor's details into an idea.
