# Captain Dreamer — Mission Control V05

Responsive portfolio with a celestial navigation identity, motion controls, live public GitHub repository data, repository search/filter/sort, a read-only developer console, and public activity.

## Architecture

- GitHub Pages: HTML, CSS and JavaScript frontend.
- GitHub REST API: live public repository data, no credentials in the browser.
- Optional Cloudflare Worker: fixed read-only API route, filtered public data, two-minute edge caching, origin-specific CORS and upstream error handling.
- Local storage: recent public-data cache and motion preference. No server database, login, visitor tracking or contact collection.

## Deployment

GitHub Pages serves the root of main. The website works with GitHub's public API without additional setup. Archived projects, forks and profile/portfolio infrastructure are excluded from the project list. An empty project list is a valid result.

To deploy the optional backend:
1. Install Node.js and open a terminal in the backend directory of a local clone.
2. Run `npx wrangler login` and authorize your Cloudflare account.
3. Run `npx wrangler deploy`. This creates a Worker on your account.
4. Copy its HTTPS workers.dev origin into the root config.json apiBase field (without path).
5. Commit that change and test the site. The frontend falls back to the public GitHub API if the Worker is unavailable.

The Worker is not deployed automatically by GitHub Pages. Public GitHub API requests are rate-limited; the dashboard handles failures and labels cached data. No secrets should be committed.

## Local preview

Run `python -m http.server 8000` from the repository root, then visit http://localhost:8000. The optional Worker is configured for the published site origin; local preview can use the direct GitHub API.

## Status

Frontend source published; Worker source prepared for separate deployment. Browser and cloud runtime testing are still required.
