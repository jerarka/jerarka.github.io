# jerarka.github.io

The organization site for `jerarka`, published by GitHub Pages from `main` at
the repository root.

Two things live here, and neither is a build: a static landing page for a point
shared out of Tu Cromi, and the Android App Links verification file that lets
that page open the app instead of a browser tab.

## Layout

```
.nojekyll                  Empty. Disables Jekyll so `.well-known` is served.
.well-known/
  assetlinks.json          Android App Links verification, one entry per app.
index.html                 Neutral organization page at the domain root.
tucromi/
  p/index.html             Landing page for a shared point.
```

`.nojekyll` is not decoration. Jekyll skips every file and directory whose name
starts with a dot, so without it `/.well-known/assetlinks.json` answers 404 and
Android's verification fails **silently** - the app simply never opens from a
link, with no error anywhere a rider could see.

## URLs

```
https://jerarka.github.io/
https://jerarka.github.io/tucromi/p/?c=<lat>,<lng>&label=<url-encoded name>
https://jerarka.github.io/.well-known/assetlinks.json
```

The trailing slash before `?` is load-bearing: it resolves straight to
`tucromi/p/index.html` with HTTP 200, which is what keeps WhatsApp and Telegram
from rendering a broken preview.

`/p/` is not the same shape as `/tu-cromi-legal/`, and the difference is
deliberate. `tu-cromi-legal` is a *project* site served from its own repository;
`tucromi/p/` is a directory inside this *user* site, which is what leaves the
root free for the organization and for future apps (`/otraapp/`).

## Fingerprints

Android compares against the certificate that **signed the installed build**,
which is not always the one in the upload keystore:

| Fingerprint | What it is | When it matters |
|---|---|---|
| `41:E7:…:BF:DA` | Play App Signing certificate | Any install from Google Play |
| `BE:C1:…:4E:84:73` | Local debug keystore | `flutter run` and debug builds |
| `A0:54:…:38:BD:B3` | Upload / release keystore | Release builds signed locally |

The Play one is the only one most riders will ever exercise, and it is the one
people forget: the upload key is what *you* sign with, but Play re-signs the
bundle, and the device sees Play's certificate. Get it from Play Console ->
App integrity -> App signing -> App signing key certificate.

All three are uppercase hexadecimal separated by colons. Android also accepts
the bare lowercase form, which is what `keytool` and `apksigner` print; the
colon form is kept here because that is the shape the Play Console shows and it
compares by eye.

## The landing page

One self-contained file. No framework, no CDN, no external font, no cookie, no
third-party script - a rider on a slow connection gets the whole thing in the
first round trip.

What it guarantees:

- `c` is parsed and validated before anything is shown. Missing, not numeric,
  or outside `[-90, 90]` / `[-180, 180]` ends in the neutral state and hides
  every action button.
- `label` is rendered with `textContent` only. It is whatever the sender put in
  a URL and it must never become markup.
- The coordinate is displayed and copied as four decimals with a space after
  the comma (`-17.7833, -63.1812`), because that is the exact text
  `coordinateLabel` prints in the app and the exact shape `parseCoordinateInput`
  reads back. The URL carries the same pair without the space.
- `Copiar coordenadas` is always on screen and never behind the custom-scheme
  button: iOS has no handler for `tucromi://`, and in-app webviews block it.
- `Abrir en Tu Cromi` points at `tucromi://point/<lat>,<lng>[?label=…]`, the
  only deep-link transport that needs no verification at all.

### When the app is not installed

A bare custom-scheme link is a trap: the browser finds no handler, leaves the
page on an error, and the coordinate the rider was reading is gone. On Android
the button therefore points at an `intent://` URL instead:

```
intent://point/<lat>,<lng>[?label=…]#Intent;scheme=tucromi;package=com.tucromi.app;S.browser_fallback_url=<encoded Play URL>;end
```

Chrome hands the same URI to the app, and when nothing installed can take it,
loads `S.browser_fallback_url` - the Play listing - instead of an error page.
No detection heuristic is involved, which is the point: a page cannot reliably
ask a browser whether a scheme has a handler, and the visibility tricks people
use answer "no" for a slow app start too.

Two constraints on that fallback, both easy to break and both silent: the value
has to be a percent-encoded http(s) address, and it only fires from a real tap.
A `market://` URL is dropped, and so is one assigned from a timer.

Elsewhere the plain scheme stays. iOS has no handler and no mechanism a page can
use to find out, which is exactly what `Copiar coordenadas` is for.

Open Graph tags are static, so a WhatsApp preview shows the same title for every
shared point. That is a property of the format, not an oversight: the page is
one file, and its bytes cannot depend on the query.

## Adding another application

Append one object to the array in `.well-known/assetlinks.json`:

```json
{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.example.otherapp",
    "sha256_cert_fingerprints": ["AA:BB:…"]
  }
}
```

Do **not** filter paths here. A path prefix belongs in each app's
`AndroidManifest.xml`, where it is also what keeps `/tucromi/` from being
claimed by an app that cannot read it.

## Verifying

```sh
curl -sI https://jerarka.github.io/.well-known/assetlinks.json
# HTTP 200, content-type: application/json, no redirect

curl -sI "https://jerarka.github.io/tucromi/p/?c=-17.7833,-63.1812"
# HTTP 200

adb shell pm get-app-links com.tucromi.app
# jerarka.github.io: verified
```

On Windows, `curl` in PowerShell is an alias for `Invoke-WebRequest` and rejects
`-sI`; use `curl.exe`.

Verification runs when the app is installed. A device that installed the app
before this file was live keeps the failed result cached - uninstall and
reinstall, or force it with `adb shell pm verify-app-links --re-verify com.tucromi.app`.
