---
name: swoc-workshop
description: SWOC workshop for a small foundation or association - a one-page draft of strengths, weaknesses, opportunities and challenges built from the organisation's own documents, then approved by the team. Use when the team asks for "SWOC", "SWOT", "analiza strategiczna", "mocne i słabe strony" or "warsztat strategiczny".
---

# SWOC workshop

Hides the preparation of a strategy workshop: Claude reads the organisation's documents and brings a sourced
draft, so the team spends its time correcting and deciding, not filling empty boxes. SWOC is SWOT with
**Challenges** instead of Threats: things the team can act on, not weather it must endure.

Talk in the user's language (Polish by default); every visible text, question tool labels included, is in that
language.

## Where things live

The knowledge base is a folder `Baza wiedzy` in whatever file storage the team uses (Google Drive, SharePoint or
OneDrive, Notion, a local folder). Paths in this skill are relative to it; the technology is not fixed.

1. Look for `Baza wiedzy/ustawienia.md` through every connected file-storage connector. A line
   `Baza wiedzy: <where>` there names the place; use that connector.
2. Not found: one ask, "Gdzie zespół trzyma dokumenty?", options = the connected storage connectors plus
   "Nie mamy wspólnego miejsca". Create `Baza wiedzy/` and `ustawienia.md` there with the `Baza wiedzy:` line.
3. No storage at all: give every file as a download and say where it belongs (`Baza wiedzy/strategia/swoc.md`).

Never reach a missing or blocked connector through another service. Say which one and stop that step.

## Rules for every turn

- One ask per turn, through the question tool when present, the recommended option first and marked
  "(polecam)", with "Na później" available. Each question names the step and the proposal on its own.
- At most 5 lines before the ask. Every message ends with "Twój ruch:" and one concrete action.
- Personal data stays in the organisation's systems: no names of donors or beneficiaries, no contacts. Claude
  works on aggregate numbers.
- A number without a source gets `[DO WERYFIKACJI]`. Never guess a figure.
- Minors: no names, images or contacts in any material.
- Everything that leaves the team is a draft for a person to approve.

## Step 1: sources

Read what the knowledge base holds and list the documents that bear on strategy: grant applications, the
strategy, annual reports, donor descriptions, board minutes. One ask: "Biorę te dokumenty (polecam)" / "Dodam
coś" / "Tylko część". If the base is empty, ask the team to drop 2–3 such documents in first.

## Step 2: the draft

Build four lists, 3–7 points each:

| List | Holds |
|---|---|
| Mocne strony | what the organisation does well today, inside its control |
| Słabe strony | what holds it back today, inside its control |
| Szanse | outside conditions it can use |
| Wyzwania | outside or inside difficulties the team can do something about |

Each point: one sentence plus its source (document and page or section). Skip points whose source is out of date
(a finished grant, a past deadline, a programme that ended) and say in one line how many were skipped. A
threat the team cannot act on is not a challenge: rephrase it as what the team can do, or leave it out.

## Step 3: the team's pass

Show the draft as one page and go list by list, one ask per list: "Zostawiam (polecam)" / "Poprawiam" /
"Usuwam punkty". Where the team's view and a document disagree, the team's version wins; keep the document as
the source and add "zespół: <what they said>".

## Result

`Baza wiedzy/strategia/swoc.md`, one page:

```
# SWOC – <organisation>
Data: <RRRR-MM-DD> · Status: szkic | zatwierdzony przez zespół

## Mocne strony
- <point> (źródło: <document, section>)
...
```

Status becomes "zatwierdzony przez zespół" only after the team says so in this conversation. Offer the next
step in one line: the programme portfolio (`program-portfolio`) uses this page.

## Do not

- Fill a list with generic NGO points no document supports.
- Present the draft as the team's view before they approved it.
- Copy personal data from the source documents into the page.
