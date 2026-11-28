# أبطال المعرفة — Learning Heroes (V0.2)

Kids' learning game: Arabic letters, English letters, numbers (Arabic + English) and short vowels.
Static PWA: no backend, no ads, works offline after the first visit.

## Publish on GitHub Pages
1. Create a new **public** repo, e.g. `learning-heroes`.
2. Upload all files in this folder to the repo root (Add file → Upload files → Commit).
3. Settings → Pages → Source: **Deploy from a branch** → Branch `main`, folder `/ (root)` → Save.
4. After ~1 minute the game is at `https://<your-username>.github.io/learning-heroes/`

## Install on iPhone
Open the link in **Safari** → Share → **Add to Home Screen** → open it from the new icon.
Play once while online so it saves itself for offline use.

## Updating
Change files, then bump `CACHE` in `sw.js` (e.g. `heroes-v3`) so phones pick up the new version.
