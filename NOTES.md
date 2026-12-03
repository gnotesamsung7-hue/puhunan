# Puhunan: notes

Passive-income advisor app. You answer the 5 calibration questions (capital, time,
skills and assets, risk and taxes, targets); the app sends them to Claude with the
five-role advisor prompt and shows the full blueprint (ecosystem map, unit economics,
automation stack, risks, 90-day roadmap). Blueprints are saved on the phone.

## Where things are
- The whole app: `app/src/main/assets/index.html`
- Advisor prompt: `const SYSTEM` in index.html
- Models: `const MODELS` in index.html (Sonnet 5.5 default, Opus 5.5 option; key test uses Haiku 5.5)
- Android wrapper: `app/src/main/java/ph/markdave/puhunan/MainActivity.java`
  (WebView + WebViewAssetLoader, bridge: copy, share, keepAwake; back button goes back a screen)
- Build: `.github/workflows/main.yml` (every push to main builds a signed APK and publishes it as the latest release)
- Printable QR card: `qr-card.html` (open in a browser, print on A6)

## Decisions
- Package name: `ph.markdave.puhunan`. Changing it later means uninstalling the old app once (deletes saved plans and the key).
- Version lives in ONE place: `const VERSION = 'x.y.z'` in index.html. Gradle and the workflow read it from there.
  versionCode = major*10000 + minor*100 + patch. Bump it on every change.
- QR link (latest build, never changes):
  https://github.com/gnotesamsung7-hue/puhunan/releases/latest/download/puhunan.apk
- The API key is the user's own Anthropic API key, typed into Settings and kept only in the phone's WebView storage.
  It is never in the repo. allowBackup is off so it is not copied into cloud backups.
- Calls go straight from the phone to api.anthropic.com (header anthropic-dangerous-direct-browser-access), streamed.
- Signing key: GitHub Secrets only (KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_ALIAS). Keep a backup of the .jks and password.

## Status
- v1.0.0: first version. Tested in a desktop headless browser with a fake Claude response.
  Not yet tested: a real phone, a real API call, the APK build itself.
