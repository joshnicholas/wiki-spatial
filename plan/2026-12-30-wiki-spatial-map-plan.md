# wiki-spatial: Melbourne Wikipedia map — plan

**Status: draft, not reviewed. Nothing gets built until Josh approves this.**

## Goal

A full-page, mobile-first map of metropolitan Melbourne showing pins for geolocated
Wikipedia articles. Two controls sit on top of the map:

- A **suburb focus** — zoom/filter down to a single suburb's pins, or see all of
  metro Melbourne at once.
- A **category filter** — show/hide pins by topic (buildings, parks, transport, etc.),
  derived from each article's Wikipedia categories.

Pins are not all equal: an **importance score** (PageRank, reused from an
already-computed whole-Wikipedia PageRank cache rather than built fresh — see
Research) controls which pins surface first — dense, prominent pins at low zoom, with
smaller/less important ones appearing as you zoom in.

Everything ships as a **static site on GitHub Pages** — no backend, no server, no
runtime API calls. All the Wikipedia/boundary/importance work happens once, offline,
in a Python pipeline, and the SvelteKit app only ever reads the static files that
pipeline produces.

## Style / format

Two separate things, not one pipeline:

1. **A Python data-prep pipeline** (not deployed) — a sequence of plain `.py`
   scripts, each run top-to-bottom in VS Code, each reading/writing files under
   `pipeline/input/`, `pipeline/inter/`, `pipeline/output/`. Matches the existing
   `input/inter/output` scaffolding already in this repo, extended with a Python
   subfolder of its own.
2. **A SvelteKit static site** (`adapter-static`) — the actual map app, deployed to
   GitHub Pages via GitHub Actions. Reads only the finished files the pipeline leaves
   in `static/data/`.

## Inputs, outputs, and display

**Inputs** (fetched once, offline, by the pipeline):
- MediaWiki `geosearch` API (en.wikipedia.org) — candidate pages with coordinates.
- MediaWiki action API (`prop=categories|extracts|pageimages|links`) — per-page
  metadata and outbound links.
- ABS Digital Boundary Files (ASGS Edition 4) — Suburbs and Localities (SAL) polygons
  and the Greater Melbourne GCCSA boundary, used to clip to "metro Melbourne" and to
  assign each pin to a suburb.
- Wikimedia pageviews REST API — optional secondary importance signal.
- A Protomaps basemap, as a PMTiles file (self-built regional extract, or the hosted
  Protomaps API as a fallback) — the only thing that needs an outside call at runtime,
  and only to fetch map tiles, not article data.

**Outputs**: static `.geojson`/`.json` files under `static/data/`, built into the
SvelteKit site, deployed as a GitHub Pages site.

**Display**: full-viewport MapLibre GL map (mobile-first, works on desktop too), with
floating overlay controls for suburb focus and category filtering, and a detail
panel/sheet when a pin is selected.

## Research

What was actually checked before proposing the approach below:

- **Geosearch** — `list=geosearch` takes a point+radius (radius capped at 10,000m) or
  a bounding box, and returns nearby pages with coordinates. No bulk "give me
  everything in this large region" call exists, so covering metro Melbourne means
  tiling it into overlapping ~10km-radius cells and de-duplicating results.
  [API:Geosearch](https://www.mediawiki.org/wiki/API:Geosearch)
- **PageRank over all of Wikipedia is a real, done-before thing, and it turns out
  Josh already has one computed.** `wiki-feeds` (a separate project on this machine)
  built a full enwiki link graph from the live SQL dumps and cached a global PageRank
  vector from it, at `/Users/josh/Repos/wiki-feeds/build/graph_cache/`:
  `titles.parquet` (`page_id`, `title` — 19,399,458 namespace-0 pages, redirects
  already resolved) and `global_pagerank.npy` (a same-length float array, row-aligned
  to `titles.parquet` by position — row *i* in one is row *i* in the other). Checked
  directly: joining a sample of real Melbourne page IDs (e.g. "Melbourne Cricket
  Ground", "Melbourne Cup") against this cache resolves cleanly by `page_id`, so this
  is usable as-is rather than theoretical. One real caveat found while checking it —
  the *raw* top of this global ranking is dominated by universally-cited
  infrastructure pages (`ISBN`, `Digital object identifier`, `Wayback Machine`,
  `ASCII`), not famous places or people, because nearly every article's citations
  link to them. None of those pages will be in our Melbourne candidate set, so this
  doesn't corrupt relative ordering *among* Melbourne pages — but it means the raw
  score isn't directly comparable across topics, and it's worth remembering why
  "Melbourne" the article itself still only has a modest global-PageRank value (far
  below those hub pages) when eyeballing results later. See Proposed approach and
  Alternative methodologies.
- There's also a full sparse adjacency matrix cached alongside it
  (`adjacency.npz`, 19.4M × 19.4M, ~1.9GB) and a reusable `compute_pagerank()`
  function (`wiki-feeds/build/wikipedia_graph_lib.py`) that can run *personalized*
  PageRank from any restart vector — meaning a Melbourne-only, topic-sensitive
  variant is also available without building a new subgraph by hand, if plain global
  PageRank turns out not to be the right signal. See Alternative methodologies.
- **Wikidata's `P131` ("located in the administrative territorial entity")
  chain** exists and can link an article up to a suburb, but Australian suburb
  coverage is inconsistent — plenty of Melbourne articles have coordinates but no
  `P131`, or `P131` only to the municipality (LGA), not the suburb. [Wikidata — e.g.
  Keilor Lodge (Q...)](https://en.wikipedia.org/wiki/List_of_Melbourne_suburbs). A
  geometric point-in-polygon join against real suburb boundaries is more complete and
  doesn't depend on that being filled in.
- **ABS Suburbs and Localities (SAL) boundaries** and the Greater Melbourne GCCSA
  boundary are the standard, stable definition of "a Melbourne suburb" / "metro
  Melbourne," free, no key required. [ABS ASGS Edition 4 digital boundary
  files](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs/edition-4-july-2026-june-2031/access-and-downloads/digital-boundary-files).
  Geoscape/PSMA locality boundaries (via data.gov.au) are a live alternative, updated
  quarterly, used by some government portals. [VIC Suburb/Locality Boundaries —
  Geoscape](https://www.data.gov.au/data/dataset/vic-suburb-locality-boundaries-geoscape-administrative-boundaries).
- **PMTiles + MapLibre GL JS** is explicitly designed for this: a single static
  vector-tile file, read directly by the browser over HTTP range requests, with no
  tile server — which is exactly what a GitHub-Pages-only deployment needs.
  [docs.protomaps.com/pmtiles/maplibre](https://docs.protomaps.com/pmtiles/maplibre),
  [MapLibre PMTiles example](https://www.maplibre.org/maplibre-gl-js/docs/examples/pmtiles-source-and-protocol/),
  [Protomaps Basemaps](https://protomaps.com/).
- **SvelteKit on GitHub Pages** is a well-trodden path with `adapter-static`: set
  `paths.base` to the repo name for production builds, add an empty `.nojekyll` to
  `static/`, build via GitHub Actions. [SvelteKit adapter-static
  docs](https://svelte.dev/docs/kit/adapter-static).
- **PetScan** (Wikipedia category-intersection tool) can combine/intersect category
  trees to depth N, which is useful for *discovering* candidate categories to fold
  into our filter taxonomy, but it's a manual lookup tool, not something the pipeline
  calls at build time. [PetScan](https://meta.wikimedia.org/wiki/PetScan).
- **Wikimedia pageviews REST API** — `per-article` endpoint, monthly or daily
  granularity, no key required, data from mid-2015 onward. [Pageviews API getting
  started](https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/documentation/getting-started.html).

## Proposed approach

Pipeline stages (each a standalone script, run in order, each one's output read by
the next — see Schematic for exact files):

1. Download ABS SAL + GCCSA boundaries, clip SAL to Greater Melbourne.
2. Tile a bounding box over metro Melbourne and sweep it with `geosearch` to collect
   every candidate page + coordinate inside it, de-duplicated by page ID.
3. Point-in-polygon join candidates against the suburb polygons from step 1; anything
   that doesn't land inside a Greater Melbourne suburb gets dropped.
4. For the surviving pages, fetch categories, a short extract, and a thumbnail (if
   any). No outbound-link fetch needed anymore — see step 5.
5. Join the surviving pages' `pageId`s against `wiki-feeds`'s cached
   `titles.parquet`/`global_pagerank.npy` (see Research) to pick up each page's
   already-computed global PageRank score — no graph building, no `networkx`, just a
   lookup. Pull only the matched rows into our own small `pipeline/inter/` file so the
   rest of the pipeline never touches the 2GB+ cache files directly.
6. Map each page's raw Wikipedia categories onto a small, hand-maintained set of
   filter buckets (the full category graph is too messy to expose directly as a UI
   filter).
7. Join everything and write the final static files the app reads: one GeoJSON per
   suburb, a combined metro-wide file, and a small suburb index.

Frontend: SvelteKit + `adapter-static`, MapLibre GL JS reading a PMTiles basemap,
overlay Svelte components for suburb/category controls and pin detail, deployed by a
GitHub Actions workflow to GitHub Pages.

## Schematic

The exact inventory: every file to be created, what lives inside it, and what
references what. Treat names here as a first draft, not final.

### Data flow, end to end

```
ABS boundary files ──────────────────────┐
MediaWiki APIs ───────────────────────────┼─► pipeline scripts (1-7, in order) ─► static/data/*.json|geojson
wiki-feeds graph_cache (pagerank lookup) ─┘                                                   │
                                                                                                ▼
                                                                      SvelteKit app reads static/data/*
                                                                                                │
                                                                                                ▼
                                                               MapLibre map + overlay controls (browser)
                                                                                                ▲
                                                                                                │
                                                   PMTiles basemap file (fetched directly, range requests)
```

### Pipeline (`pipeline/`, Python, run manually, in this order)

Intermediate/output files are overwritten on every run (same plain name each time —
treated like the "stable pointer" exception in AGENTS.md's file-naming rules, since
the next script always needs to find the *current* run's output at a fixed path, not
hunt for the latest dated file).

| Script | Reads | Writes | What it does |
|---|---|---|---|
| `pipeline/20261230-fetchSuburbBoundaries.py` | ABS SAL + GCCSA downloads (cached under `pipeline/input/`) | `pipeline/inter/suburbBoundaries.geojson` | Downloads ABS SAL polygons, downloads the Greater Melbourne GCCSA polygon, clips SAL to GCCSA. Columns: `suburbName`, `salCode`, `geometry`. |
| `pipeline/20261230-fetchWikiCandidates.py` | — (calls `geosearch` API) | `pipeline/inter/wikiCandidatesRaw.parquet` | Builds a grid of bounding boxes covering metro Melbourne's extent, calls `list=geosearch` per cell, merges + de-dupes by `pageId`. Columns: `pageId`, `title`, `lat`, `lon`. |
| `pipeline/20261230-assignSuburbs.py` | `suburbBoundaries.geojson`, `wikiCandidatesRaw.parquet` | `pipeline/inter/wikiCandidatesWithSuburb.parquet` | `geopandas` point-in-polygon join. Drops any page whose point falls outside every suburb polygon (i.e. outside Greater Melbourne). Adds `suburbName`, `salCode`. |
| `pipeline/20261230-fetchPageMetadata.py` | `wikiCandidatesWithSuburb.parquet` | `pipeline/inter/wikiPagesMetadata.parquet` | For each surviving `pageId`, calls the action API for `categories`, `extracts` (intro), `pageimages` (thumbnail). Adds `categories` (list), `extractText`, `thumbnailUrl`. |
| `pipeline/20261230-computeImportance.py` | `wikiCandidatesWithSuburb.parquet` (for the `pageId` list); `/Users/josh/Repos/wiki-feeds/build/graph_cache/titles.parquet` + `global_pagerank.npy` (read directly from that repo, not copied in) | `pipeline/inter/wikiPagesImportance.parquet` | Joins our surviving `pageId`s against the `wiki-feeds` cache's `page_id`/`global_pagerank` arrays (row-aligned by position) to pick up each page's already-computed global PageRank — a lookup, not a graph build. Also pulls trailing-12-month pageview totals from the Wikimedia pageviews API as a secondary, recorded-but-not-yet-used signal. Adds `pagerankScore`, `pageviewCount`. |
| `pipeline/20261230-assignCategoryTags.py` | `wikiPagesMetadata.parquet` | `pipeline/inter/wikiPagesTagged.parquet` | Maps each page's raw `categories` list onto a small fixed set of filter buckets via a lookup table defined at the top of the script (e.g. `buildings`, `parksAndNature`, `historyAndMonuments`, `transport`, `education`, `sportAndRecreation`, `cultureAndEntertainment`). A page can get more than one bucket. Adds `categoryTags` (list). |
| `pipeline/20261230-buildMapData.py` | `wikiCandidatesWithSuburb.parquet`, `wikiPagesImportance.parquet`, `wikiPagesTagged.parquet` | `static/data/suburbIndex.json`, `static/data/melbourne.geojson`, `static/data/suburbs/<suburbSlug>.geojson` (one per suburb) | Joins everything into the final pin shape (see below), buckets `pagerankScore` into a display tier (1–5, used for zoom-based visibility), writes the files the app actually reads. |

**Pin shape** (one GeoJSON Feature per article, used in both the per-suburb and
metro-wide files):

```json
{
  "type": "Feature",
  "geometry": { "type": "Point", "coordinates": [lon, lat] },
  "properties": {
    "pageId": 12345,
    "title": "...",
    "suburbName": "...",
    "extractText": "...",
    "thumbnailUrl": "...",
    "categoryTags": ["buildings", "history"],
    "importanceTier": 4
  }
}
```

### Frontend (`src/`, SvelteKit, deployed by `adapter-static`)

| File | References | Purpose |
|---|---|---|
| `src/routes/+layout.svelte` | global CSS | Sets up base path/meta, imports the one global stylesheet. Nothing else. |
| `src/routes/+page.svelte` | `Map.svelte`, `SuburbPicker.svelte`, `CategoryFilter.svelte`, `PinDetail.svelte`, `mapData.js` | The only page. Owns top-level state: `selectedSuburb`, `activeCategoryTags`, `selectedPin`. Calls `loadSuburbIndex()` on mount; calls `loadSuburbGeojson(slug)` or `loadMetroGeojson()` depending on `selectedSuburb`. Passes filtered data down as props. |
| `src/lib/components/20261230-Map.svelte` | receives `pins`, `activeCategoryTags`, `onSelectPin` as props | Owns the MapLibre GL instance. On mount: registers the PMTiles protocol, creates the map, adds the basemap style, adds a GeoJSON source from `pins`, adds a layer styled by `categoryTags` + `importanceTier`. No business logic — purely "given data + filters, draw it." |
| `src/lib/components/20261230-SuburbPicker.svelte` | receives `suburbIndex`, emits `onSelect(suburbSlug \| null)` | Dropdown/list of suburbs plus an "All Melbourne" option. |
| `src/lib/components/20261230-CategoryFilter.svelte` | reads `src/lib/20261230-categoryBuckets.js`, emits `onChange(activeTags)` | Checkbox list of the fixed category buckets (same bucket names as the pipeline's `assignCategoryTags.py` — kept in sync by hand, since one side is Python and one is JS). |
| `src/lib/components/20261230-PinDetail.svelte` | receives `pin` prop | Shows title, extract, thumbnail, suburb, category tags, and a link out to the real Wikipedia article. Side panel on desktop, bottom sheet on mobile. |
| `src/lib/20261230-mapData.js` | fetches `static/data/*` | `loadSuburbIndex()`, `loadSuburbGeojson(slug)`, `loadMetroGeojson()` — three thin fetch wrappers, nothing else. |
| `src/lib/20261230-categoryBuckets.js` | — | The fixed list of category buckets + display labels/colours, shared by `CategoryFilter.svelte`. |
| `static/data/suburbIndex.json`, `static/data/melbourne.geojson`, `static/data/suburbs/*.geojson` | written by the pipeline | The actual map data. Plain stable names — these are fetched by fixed URL path at runtime, so they're exempt from the dated-filename rule the same way a route file is. |
| `static/basemap.pmtiles` | fetched directly by MapLibre via the `pmtiles` protocol | The basemap tile data. Either a self-built Melbourne-region extract (no key, no ongoing cost, smaller file) or a pointer to the hosted Protomaps API (needs a key) — open question below. |
| `svelte.config.js` | — | `adapter-static` config; `paths.base` set from an env var for the GitHub Pages build. External-contract name, no date prefix. |
| `.github/workflows/deploy.yml` | builds the SvelteKit app | Builds with `BASE_PATH` set to the repo name, deploys the output to GitHub Pages. |

**Open layout question**: does the SvelteKit app live at the repo root (pipeline
tucked into `pipeline/`), or does the app live in a subfolder like `web/`? Root is
more conventional for a SvelteKit+GitHub-Pages repo and simpler Actions config; a
subfolder keeps the "data project" and "web app" halves more clearly separated. Plan
assumes **root**, flagged as an assumption below.

## Styling & CSS choices

- **Layout**: map fills the viewport (`position: fixed; inset: 0`), overlay controls
  float on top. On mobile: a slim top bar (suburb picker) and a collapsible bottom
  sheet (category filter + pin detail share the sheet, one at a time). On desktop
  (media query, no JS breakpoint logic): top bar stays, category filter and pin
  detail become a fixed-width side panel instead of a bottom sheet.
- **Colours**: not decided yet — no palette exists today. Proposing to start from
  a small neutral set (background, text, one border tone) plus a single accent colour
  for the selected pin / active filter state, as named CSS custom properties in
  `src/routes/+layout.svelte` or a `src/app.css`, with real hex values picked by Josh
  before anything is built.
- **Font**: Open Sans at `1rem` (AGENTS.md default), unless Josh wants something else.
- **Hard bans confirmed**: no `border-radius`, no shadows (box/text/glow), no
  gradients/glassmorphism, no Tailwind — plain CSS only. No card wrappers, no
  centered app box, no decorative emoji/badges/motion.

## Alternative methodologies

**Candidate discovery — grid `geosearch` sweep + point-in-polygon suburb join
(proposed)** vs. **Wikidata SPARQL query** (`P625` coordinates + `P131` chain to a
Melbourne suburb in one query): the SPARQL route is fewer round-trips and would hand
back suburb attribution directly, but Australian `P131` suburb coverage is patchy
(many articles only chain up to the LGA or nothing at all), and large-region SPARQL
queries against the public endpoint are prone to timing out. The geosearch+geometry
route is more calls but every page gets a real, complete suburb assignment from
actual boundary polygons rather than however complete Wikidata happens to be.

**Importance — reuse `wiki-feeds`'s cached global PageRank (proposed)** vs.
**PageRank on a restricted link subgraph of only Melbourne pages**: the restricted
subgraph was the original plan here, specifically to avoid downloading/parsing the
full dumps — but `wiki-feeds` has since built exactly that (the full graph, parsed
from the real dumps, global PageRank already computed and cached), so the "overkill"
objection to a true whole-Wikipedia PageRank no longer applies; it's a free lookup
now, not an 11GB download and an hours-long build. The tradeoff that remains is about
what the score *means*: global PageRank measures a page's importance across all of
Wikipedia (a proxy for real-world fame/centrality), while a Melbourne-restricted
subgraph PageRank measures importance *relative to other Melbourne pages only* — e.g.
a well-known building might dominate the Melbourne subgraph version even if it's a
minor page globally, whereas the global version would rank it modestly alongside
every other building everywhere. Current plan: use the cached global score, since
it's already built, correct, and the far smaller lift — flagged as an open question
below in case the subgraph behaviour (relative-to-Melbourne-only) is actually what's
wanted for "which pins surface first on this specific map."

**Importance — personalized PageRank via the same cache's adjacency matrix** vs.
**plain global PageRank (proposed)**: `wiki-feeds`'s cache also includes the full
sparse adjacency matrix and a `compute_pagerank()` function that accepts a
personalization vector (this is exactly the topic-sensitive technique `wiki-feeds`
itself uses for its own topic discovery — see
`wiki-feeds/plan/20261230-wikipedia_dump_pagerank_plan.md`). Restarting that walk
from our Melbourne page set instead of uniform restart would bias the score toward
"important to Melbourne specifically" without the citation-infrastructure skew global
PageRank has at its very top (ISBN, DOI, etc. — see Research) — essentially a free,
already-built version of the originally-proposed subgraph approach, but over the real
full graph rather than an edges-only-within-Melbourne subgraph. Not proposed as the
default here since it's a second, slower computation (minutes, not instant) for a
difference that may not matter once pageranks are bucketed into 5 display tiers —
worth trying if the plain global lookup's tiering looks wrong in practice.

**Importance — pageviews only** vs. **PageRank (proposed)**: pageviews is a single
REST call per page, no graph lookup needed at all, and arguably a more honest "what
do people actually care about" signal — but it's biased toward whatever's currently
newsworthy rather than structurally central, data is patchy before mid-2015 and for
low-traffic pages, and it isn't actually PageRank, which is specifically what was
asked for. Current plan: use the cached PageRank as the primary score, record
pageviews alongside it but leave deciding whether to blend them as an open question
rather than guessing at weights now.

**Basemap — self-built PMTiles extract (proposed)** vs. **hosted Protomaps API**:
a self-built Melbourne-region `.pmtiles` file ships as a plain static asset (no API
key, no per-request cost, works forever as long as the file sits in the repo), but
building it requires running Protomaps' build tooling once against an OSM extract.
The hosted API needs no build step but needs an API key and has ongoing usage limits/
cost, which is a worse fit for "static site with no backend."

## Assumptions

- **"Metro Melbourne"** = the ABS Greater Melbourne GCCSA boundary, not just the City
  of Melbourne LGA. **"A suburb"** = an ABS SAL (Suburbs and Localities) polygon.
- English Wikipedia only (`enwiki`); a page counts as "geolocated" only if Wikipedia/
  Wikidata already has coordinates for it — no manual geocoding of addresses
  mentioned in article text.
- The pipeline is run manually/periodically by Josh to refresh the data; the site
  itself has no live data and no backend at runtime — refreshing means re-running the
  pipeline and redeploying.
- No authentication, no analytics, no per-user state — this is a read-only public map.
- Category buckets are a small, hand-maintained list (not the full Wikipedia category
  tree exposed as-is) — curating that list is manual work, not something the pipeline
  derives automatically.
- **Importance reuses `/Users/josh/Repos/wiki-feeds/build/graph_cache/` as-is**, read
  directly from that path at pipeline run time rather than copied into this repo —
  those files (~2.4GB total) are `wiki-feeds`'s own gitignored build output, not
  something `wiki-spatial` owns or commits. This is a real cross-repo dependency with
  no formal contract between the two projects: if `wiki-feeds` rebuilds the cache with
  a different schema, moves it, or the dumps get refreshed and `page_id`s shift for any
  reason, `computeImportance.py` breaks (or silently drops matches) with no warning
  from `wiki-feeds`'s side. Acceptable for a manually-run, personal pipeline on one
  machine; would need rethinking (e.g. pinning a copy of the matched rows) if this ever
  runs anywhere else or unattended.

## Open questions

- SvelteKit app at repo root vs. a `web/` subfolder (pipeline stays in `pipeline/`
  either way)?
- Self-built regional PMTiles basemap vs. the hosted Protomaps API (key + cost) vs.
  some other basemap source entirely?
- Blend pageviews into the importance score, or keep PageRank as the only signal and
  just record pageviews for later reference?
- Plain global PageRank (proposed) vs. a Melbourne-personalized PageRank over the same
  cached adjacency matrix, vs. the original Melbourne-only restricted-subgraph
  PageRank — does "important" here mean "important to Wikipedia as a whole" or
  "important relative to other Melbourne pins"? Worth deciding once real tiering
  output can actually be eyeballed on the map, rather than guessing now.
- Any minimum filter on candidate pages — e.g. drop very short stub articles, or
  pages whose only category is something clearly irrelevant (disambiguation pages,
  redirects)?
- Colour palette and any branding/visual direction beyond the neutral/Open Sans
  default above?
- Roughly how many pins do you expect across metro Melbourne — does a single combined
  `melbourne.geojson` sound like a reasonable size, or should the zoomed-out view also
  be pre-thinned rather than just tiered by `importanceTier`?

---

This plan is **not approved**. The **Schematic** section is the part to iterate on
first — once it's right, the plan is what gets folded into AGENTS.md as a standing
"schematic" requirement for future planning docs. Nothing gets scaffolded or built
until you say go.
