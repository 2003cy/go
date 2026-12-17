# go

Short links served at `https://2003cy.github.io/go/<name>`.

- **Add or change a link:** edit one line in `links.json`, commit, push. Takes effect in about a minute.
- **Counting (optional):** put a GoatCounter site code in `config.js` (`goatcounter: "yangcheng"`). Each visit is recorded under its short name, e.g. `/clear-psu`. Leave it empty to turn counting off.
- **How it works:** GitHub Pages serves `404.html` for any path that does not exist. That page reads `links.json` and redirects. Unknown names go to the homepage.

Current links: `clear` (CLEAR Balmer decrement paper) and `neurips` (NeurIPS 2026 RPS workshop paper).
