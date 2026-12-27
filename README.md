# EU Pay Transparency 2027 — Free Deadline Checker & ≥5% Gender Pay Gap Flag

A free, browser-only mini-tool for Directive (EU) 2023/970 — built for HR, reward and people-analytics leads at EU employers who need a fast first answer on the 2027 pay-gap reporting deadline and the Article 10 joint pay assessment trigger.

**Planned live URL:** https://suapapa79.github.io/EU-Pay-Gap-Check/ — the GitHub repository has not been created yet, so the first push is pending.

- **Tab 1 — Scope & Reporting Deadline Checker:** enter EU/EEA presence and headcount (optional headcount-band override) → headcount tier, reporting obligation, first report deadline (`7 June 2027` for 250+ and 150–249 workers, `7 June 2031` for 100–149, `Not in mandatory cohort` below 100, `Out of scope` with no EU/EEA workers), reporting cadence, next report date, reference year, Art 11 support and the deadline status in days. Blank / `Unknown` / non-numeric input shows **HOLD** — never a silent "not required".
- **Tab 2 — Quick ≥5% Gender Pay Gap Flag Calculator:** enter average annual pay for men and women in one category of workers plus an optional justified difference (%) → raw gap, unexplained gap and the **`≥5% Joint Pay Assessment Triggered`** warning badge (Art 10(1)), with a 5% threshold meter, the formula and the next Art 10 steps.

## Privacy

Everything runs locally in your browser as a single static HTML page. There are no accounts, no cookies, no analytics or trackers, and no network calls — the only thing stored locally is your light/dark preference. The only outbound links are to the EUR-Lex text of Directive (EU) 2023/970 and to the optional paid Excel toolkit and free sample on Gumroad.

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/
```

## Repository layout

```
index.html      the mini-tool (inline CSS + vanilla JS, zero external dependencies)
robots.txt,
sitemap.xml     search-engine discovery files
.nojekyll       serve files as-is on GitHub Pages
```

## Source & disclaimer

Rules and dates follow Directive (EU) 2023/970 — OJ L 132, 17.5.2023, p. 21–44 (CELEX 32023L0970), https://eur-lex.europa.eu/eli/dir/2023/970/oj.

Not legal advice. National transposing laws may differ on thresholds, worker counting, penalties and deadlines — check your Member State's rules and consult qualified counsel before filing. Built with AI assistance (RYUCO).
