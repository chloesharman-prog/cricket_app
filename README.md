# 🏏 The Hundred — Score Game

A real-time cricket score guessing game for 60 people. Guess the winning team's runs, closest without going under wins the pot.

## Deploy in ~10 minutes (free)

### Step 1 — GitHub
1. Go to **github.com** → New repository → name it `cricket-game` → Create
2. Upload all these files (drag the folder in, or use GitHub Desktop)

### Step 2 — Vercel
1. Go to **vercel.com** → Sign up (free) → "Add New Project"
2. Import your `cricket-game` GitHub repo
3. Click **Deploy** (no config needed — it auto-detects Next.js)

### Step 3 — Add the database (Vercel KV)
1. In your Vercel project dashboard → **Storage** tab → **Create Database**
2. Choose **KV (Redis)** → give it any name → Create
3. Click **Connect to Project** → select your `cricket-game` project → Connect
4. That's it — environment variables are added automatically

### Step 4 — Redeploy
1. Back in your project → **Deployments** tab → click the three dots on the latest deploy → **Redeploy**
2. Wait ~1 minute

### Your URLs
- **`your-app.vercel.app`** — submission form (share this in WhatsApp/Teams)
- **`your-app.vercel.app/leaderboard`** — live leaderboard (put this on a screen)
- **`your-app.vercel.app/admin`** — your control panel (keep this one for yourself)

---

## On the day

1. **Before the match:** Share `your-app.vercel.app` in the group chat. People open it, enter their name + company + guess. Each person submits £5 to the pot.

2. **Lock submissions:** Go to `/admin` → click **Lock Submissions** just before the match starts.

3. **During the match:** Use `/admin` to update the score as it changes. The +1 / +2 / +4 / +6 buttons make it quick to update after each ball/over. Everyone watching `/leaderboard` sees it update automatically every 10 seconds.

4. **Watch the carnage:** As the score rises, people's guesses get passed and they drop to the "Busted" section in real time.

5. **End the match:** Click **End Match** when the innings is complete. The winner is the person with the closest guess that the score reached or passed.

---

## Rules summary (for the group chat)
> Guess how many runs the winning team will score. £5 each into the pot. As the score climbs, anyone whose guess gets passed drops out. Last one standing — or whoever's closest when the match ends — wins the lot!
