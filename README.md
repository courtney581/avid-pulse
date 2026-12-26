# avid-pulse

A one-tap pulse check for live workshops. Learners scan a QR code on a slide, tap one emoji, and the result appears live on the slide.

- `index.html` is the voting page, served by GitHub Pages. The link says which check it is: `?c=<session>-<kind>`, e.g. `?c=s1-confidence`. Sessions are `s1`, `a1`, `b1` and so on (or `test` for rehearsals). Kinds are `confidence`, `energy`, `why`, `pick` (a generic A/B/C/D answer to a question shown on the slide; the page holds letters only, never the question) and `setup` (three options). A check can add a suffix to run the same kind twice in a session, e.g. `?c=s1-confidence-agg`.
- Each kind's question and options are in `KINDS` in index.html. `QUESTIONS` gives a single check its own wording, and `OPTIONS` gives it its own answers.
- Votes are stored in a Firebase Realtime Database under `pulse/<date>/<check>/<random id>` as a number, from the number of options (first answer) down to 1 (last answer). No names, emails or other personal details are collected.
- `database.rules.json` holds the database's access rules. They allow only a 1 to 5 vote in that shape, and no deletes. Paste them into Firebase console → Realtime Database → Rules if they ever need resetting.
