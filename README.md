# Captain Dreamer — Work & Notes

A personal developer portfolio with responsive layouts, dark/light appearance, accessible motion controls, project notes, a local-only file inspector, and a live public GitHub development journal.

## Features

- Inspect local file names, MIME types and sizes without uploading or reading file contents.
- Search, sort, copy names and copy visible file lists; sample data and reset included.
- Retrieve recent public website commits and other public non-archived repositories; show cached data when the API is unavailable.
- Respect reduced-motion preferences and save theme/motion preferences locally.

## Architecture

The active frontend is self-contained in `index.html` (HTML, CSS, JavaScript), hosted on GitHub Pages. GitHub REST API provides public repository and commit data. `app.js` is retained from an older version and is not loaded by the current page.

The optional Cloudflare Worker in `backend/` provides a read-only public repository endpoint. To use it, deploy with `npx wrangler login` and `npx wrangler deploy` in the backend directory, then set `apiBase` in `config.json` to its HTTPS workers.dev origin. The frontend falls back to GitHub directly. Commit history uses the GitHub API. The Worker is not deployed by GitHub Pages. No database, authentication, visitor tracking or file uploads are configured.

## Preview and testing

Run `python -m http.server 8000` from the repository root and open http://localhost:8000. JavaScript syntax, element references, and simulated DOM tests for search, sorting, file selection, copy, reset, theme switching and public API rendering have passed. Actual browser rendering, live API calls from the published page and Worker deployment still require verification.
