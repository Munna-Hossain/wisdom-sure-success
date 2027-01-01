# SSC Timer — Android APK

Minimal native WebView shell for the SSC Timer web app:
https://munna-hossain.github.io/wisdom-sure-success/ssc-timer/

- Package: `com.wisdomsuresuccess.ssctimer`, minSdk 24 (Android 7+), targetSdk 35
- JavaScript + DOM storage on — শেষ/রিভিশন ticks save inside the app
- `setMediaPlaybackRequiresUserGesture(false)` — minister dialogue plays on entry
- Exam date fixed in the web app (14 Mar 2027); change it in code, not in the app

## Direct install

Download **SSC-Timer.apk** from the GitHub Release `ssc-timer-v1` and install.
Allow "install unknown apps" for your browser/file manager when Android asks.

## Build

GitHub Actions workflow `.github/workflows/ssc-timer-apk.yml` builds
`assembleDebug` and publishes the APK to the `ssc-timer-v1` release.
