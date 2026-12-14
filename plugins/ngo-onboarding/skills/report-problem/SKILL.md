---
name: report-problem
description: Helps the user when something in Claude does not work (a step fails, a tool is missing or blocked, a skill gives a wrong result) and turns it into a ready e-mail draft to the person who helps them. Use when the user says something does not work or wants to report a problem ("nie działa", "zgłoś problem", "coś się zepsuło", "mam błąd").
---

# Report a problem

Hides the support loop: first try the usual fix with the user, then hand the person who helps them a
description they can act on, without the user having to explain anything technical. The user sends; Claude
never does.

Talk in the user's language. Same turn rules as the other skills of this plugin: one ask per turn, the question tool with options
when present, "Pomiń" always available, every message ends with "Twój ruch:".

## Turn 1: what happened

One ask with options: a step did not work / a tool is missing or blocked / the result is wrong / something
else. If the conversation already shows the problem, propose your reading and ask only to confirm.

## Turn 2: the usual fix

If a tool is missing or blocked: Customize → the connector → tool permissions, set it to allowed, then open a
new conversation (the tool list loads when a conversation starts). Reconnecting the connector does not reset a
blocked tool. Ask "pomogło?" with options yes / no.

Never work around a missing tool through another connector or service.

## Turn 3: the draft

If the fix did not help, write the description:

```
Co chciałam/chciałem zrobić:
Skill / krok:
Narzędzie (konektor):
Dokładny komunikat błędu:
Co już sprawdziliśmy:
Kiedy:
```

No personal data of other people, no passwords, no client content; describe, don't paste.

Recipient: read `Baza wiedzy/ustawienia.md` (in whichever file storage holds it, as the line `Baza wiedzy:`
there says) for "Pomoc: <e-mail>". If it is not there, ask once for the e-mail
of the person who helps the user and save it there.

With a mail connector (e.g. Gmail): create a draft to that address with the subject "Problem z Claude: <one
line>". Without one: show the text ready to copy. "Twój ruch:" open the draft and press Send.
