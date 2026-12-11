# solo-plugins

Generic Claude plugins for solo business owners. Nothing here is tied to a specific client or organisation.

## Install (claude.ai, no terminal)

In the Claude desktop app: **Plugins** in the left sidebar → Add → Add marketplace → paste
`https://github.com/<owner>/solo-plugins` into URL, keep "Sync automatically" on → Add. Then under "From your
marketplaces" click **+** next to `solo-start`. In a new chat: `/solo-onboarding`.

Install it through Plugins (not inside Claude Code): that saves it to the account, so Chat, Cowork and Claude Code all see it.
A plugin added inside Claude Code (`/plugin`) stays on that machine and does not appear in Chat.

Without GitHub: build `solo-start.plugin` and use Add → Upload plugin:

```sh
cd plugins/solo-start && zip -qr ../../solo-start.plugin . -x '.*DS_Store'
```

## Plugins

| Plugin | What it does |
|---|---|
| `solo-start` | Privacy settings before any data, a knowledge-base folder on Google Drive, a short interview, and a brand book (PDF, `marka.md`, Canva Brand Kit). Plus `report-problem` (fix first, then an e-mail draft to the person who helps) and `lessons` (`Baza wiedzy/lekcje.md`, read before work, one entry proposed after). |
