# Theme link site

The contents of this folder are published as the GitHub Pages site
`https://sonicblissed.github.io` (repository `SonicBlissed.github.io`). It is
what makes a theme QR code open the app.

- `ne-usapl/theme/index.html` is the page behind every theme link. Phones
  with the app skip it and open the app; everyone else sees the theme, a
  button that opens the app, and the store link.
- `.well-known/assetlinks.json` tells Android the app may open these links.
  It must list the SHA-256 fingerprint of every certificate the app is
  signed with. Both are listed: the Play app signing key, which Play
  installs carry (print it with `dart run play_publisher:signing_cert` in
  `scripts/play_publisher`), and the upload key, which release builds made
  on a PC carry. Without the Play one, links from a Play install open the
  page instead of the app.
- `.well-known/apple-app-site-association` does the same for iOS, by team
  id and bundle id.
- `.nojekyll` keeps GitHub Pages from skipping the `.well-known` folder.

The host and path are also written in `lib/services/theme_link.dart`,
`android/app/src/main/AndroidManifest.xml` and
`ios/Runner/Runner.entitlements`. Change them together.

After changing anything here, copy the folder to the site repository and
push it.
