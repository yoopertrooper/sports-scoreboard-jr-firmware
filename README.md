# sports-scoreboard-jr firmware channel

Public, **binaries only** — the signed over-the-air update channel for the `sports-scoreboard-jr`
gift board. The source stays private. The board downloads `manifest.json` + `firmware-v<N>.bin`
and installs an update **only if its RSA signature verifies** against the public key compiled
into the running firmware, so a public binary here is safe to publish.

- `manifest.json` — `{version, bin, sha256, sig}`, written by the project's `tools/publish.py`.
- `firmware-v<N>.bin` — the signed application image.
- `command.json` — small remote nudges the board polls (`checknow`, `sendlogs`); not signed, it
  can only ask for an already-signed update check or a log push, so it needs no signature.

Nobody but the holder of the Mac-only private key can publish a firmware the board will accept.
