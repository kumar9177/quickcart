# QuickCart Compare (personal, local-first)

```
quickcart/
├── www/
│   ├── index.html          the whole app
│   ├── manifest.json       makes it installable
│   ├── sw.js               offline cache
│   └── icons/              180, 192, 512, maskable 512
├── .github/workflows/
│   ├── pages.yml           publishes www/ to GitHub Pages
│   └── android.yml         builds an APK (manual run)
├── package.json            Capacitor 9 (APK only)
├── capacitor.config.json
└── .gitignore
```

## Before you switch
If your old app holds data, use its JSON export first. Storage does not move between
a file, a website and an APK. This app may not read the old export format.

## Route A: PWA (Android and iPhone, no tools to install)
1. Create a **public** GitHub repo named `quickcart`.
2. Upload this folder's contents, including the hidden `.github` folder:

       git init -b main
       git add .
       git commit -m "QuickCart"
       git remote add origin https://github.com/YOUR_NAME/quickcart.git
       git push -u origin main

3. Repo Settings > Pages > Source: **GitHub Actions**.
4. Actions tab > Deploy PWA > Run workflow (the first push may fail before step 3).
5. Open https://YOUR_NAME.github.io/quickcart/
   - Android, Chrome: menu > Add to Home screen > Install.
   - iPhone, Safari: Share > Add to Home Screen.

The code is public. Your prices are not: they stay on your phone. Never commit backups.

## Route B: Android APK
1. Make a signing key once, on any computer with a JDK:

       keytool -genkeypair -keystore debug.keystore -storepass android -keypass android \
         -alias androiddebugkey -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug"

2. Turn it into text.
   - Mac/Linux: `base64 < debug.keystore | tr -d '\n'`
   - PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("$PWD\debug.keystore"))`
3. Repo Settings > Secrets and variables > Actions > new secret `DEBUG_KEYSTORE_B64`.
   Keep the keystore file safe; do not commit it.
4. Actions > Build Android APK > Run workflow. Download `quickcart-apk`, unzip.
5. Install: `adb install -r app-debug.apk`, or open the APK on the phone and allow the install.

Local build instead (Node 24+, Android Studio with its JDK 21):

    npm install
    npx cap add android
    npx cap sync android
    npx cap open android     # Build > Build APK(s)

After editing `www/`: `npx cap sync android`, then rebuild.

**Android developer verification:** Google's global rollout starts January 2027 and reaches
all install sources over several months. ADB installs keep working. For tap-to-install,
use a free limited distribution account or Android's "advanced flow".

## iPhone native wrapper (Mac only, usually not worth it)

    npm install @capacitor/ios@9
    npx cap add ios
    npx cap open ios         # Signing: your Personal Team, then Run

A free Apple ID signature expires after 7 days. Use Route A.

## Check after installing
- Tap each app's **Search** link. The URL patterns are unverified and can change;
  fix them under "Fees, coupons and search links".
- Enter your real fees. They start at zero.
- Back up weekly.
