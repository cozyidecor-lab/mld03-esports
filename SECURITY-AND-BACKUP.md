# MLD 03 — keeping the site safe & backed up

Simple, non-technical checklist. Do the ⭐ items first — they matter most.

## 1. ⭐ Turn on 2-Factor Authentication (2FA) — most important
2FA means even if someone steals your password, they still can't log in without your phone.
Turn it on for the 2–3 accounts that control everything:
- **GitHub** (the `cozyidecor-lab` account — it controls the whole website): github.com → Settings → Password and authentication → enable 2FA.
- **The Google account that owns Firebase** (your brother's): myaccount.google.com → Security → 2-Step Verification.
- **Wherever the domain `mld03-esports.store` was bought** (the registrar account): turn on 2FA there too.

Use a strong, unique password on each (not reused anywhere else).

## 2. The website code is ALREADY backed up
Every version of the site lives in GitHub with full history. If anything is ever broken or deleted,
it can be rolled back to any earlier version in minutes. Nothing extra to do here.

## 3. Back up the live game data (Firebase) now and then
The Flick game scores, likes, birthdays etc. live in Firebase (not in the code), so they need their own backup.
Easiest way (your brother, ~1 minute, do it every week or two):
1. Open the Firebase console → your project → **Realtime Database**.
2. Click the **⋮ (three dots)** menu at the top-right of the data view → **Export JSON**.
3. Save that file somewhere safe (Google Drive / your phone). That's a full backup.

If anything ever gets messed up, send me that file and I can restore it.

## 4. ⭐ Firebase: paste the hardened security rules
I tightened the database rules (`firebase-rules.json`) so people can't create fake inflated
leaderboard players or dump junk into the game data. **These only take effect once pasted in:**
1. Firebase console → **Realtime Database** → **Rules** tab.
2. Open `firebase-rules.json` from the project, copy ALL of it, paste over what's there.
3. Click **Publish**.
Nothing on the live site changes for members — it just locks the back door tighter.

## 5. Firebase budget alert (stops surprise bills if someone floods it)
Firebase console → **Usage and billing** → set a **budget/spending alert** so you get an email
if usage spikes. (On the free Spark plan it simply stops instead of charging — even safer.)

## Honest note on limits
This is a public, static community site, so its database address is visible in the code (normal and
unavoidable). The rules limit and slow down tampering but can't make it 100% impossible for a
determined person — the real safety net is that **everything is recoverable from backups**, and your
**accounts are protected by 2FA**. Do items 1 and 4 and you're in very good shape.
