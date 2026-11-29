# Kids Food Tracker

A simple web app to track what food each kid (Lillian, Nolan, Maybelle) liked at different restaurants.

## How it's built

- `index.html` — the whole app
- Data syncs to a Google Sheet via a Google Apps Script web app (`Code.gs`)
- Planned additions: Google Places autocomplete for restaurants and a "near me" view of logged restaurants
- Hosted on GitHub Pages at `https://danspengeman-creator.github.io/kids_food/`

## Making changes

Edit `index.html` and push to `main` for frontend changes. Changes to data syncing require updating the Apps Script project and then updating the `SCRIPT_URL` constant in `index.html` to match the new deployment.
