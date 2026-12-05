# Pantry

A single-file home food catalogue — pantry inventory, shopping list, recipes,
bar and meal planner. Runs as a web app (GitHub Pages) and builds to an
installable Android APK.

Everything lives in `index.html`: no build step, no framework, no bundler.
Open it in a browser and it works.

---

## Repository layout

| Path | What it is |
|---|---|
| `index.html` | The entire app — markup, styles and logic |
| `sw.js` | Service worker (web only; not bundled into the APK) |
| `manifest.json` | PWA manifest |
| `icon-192.png`, `icon-512.png` | App icons |
| `capacitor.config.json` | Android wrapper config |
| `scripts/prepare-www.mjs` | Copies the web app into `www/` for packaging |
| `scripts/android-icons.mjs` | Writes the app icon into Android's launcher slots |
| `.github/workflows/android.yml` | Builds the APK and publishes a Release |
| `.github/workflows/pages.yml` | Deploys the web app to GitHub Pages |

`node_modules/`, `www/`, `android/` and `dist/` are all generated and
git-ignored. Nothing in the repo needs compiling to edit the app.

---

## Getting the APK

Push to `main` and the **Build Android APK** workflow produces one
automatically. Two modes:

- **Push to `main`** → updates the rolling `latest` pre-release.
- **Push a tag** like `v1.2.0` → creates a proper versioned release.

```bash
git tag v1.2.0
git push origin v1.2.0
```

Then open **Releases**, download the `.apk`, and open it on your phone.
Android asks permission to install from this source the first time.

The `versionCode` comes from the workflow run number, so it always increases
and Android never refuses an update as "older".

---

## Signing

Worth doing once. Without a signing key the workflow still builds a **debug**
APK you can install, but its signature is regenerated every run, so Android
treats each build as a different app — you have to uninstall before
reinstalling, which wipes the app's local data.

With a key, builds install straight over the top and your data survives.

**1. Generate a keystore** (keep the file somewhere safe and private):

```bash
keytool -genkeypair -v \
  -keystore pantry-release.keystore \
  -alias pantry \
  -keyalg RSA -keysize 2048 -validity 10000
```

**2. Base64-encode it:**

```bash
base64 -w0 pantry-release.keystore > keystore.b64   # Linux
base64 -i pantry-release.keystore | tr -d '\n' > keystore.b64   # macOS
```

**3. Add four repository secrets** under
*Settings → Secrets and variables → Actions*:

| Secret | Value |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | contents of `keystore.b64` |
| `ANDROID_KEYSTORE_PASSWORD` | the keystore password you chose |
| `ANDROID_KEY_ALIAS` | `pantry` |
| `ANDROID_KEY_PASSWORD` | the key password you chose |

The next build is signed. Each release note states whether it was a signed
build, so you can tell at a glance.

> Never commit the keystore or its passwords. `.gitignore` already blocks
> `*.keystore` and `*.jks`.

---

## Web app

`pages.yml` publishes to `https://<user>.github.io/<repo>/` on every push to
`main`. Enable it once under *Settings → Pages → Source → GitHub Actions*.

The service worker is network-first for HTML and refreshes its cached copy on
every successful load, so a new deploy is picked up rather than being masked
by a stale cache. When a newer build is detected the app offers a **Refresh**
prompt instead of swapping underneath you mid-edit.

Bump `VERSION` at the top of `sw.js` if you ever need to force a clean cache.

---

## What it does

- **Pantry** — grouped by category or location. Tap the stock pill to cycle
  Good → Low → Out. Out items go straight onto the shopping list. Search
  doubles as quick-add ("500g beef mince" + Enter files it under Meat).
- **Shopping list** — type "2 milk" or "eggs x12". Grouped by aisle. Tick
  things off, tap **Done shopping**, and everything ticked goes back into the
  pantry at full stock with its usual quantity. Low-stock and meal-plan
  suggestions appear at the top.
- **Recipes & Bar** — each knows what you have. **Cooked / Made it**
  subtracts what you used with real units (2kg − 320g = 1.68kg) and puts
  anything that runs out on the list. Cooking mode has step timers and keeps
  the screen on.
- **Meal planner** — breakfast/lunch/dinner per day, leftovers, copy last
  week, add what the week needs to the list.
- **Undo** on every change, and the phone's Back button closes sheets.

One matching engine decides whether a pantry item satisfies an ingredient
(synonyms, plurals, "egg" ≠ "eggplant", "rice" ≠ "rice bran oil").

---

## How your data is stored

All data is local to the device. Nothing is uploaded.

- **IndexedDB** is the system of record; **localStorage** is a synchronous
  mirror (plus a `_bak` copy) so the app paints instantly. On boot the newer
  of the two wins. The meal plan is part of the same record.
- Writes are debounced (200 ms) and flushed on `pagehide` /
  `visibilitychange`, because phones kill backgrounded apps without warning.
- Storage keys are unchanged from v1, so existing data loads as-is and is
  validated and repaired on load (bad ids, dangling links, old formats).
- If both stores fail you get a persistent warning rather than silent loss.

## Backup, import & export

Menu → **Backup, import & export**:

- **Download backup** (.json) — everything. Older builds can restore it too.
- **Import** a backup (merge into what you have, or replace everything),
  a spreadsheet (.csv — flexible column names, unknown categories are
  created), or a plain list (.txt). Every import shows a preview and can be
  undone.
- **Export** the pantry as CSV, the shopping list as text, or recipes as text.

Inside the Android APK, files are handed to the system share sheet via the
`@capacitor/filesystem` and `@capacitor/share` plugins (browser downloads
don't work in a WebView), falling back to the clipboard.

---

## Firebase

Recipe/cocktail share links are shortened through a Firebase Realtime
Database (the kamiurl shortener). The SDK is only loaded when you share. The config in `index.html` is a public client
config, which is normal — it is not a secret.

**Your database rules are the only access control.** Since this repo and the
Pages site are public, anyone can read that config, so make sure the rules in
the Firebase console restrict access to the paths this app actually uses
rather than leaving the database world-readable and world-writable.

---

## Local development

Just open `index.html` in a browser. For service-worker testing you need a
real origin:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

To build an APK locally:

```bash
npm install
npm run prepare:www
npx cap add android          # first time only
node scripts/android-icons.mjs
cd android && ./gradlew assembleDebug
# APK lands in android/app/build/outputs/apk/debug/
```

Requires JDK 21 and the Android SDK.
