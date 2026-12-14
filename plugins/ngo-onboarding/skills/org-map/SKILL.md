---
name: org-map
description: Maps of a small foundation or association - a dependency map of typed entities and named edges (bottlenecks, value flow, inventory) and a one-page domain map laid out as a house with one health indicator per domain. Use when the team asks for "mapa zależności", "mapa organizacji", "wąskie gardła", "kto od kogo zależy", "bus factor", "mapa domen" or "wskaźniki".
---

# Organisation maps

Hides the modelling discipline behind two kinds of pictures: a dependency map that answers one question at a
time, and a domain map that shows the whole organisation on one page. The pictures are about people, so they
stay in the organisation's knowledge base and nowhere else.

Talk in the user's language (Polish by default); every visible text, question tool labels included, is in that
language.

## Where things live

The knowledge base is a folder `Baza wiedzy` in whatever file storage the team uses (Google Drive, SharePoint or
OneDrive, Notion, a local folder). Paths in this skill are relative to it; the technology is not fixed.

1. Look for `Baza wiedzy/ustawienia.md` through every connected file-storage connector. A line
   `Baza wiedzy: <where>` there names the place; use that connector.
2. Not found: one ask, "Gdzie zespół trzyma dokumenty?", options = the connected storage connectors plus
   "Nie mamy wspólnego miejsca". Create `Baza wiedzy/` and `ustawienia.md` there with the `Baza wiedzy:` line.
3. No storage at all: give every file as a download and say where it belongs (`Baza wiedzy/mapy/<name>.md`).

Never reach a missing or blocked connector through another service. Say which one and stop that step.

## Rules for every turn

- One ask per turn, through the question tool when present, the recommended option first and marked
  "(polecam)", with "Na później" available. Each question names the step and the proposal on its own.
- At most 5 lines before the ask. Every message ends with "Twój ruch:" and one concrete action.
- Personal data stays in the organisation's systems: a map holds names of team members only when the team
  wants them; never contacts, never beneficiaries, never minors.
- A number without a source gets `[DO WERYFIKACJI]`. Never guess a figure.

## First ask: which picture

"Mapa zależności – jedno pytanie, np. gdzie są wąskie gardła (polecam)" / "Mapa domen – całość na jednej
stronie". Then follow the matching section.

## Dependency map

**One diagram = one question.** Ask which: bottlenecks ("gdzie praca czeka na jedną osobę?"), value flow ("skąd
przychodzą pieniądze i dane, dokąd idą?") or inventory ("co w ogóle mamy?"). Never mix two questions in one
diagram.

**Type entities before drawing.** Each node has exactly one type:

| Type | Example |
|---|---|
| osoba | a team member |
| rola / funkcja | koordynator programu, księgowość |
| program | a programme or activity |
| zasób | the donor database, the website, the knowledge base |
| aktor zewnętrzny | a funder, a partner, an office |
| proces | the monthly report, the grant cycle |

The same thing under two types is a modelling error: stop and ask which it is. Keep a role apart from the
person who fills it; only then does a person with many roles show up.

**Edges are named and directed**, one of five kinds:
- governance: powołuje, nadzoruje, raportuje do;
- ownership: administruje, utrzymuje;
- dependency: zależy od, blokuje;
- flow: finansuje, zasila danymi;
- approval: zatwierdza.

**Three passes**, one ask after each: (1) nodes only, confirm the list; (2) only "blokuje" and "zatwierdza"
edges; (3) the rest, with edges that rest on unwritten knowledge drawn dashed (`-.->`): that is debt.

**Zoom levels:** context (the organisation and outside actors) → inside (roles, programmes, resources) →
component (one process). Start at context; go deeper only on the user's word.

**Smells to name** after the last pass, one line each: a node with many incoming arrows (bottleneck), a node
touching everything, an edge on unwritten knowledge. Each smell gets one proposed next step, not a verdict.

Draw with Mermaid `flowchart TD`. Above about 15 nodes let the engine lay it out (`layout: elk` where
supported); do not place nodes by hand.

## Domain map

One page, no arrows, laid out as a house:

- **dach** – the mission;
- **piętro** – the programmes;
- **silnik** – functions: fundraising, marketing, operations;
- **fundament** – technology, funding, people. (Wider than "fundament" in `program-portfolio`, which means tools
  and the knowledge base only.)

Each domain gets **one health indicator**. Propose candidates, e.g. share of recurring donations; size of the
mailing list; bus factor of the key process; share of revenue from the five largest donors. The value is
entered by the person who holds the data; Claude leaves the field empty with the name of the role that fills it.

## Result

`Baza wiedzy/mapy/<question-or-domains>-<RRRR-MM-DD>.md`: the Mermaid source, the question it answers, the list
of smells or indicators, and the date. Nothing from a map goes anywhere outside the knowledge base.

## Do not

- Draw before the entities are typed.
- Put two questions into one diagram.
- Fill an indicator value yourself.
