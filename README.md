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

Status: the app loads the address above (`siteURL` in `ios-broadcast/ContentView.swift`). Phones
that still run an older build keep loading the old `anime-list` address until they update.

## Building the app

`ios-broadcast/Generated/` (entitlements and Info.plists) is gitignored, so a fresh clone does not
have it. Create it before opening or building the project:

```sh
cd ios-broadcast && xcodegen generate
```

The project file is unchanged by this; it only writes the generated files. Then build the
`WatchListBroadcast` scheme in Xcode.

Bump `CURRENT_PROJECT_VERSION` in `ios-broadcast/project.yml` for every build you install. It is the
build number all three targets share, and it is what tells two installs of the same version apart.
Build 20 was `bff45ea` and `2b7b462`; the next is 21.
