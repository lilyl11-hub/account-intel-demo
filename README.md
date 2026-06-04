# Account Intelligence — Static Demo

A single-page **target-account intelligence & outreach** dashboard, published as a static
site on GitHub Pages. It pairs **public company information** about Honeywell International
Inc. (NASDAQ: HON) with **clearly-labeled illustrative** account, contact, persona, and
outreach data.

> **Live site:** https://lilyl11-hub.github.io/account-intel-demo/

This is a demonstration only. "Northwind AI Advisory" and every contact, engagement,
opportunity, and outreach message are **fictional samples**. The site is not affiliated
with, endorsed by, or an official record of Honeywell. Verify all figures against primary
sources before any external use. Not investment advice.

## How it works

Everything is static. The page makes **no live network calls except the Google Fonts CDN** —
all dynamic content is read from committed JSON files using relative paths, so it works both
locally and under the `/account-intel-demo/` GitHub Pages subpath.

| File | What it holds |
|---|---|
| `index.html` | The whole dashboard — layout, styles, and logic. |
| `data/news.json` | The **Recent News** items, plus the `generated` timestamp that drives the "Brief generated" stamp and the "Sources current as of" / "Public data current as of" labels. |
| `data/playbooks.json` | The alternate outreach copy set that the **Regenerate outreach copy** button swaps in. |

There is no build step and no framework.

## Run it locally

Because the page fetches `./data/*.json`, open it through a local web server — **not** by
double-clicking the file (browsers block `fetch` on the `file://` protocol).

```bash
# from the repository root
python3 -m http.server 8000
# then open http://localhost:8000/ in your browser
```

To confirm it is serving:

```bash
curl -I http://localhost:8000/
# expect: HTTP/1.0 200 OK
```

## Update the data

All edits are plain JSON or HTML — commit and push to redeploy (see below).

- **Change the company / financials / leadership / strategy text:** edit the relevant
  `<section>` in `index.html`. These sections are written directly in the HTML.
- **Update the news feed:** edit `data/news.json`.
  - `generated` — ISO 8601 timestamp; shown as the "Brief generated" stamp.
  - `asOf` — the "Sources current as of" label in the Recent News section.
  - `publicDataAsOf` — the "Public data current as of" label in the header.
  - `items[]` — each item has `date`, `title`, `url` (optional), `desc`, and `source`.
    Items render in the order listed (newest first by convention).
- **Update the regenerated outreach copy:** edit `data/playbooks.json`.
  - `copy` — a map of element IDs to replacement text. The IDs match the persona copy
    blocks in `index.html` (`op-email1`, `op-li`, `fin-email1`, `fin-li`, `it-email1`,
    `it-li`). Add or remove keys to control which blocks change.
  - `label` — a short name shown in the status line after regenerating.
  - `news[]` — optional rows prepended to Recent News (and removed on revert).

## Redeploy

GitHub Pages serves the `main` branch, root folder. To publish a change:

```bash
git add -A
git commit -m "Update content"
git push origin main
```

Pages rebuilds automatically; the live site refreshes within a minute or two.

### Pages setup (one-time, already done)

Repo **Settings → Pages → Source: Deploy from a branch → Branch: `main` → Folder: `/ (root)` → Save.**

## Constraints

- Only public company information is used; all engagement, opportunity, and contact data is
  clearly labeled as illustrative.
- No real product or vendor names beyond the generic AI-transformation framing.
- No secrets or API keys are committed; the site calls no private endpoints.
