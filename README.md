# Money Mantra app package

This folder holds three ways to run the same app (website, billing app, admin practice manager and chat):

1. **Website**: upload the contents of `www/` to your hosting.
2. **Installable app (PWA)**: the same upload, installed from the browser on Android and iPhone.
3. **Android APK and iOS app**: a Capacitor wrapper around `www/`. It must be built on your own computer (steps below). It cannot be built inside Claude.

`www/index.html` is the same file as `Money_Mantra_Website.html`, with the app tags added.

## 1. Website and installable app (quickest)

1. Upload everything inside `www/` to an HTTPS host (your moneymantra.in hosting, Netlify, GitHub Pages or Firebase Hosting). Keep `index.html`, `manifest.webmanifest`, `sw.js` and `icons/` together.
2. Android (Chrome): open the site, tap the menu, then "Install app".
3. iPhone (Safari): open the site, tap Share, then "Add to Home Screen".
4. When you replace `index.html`, change `VERSION` in `sw.js` (for example to `mm-v2`) so phones fetch the new copy.

## 2. Firebase setup (required for accounts and cloud features)

The website is configured for Firebase project `money-mantra-e4214`. The browser Firebase config is public by design; never add a service-account JSON file, Admin SDK private key, or other server secret to this repository.

1. In Firebase Console, open **Authentication > Sign-in method** and enable **Phone**.
2. In **Authentication > Settings > Authorized domains**, add `moneymantra7.github.io`. Add `localhost` only for local testing.
3. In **Realtime Database > Rules**, publish the contents of `database.rules.json`.
4. In **Storage > Rules**, publish the contents of `storage.rules` if Storage is enabled.
5. In **Project settings > Your apps**, confirm the web app matches the configuration in `index.html`.
6. In Google Cloud Console, restrict the browser API key to the required website referrers and Firebase APIs.

### Authentication and data access

- Sign-in uses Firebase Phone Authentication with SMS OTP; the old four-digit PIN login is removed.
- The administrator account is the verified phone number ending in **8832**. Admin access is granted by the database rules only after Firebase Phone Authentication verifies that number.
- Realtime Database requests include the signed-in user's Firebase ID token. The rules deny unauthenticated access and isolate client records, chat, and bills by account.
- Existing local invoices remain in the browser on the device where they were created. Old PIN records and legacy plan records are not automatically migrated to Firebase Authentication UIDs.
- Saved calculator results are still stored locally in this release. Firebase Storage rules are prepared for per-user files, but document upload/download UI is a separate implementation step.
- Do not switch the database to public read/write rules. Never store GST/ITR portal passwords or other credentials in Realtime Database.

## 3. Android APK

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

## 4. iPhone / iPad app

Needs: a Mac with Xcode, and an Apple Developer account (paid yearly) for anything beyond testing on your own phone.

```
npm install
npx cap add ios
npm run icons
npm run sync
npm run ios            # opens Xcode
```

In Xcode: choose your Team under Signing & Capabilities, connect your iPhone and press Run. To publish: Product > Archive, then upload to App Store Connect and TestFlight.

## After every change to www/

Run `npm run sync` again, then rebuild in Android Studio or Xcode.

## Good to know

- The Excel and PDF libraries and the web fonts load from the internet. `npm run libs` makes the two libraries local; fonts fall back to the phone's own font when offline.
- Downloads inside the app open the phone's share sheet (this uses the Filesystem and Share plugins already listed in `package.json`).
- Versions in `package.json` may need updating if Capacitor has released a newer major version.
