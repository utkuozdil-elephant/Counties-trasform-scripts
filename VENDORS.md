# Vendor index

Working code by source platform. Before writing a fetcher or transform for a new county,
find the platform here and start from the listed files. Add or update a line when a county
pull request merges.

| Platform | Recognize it by | County | Start from | Notes |
|---|---|---|---|---|
| ArcGIS layer behind a city map proxy | A map page that posts to `<page>.ashx?<service>/query` | `duval/` | `capture/harvest_bid.py`, `transform/convert_permits.py` | Send the map page as `Referer`. Keyset pagination on `OBJECTID` against a frozen maximum |
| ArcGIS layer, point geometry for linking | Same layer, `returnGeometry=true` | `duval/` | `capture/fetch_points.py`, `transform/link_v2.py` | Link a record to a parcel only when its point lies in exactly one parcel. Validate on records with a known parcel first |
| Property appraiser bulk files (Florida) | A "data offerings" download page with sales and certified roll files | `duval/` | `transform/rebuild_county.py` | Rebuilds a published group with full sales and tax while keeping property CIDs |
| Filebase upload of a large archive | Archives over about 3 GB | `duval/` | `pipeline/upload_group.sh` | A server-side copy drops the `import=car` metadata, so the local archive goes straight to the `import/` key |
| ArcGIS FeatureServer layer, objectid ranges | A public `.../server/rest/services/<Layer>/FeatureServer/0` with `objectid` | `mecklenburg/` | `capture/fetch-layer.mjs`, `capture/fetch-edms-layer.py` | Ranges of 2,000, `returnGeometry=false`, one request at a time 1.5 s apart. `fetch-layer-strict.mjs` stops on the first throttle |
| POSSE / WebPermit permit portal | `Default.aspx?PosseMenuName=ViewPermits`; search by permit number, no date listing | `mecklenburg/` | `capture/webpermit.py`, `capture/webpermit_harvest.py`, `transform/webpermit_join.py` | A permit-number prefix (letter + 5 digits) lists up to 100 permits with issue date and address. Join the address to the county master address table on exactly one parcel |
| Extending a published packed group | A county already in Atlas whose group gets more records | `mecklenburg/` | `capture/published/rebuild-base.mjs`, `transform/merge-cars.mjs` | Rebuild published blocks from the published tables, keep each only on CID equality, then merge; property CIDs stay the same |
