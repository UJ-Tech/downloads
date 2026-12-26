# UJ Tech downloads

Static files served at https://downloads.ujjwalit.co.in by Netlify. There is no
build step: whatever is committed on `main` is published within seconds.

## Layout

```
_headers                     # CORS + caching, shared by every app
apps/<slug>/latest.json      # manifest read by the website and the app
apps/<slug>/<slug>-<version>.apk
```

Every product gets one folder under `apps/`. **Never delete an older APK** —
rolling back is a one-line edit to `latest.json` (or `git revert` of the release
commit). `_headers` gives manifests `Access-Control-Allow-Origin: *` and
`Cache-Control: no-store`, and gives APKs the right MIME type and a one-year
cache.

## Publishing

Each product's release workflow commits its own folder here, so apps never
overwrite each other. For a new product, publish with
`scripts/publish-downloads.mjs --slug <product>` from that product's repository.
