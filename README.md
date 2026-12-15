# declare-moved

A one-page notice for the old Render address of Declare
(`declare-client.onrender.com`). It explains the move and sends visitors to
https://declare.alphabetgreens.in after a few seconds.

## Render settings (Static Site)
- Build command: none (leave empty)
- Publish directory: `.`
- Redirects/Rewrites: add `/*` → `/index.html` (Rewrite) so every old link,
  not just the home page, shows this notice.
