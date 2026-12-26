# Armory.Reel

The movie weapons database: weapons, the films they're in and the characters who carry them.
Live at https://captbosh-glitch.github.io/armoryreel/ (noindexed for now).

## How it's built

- `data/*.json` holds the content: `weapons`, `films`, `characters`, `categories`, and `site`
  (the home page's hero weapon, featured weapons and films). With JavaScript on, the home page
  draws all three at random on each visit; `site` sets how many show and what shows without it.
- `python3 scripts/build.py` writes every page: `index.html` plus `weapons/`, `films/`,
  `characters/` and `categories/`. Don't edit those by hand; edit `data/` and rebuild.
- `assets/site.css` and `assets/site.js` are shared by every page.
- The build also makes resized copies in `assets/thumbs/` (needs Pillow: `pip3 install pillow`) and the
  search index `assets/search-index.json`. Both are generated; commit them with the pages.

## Adding a weapon

1. Drop the images in:
   - `assets/weapons/{art}.jpg` (2400x1350 art) or `assets/photos/{art}.jpg` (a photo wins over the art)
   - `assets/gallery/{slug}/` for gallery photos
   - `assets/posters/{poster}.jpg` (600x900) and `assets/characters/{photo}.jpg` (640x800)
2. Add the weapon to `data/weapons.json` (and any new film or character to theirs).
   Videos are YouTube ids (`yt`) with a caption, credit and duration.
3. Run the build. It stops on a bad reference or a missing gallery photo, and lists
   images on disk that no page uses yet.

## Film order

Films list A-Z by title, ignoring a leading "The" or "A". Give a film a `"series"` (e.g. `"Star Wars"`)
to keep a franchise together: its films sort under the series name, in release order.

Films in a series also link to each other: a line under the title, and a row of posters near the bottom.
- `"episode"` (Star Wars) sets the story order and shows "Episode V". Without it, films run in release order.
- `"crossover"` links films without changing the A-Z list (Freddy and Jason).
- List a series in `complete_series` in `data/site.json` once every film is here, to show "Film 2 of 5".
