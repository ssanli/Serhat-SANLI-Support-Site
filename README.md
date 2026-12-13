# Serhat-SANLI-Support-Site

## Store version file (`/version/games.json`)

Public URL: https://ssanli.github.io/Serhat-SANLI-Support-Site/version/games.json

Apps read this file with HTTP GET at launch. Missing network, timeout, 404, or invalid JSON must be treated as fail-open (no error).

After a new build is **actually live** on Google Play and/or the App Store, update that game’s `android.latest` and/or `ios.latest` in `version/games.json` to the new **buildNumber** (integer, not `1.0.x`). Do not set `latest` to a build that is still in review or only on a local machine. Keep `min` at `1` unless you intentionally force an upgrade. Leave the path `/version/games.json` unchanged.
