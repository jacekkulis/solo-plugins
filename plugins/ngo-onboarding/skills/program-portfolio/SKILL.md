---
name: program-portfolio
description: Portfolio of programmes and activities of a small foundation or association as a 2x2 matrix - mission fit against return (mission impact plus money) - with a working decision per quadrant for the board. Use when the team asks for "portfel programów", "macierz", "które programy rozwijać, a które zamknąć", "priorytety działań" or "dryf misji".
---

# Programme portfolio

Hides the sorting of everything the organisation does into four working decisions, so the board discusses
placements with evidence instead of defending favourites. The placement is a working hypothesis to move as data
comes in; the decision belongs to the board.

Talk in the user's language (Polish by default); every visible text, question tool labels included, is in that
language.

## Where things live

The knowledge base is a folder `Baza wiedzy` in whatever file storage the team uses (Google Drive, SharePoint or
OneDrive, Notion, a local folder). Paths in this skill are relative to it; the technology is not fixed.

1. Look for `Baza wiedzy/ustawienia.md` through every connected file-storage connector. A line
   `Baza wiedzy: <where>` there names the place; use that connector.
2. Not found: one ask, "Gdzie zespół trzyma dokumenty?", options = the connected storage connectors plus
   "Nie mamy wspólnego miejsca". Create `Baza wiedzy/` and `ustawienia.md` there with the `Baza wiedzy:` line.
3. No storage at all: give every file as a download and say where it belongs (`Baza wiedzy/strategia/portfel.md`).

Never reach a missing or blocked connector through another service. Say which one and stop that step.

## Rules for every turn

- One ask per turn, through the question tool when present, the recommended option first and marked
  "(polecam)", with "Na później" available. Each question names the step and the proposal on its own.
- At most 5 lines before the ask. Every message ends with "Twój ruch:" and one concrete action.
- Personal data stays in the organisation's systems. Claude works on aggregate numbers.
- A number without a source gets `[DO WERYFIKACJI]`. Never guess a figure.
- Everything that leaves the team is a draft for a person to approve.

## The matrix

- **X axis – mission fit:** how directly the item serves the mission as written in the statute or strategy.
- **Y axis – return:** mission impact plus financial result together.

| | Return high | Return low |
|---|---|---|
| **Fit high** | **Inwestuj** | **Przebuduj albo deleguj** (automation, AI, a partner) |
| **Fit low** | **Kontynuuj ostrożnie**, watch for mission drift | **Zamknij bez sentymentu** |

"Przebuduj" does not mean a weak programme: it means core mission work served inefficiently. The Y axis mixes
the value of a programme with how well it is run today, so never propose closing something only because it is
badly run now; ask first whether running it differently moves it up.

**Fundament** stays outside the matrix: tools, the knowledge base and other things every item stands on are not
portfolio items. (The domain map in `org-map` uses "fundament" more widely: technology, funding, people.)

Markers on items:
- no marker = runs today;
- `[pomysł]` = does not exist yet;
- `[park]` = paused because of an outside barrier (name the barrier).

## Steps

1. **Inventory.** From the knowledge base (strategy, `strategia/swoc.md` if it exists, reports, grant
   applications) list programmes and activities with their marker. One ask: confirm the list / add / remove.
2. **Placement.** Propose a quadrant for each item with one sentence of evidence per axis and its source. No
   source for a number: `[DO WERYFIKACJI]`. Go through the items in groups of up to 5, one ask per group.
3. **Picture.** Draw the matrix as a Mermaid `quadrantChart` (points on 0–1 scales, labels without people's
   names) next to the table.
4. **Questions for the board.** For each item in "Przebuduj albo deleguj" and "Zamknij", one question the board
   has to answer, e.g. "Co musiałoby się zmienić, żeby ten program wrócił do ćwiartki »Inwestuj«?".

## Result

`Baza wiedzy/strategia/portfel.md`:

```
# Portfel programów i działań – <organisation>
Data: <RRRR-MM-DD> · Status: hipoteza robocza | przyjęty przez zarząd

| Pozycja | Znacznik | Dopasowanie do misji | Zwrot | Ćwiartka | Dowód (źródło) |

## Fundament (poza macierzą)
## Pytania do zarządu
```

Status becomes "przyjęty przez zarząd" only when the user says the board accepted it.

## Do not

- Call a "Przebuduj" item weak, or propose closing an item for poor execution alone.
- Put tools or the knowledge base into the matrix.
- Present placements as decisions.
