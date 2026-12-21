# WatchList for iOS

The official iOS app and the web content it loads. Split out of `anime-list` so that nothing
published for the public GitHub version can reach the app.

- `ios-broadcast/`, `ios-safari-ext/` -- the Swift app, widget, share extension and Safari extension.
- `web/` -- the web app the app's web view loads, served from GitHub Pages at
  https://theteknojunkie456.github.io/watchlist-ios/ . iOS rule: smart links only (official
  per-episode links and the user's own sources). No stream scrapers, no embed players.
- `scripts/` -- `ios-sync.sh` (Xcode project from project.yml), `build-twins.mjs`, `stamp-sw.mjs`.

The public GitHub version lives in `theteknojunkie456/anime-list` and is unrestricted.
Same origin as before (theteknojunkie456.github.io), so the saved list and the cloud workers'
CORS allowlists carry over.

Status: the app still points at the old address. Switching `siteURL` in
`ios-broadcast/ContentView.swift` needs a new app build and is the last step.
