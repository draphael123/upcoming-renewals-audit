# Upcoming Renewals Audit

A small **client-side** web tool to:

- **Upload** your Provider Compliance Dashboard Excel (`.xlsx`)
- **Optionally upload** an export CSV (e.g. Provider RN Renewals from your export block)
- **View** renewals in the next 90 days (from a chosen “from” date)
- **Compare** dashboard vs export and see renewals **missing from the export** (e.g. February renewals that don’t appear in the report)

All processing runs in your browser. **No data is sent to any server.**

## How to use

1. Open `index.html` in a modern browser (or use [GitHub Pages](#github-pages) after deploying).
2. Choose **Dashboard Excel**: the workbook that contains the “ProviderRN Renewals” (or similar) sheet.
3. Optionally choose **Export CSV**: the Provider RN Renewals export (CSV) to compare against.
4. Set **From date** (default: today). The tool shows renewals from that date through the next 90 days.
5. Click **Load & compare**.
6. Review:
   - **Renewals in next 90 days** – full list from the dashboard in range.
   - **Missing from export** – rows that are in the dashboard but not in the CSV (often the ones missing from expiration reports).

## Deploy to GitHub

```bash
cd upcoming-renewals-audit
git init
git add index.html README.md .gitignore
git commit -m "Initial commit: Upcoming Renewals Audit web tool"
git branch -M main
git remote add origin https://github.com/draphael123/upcoming-renewals-audit.git
git push -u origin main
```

## GitHub Pages (optional)

1. In the repo on GitHub: **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Branch: **main**, folder: **/ (root)**.
4. Save. The site will be at `https://draphael123.github.io/upcoming-renewals-audit/`.

## Tech

- Single HTML file with inline CSS/JS.
- [SheetJS (xlsx)](https://sheetjs.com/) (CDN) to read Excel in the browser.
- No build step, no server, no database.

## License

Use and modify as you like.
