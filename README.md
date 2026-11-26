# TactiBench (web, cloud sync)

Offline-capable web version of TactiBench. Data is stored on the device and synced to your account through Firebase (project `tactibench`).

## Firebase setup (once)
- Authentication -> Sign-in method: enable **Google** and **Email/Password**.
- Authentication -> Settings -> Authorized domains: add `<username>.github.io`.
- Firestore Database (EU location) with these rules:

```
rules_version = '2';
service cloud.firestore { match /databases/{db}/documents {
  match /users/{uid}/{document=**} { allow read, write: if request.auth != null && request.auth.uid == uid; }
} }
```

## Publish with GitHub Pages
Upload everything in this folder to the repository root (`index.html`, `sw.js`, `manifest.webmanifest`, `icons/`, `README.md`). Settings -> Pages -> Deploy from a branch -> `main` / `(root)`.

## Install on iPhone
Open the address in Safari -> Share -> Add to Home Screen. Then Settings -> Sign in.

## How sync works
- The device copy is always the working copy, so the app works without internet.
- Changes upload a moment after you make them and when you tap Sync now. The app also pulls when it is opened again.
- Active matches and appearance settings stay on the device; teams, players, opponents, matches and stats are synced.
- If the same item is edited on two devices, the device that syncs last wins for that item.
- Sign out removes the data from the device (it stays in the account).

## Updating
Replace the files in the repository. Open the app twice online to pick up the new version.
