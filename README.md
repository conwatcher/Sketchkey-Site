# Sketchkey landing page (unpublished)

One static page: `index.html` plus `assets/`. Plain HTML and CSS, no JavaScript, no third-party loads. The page carries `noindex, nofollow` and there is no sitemap.

This folder is **not** inside the CraftBeacon repo. Do not copy it there until the publish gate opens.

## Open markers

Amber `[ markers ]` are visible blanks that need Patrick. `<!-- MARKER: ... -->` comments are hidden slots. None should survive to publishing.

| Where | Marker | What it needs |
| --- | --- | --- |

## Assumptions

## How to deploy later

Only after the publish gate (see `FWB-Landing-Page-Copy.md`: DBA filed, USPTO search done, both pilots wrapped, pricing session done, CB Tools-page button on):

1. Clear every open marker above.
2. Copy `index.html` and `assets/` into the CraftBeacon repo folder `sketchkey\`.
3. Remove `noindex, nofollow` only when Patrick says the page goes public.
