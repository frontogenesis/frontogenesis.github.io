---
name: weatherprogrammer-pages
description: Static site chrome for weatherprogrammer.com. Product forecast folders are owned by misc publish pipelines, not this repo's seed.
---

# weatherprogrammer.com (GitHub Pages mirror)

## Site ownership

Live **weatherprogrammer.com** is **S3 + CloudFront**, not GitHub Pages alone.

| What | Edit where | Publish how |
|------|------------|-------------|
| Homepage, layouts, assets, static tools | this repo (`github_pages`) | Jekyll Pages deploy and/or `misc/site_publish/seed_site.sh` |
| `tropical_forcing/`, `polar_vortex/`, `subseasonal/`, `fog/` (not in this repo) | **`misc/<product>/site/`** (HTML) + scheduled job outputs (PNGs/meta) | `python -m <product>.publish_pages --s3` from **misc** |
| `seasonal/` | `seasonal/index.html` in this repo is the page's only source. The charts and `meta.json` come from `misc/s2s/` | The monthly `misc` job uploads the charts to S3, never the page |
| `vp200_regression_maps/` (Subseasonal Forcing; not in this repo) | **`misc/vp200_regression_maps/site/`**, maps from `misc/climate/vp200_lag_regression_maps.py` | `python -m vp200_regression_maps.publish_pages --s3` from **misc**. Its RMM badge reads the live `tropical_forcing/meta.json` |
| `vp200_monthly_regression_maps/` (Low Frequency Forcing; not in this repo) | **`misc/vp200_monthly_regression_maps/site/`**, maps from `misc/climate/vp200_monthly_regression_maps.py` | `python -m vp200_monthly_regression_maps.publish_pages --s3` from **misc** |
| `sign-in/`, `members/` and the private pages (not in this repo) | **`misc/site_auth/`** | `python -m site_auth.deploy pages` from **misc**. The homepage only has the Sign in button and the code that loads the private cards. Never name the private pages or their cards in this public repo |
| `stormcast/index.html` (the interactive map page) | this repo | push to `main`: `.github/workflows/deploy-stormcast-page.yml` copies it to S3. Forecast data under `stormcast/` comes from the `data_science/stormcast` repo (`python -m stormcast upload`, or `scripts/launch_forecast.py --upload`) |

## Hard rules

- Do **not** add product folders back to this repo. Their pages live in `misc/<product>/site/index.html`.
- Do **not** run a full S3 seed that uploads product folders. `seed_site.sh` excludes them; do not bypass that.
- Favicon / chrome changes may touch product HTML only for shared head tags; if you change product page body/controls, change **misc** first and republish with `--s3`.
