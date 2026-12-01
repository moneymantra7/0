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

The website is configured for Firebase project `money-mantra-e4214`. The browser Firebase config is public by design; never add a service-account JSON file, Admin SDK private key, or other server secret to this repository. The admin UI and database rules recognize the verified owner email `konbhai82@gmail.com` (and retain the existing verified phone admin claim).

1. In Firebase Console, open **Authentication > Sign-in method** and enable **Email/Password** for account registration. The legacy Phone provider may remain enabled for existing accounts. Verify the owner email `konbhai82@gmail.com`; the admin dashboard requires a verified owner token.
2. In **Authentication > Settings > Authorized domains**, add the preview host `money-mantra-preview.pages.dev` (and any custom preview domain you use).
3. Keep `moneymantra7.github.io` if that host is still used; add `localhost` only for local testing.
4. In **Realtime Database > Rules**, publish the contents of `database.rules.json`.
5. In **Storage > Rules**, publish the contents of `storage.rules` if Storage is enabled.
6. In **Project settings > Your apps**, confirm the web app matches the configuration in `index.html`.
7. In Google Cloud Console, restrict the browser API key to the required website referrers and Firebase APIs.

### Authentication and data access

- Sign-in and registration use Firebase Email/Password Authentication.
- The admin dashboard is restricted to the verified owner email `konbhai82@gmail.com`; Realtime Database rules also retain the existing verified phone admin claim ending in **8832**.
- Realtime Database requests include the signed-in user's Firebase ID token. The rules deny unauthenticated access and isolate client records, chat, and bills by account.
- New registrations and later sign-ins upsert `/users/{Firebase Auth UID}` with email, name, registration time, status, and last-seen time. The admin Users tab loads this directory and merges known legacy `/clients/{UID}` records on every open.
- The browser cannot enumerate Firebase Authentication accounts or read their disabled/enabled flag. Existing users are added when they next sign in; older synced client records appear as legacy rows. A complete one-time backfill of Auth-only accounts and authoritative status needs a trusted Firebase Admin SDK function or owner-run migration. Legacy records with no creation timestamp show that the date was not recorded.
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

## 5. Razorpay payments (development branch)

A Cloudflare Worker named `money-mantra-payments` and a D1 database named `moneymantra-payments` have been provisioned for server-side payment handling. The website checkout UI supports:
- Professional service payments with an agreed fee and service reference.
- ₹250 monthly and ₹2,500 yearly software subscriptions.
- Server-side Razorpay order creation, signature verification, captured-payment checks, webhook verification, and subscription records.
- Payment history for authenticated software subscribers.

Payment API endpoint: `https://money-mantra-payments.moneymantra.workers.dev`

**Before testing, configure these Worker secrets** in Cloudflare Dashboard > Workers & Pages > `money-mantra-payments` > Settings > Variables and Secrets:
- `RZP_KEY_ID` — Razorpay API Key ID (start with a Test Mode key).
- `RZP_KEY_SECRET` — matching Razorpay API Key Secret.
- `RZP_WEBHOOK_SECRET` — a new webhook secret you choose in Razorpay.
- `FIREBASE_WEB_API_KEY` — the Firebase web API key from the existing `firebaseConfig` in `index.html`.

Do not commit these values to GitHub or paste the Razorpay secret into chat. Add them as encrypted Worker secrets. The website is a static GitHub Pages site, so it has no Node.js backend or local `.env` runtime; the Cloudflare Worker is the backend and its encrypted secrets are the environment variables. The Worker uses native `fetch` and Web Crypto, so no Razorpay SDK dependency is needed. `.gitignore` now excludes local `.env` files. The Firebase API key is already present in the public Firebase web configuration; the Worker uses it to validate Firebase Phone-authenticated ID tokens.

In Razorpay Dashboard (Test Mode), create a webhook pointing to:
`https://money-mantra-payments.moneymantra.workers.dev/webhook`
Subscribe to `payment.captured` (and optionally `order.paid`) and use the same webhook secret as `RZP_WEBHOOK_SECRET`.

After adding secrets, test a service payment and a monthly subscription with Razorpay Test Mode. Confirm the D1 payment record and subscription status before switching to Live Mode. Never test with a real customer card or UPI account until test mode passes.

**Important:** The Worker is deployed with CORS restricted to `https://moneymantra7.github.io`. The Key Secret previously pasted into a chat must be considered compromised: revoke/rotate it in Razorpay and configure the replacement as `RZP_KEY_SECRET` in Cloudflare. Do not reuse the exposed secret. Checkout is not ready to test until all four Worker secrets and the webhook are configured and a complete Test Mode payment succeeds. The live website on `main` has not been changed or deployed.
