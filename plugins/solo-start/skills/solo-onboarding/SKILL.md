---
name: solo-onboarding
description: Onboarding of a solo business with Claude, in Polish - privacy settings, a knowledge base on Google Drive, research about the business, a brand book and a first win. Use when the user types /solo-onboarding or asks for "onboarding firmy", "baza wiedzy", "brand book" or "marka". Not the general Claude onboarding (role, plugin and connector suggestions).
---

# Onboarding

Hides the first setup of a solo business behind one conversation: privacy settings, a Drive folder
the client owns, a short interview that turns into files, and a brand book in three forms. The user runs it alone; when a
consultant assists, only the marked parts differ.

Talk to the user in their language (Polish by default). Every visible text is in that language, question tool labels and options included. Nothing leaves as a message to anyone: drafts only.

## How every turn looks

The user is not technical and must always know what to do next. A first test produced a wall of text with
three asks at once and no clear next move; these rules prevent that.

- **One ask per turn.** Never two questions or a question plus a task in the same message. Ask the next
  thing only after the answer.
- **Short.** At most 5 lines before the ask. No background the user did not ask for; give the reason in one
  clause ("bo wyłączenie działa tylko od tej chwili").
- **Where we are.** Every turn opens with one progress line, as in a real onboarding:
  `Krok 3 z 5 · Poznaję Twoją firmę · ok. 20 min` (bold). The user always sees which step this is and what is left.
  When the interface offers a progress or checklist panel, also put the 5 steps there (in Polish) and mark
  the current one.
- **Propose, don't ask.** Every ask is a proposal built from what you found, with your recommendation, not an
  open question and never "napisz »pomiń«". Use the interface's question tool for every ask, the recommended
  option first and marked "(polecam)", typically: accept / change / "Na później". Without the tool, the same
  as numbered options. A postponed item goes into `ustawienia.md` as open, and the end of the run lists it.
- **Each question stands on its own.** The question tool often covers the text above it, so the question
  itself names the step and the proposal ("Krok 4 · Brand book: przyjmuję Twoją obecną paletę?"), never
  "Pasuje?" alone.
- **Look before asking.** What a connector or the web can answer (an account's data region, the user's
  website, files already on Drive), read first and ask the user only to confirm or correct.
- **End with "Twój ruch:"** followed by exactly one concrete action ("kliknij …, potem napisz »gotowe«"), or
  "wybierz w okienku" when the question tool carries the ask.
- Ask about the business (trade, clients) only in the step that needs it, not ahead of time.

## Rules that hold for every step

- **Data boundary.** Into the knowledge base go: the user's own material, public links, company names of
  prospects. Never: passwords, private e-mails or phone numbers of people, signed contracts, client photos that
  are not public. If the user pastes such data, say so and do not save it.
- **Settings are the user's clicks.** Connectors cannot change account settings (verified 2026-12-11 for the
  HubSpot, Zoho CRM and Pipedrive connectors). Give the path, ask for confirmation, never claim a setting is done.
- **No workarounds.** If a tool or connector is missing or blocked, say which one and stop that step; never
  reach the same goal through another connector or service. Most common cause: the tool is blocked in the
  connector's own settings (Customize → the connector → tool permissions); after changing it the user opens a
  new conversation, because the tool list loads when a conversation starts.
- **Raw is fine.** Screenshots, voice notes, pasted text. Order comes later; do not ask the user to polish.

## Opening turn: the map

Before step 0, one short message with the plan, so the user knows what is coming and can postpone parts:

```
Onboarding ma 5 kroków:
1. Prywatność – wyłączamy trenowanie AI na Twoich danych (ok. 10 min)
2. Folder „Baza wiedzy” na Dysku Google (ok. 5 min)
3. Poznaję Twoją firmę: najpierw sam szukam, potem krótko potwierdzasz (ok. 20 min)
4. Brand book: kolory, fonty, ton (2 wieczory)
5. Pierwsza wygrana: 3 propozycje pomocy, jedną robimy od razu (ok. 30 min)
```

The user sees the steps numbered 1–5 everywhere (map, progress line, progress panel): Step 0 below is "Krok 1".
A first test numbered them 0–4 and showed "Krok 3 z 5" for the fourth step.

Then one single-choice ask: "Wszystkie po kolei (polecam)" / "Wybiorę kroki". Only after "Wybiorę kroki" a
multiple-choice ask with the steps alone; a first test mixed "all" with single steps in one list and it read as
unclear. Dependencies (section numbers of this file): step 3 (brand book) needs step 1 (a place for files) and step 2
(material); step 4 (first win) needs step 2. When a chosen step lacks one, one ask: add the missing step (polecam) / go on with the short version
(five interview questions instead of research; files offered for download and saved once the folder exists). A
postponed step goes into the open list (in `ustawienia.md` once the folder exists) and is offered again at the
end of the run and in the next conversation that starts onboarding. Postponing step 0 is allowed, but say in
one sentence that no client data should go into any tool until it is done.

When a conversation starts onboarding again, read `ustawienia.md` first and offer only the open steps.

## Step 0: privacy before any data

Run it as separate turns; each turn is one message with one ask.

- **Turn 1:** only the Claude setting. Settings → Privacy → turn off "Help improve Claude". "Twój ruch:" click
  it, then write "gotowe". Nothing else in this message: no tool list, no questions about the business.
- **Turn 2:** which connected tools will hold client data. List every connector you can see as options, mail
  and file storage included (they hold client data too), plus "żadne z nich" and "coś innego"; multiple
  choice. Use the interface's question tool when present, numbered options otherwise.
- **Turn 3, one per chosen tool, one setting per turn:** model-training default, then data region, then
  data-processing agreement. Read through the connector what it can show; state the DPA as a fact with its
  link when the vendor includes it in its terms. Give the path if you know it; otherwise say where to look.
  Only settings that govern the data this tool holds; no settings of other products from the same vendor. Training opt-outs usually
  apply only from the moment they are switched, so this happens before the tool's first record.
- After the last tool: record what was checked in `Baza wiedzy/ustawienia.md` (tool, setting, date, confirmed
  by the user) once the folder exists in step 1.

*With a consultant:* they watch the user click; they do not log into the user's accounts.

## Step 1: the folder

Create on the user's Google Drive, through the Drive connector:

```
Baza wiedzy/
  marka/
  oferta/
  umowy-wzory/
  warsztat/        (craft notes; for a photographer: lighting setups)
  ustawienia.md
```

Without a Drive connector, say so once, give every file as a download and list in the run card where each
belongs (`Baza wiedzy/marka/marka.md` and so on), so the user can put them in place.

If the connector cannot create folders, give the user the five names and wait until they confirm. Adjust
`oferta/` and `warsztat/` names to the user's trade; keep `marka/` and `umowy-wzory/`.

No Claude project is needed: Claude cannot create projects, and the Drive connector reads the folder in any
conversation. Whenever brand, offer or tone matters, read `Baza wiedzy/marka/marka.md` (or the raw files in
`marka/` before it exists) through the connector first.

Tool permissions: the first time a connector asks for approval, tell the user in one line to click "Allow always"
when the dialog offers it, so later steps run without clicks; otherwise "Allow once" each time (labels as seen in
the Claude desktop app, 2026-12-11).

## Step 2: getting to know the business

So the user does not have to tell everything from scratch, look first, then confirm.

1. **Consent, one ask:** "Mogę najpierw sam poszukać: Twoja strona i profile w sieci, pliki na Dysku, Twoje
   wysłane maile?" Options: "Tak, wszystko (polecam)" / "Tylko sieć" / "Nie, zapytaj mnie".
2. **Research** within that consent: web search for the user and the business; Drive files; the user's own sent
   mail for how they write and to whom they sell (read only; store conclusions, never other people's data).
3. **Findings as proposals, one per turn**, each with a draft the user only confirms or corrects, e.g.:
   "Znalazłem stronę X i profil Y. Zapisuję do `marka/linki.md`?" [Zapisz (polecam) / Popraw / Na później].
   Interview answers too: propose your reading ("Z tego, co widzę, 3 słowa: konkretnie, spokojnie, rzetelnie
   – pasuje?") instead of asking the open question.
4. Ask openly only what research could not answer.

Save each confirmed item as a file in the right folder (Drive connector), named by topic, not by date. What
the step collects:

**marka/**
- logo files they have (none is fine)
- links: portfolio, Instagram, the gallery that shows their style best
- 10–15 public works that are "most them"
- 3–5 brands or accounts whose look they like, one sentence each on why
- interview (voice or text), saved as `marka/wywiad.md`:
  1. Three words for your work.
  2. Which clients you want to work for, and which not.
  3. How you want to sound in an e-mail to a client: words and tone you would never use.
  4. What makes you different from others in your trade.
  5. Which colours you already feel are "yours", if any.

**oferta/**
- 4–5 client segments to start with, each with the user's works that already fit it
- 3–5 example companies per segment: name and link only
- any prices or packages, even rough
- 2–3 offers from others they like (screenshots)

**umowy-wzory/**
- contract templates without client data

**warsztat/**
- screenshots of techniques they want to repeat, no description needed

Done when `marka/` has the links, at least 10 works and `wywiad.md`. The other folders may stay thin.

## Step 3: brand book (two evenings)

**When a brand already exists** (in memory, on Drive, on the user's website), one ask before evening 1:
"Przyjmuję obecną markę i robię tylko brakujące elementy (polecam)" / "Od nowa" / "Test obok, obecna zostaje bez
zmian".

Principle: a brand book is decisions with roles. Every colour and font knows what it is for; the only hard
decision is the three accent colours. For a visual trade one more rule: **the brand must not compete with the
work** – mostly neutral surfaces, small muted accents, the work carries the colour.

**Evening 1 – the decision.** Working as a brand identity designer, from the files in `Baza wiedzy/marka/` (Drive): ask up to
5 questions the interview did not answer, then propose 3 variants. Each variant: 3 accent colours + background
+ card colour, the role of each, and one sentence on how it works with the user's own work. Show them as a page
with swatches next to the user's works. Then one ask: "Prześpię się z tym (polecam)" / "Wybieram teraz"; a choice made the same evening is allowed.

**Evening 2 – the rest.** For the chosen variant:
- 2 Google Fonts with full Polish characters, available in Canva (headings, body); scale H1/H2/body/caption
- warm neutral scale, 5–6 steps, each with a role
- light and dark theme, text contrast at least 4.5:1 (compute it, do not estimate)
- tone: 5 do/don't rules for e-mails to clients, one example sentence
- logo: if none, the name set in the heading font
- one example card or slide in each theme

Before publishing, check that `Baza wiedzy/` exists on Drive. If step 1 was postponed, one ask first: "Zakładam teraz folder, żeby brand book nie został tylko w tej rozmowie?" [Tak (polecam) / Na później]. Files left only as chat attachments get lost; a first test ended with the PDF and `marka.md` as downloads only.

Publish in three forms:
1. **PDF** (about 7 pages: cover, logo, type, colours, neutrals, themes, example) – to show and send.
2. **`marka/marka.md`** – colours with hex codes and roles, fonts, tone, do/don't rules. This is what Claude
   reads before every offer, e-mail or post; it uses text far better than images in a PDF.
3. **Canva Brand Kit** – colours, fonts, logo. If the Canva connector cannot fill it, give the user the values
   to paste (about 10 minutes).

Then the same colours and fonts on the user's website or gallery, and in the e-mail signature.

## Step 4: first win

From everything found and confirmed, propose 3 concrete ways to help this business, no generalities. Each:
what the user gets, how often, what you need from them. Base each on something specific you found (a
repeated task in their mail, a gap on their website, a segment from `oferta/`). Show them as a short page
(artifact or doc on Drive, `Baza wiedzy/propozycje.md`), then one ask with the question tool: which one now,
your recommendation first.

Do the chosen one now, to the end, as a draft the user approves; nothing is sent or published by you.

## Done when

- `ustawienia.md` lists every tool checked in step 0, confirmed by the user.
- In a new conversation, asked for an offer slide, Claude uses the right colours and
  fonts without being reminded.
- A new Canva design opens with the brand's colours and fonts.

## Do not

- Start with the logo: it follows from colours and type.
- Take more than 3 accents.
- Keep the brand book only as a PDF.
- Save personal data of other people, or anything the user did not hand over.

## After the run

Ask the user for a short run card in `ustawienia.md`: minutes per step, where they got stuck, what they had to
ask someone about. Every question they had to ask someone else is a gap in this skill.

Give the link to the `Baza wiedzy/` folder on Drive with one sentence on what lies where (brand in `marka/`, checked
settings and open items in `ustawienia.md`, lessons in `lekcje.md`). It is the user's own folder: they may read and
correct anything; when a file Claude expects is missing later, Claude offers to recreate it.

Close with two lines the user will need later: "Gdy coś nie działa, napisz »zgłoś problem«." and "Przy
każdej pracy dla firmy będę zapisywać lekcje w `lekcje.md`, żeby nie pytać dwa razy."
