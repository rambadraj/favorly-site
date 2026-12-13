# Favorly website

Public pages for the Favorly app, served by GitHub Pages:

- Home and support: https://rambadraj.github.io/favorly-site/
- Privacy policy: https://rambadraj.github.io/favorly-site/privacy.html
- Delete your account: https://rambadraj.github.io/favorly-site/delete-account.html

The source copy lives in the app repository under `site/`. Edit there and copy here, or ask Claude to sync.

Contact: support.favorly@gmail.com

## app/

The Favorly web app, built from the `favorly` repo for trying it in a phone's browser:
`https://rambadraj.github.io/favorly-site/app/`. To update it, from `favorly/app` run
`flutter build web --release --no-web-resources-cdn --base-href /favorly-site/app/`
and copy `build/web` here as `app/` (leave out `flutter.js.map`).
