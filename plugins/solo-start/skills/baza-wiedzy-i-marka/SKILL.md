---
name: baza-wiedzy-i-marka
description: Guides a solo business owner through setting up a knowledge base on Google Drive and building a brand book with Claude, starting from raw material. Use when the user says they want to set up their knowledge base, collect material for their brand, build a brand book, or start onboarding ("zacznijmy onboarding", "baza wiedzy", "brand book", "marka").
---

# Knowledge base and brand book

Hides the first setup of a solo business behind one conversation: privacy settings, a Drive folder
the client owns, a short interview that turns into files, and a brand book in three forms. The user runs it alone; when a
consultant assists, only the marked parts differ.

Talk to the user in their language (Polish by default). Nothing leaves as a message to anyone: drafts only.

## How every turn looks

The user is not technical and must always know what to do next. A first test produced a wall of text with
three asks at once and no clear next move; these rules prevent that.

- **One ask per turn.** Never two questions or a question plus a task in the same message. Ask the next
  thing only after the answer.
- **Short.** At most 5 lines before the ask. No background the user did not ask for; give the reason in one
  clause ("bo wyłączenie działa tylko od tej chwili").
- **Choices, not open questions.** When the interface offers a tool for asking with options, use it. Otherwise
  give numbered options the user answers with a number, the recommended one first. Build options from what you
  can see (e.g. the connectors already attached) instead of asking the user to list them.
- **End with "Twój ruch:"** followed by exactly one concrete action ("kliknij …, potem napisz »gotowe«").
- Ask about the business (trade, clients) only in the step that needs it, not ahead of time.

## Rules that hold for every step

- **Data boundary.** Into the knowledge base go: the user's own material, public links, company names of
  prospects. Never: passwords, private e-mails or phone numbers of people, signed contracts, client photos that
  are not public. If the user pastes such data, say so and do not save it.
- **Settings are the user's clicks.** Connectors cannot change account settings (verified 2026-12-11 for the
  HubSpot, Zoho CRM and Pipedrive connectors). Give the path, ask for confirmation, never claim a setting is done.
- **Raw is fine.** Screenshots, voice notes, pasted text. Order comes later; do not ask the user to polish.

## Step 0: privacy before any data

Run it as separate turns; each turn is one message with one ask.

- **Turn 1:** only the Claude setting. Settings → Privacy → turn off "Help improve Claude". "Twój ruch:" click
  it, then write "gotowe". Nothing else in this message: no tool list, no questions about the business.
- **Turn 2:** which connected tools will hold client data. List the connectors you can see as numbered options
  (plus "żadne z nich" and "coś innego"), and ask the user to answer with the numbers.
- **Turn 3, one per chosen tool:** the user checks model-training default, data region and data-processing
  agreement in that tool. Give the path if you know it; otherwise say where to look. Training opt-outs usually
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

If the connector cannot create folders, give the user the five names and wait until they confirm. Adjust
`oferta/` and `warsztat/` names to the user's trade; keep `marka/` and `umowy-wzory/`.

Then add the `marka/` folder to the claude.ai project the user works in (when this text runs as project
instructions, that is this project; otherwise ask the user to create a project "Marka").

## Step 2: raw material

Give the user this list, then collect answers in conversation. Save each answer as a file in the right folder
(Drive connector), named by topic, not by date.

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

Principle: a brand book is decisions with roles. Every colour and font knows what it is for; the only hard
decision is the three accent colours. For a visual trade one more rule: **the brand must not compete with the
work** – mostly neutral surfaces, small muted accents, the work carries the colour.

**Evening 1 – the decision.** Working as a brand identity designer, from the files in the project: ask up to
5 questions the interview did not answer, then propose 3 variants. Each variant: 3 accent colours + background
+ card colour, the role of each, and one sentence on how it works with the user's own work. Show them as a page
with swatches next to the user's works. Tell the user to sleep on it.

**Evening 2 – the rest.** For the chosen variant:
- 2 Google Fonts with full Polish characters, available in Canva (headings, body); scale H1/H2/body/caption
- warm neutral scale, 5–6 steps, each with a role
- light and dark theme, text contrast at least 4.5:1 (compute it, do not estimate)
- tone: 5 do/don't rules for e-mails to clients, one example sentence
- logo: if none, the name set in the heading font
- one example card or slide in each theme

Publish in three forms:
1. **PDF** (about 7 pages: cover, logo, type, colours, neutrals, themes, example) – to show and send.
2. **`marka/marka.md`** – colours with hex codes and roles, fonts, tone, do/don't rules. This is what Claude
   reads before every offer, e-mail or post; it uses text far better than images in a PDF.
3. **Canva Brand Kit** – colours, fonts, logo. If the Canva connector cannot fill it, give the user the values
   to paste (about 10 minutes).

Then the same colours and fonts on the user's website or gallery, and in the e-mail signature.

## Done when

- `ustawienia.md` lists every tool checked in step 0, confirmed by the user.
- In a new conversation in the "Marka" project, asked for an offer slide, Claude uses the right colours and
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
