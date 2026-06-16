# Albert 4.6 — Interactive Mockups

Self-contained HTML prototype of Albert's 4.6 features for Aperio Datawise: the organic "Following" flow, the proactive nudge, the scheduler, the Albert chat (side / floating / full-screen), and the in-panel inbox.

Everything is in a single file (`index.html`) — no build step, no dependencies to install. It loads the Inter font from Google Fonts; with no network it falls back to a system font.

## View locally
Open `index.html` in any browser (double-click it).

## Share via a link

### Option A — Netlify Drop (fastest, no account)
1. Go to https://app.netlify.com/drop
2. Drag `index.html` (or this whole folder) onto the page.
3. Copy the generated URL and send it to the PM.

### Option B — GitHub Pages
1. Create a new repo and push these files:
   ```
   git init
   git add index.html README.md
   git commit -m "Albert 4.6 mockups"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, pick `main` / `/ (root)`, Save.
3. The link appears at the top of the Pages settings after ~1 min: `https://<you>.github.io/<repo>/`

### Option C — Vercel / Cloudflare Pages
Drag-and-drop deploy of this folder on either platform's dashboard; both give a public URL on the free tier.

## How to use the prototype
The light bar at the bottom (clearly not part of the app) switches between screens:
1. **Albert nudge** — Albert notices a repeated question and offers to pin it.
2. **Overview + Following** — the pinned insight band above the treemap.
3. **Configure insight** — cadence, notifications, scope.
4. **Scheduler** — all automations (also reachable under Setup in the nav).
5. **Inbox** — opens in the Albert panel (chat header → inbox icon).

In the Albert panel header, the layout menu switches between **Side**, **Floating**, and **Full screen** (NotebookLM-style) modes.
