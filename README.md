# starfleet-computer-updates

Update feed for **Starfleet Computer** (Android, `com.brayden.starfleet`).
The app polls this repo's GitHub Releases **once a minute** with an ETag
conditional request and **no GitHub token in the app**. Unchanged releases
answer `304 Not Modified`, which keeps polling under GitHub's
unauthenticated rate limit (60 requests/hour). Literal every-second polling
is not used: it would be rate-limited within a minute and waste battery.

## Brayden's steps (you sign in yourself — Jarvis never does)

1. Sign in to GitHub yourself and create a **public** repository named
   **`starfleet-computer-updates`**.
   - Public is required: the app has no token, so it can only read public
     releases. Never put keys, passwords, or sealed key files in this repo.
2. Upload the contents of this folder to that repo (README, `.github/`,
   `scripts/`, `latest.json`).
3. In Starfleet on the tablet: **Settings → Device Owner & Updates →
   GitHub repo**, type `YOUR_USERNAME/starfleet-computer-updates`
   (your real GitHub username), tap **Save repo**. Leave
   **Auto-updates** on (polls once a minute) or turn it off and use
   **Check for updates now**.

## Publishing a release (manual APK upload — recommended)

The signing key stays private and is **never** uploaded. Build/sign the
APK locally (Jarvis does this), then:

1. Generate the checksum + manifest:
   ```sh
   scripts/make-release-files.sh STARFLEET-COMPUTER.apk 3.6.0 54
   ```
   This writes `STARFLEET-COMPUTER.apk.sha256` and `latest.json`
   (fill in the release download URL inside `latest.json` — the script
   prints exactly what to check).
2. On GitHub: **Releases → Draft a new release**.
   - Tag: `v3.6.0` (match the app versionName, with a leading `v`)
   - Title: `Starfleet Computer 3.6.0`
   - Attach **all three** files: `STARFLEET-COMPUTER.apk`,
     `STARFLEET-COMPUTER.apk.sha256`, `latest.json`
   - Publish release.
3. Within a minute the tablet sees it (or tap **Check for updates now**).
   The app announces it in the computer voice, shows a banner +
   notification, downloads, and installs only if **all** checks pass:
   SHA-256 matches, package is `com.brayden.starfleet`, signer matches the
   installed Starfleet, versionCode is greater. Silent as device owner;
   otherwise one Android confirm sheet.

## latest.json format

```json
{
  "versionName": "3.6.0",
  "versionCode": 54,
  "apkUrl": "https://github.com/YOUR_USERNAME/starfleet-computer-updates/releases/download/v3.6.0/STARFLEET-COMPUTER.apk",
  "sha256": "<64 hex chars, SHA-256 of the APK>",
  "notes": "What changed in this version."
}
```

`versionCode` must increase every release or the app refuses the update
(no downgrades). The `.sha256` asset is a fallback if `latest.json` is
missing its hash; an update with no valid checksum is always refused.

## Optional: GitHub Actions release workflow

`.github/workflows/release.yml` can build the checksum + `latest.json`
and attach them to a release when you push a `v*` tag **with the signed
APK already committed as a release asset by you**, or — only if you choose
to add them yourself in GitHub **Settings → Secrets and variables →
Actions** — sign in CI using secrets **you** add:

- `STARFLEET_KEYSTORE_BASE64` — base64 of the keystore file
- `STARFLEET_KEYSTORE_PASSWORD` — its password

Jarvis never adds these and they are never in this repo's files. Manual
upload above needs no secrets at all and is the safer default: the key
never leaves the build machine.

## Rollback

The tablet keeps the previous APK before installing an update. If the new
version crashes repeatedly before its first healthy launch, Starfleet
offers rollback (performs it silently as device owner). Manual rollback:
**Settings → Device Owner & Updates → Roll back to previous version**.
Update history is shown in the same Settings section.
