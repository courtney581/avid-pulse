# avid-pulse

A one-tap pulse check for live workshops. Learners scan a QR code on a slide, tap one emoji, and the result appears live on the slide.

- `index.html` is the voting page, served by GitHub Pages. The link says which check it is: `?c=s1-confidence`, `?c=s1-energy`, `?c=s2-confidence`, `?c=s2-energy`, plus `?c=s1-why` ("What brought you here today?", four options) and `?c=s2-pick-…` (a generic A/B/C/D answer to a question shown on the slide; the page holds letters only, never the question) (or `test-…` for rehearsals). A check can add a suffix to run the same kind twice in a session, e.g. `?c=s1-confidence-agg`. Each kind's question and options are in `KINDS` in index.html; `QUESTIONS` gives a single check its own wording.
- Votes are stored in a Firebase Realtime Database under `pulse/<date>/<check>/<random id>` as a number from 1 to 5 (1 to 4 for `why` and `pick`, where A = 4 and D = 1). No names, emails or other personal details are collected.
- `database.rules.json` holds the database's access rules. They allow only a 1 to 5 vote in that shape, and no deletes. Paste them into Firebase console → Realtime Database → Rules if they ever need resetting.
