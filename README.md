# Ada — Static Demo (single-file)

This folder is a **deploy-ready static site**. The entire app is `index.html`
(a copy of `Ada App.html`) — markup, the "Soft Garden" design system, and all
JavaScript in one file. No build step, no server.

Each visitor supplies their **own** Google Gemini API key in *Settings* (stored
only in their browser). Without a key, Ada falls back to a built-in keyword
companion, so it always works.

## Deploy options (pick one)

### A. Netlify Drop — fastest (~30 seconds, no account required to try)
1. Go to <https://app.netlify.com/drop>.
2. Drag **this whole `ada-static-site` folder** onto the page.
3. Netlify gives you a live URL instantly (e.g. `https://ada-demo.netlify.app`).
   Sign in to keep it permanently and rename the subdomain.

`netlify.toml` here tells Netlify there is no build and to publish the folder as-is.

### B. GitHub Pages
1. Create a new GitHub repo and push the contents of this folder to it.
2. Repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `root`.
3. Your site goes live at `https://<user>.github.io/<repo>/`.

### C. Vercel / Cloudflare Pages
Both auto-detect a static site. Set the **output/publish directory** to this
folder and leave the build command empty.

## Notes
- Voice (speech-to-text / text-to-speech) needs a Chromium browser (Chrome/Edge)
  and works best over **HTTPS** — all hosts above serve HTTPS automatically.
- Data (accounts, profiles, chat, the Gemini key) is stored **per browser** in
  `localStorage`. This is a demo-grade, device-local store — see the project
  documentation's Security section. For real multi-user data, use the Flask
  backend version instead.
- Caregiver alerts POST to a webhook URL the user sets in *Settings* (browsers
  can't send SMS/email directly).
