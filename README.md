# go

Short links served at `https://2003cy.github.io/go/<name>`.

- **Add or change a link:** edit one line in `links.json`, commit, push. Takes effect in about a minute.
- **Counting (optional):** put a GoatCounter site code in `config.js` (`goatcounter: "yangcheng"`). Each visit is recorded under its short name, e.g. `/clear-psu`. Leave it empty to turn counting off.
- **How it works:** GitHub Pages serves `404.html` for any path that does not exist. That page reads `links.json` and redirects. Unknown names go to the homepage.

Use one short name per application (e.g. `clear-psu`, `clear-ucl`) to see which program's readers opened the link.
