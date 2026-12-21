# Mob Surge: Royal Siege — Phone-Only Android App Package

Everything inside this ZIP is ready to turn **Mob Surge: Royal Siege** into a real installable Android app (`.apk` and Play Store `.aab`) **without a laptop or PC** using GitHub Actions.

## What's Inside
- `www/index.html` — Your complete Glory Edition 3D `(X, Y, Z)` game (all art, audio & sprites embedded).
- `www/manifest.json` & `www/icons/` — Progressive Web App (PWA) support for instant browser installs.
- `android-res/mipmap-*/` & `android-res/values/` — Pre-sized legacy square/round and Android 8+ adaptive 3D launcher icons (`mdpi` through `xxxhdpi`).
- `play-store/icon-512.png` — Exact `512×512` Google Play Store app icon.
- `play-store/feature-graphic-1024x500.png` — Exact `1024×500` Google Play Store banner graphic.
- `play-store/store-listing.txt` — Ready-to-paste title & description copy.
- `privacy-policy.html` — Ready-to-host privacy policy page required by Google Play.
- `package.json` & `capacitor.config.json` — Capacitor Android wrapper configuration.
- `.github/workflows/build-android.yml` — Automated cloud builder that outputs `.apk` & `.aab`.

## How to Build Your APK / AAB From Your Phone (Free)
1. **Create a free GitHub account** on your phone browser (`github.com`) and create a new repository (e.g. `mob-surge-royal-siege`).
2. **Upload all files** from this unzipped folder into your repository (make sure `.github/workflows/build-android.yml` is included).
3. Open the **Actions** tab in your GitHub repository -> select **Build Android APK & AAB** -> tap **Run workflow**.
4. Wait ~3–5 minutes for the green checkmark.
5. Tap the completed run and scroll to **Artifacts** to download:
   - `mob-surge-debug-apk` -> Install directly on your Android phone to test!
   - `mob-surge-release-aab` -> Sign & upload to Google Play Console when ready to publish!

## Publishing Note for Google Play
- Play Console requires a one-time **$25 developer fee**, a **signed release `.aab`** (using your own upload keystore), and a **closed test** phase for new personal accounts before public launch.
- To enable automatic signed Release APK & AAB builds in GitHub Actions, add repository secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD`. Without them, CI builds an installable debug APK and an unsigned AAB.
- To monetize with real ads later, install `@capacitor-community/admob`, add your AdMob App ID in `AndroidManifest.xml`, and replace the preview `btn-rewarded-ad` click handler in `www/index.html`.
- Host `privacy-policy.html` free by enabling **GitHub Pages** on your repository settings.
