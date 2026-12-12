# jable-status

Static emergency channel for Jable's maintenance mode, served by GitHub Pages at
`https://xaavieete7.github.io/jable-status/`. Schema: [SCHEMA.md](SCHEMA.md).

Files: `status.json` (what the app reads), `index.html` (the generator page), `.nojekyll`.

## One-time setup (Xavi)
1. Create the **public** repo `xaavieete7/jable-status` and push these files to `main`.
2. Settings > Pages > Source: "Deploy from a branch", `main`, `/ (root)`.
3. Settings > Branches: protect `main`. Turn on 2FA on the GitHub account.
4. Check with a fresh stamp (the CDN caches 10 minutes unless the query changes): `curl -s "https://xaavieete7.github.io/jable-status/status.json?m=$(date +%s)"` returns the OFF block. (Pages runs on GitHub Actions: if billing is blocked, check that the first publish works.)

## Emergency card (about 1 minute, from the phone)
1. Open `https://xaavieete7.github.io/jable-status/` in the browser. The banner at the top shows what the app sees right now (reads `status.json` with the app's rules, every 30 s while the page is open, or tap **Actualizar**; times in Canary time).
2. Pick TOTAL or SOLO LECTURA, set "Caduca en" (hours; the page works out the UTC time) and, if you know it, "Vuelve en". Tap **Copiar JSON**. TOTAL without "Solo versiones hasta" needs the «Entiendo» box ticked first (it would also block a build in store review).
3. Tap **Abrir GitHub**: it opens the editor of `status.json`. Select all, paste.
4. **Commit changes** > "Commit directly to the main branch". Pages publishes in about 1 minute. The app checks the file at start, when it returns to the foreground (at most once a minute) and every 60 s while a level is on, so apps see it within about 1 minute more.

To end it: pick OFF, copy, paste, commit. If Supabase comes back first, nothing is needed: `until` expires by itself (at most 7 days).

Against a wave of fake sign-ups the app only hides "Crear cuenta"; the real lever is Supabase Auth > Sign In / Providers > turn off "Allow new users to sign up". Turn it back on afterwards.

## Blocks to paste by hand (if the generator is unavailable)
Replace the UTC time (`until` must be in the future and within 7 days).

TOTAL:
```json
{"v":1,"level":"total","until":"2026-12-20T20:00:00Z","eta":null,"platforms":null,"max_version":null}
```
SOLO LECTURA:
```json
{"v":1,"level":"read_only","until":"2026-12-20T20:00:00Z","eta":null,"platforms":null,"max_version":null}
```
OFF:
```json
{"v":1,"level":"off","until":null,"eta":null,"platforms":null,"max_version":null}
```

## If the GitHub account is compromised
Worst case is a block of at most 7 days with the fixed app text. Cut it from the backoffice: Mantenimiento > "Ignorar fichero estático" (`ignore_static`), then recover the account.
