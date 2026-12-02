# Sunny Stash

Your sunny money diary: a calendar to track deposits, withdrawals, transfers and notes.
All data stays on your phone (no account, no internet needed).

## Get the app (Android)

1. Open the **Releases** page of this repository.
2. Download **SunnyStash.apk** on your phone and open it.
3. If Android asks, allow installing apps from your browser or Files app.

The APK is rebuilt automatically by GitHub Actions whenever this repository changes.

## What is in here

- `app/src/main/assets/www/index.html` is the whole app (HTML, CSS, JS in one file).
- `app/` is a tiny Android wrapper (a WebView) that shows that file as a real app.
- `.github/workflows/build-apk.yml` builds the APK.
