# solo-plugins

Generic Claude plugins for solo business owners. Nothing here is tied to a specific client or organisation.

## Install (claude.ai, no terminal)

Customize → Plugins → Add → Add marketplace → Add from a repository → `<owner>/solo-plugins`, then install
`solo-start`. In a new chat: `/solo-onboarding`.

Install it through Customize → Plugins: that saves it to the account, so Chat, Cowork and Claude Code all see it.
A plugin added inside Claude Code (`/plugin`) stays on that machine and does not appear in Chat.

Without GitHub: build `solo-start.plugin` and use Add → Upload plugin:

```sh
cd plugins/solo-start && zip -qr ../../solo-start.plugin . -x '.*DS_Store'
```

## Plugins

| Plugin | What it does |
|---|---|
| `solo-start` | Privacy settings before any data, a knowledge-base folder on Google Drive, a short interview, and a brand book (PDF, `marka.md`, Canva Brand Kit). Plus `report-problem` (fix first, then an e-mail draft to the person who helps) and `lessons` (`Baza wiedzy/lekcje.md`, read before work, one entry proposed after). |
