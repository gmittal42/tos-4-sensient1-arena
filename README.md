# Legal documents — Sensient1 Arena (AI Aletheia project)

Public hosting for the Terms of Service and Privacy Policy of **Sensient1 Arena**, the Discord
application of the AI Aletheia project. These pages exist so the URLs can be pasted into the Discord
Developer Portal.

| Document | Web page (GitHub Pages) | Markdown source |
| --- | --- | --- |
| Terms of Service | `https://gmittal42.github.io/tos-4-sensient1-arena/` | [TERMS.md](./TERMS.md) |
| Privacy Policy | `https://gmittal42.github.io/tos-4-sensient1-arena/privacy.html` | [PRIVACY.md](./PRIVACY.md) |

The HTML pages and the Markdown files carry identical text. The HTML pages are self-contained (no
external CSS, fonts, scripts, or trackers) and render in both light and dark mode.

## Enabling GitHub Pages

1. Push this branch: `git push origin main`
2. On GitHub: **Settings → Pages**
3. **Source:** "Deploy from a branch" — **Branch:** `main`, **Folder:** `/ (root)` — **Save**
4. Wait for the first deploy (about a minute), then confirm both URLs above load.

The repository must be public for Pages to serve without a paid plan.

## Pointing Discord at them

In the [Discord Developer Portal](https://discord.com/developers/applications) → your application →
**General Information**:

- **Terms of Service URL:** `https://gmittal42.github.io/tos-4-sensient1-arena/`
- **Privacy Policy URL:** `https://gmittal42.github.io/tos-4-sensient1-arena/privacy.html`

Save, and Discord will surface these links on the app's authorization screen and profile.

## Updating

Edit the `.html` page **and** its matching `.md` file so the two stay in sync, bump the
"Last updated" date in both, and push. Pages redeploys automatically.

## Notes

- Governing law is set to **California, United States** (Terms §14.2). Change it if you want a
  different jurisdiction.
- The authorization and notice address in both documents is **sensient1.arena@gmail.com**. Under the
  Terms, written consent is only valid coming from that address, so keep it current and monitored.
- The Operator is deliberately unnamed. Terms §15 and Privacy §10 state that the Operator's legal
  identity is disclosed on written request where law requires it — keep that promise, and name an
  entity here if the App is ever offered beyond a private research group.
- These documents were drafted for a private, invitation-only research deployment; they are not legal
  advice. Have a lawyer review them if the App's exposure grows beyond that.
