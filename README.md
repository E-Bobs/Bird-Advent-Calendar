# Bird Advent Calendar

A standalone static family calendar for December 1–24, 2026. Days unlock at midnight in the visitor’s local time. Reveals are saved in that browser.

## Run locally

From the repository root, run:

```sh
python3 -m http.server 3000 --bind 0.0.0.0
```

Open `http://localhost:3000/`. To test another December date, use `http://localhost:3000/?preview=2026-12-24`. The date override works only on loopback hosts and uses separate reveal history.

## Publish

GitHub Pages can serve the repository root from the publishing branch. The site uses relative asset paths, requires no build, and can run under the repository path. Sound recording credits and licenses are listed on the credits page.

## Content review

The four-state occurrence summaries describe possible year-round or seasonal occurrence, including migration and occasional records. They came from the supplied draft and have not been independently verified for every species and state. The Downy Woodpecker and Red Crossbill illustrations were revised using the species descriptions from Rocky Mountain National Park.
