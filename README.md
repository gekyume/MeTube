# MeTube

A two-lane YouTube for your iPhone: **Beats** and **Learn**. No YouTube search, no recommendations, no comments, no way out to YouTube.

- `docs/`: the phone app, a static web app you add to your home screen. Videos play in the youtube-nocookie embed with YouTube's controls hidden, and its title, logo, and end-screen links are covered.
- `curator/`: a daily job that fills `docs/videos.json`.
  - **Subscriptions** come from the channels in `curator/config.json`. They're read from YouTube's public RSS feeds, need no key, and skip Shorts.
  - **Discovery** (optional) searches your topics with the YouTube Data API. Claude then picks at most `maxNewPerDay` videos that match your `tasteProfile`. These show up with a **PICK** badge and a one-line reason.
- `.github/workflows/curate.yml`: runs the curator every day at 11:00 UTC and deploys to GitHub Pages.

## Setup (one time, about 10 minutes)

1. **Put it on GitHub.** Create a new repo on github.com (public, so Pages is free), then push this folder to it:
   ```bash
   git remote add origin https://github.com/<you>/metube.git && git push -u origin main
   ```
2. **Turn on Pages.** In the repo, go to Settings → Pages → Source and choose **GitHub Actions**.
3. **Run it once.** Go to Actions → "Curate and deploy" → Run workflow. When it finishes, your app is at `https://<you>.github.io/metube/`.
4. **On your iPhone,** open that URL in Safari, tap Share, then **Add to Home Screen**. From then on, open MeTube from the home screen icon. It runs full screen with no address bar.

### Optional: AI discovery
Add two secrets in Settings → Secrets and variables → Actions:
- `YOUTUBE_API_KEY`: in Google Cloud Console, create a project, enable "YouTube Data API v3", then go to Credentials and create an API key. The free quota is more than enough.
- `ANTHROPIC_API_KEY`: get one from console.anthropic.com. This costs cents per day.

Without these secrets, discovery is skipped and only your channels feed the app.

## Changing what's allowed in
Edit `curator/config.json` on github.com. The site redeploys automatically.
- `channels`: `@handles` or `UC…` channel IDs.
- `playlists`: playlist URLs or IDs. Good for a beat producer's "freestyle" playlist.
- `videos`: individual video URLs to pin.
- `learn.discovery.queries` and `tasteProfile`: what the curator hunts for, written in plain English.
- `maxNewPerRun` and `maxNewPerDay`: the scarcity dials.

The friction is deliberate. Adding a channel takes a laptop-ish edit, not a tap.

## Lockdown (this is what makes it stick)
On the iPhone, go to **Settings → Screen Time → Content & Privacy Restrictions**:
1. **Delete the YouTube app.** Then in App Store, Media, Web & Apps → **Installing Apps**, choose **Don't Allow**. You can flip this back briefly when you need other apps.
2. In App Store, Media, Web & Apps → **Web Content**, choose **Limit Adult Websites**. Under **Never Allow**, add `youtube.com`, `m.youtube.com`, and `youtu.be`.
   - Do **not** block `youtube-nocookie.com`, `googlevideo.com`, or `ytimg.com`. The player and thumbnails need them. The embed loads its code from youtube-nocookie.com and only uses youtube.com for its "watch on YouTube" links, so blocking youtube.com closes those links without breaking playback.
3. Set a **Screen Time passcode you don't know**. Have a friend type it in.

After step 2, open MeTube and play one Beat and one Learn video to confirm everything still works.

## Using it
- **Home:** Beats and Learn tabs. Beats opens on your **Liked** folder; Learn opens on **Browse**, which has shelves for Continue watching, New for you, and each topic (History, Science, Engineering & Tech, Society).
- **Watch page:** tap any video. The back arrow (or swipe back on iPhone, or Esc on a computer) returns you where you were. Tap the channel name for that channel's page, with Play all and Shuffle.
- **Mini player:** leave the watch page and the video keeps playing in a bar at the bottom. Tap it to return; ✕ closes it.
- The first video of a session: tap the video itself to start (iOS rule). After that, the buttons do everything.
- **Auto-next / Loop / Stop at end** is a button on the watch page; each tab remembers its own setting.
- **Share** (watch page, Shorts player, series pages): opens the iPhone share sheet, or copies the link on a computer. The link opens that exact video, Short or series in MeTube. Videos opened through 🔗 share their YouTube link instead.
- **Studio (beats only):** under every beat there's a **Lyrics** pad (autosaves per beat; **Insert time** stamps the beat's current time like `[1:24]`) and a **Record** tab. Tap ● to record yourself while the beat plays (it restarts from 0:00, or tap the toggle to keep going from where it is). Each take can **Play with beat** (the beat jumps back to where the take started and your vocals play on top), play **Vocals only**, or **Save** as an audio file through the share sheet. Each take has a **Sync** control: tap **− Earlier** or **Later +** (20 ms per tap) to line your vocals up with the beat by ear, even while it plays. New takes start from your last setting. **Audio / Video:** Video mode records you with the front camera (tap **Turn on camera** to frame yourself first; the preview is mirrored like a selfie), and video takes play back in that box, synced to the beat. Recording uses music settings (no phone-call noise suppression or auto volume, higher bitrate). If more than one mic is available, a mic picker appears after your first take. AirPods' mic switches iPhone into call-quality audio, so wired headphones or the iPhone mic sound much better. Recordings are your voice only: the browser doesn't let MeTube capture YouTube's audio, so use headphones. Lyrics and takes are stored on this device only. **Notebook** (chip in Beats) lists every beat you've written to or recorded on.
- **New to you (Beats):** every morning the curator searches YouTube for recent Detroit, West Coast and bouncy type beats (2–6 min, no mixes/slowed versions, max 3 per producer per day) that aren't already in your library. They show with a **NEW** badge until you play them. Detroit, West Coast and Bouncy are also mood filters. Change the searches under `beats.discover` in `curator/config.json`.
- **Beat previews and stats:** every beat shows views and likes (refreshed weekly), and **🔥 Popular** sorts beats by views. The ▶ button on a beat plays about 8 seconds from roughly a third of the way in (past the intro) in a small card, without opening the beat. The first preview needs one tap on the little video (iOS rule). YouTube may still show an ad at the start of the preview player. New-to-you beats must have at least `beats.discover.minViews` views (10,000) and come from this year's uploads.
- **Not for me** on the watch page hides a video on this device. **♥** saves a beat to Liked.
- **Open a link (🔗 at the top of Home):** the only way to watch something outside your library, and it's a hassle on purpose. You write why it's essential (20+ characters), type the phrase "this is absolutely essential" (pasting is blocked), and wait out a 15-second countdown. Then you paste a single YouTube video link: typed words, channels, playlists and search pages are refused. It's capped at 3 per day, and every link is logged with its reason. Change the limits in `LINK` in `docs/index.html`.
- **Search** only looks through your MeTube library (titles, channels, topics), never all of YouTube.
- **Shorts tab:** educational Shorts from 38 channels across science, quantum and photonics, chips, health and anatomy, gadgets and making, history, exploration, world issues and uplifting stories (see `shorts.channels` in `curator/config.json`). The feed rotates between channels. Tap one, tap the video once to start, then swipe up and down.
- **Video lengths** show on every thumbnail. Learn has a **Quick (≤10 min)** filter and a Quick watches shelf.
- **Speed** (Learn videos only): 1x to 2x under the player, remembered for next time. On a computer, `>` and `<` step it. Beats always play at 1x.
- **Quiz me** (series pages, once you've finished an episode): opens Claude with the episodes you've finished, so it only asks about those. An episode counts as finished at 90%. The list is kept on this device.
- **Recent** lists what you've watched, newest first. Learn videos resume where you left off.
- **On a computer:** space plays or pauses, ←/→ skip 10s, `n` goes to the next video, `/` jumps to search.
- **Background / screen off (best effort):** iOS normally pauses web video when you leave the app or lock the screen. MeTube immediately asks the player to keep going. If it still pauses, press play on the lock screen or in Control Center's media player.
- **Series:** Learn → Browse has a **Series** row (Crash Course Philosophy, World History 1 & 2, US History, European History, History of Science). Each series page shows every episode in order, with **Continue** from your first unwatched episode. Add a series under `learn.series` in `curator/config.json` with its YouTube playlist ID.
- **Deep dives:** `learn.searches` pulls the most-watched substantial explainers (5–60 min, 200k+ views by default) for niche subjects like data centers, chips, memory, photonics, quantum computing and neuroscience. They're kept permanently under their topic.
- **Back catalogs:** `learn.collections` pulls up to 100 of a channel's past videos (Kurzgesagt is set up this way).
- **Topics:** edit `learn.topics` in `curator/config.json` to add a channel to a shelf, or to add a new shelf.

## Local dev
```bash
npm install && npm run curate && npm run serve
```
Then open http://localhost:8787.
