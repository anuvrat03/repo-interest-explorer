# GitHub Repo Explorer & Saver

A single-file, browser-based web utility (`index.html`) for discovering GitHub repositories by topic or keyword, previewing live demos when available, and saving a personal shortlist locally—hosted on GitHub Pages with no backend required.

## Features

- **Interest Presets & Search:** One-tap preset chips (e.g., `exif browser`, `google apps script`, `panchang`, `pharmaceutical formulation`, `web utility`) plus keyword and language filtering (`HTML`, `JavaScript`, `Python`) via the GitHub Search API.
- **Live Demo Preview:** Opens a repository's `homepage` demo URL in a sandboxed `<iframe>` when supported, with direct links to the GitHub repository.
- **Local Shortlist (`localStorage`):** Save and remove repositories directly in your browser without setting up a database or logging in.
- **Markdown Export:** Copies your saved shortlist as a Markdown bullet list (`- [owner/repo](url) (★ count)`) so you can back it up in a `SHORTLIST.md` file inside this repository.

## Project Structure

- `index.html` — Self-contained HTML, CSS, and JavaScript application.
- `README.md` — Project overview, setup, and limitations.
- `SHORTLIST.md` *(optional)* — Durable backup of exported Markdown shortlists.

## Setup (GitHub Pages)

1. Push `index.html` and `README.md` to the `main` branch of your repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
4. Wait 1–2 minutes for deployment, then open:
   `https://<your-username>.github.io/<repo-name>/`

## Usage

1. Tap a preset chip or type keywords into the search bar and select a language if desired.
2. Click **Explore** to fetch matching repositories sorted by stars.
3. Click **Save** on any repository you want to keep in your shortlist.
4. Click **Try Demo** (when available) to preview the repo's homepage, or open the repository link directly in a new tab.
5. Click **Copy Markdown** in the **Saved Shortlist** section to paste a backup into `SHORTLIST.md`.

## Limitations & Notes

- **Static client-side only:** This app cannot install, compile, or execute backend/CLI repositories (e.g., Python, Node, Docker) inside the browser.
- **Iframe blocking:** Some demo sites set `X-Frame-Options` or `CSP frame-ancestors` headers that prevent embedded previews; open those links directly in a new tab if the preview frame stays blank.
- **API rate limits:** Unauthenticated GitHub Search API requests are rate-limited; if a search fails, wait a minute before retrying.
- **Browser storage:** Saved items live in `localStorage` on your current device/browser. Use **Copy Markdown** regularly if you want a permanent copy.
