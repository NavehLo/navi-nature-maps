# navi-nature-maps

The illustrated nature map of [Navi](https://navi-trails.com): one painted picture
(`<CC>-painted-*.webp`), one data file (`<CC>.json`) and one close-up file
(`<CC>-near.json`) per country, plus `index.json`.

The app loads these files through jsDelivr
(`https://cdn.jsdelivr.net/gh/NavehLo/navi-nature-maps@main/`), so the app's own
deployments stay small. They are written by `scripts/buildNatureMap.mjs` in the
Navi repository — never edit them by hand.

Built from open data: Natural Earth (public domain), Wikidata (CC0), OpenStreetMap
(© OpenStreetMap contributors, ODbL), GMBA mountain inventory (CC BY 4.0) and
terrain heights from the open Terrain Tiles.
