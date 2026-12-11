# Egg Ledger
by Muhammad Mudassar

- `index.html` / `Egg_Ledger.html` : the app (same file)
- `resources/` : icon.png (1024, dark blue + white egg), icon-foreground.png + icon-background.png (adaptive icon)
- `android-res/` : ready mipmap icons, copy into `android/app/src/main/res/`

Capacitor: put index.html in `www/`, then run `npx @capacitor/assets generate --android` (reads `resources/`).

## APK from GitHub
Upload everything to a GitHub repo (branch main). Go to Actions > "Build Egg Ledger APK" > Run workflow.
When it finishes, download `Egg-Ledger-APK` from Artifacts and install app-debug.apk.
