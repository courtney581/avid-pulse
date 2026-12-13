# avid-pulse

A one-tap pulse check for live workshops. Learners scan a QR code on a slide, tap one emoji, and the result appears live on the slide.

- `index.html` is the voting page, served by GitHub Pages. The link says which check it is: `?c=s1-confidence`, `?c=s1-energy`, `?c=s2-confidence`, `?c=s2-energy` (or `test-…` for rehearsals).
- Votes are stored in a Firebase Realtime Database under `pulse/<date>/<check>/<random id>` as a number from 1 to 5. No names, emails or other personal details are collected.
- `database.rules.json` holds the database's access rules. They allow only a 1 to 5 vote in that shape, and no deletes. Paste them into Firebase console → Realtime Database → Rules if they ever need resetting.
