> **Before any work here:** read /workspace/RESOURCES.md (team rules), your /workspace/bot-tools/<slug>.md tool list, and the game order in /workspace/NAMES.md. (Will, Nov 1, 2026)

# North Dakota Explorer — agent handoff

Static Leaflet map, same shared app as the other state explorers. This folder was copied from Utah (which was copied from Idaho) on Nov 14 2026 and then filled with North Dakota base data. `explorer/build.py` `STATE` comes from `scripts/port_build.py --restate` (marker PORT_ST). The state in every script is the folder name via `scripts/common.py` (ND, FIPS 38, 53 counties, `ls` prefix `ndx_`, service-worker prefix `ndx-`). Folder name is `north-dakota` (hyphen) wherever a dict is keyed by the folder. Neighbors include Canada (MB, SK).

Not published. No GitHub repo was created. `scripts/sync_shared.sh` was not run: Kentucky `explorer/app.js` was not edited. Shared `BST_NAME` already includes North Dakota.

Live check when published: `share/county-cass.html`. Lock: `/tmp/ndx_publish.lock`. Repo slug would be `north-dakota-explorer`.

## Caps
5+ acres, 1+ acre, and near-hospital: under $550,000. Houses/Towns (`nlh` / `tha`): $350,000. No cabin category.

## Blocks
53 counties (`data/statewide/raw/nd_blocks_500k.zip`).

## What is built (Nov 14 2026, ~16:33 ET)
Preliminary `python3 explorer/build.py` succeeded: 53 counties, 45 hospitals (44 in-state + Rapid City SD Level II), 497 schools, 26 colleges, 85 activities, 6 airports, 22 attractions, appeal for 53 counties, climate, compare areas for Fargo, Bismarck, Grand Forks, Minot, and Williston. Homes, permanent jobs, travel jobs, for-sale, history, ski, border, Target, big-land, and cave/falls layers are not in this build.

Trauma source: ND HHS levels I–V, per-hospital list from the simplemaps.com US Hospitals Database page "North Dakota Trauma Centers", read Nov 14 2026. Level V is stored as Level IV with the note "ND Level V" because the map only has I–IV. CHI St. Alexius Level II is the Bismarck campus only. Details and the three border centers dropped past 160 miles: `/workspace/north-dakota/STATUS.md`.

## How to rerun
Pandas and geopandas scripts need a venv. `/workspace/kentucky/.venv/bin/python` is not on this machine. The run on Nov 14 used `/tmp/plains/venv` (`python3 -m venv --system-site-packages` plus `pip install geopandas`). Other scripts use `/usr/bin/python3`.

Do not run `forsale`, `perm_jobs`, `travel_jobs`, `listings_build`, or `publish.sh` until those jobs are assigned. Do not import `perm_jobs` or `travel_jobs` just to check them. `scripts/build_hospital_systems.py` has an early exit for this folder that groups `data/hospitals.json` and does not import Vermont `spec.py`.

RN wages: O*NET May 2025 state median only. BLS county HTML was not fetched after HTTP 403. Do not invent county or metro wages.

Hector International Airport (Fargo) is not on the map: the Wikipedia page returned no coordinates. Wikidata returned no caves in the state box.
