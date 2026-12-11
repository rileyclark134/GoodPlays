# GoodPlays

Find games, save what you want to play and share reviews. Installs to a phone home screen as an app.

## Files
| File | What it does |
|---|---|
| index.html | The app |
| manifest.json | App name, icon and full-screen setting |
| icon-180.png | iPhone home-screen icon |
| icon-192.png, icon-512.png | Android icons |
| sw.js | Lets the app open offline (never caches Supabase data) |
| icon.svg | Source artwork for the icons (optional) |

## Optional: connect Supabase for everyone automatically
Right now each phone enters the Supabase details in Settings. To build them in instead,
open index.html, find these two lines (around line 270) and paste your values between the quotes:

    const SUPABASE_URL = '';
    const SUPABASE_ANON_KEY = '';

Both are in Supabase under Project Settings → API. The anon key is meant to be public;
your database rules decide what visitors can change.

## Put it online with GitHub Pages
1. github.com → **+ → New repository** → name it `goodplays` → **Public** → Create.
2. Click **uploading an existing file**, drag in every file in this folder, **Commit changes**.
3. **Settings → Pages** → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save.
4. Wait 1–2 minutes. Your link: `https://YOUR-USERNAME.github.io/goodplays/`

## Install on a phone
- iPhone (Safari): Share → **Add to Home Screen**
- Android (Chrome): ⋮ → **Install app**, or the Install button in the app's Settings

## Updating later
Upload the changed `index.html`, and change `goodplays-v1` to `goodplays-v2` in `sw.js` and upload that too.
