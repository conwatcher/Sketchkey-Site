# Sketchkey landing page (unpublished)

One static page: `index.html` plus `assets/`. Plain HTML and CSS, no JavaScript, no third-party loads. The page carries `noindex, nofollow` and there is no sitemap.

This folder is the source. A copy went live unlisted (noindex, no links) at `thecraftbeacon.com/sketchkey/` on Dec 2, 2026 as a one-off for Stripe verification (see FWB-DecisionsLog). The public gate itself is unchanged: do not link it, add it to the sitemap or remove noindex until the gate opens.

## Open markers

Amber `[ markers ]` are visible blanks that need Patrick. `<!-- MARKER: ... -->` comments are hidden slots (not rendered). None should survive to publishing.

| Where | Marker | What it needs |
| --- | --- | --- |
| Hero, under the button | "Next opening coming soon." (Patrick's wording, Dec 2) | Replace with a real opening line once the JMCook date is known. Never invented. |
| Examples section | `<!-- MARKER: pilot card 1 (JMCook) ... -->` (hidden) | Her site launched and her written yes to display it. Max two cards in the section. |
| Examples section | `<!-- MARKER: pilot card 2 (Julie Tan) ... -->` (hidden) | Same. |
| Examples section | Demo link points at `https://conwatcher.github.io/AuthorDemo/` | Swap to `demo/` when the demo is copied in after the gate. |
| Footer | "Last updated November 25, 2026" | Update the date on each publish. |

Note: the examples section holds two demo cards now. When a pilot card is added, a demo card must come out (two cards at most, no third).

## Assumptions

- Prices come from `FWB-Base-Price-Model.md` as corrected by the Nov 25 handoff, and every figure is labelled "starting at". The Care Year sentence says "starts at $125" rather than "is $125" for that reason.
- The mascot source was already 784 px wide, so it was not resized (no upscaling). Quality 78 (not 82) brought it to 141 KB, under the 150 KB target.
- The logo SVG is used as supplied, except its embedded C2PA `<metadata>` block was removed so the metadata scan is clean. The drawing paths are byte-identical.
- Screenshot cards show the AuthorDemo home page (desktop, 1280 px) and the "The Unraveling of August Finch" book page (phone, 375 px). Each callout was checked against the demo's HTML and CSS.
- The demo's notice bar is visible in card 1 but deliberately not annotated (Nov 25): it is a demo-only feature clients would not get. Its callout was replaced by the author's name and tagline (demo `index.html` `.hero__name` / `.hero__tagline`).
- "GitHub" is removed from the landing page only (Nov 25, Patrick's decision): the page says "your repository". Client guides and Business-Docs are exempt and still name GitHub. The demo URL (`conwatcher.github.io`) stays.
- The add-ons section opens with the approved Nov 25 paragraph: no accounts needed to start; I recommend a service, say what it currently costs, help set up the account in the client's name and connect it. That paragraph names no vendor. (The Analytics bullet below it still says "Google Analytics" and "Meta Pixel", as in the copy doc.)
- Both inquiry buttons open the form in a new tab, with a screen-reader-only "(opens in a new tab)" note.
- The Examples intro (approved Nov 25) says the demo is not a preview of the client's site; the layout freedom it describes ("you decide which pages… and where it sits") is limited to what the base site can do, and anything beyond that (custom layouts) is quoted.
- Font: Source Sans 3 (SIL Open Font License 1.1) from `@fontsource/source-sans-3` 5.3.1, latin subset, weights 400/600/700.

## How to deploy later

Only after the publish gate (see `FWB-Landing-Page-Copy.md`: DBA filed, USPTO search done, both pilots wrapped, pricing session done, CB Tools-page button on):

1. Clear every open marker above.
2. Copy `index.html` and `assets/` into the CraftBeacon repo folder `sketchkey\`.
3. Remove `noindex, nofollow` only when Patrick says the page goes public.
