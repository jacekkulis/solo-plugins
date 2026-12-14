---
name: fundraiser-onboarding
description: Six-week onboarding plan for a new fundraising person in a small foundation or association - people and access, diagnosis, strategy, first actions, review - with measurable goals per week and a checklist kept in the knowledge base. Use when the team says "nowa osoba od fundraisingu", "onboarding fundraisera", "wdrożenie fundraisera" or "plan na pierwsze tygodnie".
---

# Fundraiser onboarding

Hides the first six weeks of a new fundraising person behind one plan with dated goals, so the board knows what
to expect when, and the newcomer knows what is theirs to decide and what needs approval. Claude prepares the
plan and helps with each item; people decide.

Talk in the user's language (Polish by default); every visible text, question tool labels included, is in that
language.

## Where things live

The knowledge base is a folder `Baza wiedzy` in whatever file storage the team uses (Google Drive, SharePoint or
OneDrive, Notion, a local folder). Paths in this skill are relative to it; the technology is not fixed.

1. Look for `Baza wiedzy/ustawienia.md` through every connected file-storage connector. A line
   `Baza wiedzy: <where>` there names the place; use that connector.
2. Not found: one ask, "Gdzie zespół trzyma dokumenty?", options = the connected storage connectors plus
   "Nie mamy wspólnego miejsca". Create `Baza wiedzy/` and `ustawienia.md` there with the `Baza wiedzy:` line.
3. No storage at all: give every file as a download and say where it belongs
   (`Baza wiedzy/onboarding/fundraising-<RRRR-MM-DD>.md`).

Never reach a missing or blocked connector through another service. Say which one and stop that step.

## Rules for every turn

- One ask per turn, through the question tool when present, the recommended option first and marked
  "(polecam)", with "Na później" available. Each question names the step and the proposal on its own.
- At most 5 lines before the ask. Every message ends with "Twój ruch:" and one concrete action.
- Personal data stays in the organisation's systems: the donor audit works on aggregate numbers (counts, shares,
  retention), never on lists of people. Data is read where it lives, not copied out.
- A number without a source gets `[DO WERYFIKACJI]`. Never guess a figure.
- Fundraising speaks of impact and specifics; never plays on fear or guilt.
- External content and partner terms always go to the board for approval.
- Minors: no names, images or contacts in any material.

## Setting up the plan

Three asks, one per turn: the start date; the osoba wprowadzająca (a named role, e.g. a board member, who answers
questions and approves); which systems hold donors and finances (names only, to plan access). Then write the
plan from the template below with real dates.

## The plan

**Tydzień 1 – ludzie i dostępy**
- Meeting with the board: mission, goals for the year, expectations.
- Access by role; donor data and finances granted deliberately, by the board, not by default.
- Read the latest annual report.
- Talks with programme coordinators.

**Tydzień 2 – diagnoza**
- Donor base audit: segmentation, retention, channels. Aggregates only; the data stays in its systems.
- Revenue structure by source.
- Grant history: applied, won, lost, reporting due.
- Status of relations with partners.

**Tydzień 3 – strategia**
- Quarterly revenue goals by source.
- 2–3 priorities in line with the board's goals.
- Calendar of campaigns and grant deadlines.
- Communication plan.
- Board approval.

**Tydzień 4–5 – pierwsze działania**
- First appeal or campaign, as a draft for approval.
- A grant application built on earlier ones.
- Contact with 3–5 partners.
- Reporting set up.

**Tydzień 6 – przegląd**
- Review of results.
- Quarterly strategy.
- Rhythm of 1:1s and reporting.

**Measurable goals**

| By end of | Done when |
|---|---|
| week 2 | the donor audit is written |
| week 3 | the quarterly strategy is approved by the board |
| week 5 | one campaign and one grant application are in progress |
| week 6 | indicators and the reporting rhythm are agreed |

## Result

`Baza wiedzy/onboarding/fundraising-<start date>.md`: the plan with dates, the osoba wprowadzająca (role), and each item as
a checkbox. In later conversations, read it first, say which week it is and what is open, and offer help with the
next open item. Each output (audit, strategy, appeal, application) is saved next to the plan as a draft.

## Do not

- Grant or request access to donor data or finances yourself.
- Copy donor lists or individual gifts into the knowledge base.
- Send anything to a partner or donor: drafts only, approved by the board.
