Money Mantra app package
This folder holds three ways to run the same app (website, billing app, admin practice manager and chat):
Website: upload the contents of `www/` to your hosting.
Installable app (PWA): the same upload, installed from the browser on Android and iPhone.
Android APK and iOS app: a Capacitor wrapper around `www/`. It must be built on your own computer (steps below). It cannot be built inside Claude.
`www/index.html` is the same file as `Money_Mantra_Website.html`, with the app tags added.
1. Website and installable app (quickest)
Upload everything inside `www/` to an HTTPS host (your moneymantra.in hosting, Netlify, GitHub Pages or Firebase Hosting). Keep `index.html`, `manifest.webmanifest`, `sw.js` and `icons/` together.
Android (Chrome): open the site, tap the menu, then "Install app".
iPhone (Safari): open the site, tap Share, then "Add to Home Screen".
When you replace `index.html`, change `VERSION` in `sw.js` (for example to `mm-v2`) so phones fetch the new copy.
2. Cloud setup (needed for chat, plans, admin client list)
Without this, every phone keeps its own data and chat cannot reach the admin.
Go to console.firebase.google.com, create a project, then Build > Realtime Database > Create database.
Copy the database URL, for example `https://money-mantra-default-rtdb.firebaseio.com`.
In `www/index.html` find `const FIREBASE_URL="";` and paste the URL between the quotes.
Important: this app talks to the database without logins, so the database rules must allow public read and write for it to work. That means anyone who knows the URL could read or change data. Do not put anything secret in chat. GST and ITR passwords are never sent to the cloud (they stay encrypted on the admin device). For stronger security, add Firebase Authentication and tighten the rules before many clients use the app.
3. Android APK
Needs: Node.js 18+, Android Studio.
```
npm install
npm run libs           # optional, makes Excel and PDF work offline
npx cap add android
npm run icons          # makes app icons from assets/icon-only.png (optional)
npm run sync
npm run android        # opens Android Studio
```
In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s). The file is in `android/app/build/outputs/apk/debug/`.
For the Play Store, use Build > Generate Signed Bundle / APK and keep your keystore file and password safe. You cannot update the app without them.
4. iPhone / iPad app
Needs: a Mac with Xcode, and an Apple Developer account (paid yearly) for anything beyond testing on your own phone.
```
npm install
npx cap add ios
npm run icons
npm run sync
npm run ios            # opens Xcode
```
In Xcode: choose your Team under Signing & Capabilities, connect your iPhone and press Run. To publish: Product > Archive, then upload to App Store Connect and TestFlight.
After every change to www/
Run `npm run sync` again, then rebuild in Android Studio or Xcode.
Good to know
The Excel and PDF libraries and the web fonts load from the internet. `npm run libs` makes the two libraries local; fonts fall back to the phone's own font when offline.
Downloads inside the app open the phone's share sheet (this uses the Filesystem and Share plugins already listed in `package.json`).
Versions in `package.json` may need updating if Capacitor has released a newer major version.# 0
