# Eyre Coast Camp Windows

One-page web app that finds good coastal camping weather on the Eyre Peninsula, South Australia:
light winds blowing off the land, mild to warm temperatures and no rain.

Live: https://cjmorgan69.github.io/camping/

- Campgrounds and coastline come from OpenStreetMap (Overpass API), plus a short hand list in `index.html`.
- Coast direction is worked out from the OpenStreetMap coastline near each site (sea is on the right of a coastline way).
- Forecasts come from Open-Meteo, in Adelaide time.
- Settings and the campground list are cached in the browser. Double-tap Refresh to reload the campground list.
- Map panel (Leaflet): Esri satellite with place names, or OpenStreetMap street. Markers are coloured by the forecast
  (green full window, yellow some good hours, red none), lettered and dashed in the way the beach faces, gold ring for
  favourites. Tap one for its best window, Hourly view and Favourite. It follows the area, caravan and favourites filters.
- Above the grid: Hide caravan parks (tagged caravan_site in OpenStreetMap, or named Caravan Park, Tourist Park,
  Holiday Park, BIG4 or Discovery Park) and Favourites only. Tap ☆ beside a campground to make it a favourite;
  favourites are saved on that device only (`eyre-camp-favs`). The daily email ignores both.
- Shared logic is in `core.js`, used by both the page and the daily report.

## Coastal Camping Window Finder (`finder/`)

A separate single-page version: 15 hand-picked campgrounds from Streaky Bay to Lipson Cove, each with a set beach
direction, scored day by day for the next 7 days (wind speed, offshore or onshore, temperature, rain). It has its own
map, a 7-day grid and an hour-by-hour table. Live once on main: https://cjmorgan69.github.io/camping/finder/
It does not use `core.js` and is not part of the daily email.
Tap ☆ beside a campground (grid, site details or map pop-up) to make it a favourite, then tick ★ Favourites only.
Favourites are saved on that device only (`eyre-finder-favs`, separate from the main page's list).

## Daily email

`.github/workflows/daily-report.yml` runs `report/daily.js` every morning (about 6 am Adelaide time). It finds the best
windows within 60 km of Port Lincoln for the next 7 days, saves them to `report/latest.md` and opens a new issue with the
same text (closing yesterday's). GitHub emails new issues to the repo owner.

Set the area and limits once in `report/config.json`: `maxWind` and `maxGust` (km/h), `calm` (km/h below which wind
direction is ignored), `dirMode` (`off`, `cross` or `any`), `tMin`/`tMax` (daytime °C), `nMin` (overnight °C), `rain`
(% chance), `minHrs` (shortest window), `coastKm` (how close to the sea). Saving the file sends a fresh report.
