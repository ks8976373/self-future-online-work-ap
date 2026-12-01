# Self Future Online Work

## Web/PWA deploy
Upload this folder's contents to the root of the GitHub repository. GitHub Pages: Settings → Pages → Deploy from branch → main / root.

## Firebase requirements
- Enable Authentication → Email/Password.
- Realtime Database deploy the included `database.rules.json` rules.
- To grant admin, set `admins/<your-auth-uid>` to boolean true in RTDB. Do not use your email as UID.
- Add the deployed HTTPS domain to Firebase Authentication authorized domains.

## Android APK
This project includes a GitHub Actions workflow. Upload/push these files to a GitHub repository on branch `main`. Open Actions → Build Android APK → run workflow (or it runs on push). When complete, open the workflow run and download the `Self-Future-Online-Work-APK` artifact. It contains a debug APK for testing and installation. It is not a signed Play Store release.

## Important safety limitations
The app's admin review, earning credit, and withdrawal handling currently use client-side code. Withdrawal "paid" is a manual record only; no mobile banking transfer is sent. Do not use real money balances until server-side trusted functions, audit trails, idempotency, and validation are implemented and security-tested. Firebase rules must be tested in Rules Simulator before launch.
