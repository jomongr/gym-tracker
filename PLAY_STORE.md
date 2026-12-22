# Publishing Gym Tracker on Google Play

Gym Tracker is a PWA. Google Play accepts PWAs packaged as a **Trusted Web Activity (TWA)**, which is a small Android app that opens the website full-screen with no browser bar. Updates you push to GitHub Pages show up in the Play app automatically.

## What you need
- A Google Play developer account: **US$25 one-time** at <https://play.google.com/console/signup>
- About 30 minutes for the setup below
- **12 testers for 14 days.** New personal accounts must run a closed test with at least 12 people who stay opted in for 14 days in a row before the app can go public. Friends, family and gym buddies count.

## Step 1 – Build the Android package (PWABuilder)
1. Open <https://www.pwabuilder.com> and enter `https://jomongr.github.io/gym-tracker/`.
2. Click **Package for stores → Android → Generate package**.
3. Options:
   - Package ID: `io.github.jomongr.gymtracker`
   - App name: `Gym Tracker` · Short name: `Gym Tracker`
   - Signing key: **Create new**
4. Download the zip. It contains `app-release-signed.aab`, `assetlinks.json` and `signing.keystore`, plus a text file with the key passwords.
   > ⚠️ **Back up `signing.keystore` and the passwords.** Without them you can never update the app.

## Step 2 – Prove you own the website (Digital Asset Links)
Android needs `https://jomongr.github.io/.well-known/assetlinks.json`. That's the **root** of your domain, which is your portfolio repo `jomongr/jomongr.github.io`, not this repo.

1. In the `jomongr.github.io` repo, add the file `.well-known/assetlinks.json` with the content PWABuilder gave you.
2. GitHub Pages skips folders that start with a dot when it uses Jekyll. Add this line to `_config.yml` in that repo (create the file if it doesn't exist):
   ```yaml
   include: [".well-known"]
   ```
3. After uploading the app to Play (step 3), open **Play Console → your app → Test and release → App integrity → App signing**. Copy the **SHA-256 certificate fingerprint** of the *App signing key* and add it as a second fingerprint in `assetlinks.json`. Google re-signs your app, so both fingerprints must be listed. If you skip this, the app shows a browser bar at the top.

## Step 3 – Create the app in Play Console
1. **Create app** → name "Gym Tracker", type App, Free.
2. **Store listing:** use the texts below and the images in `/screenshots` (6 phone screenshots, 1082×1922) and `feature-graphic.png` (1024×500).
3. **Privacy policy URL:** `https://jomongr.github.io/gym-tracker/privacy.html`
4. **App content:** content rating questionnaire (fitness, no violence, so it should come out as Everyone/PEGI 3), target audience 13+, no ads.
5. **Data safety:** see the suggested answers below and check them yourself.
6. **Test and release → Closed testing:** create a track, upload `app-release-signed.aab`, and add your testers' Gmail addresses (or a Google Group). Send them the opt-in link.
7. After **14 days with 12+ testers**, click **Apply for production** and answer the questions. Review usually takes a few days.

## Store listing texts

**Short description (max 80 chars)**
> Free gym tracker with animated guides, AI coach, programs and calorie tracking.

**Full description**
> Gym Tracker is a free, ad-free workout app for you and your friends.
>
> 🏋️ **Learn every exercise**: 90+ animated guides for machines, free weights, cables and bodyweight, with setup steps, common mistakes and video links.
> 📅 **Train with a plan**: 5-question plan generator and 12-week programs that raise your weights automatically, with deload weeks.
> ⚡ **Log fast**: last weights pre-filled, one-tap "next set" bar, swipe to complete, rest timer, supersets, voice logging.
> 👥 **Train together**: log workouts for friends, compare progress and leaderboards.
> 🍽 **Food & macros**: calories, protein, carbs, fat and fiber for six meals; barcode and label scan, food photo AI, recipes, water.
> 🤖 **AI coach** (optional, free Gemini key): ask about your training, get meal ideas from a fridge photo, and get a video form check.
> 📈 **Progress**: strength charts, personal records with celebrations, training-year heatmap, body measurements, progress photos, monthly PDF report.
> ❤️ **More**: heart-rate straps, GPS runs, camera rep counter, injury mode, cycle tracking and female-focused plans, pelvic floor trainer, gym auto check-in and sync between phones.
>
> Your data stays on your phone: no account, no ads, no tracking.

**Category:** Health & Fitness · **Tags:** workout, gym, fitness tracker, calorie counter

## Data safety: suggested answers (please review)
- **Data collected by the developer:** none. The app has no backend.
- Some features send data to third parties **only when the user starts them**. Google may still count this as "shared", so the safer choice is to declare:
  - *Photos and videos* → shared with Google (Gemini) for food/form analysis. Optional, user-initiated, not stored by the developer.
  - *Health and fitness info* → shared with Google (Gemini) when using the AI coach. Optional.
  - *Approximate/precise location* → **not** shared (GPS stays on the device).
- Data is encrypted in transit: **Yes** (HTTPS).
- Users can request deletion: **Yes**, via in-app "Delete all data".

## Updating the app later
Push changes to this repo as usual. The Play app loads the live website, so most updates need **no new Play release**. You only need to rebuild in PWABuilder (with the *same* signing key) to change the app name, icon or package settings.
