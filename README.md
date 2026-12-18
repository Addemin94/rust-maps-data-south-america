# rust-maps-data-south-america

Prebuilt map data of **the South American countries** for **rust-maps**, a compact OpenStreetMap backend (reverse and
forward geocoding, routing, road snapping, map matching) meant to serve a whole region, and one
day the planet, from a Raspberry Pi.

One of the data repos of the hub [`Addemin94/rust-maps-data`](https://github.com/Addemin94/rust-maps-data),
which lists them in its `index.json` and holds the binaries, the shared pipeline (scripts and
reusable workflows, documented in its `pipeline/README.md`) and the planet diffs.

| What | Where |
|---|---|
| **Map data** (ODbL) | releases `data-YYYY-MM-DD-r<run>` (daily anchors), one set of files per region |
| **`latest.json`**, `graph/` | on `main`: the newest build of every region and the patch graph; read by `rust-maps fetch` / `update` through the hub's index |
| **This repo's pipeline** | `pipeline/regions.json` (the regions, `data_repo`, `hub_repo`), `pipeline/polys/`, and `.github/workflows/build-maps.yml`, `schedule.yml` (daily, 14:00 UTC) and `bases.yml`, calling the hub's at a pinned commit |

**Regions** (14): `argentina`, `bolivia`, `brazil`, `chile`, `colombia`, `ecuador`, `falkland-islands`, `french-guiana`, `guyana`, `paraguay`, `peru`, `suriname`, `uruguay`, `venezuela`. All are **cut from osm.fr's
south-america extract**, downloaded once per re-cut by `bases.yml` (`rust-maps extract`, polygon in
`pipeline/polys/`: osm.fr's extract polygon, or the country boundary where osm.fr has no
extract); the schedule gate re-cuts every 35 days when the extract is newer, and every build
rolls the regions forward with the planet's hourly diffs.

## Licence

The map data is © OpenStreetMap contributors, available under the Open Database License (ODbL
1.0); see [`LICENSE-DATA`](LICENSE-DATA).
