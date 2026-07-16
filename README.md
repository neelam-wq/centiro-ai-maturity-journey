# Centiro AI Maturity Journey

Interactive single-page site (`index.html`) hosted on GitHub Pages.

- **Live site:** https://neelam-wq.github.io/centiro-ai-maturity-journey/
- **Repository:** https://github.com/neelam-wq/centiro-ai-maturity-journey

## What it is

A self-contained static page. The only external dependency is the
`xlsx.full.min.js` library loaded from cdnjs, used to read spreadsheets
directly in the browser. Spreadsheet files loaded by a visitor are
processed locally in their browser and are never uploaded to or stored
in this repository.

## Editing and publishing

The page is served from `index.html` on the `main` branch (root folder).
GitHub Pages rebuilds automatically within about a minute of each push.

```
git pull            # get the latest first (repo has multiple contributors)
# edit index.html
git add index.html
git commit -m "describe your change"
git push
```

## Notes

- This is a **public** site — anything committed here is visible to
  anyone on the internet.
- Keep credentials, tokens, and connection strings out of the source.
