# Captain Dreamer

[Portfolio](https://captaindreamerdev.github.io/) · [File Inspector](https://captaindreamerdev.github.io/#tools) · [Side projects](https://captaindreamerdev.github.io/#lab)

A static site for my browser extensions, networking labs and Java projects. Try a subnet calculation, inspect a file list or play Bean Catch with the octopus.

## Run locally

From the repository root, run `python -m http.server 8000` and open [localhost:8000](http://localhost:8000).

The active page lives in `index.html`. It includes the styles, scripts, SVG illustrations and Manrope fonts. The font license is embedded with the font declarations. No build step is required.

## Data and controls

- File Inspector uses file names, types and sizes locally. It exports the visible list as CSV.
- The development log reads public GitHub data and caches recent results. Theme and motion preferences stay in the browser.
- Press Ctrl K or ⌘ K for navigation. Use the arrow keys to move the octopus in Bean Catch and Escape to exit.

The optional repository proxy in `backend/` runs separately from GitHub Pages. Set `apiBase` in `config.json` to its deployed HTTPS origin to enable it. Commit history comes directly from GitHub.
