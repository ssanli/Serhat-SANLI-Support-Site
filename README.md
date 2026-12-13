# Serhat-SANLI-Support-Site

## Store version file (`/checkversion/games.json`)

Public URL: https://ssanli.github.io/Serhat-SANLI-Support-Site/checkversion/games.json

Apps read this file with HTTP GET at launch. Missing network, timeout, 404, or invalid JSON must be treated as fail-open (no error).

After a new build is **actually live** on Google Play and/or the App Store, update that game’s `android.latest` and/or `ios.latest` in `checkversion/games.json` to the new **buildNumber** (integer, not `1.0.x`). Do not set `latest` to a build that is still in review or only on a local machine. Keep `min` at `1` unless you intentionally force an upgrade. Leave the path `/checkversion/games.json` unchanged.
