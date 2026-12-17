# 🎄 When does Christmas start?

A live countdown to Christmas where you are, and around the world.

## Features

- Countdown to midnight on 25 December in your local time
- 12 main areas shown first, with search for other cities, countries and UTC offsets
- Cards turn green as Christmas arrives, and show when that happens in your time
- Falling snow (hidden if you prefer reduced motion)
- Rolls over to next year once Christmas Day has ended everywhere

## Run it

Open `index.html` in a browser. There's nothing to install.

## Put it online with GitHub Pages

1. Upload these files to a public repository.
2. Go to **Settings → Pages**.
3. Choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

Your site will appear at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Add places or change offsets

Edit the script in `index.html`:

- `zones` holds each UTC offset and its card title
- `more` holds extra search names
- `main` sets which offsets show by default

Offsets are fixed to late-December values, including daylight saving. Update them if a country changes its clock rules.

## Licence

MIT. See [LICENSE](LICENSE).
