# Tile Archetypes — Terrain Vocabulary & GIS Tile Scheme

**Status:** Step 1 of Scott's approved expansion sequence (ruled 2026-12-16) ·
**Audience:** Scott's circle first (Q9) ·
**Licence:** CC BY-SA 4.0 text/lore, MIT code (Scott's standing ruling)

Companion to `MIDDLE-EARTH-REVIVAL-WORKFLOW.md`. This document formalises the
12-archetype starter table from the expansion packet — derived from the two
built countries, **Anduin Vale** (recovered terrain) and **Ered
Nimrais–Anfalas** (analogue + declared modification) — and defines the GIS
framing Scott ruled for full coverage (Q6): *a logical tile sequence as GIS
applications do, world and projection files for each tile, uniform tile size
if possible; define what is needed for full coverage, create the workflow,
then proceed.*

**Honesty note on signatures:** bands below are *indicative*, distilled from
the two countries' records (zone definitions, flora habitat rules, settlement
siting). Before the coverage campaign, each signature should be recomputed as
percentiles per zone per country from the saved DEMs, differences named
(Mediterranean analogue vs recovered temperate). That computation is flagged
as pending work, not asserted here.

---

## Part 1 — The twelve archetypes

An archetype is a *kind of country*: DEM signature, flora and fauna couplings,
settlement and transit character. A country section is a mosaic of archetypes;
a new section is composed by arranging them; an existing DEM is *read* as a
mosaic. Archetypes are descriptive now; a computed classifier comes with the
interactive instrument; generative synthesis only where invention demands it.

### 1. Snow crest
- **DEM signature:** above seasonal snowline (autumn 2,700 m in Ered Nimrais;
  winter lower), slope variable, relief high, drainage headwater only.
- **Flora:** snowpack exclusion; cliff-lichen tint on rock.
- **Fauna:** eagle overflight; ibex at lower edge. No resident population.
- **Settlement/transit:** none; a barrier. Crossings go around or through
  ruled passes, never over the crest.
- **Examples:** Ered Nimrais crest 3,121.5 m; Mindolluin 3,188 m (canon height
  ruled). **Honesty:** crest caps honour canon heights; snowline is a
  seasonal worldstate parameter, declared.

### 2. Alpine rock / crag
- **DEM signature:** ~2,000–2,700 m, slope >25°, relief high, thin soils.
- **Flora:** alpine cushion, cliff lichen; tree line below.
- **Fauna:** ibex, eagle; wolf transient.
- **Settlement/transit:** storm roofs at most; slow, weather-ruled going.
- **Examples:** Ered Nimrais high belt; Anduin plateau crags. Lower edge
  example: western-belt shepherd hamlet at 1,423 m sits below this archetype
  proper — archetype boundaries feather, they do not cliff.

### 3. Montane forest belt
- **DEM signature:** ~1,200–2,000 m, slope 5–20°, dissected valleys.
- **Flora:** high cedar above ~1,600 m, montane pine below, juniper scrub on
  dry aspects. Canopy overlaps designed to ~0 (tuning lesson).
- **Fauna:** wolf, red deer, boar, eagle.
- **Settlement/transit:** shepherd hamlets, goats and hard cheese; tracks,
  slow days, camps common.
- **Examples:** Taurus-analogue belt (Ered Nimrais, pine 23.7% of tile,
  cedar 6.0%); Anduin plateau pines.

### 4. Green foothills
- **DEM signature:** ~200–1,200 m, rolling, slope <15°, valley network open.
- **Flora:** oak in discrete copses and isolated stands (Scott's forest
  ruling), maquis on dry ground, gallery lines along streams.
- **Fauna:** deer, bees, hill sheep/goats, nightingale in gallery woods.
- **Settlement/transit:** villages, orchards, cheese and wool; good walking,
  hosts a day or two apart.
- **Examples:** Pinnath Gelin; Anduin vale shoulders.

### 5. River vale / gallery corridor
- **DEM signature:** channel-adjacent (≲480 m), low height-above-channel,
  valley floor flat to gentle.
- **Flora:** riverside gallery thick at the bank, thinning with distance and
  elevation gain (ruled gradient); sedge/iris at wet margins.
- **Fauna:** otter, nightingale, river fish, herons at pools.
- **Settlement/transit:** fords, mills, valley towns; the natural route spine.
  Crossings priced by catchment.
- **Examples:** Blackroot vale below Erech; Anduin riverside; Lefnui corridor.

### 6. Delta lowland
- **DEM signature:** <50 m, slope <2°, distributary channels, flood-aware.
- **Flora:** delta reedbed, sedge fringe, flag iris.
- **Fauna:** herons/waders, fish, otter; eel traps and ferry poles in human
  use.
- **Settlement/transit:** reed villages on terraces ≥8 m, ferries; routes
  thread levees. Confluences here are enforced in the DEM (workflow Phase 1).
- **Examples:** Ringló–Morthond delta (Ringló basin 7,336 km² > Ciril
  5,943 km², true in computed flow).

### 7. Coastal strand
- **DEM signature:** <200 m, coast-adjacent, bays and headlands at reading
  scale (eroded, never straight), coastal streams to estuary mouths.
- **Flora:** dune grass, salt marsh at bay heads, cultivation band behind.
- **Fauna:** gulls/terns, strand cattle, swallows.
- **Settlement/transit:** strand villages at stream mouths, small harbours;
  the harvest road. Longest host gaps live here — camping country between
  roofs is correct, not a defect.
- **Examples:** Anfalas strand, coastline 1,765 km after two erosion passes;
  six declared invented islets offshore east.

### 8. Harbour / estuary mouth
- **DEM signature:** sheltered water, estuary funnel, building terrace ≥8 m
  within ~1 km of shore, flood-safe.
- **Flora:** reed fringe; **mallorn only where ruled** (Edhellond grove,
  edge-only ≤5 km of the Morthond mouth, 34.6 km² — hard exclusion elsewhere).
- **Fauna:** gulls, fish-market life.
- **Settlement/transit:** harbour town; journey's end or beginning.
- **Examples:** Edhellond (established place, EverWell-defined siting);
  Lefnui-mouth village (invented, declared, renameable).

### 9. Northern plateau / approach country
- **DEM signature:** ~800–1,500 m, open, low relief, big sky.
- **Flora:** meadow matrix, pine at edges — ⚠️ feather the boundary; the
  straight preview edge is a declared artefact, never a frame feature.
- **Fauna:** sheep, wolf, eagle.
- **Settlement/transit:** steadings, horse pasture; approach country where
  journeys begin hosted and farewelled.
- **Examples:** northern approach steading, 928 m (Ered Nimrais); Anduin
  northern approaches (PROVISIONAL apron).

### 10. Pass / corridor saddle
- **DEM signature:** least-cost saddle through a range; proven maximum
  1,493 m on the Ered Nimrais western corridor; slope locally steep, line
  continuous.
- **Flora:** scrub, cushion at height, gallery in the descending valleys.
- **Fauna:** ibex, eagle.
- **Settlement/transit:** the way through; camps and storm roofs; the
  musicians' road. Paths of the Dead are *not* a corridor archetype — ruled
  excluded for transit.
- **Examples:** western belt corridor around the Ered Nimrais; Anduin
  south-eastern exit pass at 1,868 m.

### 11. Marsh / mere (apron country)
- **DEM signature:** flat, wet, channel-diffuse; lakes softened to marshy
  meres in modification passes.
- **Flora:** flag iris, sedge — PROVISIONAL where the country is interpretive.
- **Fauna:** marsh waders.
- **Settlement/transit:** avoided, or poled through; no roofs.
- **Examples:** Gladden Fields apron (Anduin, interpretive model, labelled);
  bay-head marshes on the Anfalas strand.

### 12. Cultivation mosaic
- **DEM signature:** <200 m (strand) or valley terraces, slope <5°, near
  channel/coast, inside a **ruled percentage of tile** (Anfalas 3.17%).
- **Flora:** olive/fig/vineyard or grain mosaic, discrete oak copses within,
  maquis at margins; harvest state is a seasonal hook.
- **Fauna:** bees, cattle, swallows/swifts; boar at the edges.
- **Settlement/transit:** harvest hosts — the economy that feeds travellers;
  music pays for supper.
- **Examples:** Anfalas cultivation band; Beorning homestead terrace (Anduin,
  632 m, 300 m from channel).

---

## Part 2 — GIS tile scheme (Q6)

### Uniform tile size — options and recommendation

| Option | Core | Delivered raster (with apron) | At 60 m | Character |
|---|---|---|---|---|
| A. Small | 100×100 km | 140×140 km | ~2,333² cells | Many tiles; a country = many sections; seam overhead high |
| **B. Recommended** | **200×200 km** | **240×240 km** (20 km apron each side) | **4,000×4,000 cells** | A country ≈ 2×2 to 3×2 cores; Ered Nimrais 480×300 km ≈ 3×2 cores with aprons; manageable marathon per section |
| C. Large | 400×400 km | 440×440 km | ~7,333² cells | Fewer seams; each section a very large build; failures cost more |

**Recommendation: Option B** — 200 km cores, 240 km delivered rasters, 60 m
native resolution (declared derivatives at 120 m / 240 m for packages and
web). Rationale: matches the proven country grain (Ered Nimrais was a
marathon at 480×300 km — as cores, that is a small cluster of tiles, not one
monster); 4,000² cells is a clean raster; aprons absorb seam feathering;
uniform size honours Scott's ruling and GIS practice. Degrees-based tiling is
rejected: Middle Earth has no agreed real-world latitude/longitude, and a
kilometre grid keeps distances honest for transit pacing. *(Adoption is
Scott's ruling — flagged below.)*

### Master grid, naming, sequence
- **Master grid:** planar kilometre coordinates, origin at the master extent's
  north-west corner (extent ruling pending), x east, y south in raster
  convention; north is grid-up, declared per tile (Anduin compass remains
  tentative-north, labelled).
- **Tile name:** `ME-R{row:02d}C{col:02d}` — row counted southward, column
  eastward from origin, e.g. `ME-R04C07`. Logical GIS order: row-major
  sequence, neighbours addressed by ±1 row/column.
- **Core vs apron:** the 200 km core is the locked, authoritative area; the
  20 km apron is overlap context, PROVISIONAL where interpretive, superseded
  by the neighbour's core when that tile locks. Cores never overlap; aprons
  always do.

### World + projection files per tile
Each tile ships three sidecars beside its rasters:

1. **World file** (`.tfw` / `.pgw`, classic six-line GIS form): pixel size x,
   rotation terms (0 in master grid), pixel size y (negative), centre
   coordinates of the upper-left pixel — in master-grid kilometres/metres,
   declared in the JSON sidecar.
2. **Projection file** (`.prj`): WKT declaring a **fictional** local
   tangent-plane CRS — named honestly, e.g.
   `ME-MASTER-GRID (fictional, km, origin NW)` — with the master-grid
   reference and the tile's offset. The fiction is declared in the file
   itself; no real-world CRS is impersonated. Where a tile derives from a
   real analogue DEM, the *source* CRS and attribution are recorded in the
   JSON sidecar and terrain ledger, separately from the fictional master CRS.
3. **Tile JSON sidecar** (`ME-R##C##.tile.json`): tile name, core extent and
   apron extent (master km), resolution tiers, honesty class
   (recovered/analogue/invented), source DEM + attribution if any,
   modification ledger reference, archetype mosaic summary, neighbour tile
   names, seam-contract status, package/version parentage (hashes), lock
   state and date, known-open flags.

### Seam contracts (checked per tile pair, Phase 6)
- **Elevation continuity:** core-edge elevations agree with neighbour apron
  within declared tolerance; no cliff at the seam that the country didn't
  earn.
- **Basin hand-off:** rivers crossing seams carry basin accounting across —
  mouth/headwater identity, catchment area transferred, confluence truth
  preserved (the oversized Snowbourn context basin is the cautionary tale).
- **Flora feathering:** habitat bands feather across seams; no straight
  vegetation boundary may coincide with a tile edge (the pine-boundary
  artefact, generalised into law).
- **Archetype continuity:** mosaic labels agree in overlap; disagreements
  resolved in favour of the locked core, recorded.
- **Coast continuity:** shoreline displacement seeded continuously across
  seams; erosion passes run on apron-inclusive rasters.

### Classification method
- **Now (descriptive):** a tile's archetype mosaic is assigned by the builder
  from DEM statistics — elevation percentiles, slope distribution, relief,
  drainage density, coast distance, channel adjacency — against Part 1
  signatures, recorded in the tile JSON with the statistics shown.
- **Later (computed):** with the interactive instrument, a classifier labels
  any DEM tile by archetype mosaic from the same statistics; builder reviews,
  owner rules. Signatures recomputed as percentiles from both built
  countries are the classifier's training truth — pending computation,
  flagged.
- **Generative (only where needed):** archetype-composed terrain synthesis
  for invented country with no good analogue (Mordor's plateau, Sea of Rhûn
  shore), declared invented, seam contracts still binding.

---

## Part 3 — What full coverage requires (definition sketch)

"Complete coverage of the entire heightfield" requires, before the campaign
proceeds (Scott's Q6 order: define, workflow, then proceed):

1. **Master extent ruling** (below) fixing the grid origin and tile count.
2. **Uniform tile adoption** (Option B recommended) and sidecar formats as
   above.
3. **Per-tile full document:** every tile gets the six-phase workflow
   (`MIDDLE-EARTH-REVIVAL-WORKFLOW.md`) — identification, terrain, compile,
   ecology, imagery, transit where a road runs, validation. Tiles may cluster
   into country sections for building, but cores lock tile by tile.
4. **Honesty class per tile**, declared in Phase 0, never upgraded silently:
   recovered (done — Anduin/Mindolluin), analogue (Taurus method), invented
   (archetype synthesis). Expect analogue to dominate the west, invented to
   grow east and south.
5. **Seam validation** between every locked neighbour pair.
6. **A coverage index:** tile map with lock state, honesty class, archetype
   mosaic, known-open flags — the campaign's single source of truth.
7. **Effort honesty:** per country-cluster, comparable to Ered Nimrais —
   marathon days with rulings. Full coverage is a multi-season campaign.
   The workflow doc, archetypes, L-system/fauna instruments, and interactive
   .eworld are what make it survivable and shareable within the circle.

### Master extent — ruling question for Scott

Tile counts at Option B (200 km cores) are illustrative until extent and
scale are ruled; Middle Earth scale itself (km per map unit) is part of the
ruling.

- **A. Third Age north-west map extent** — the familiar map: Eriador to Rhûn,
  Forodwaith to Harad's edge. Illustratively ~2,400×1,800 km → ~12×9 =
  **~108 core tiles**.
- **B. ME-DEM project extent as remembered** — whatever the original project
  framed, recovered from archive/memory; honours SeerBlue lineage directly.
  Tile count follows the remembered frame.
- **C. Wider** — beyond the map edges (further Harad, Rhûn, the east):
  invented-heavy, longest campaign, most freedom.

**Recommendation:** rule A or B first (B if the remembered frame is
recoverable — it is Scott's own lineage), with C as later expansion rings
around a locked core, apron discipline applied at continent scale.

## Rulings still needed (flagged, not decided)

1. Master extent (A / B / C above) and map scale (km per unit).
2. Uniform tile size adoption — Option B (200 km core / 240 km delivered /
   60 m) recommended.
3. Grid origin placement and north convention per region (Anduin
   tentative-north precedent).
4. Coverage order within the tile sequence (packet proposed radiating from
   finished countries: Gondor → Rohan → Eriador → Misty spine → Rhovanion →
   Mordor/Harad/Rhûn — to be re-expressed as tile order once extent rules).
5. Signature percentile recomputation from both DEMs — commission as part of
   step 2, or before coverage.

*Archetypes are the vocabulary; DEMs are sentences; tiles are the pages.
Next in Scott's sequence: L-system plates and the fauna registry — the
country learns its trees' shapes and its animals' habits.*

---

## Ruling recorded (Scott, 2026-12-16)

**Master extent: Third Age NW map.** Full coverage is defined against the Third Age north-west map extent (~2,400×1,800 km illustrative, ~108 core tiles at 200×200 km Option B). Map scale (km per unit) to be fixed when the coverage index is built; ME-DEM remembered extent and wider rings remain possible later expansions, not the defining bound.

---

## Extension recorded (Scott, 2026-12-17) — Archetype 13

Adopted with the Rohan recommendations (Anatolian continuity, cluster
ME-R06C06+ME-R06C07, Edoras south-central, canon geography first). The
twelve archetypes above are unchanged; this is a declared extension, the
first grass-dominant country requiring it. Fauna-registry horse/mearas
couplings previously parked under archetype 9 (northern plateau) for want
of this archetype re-home here at Rohan assembly; registry itself is not
rewritten by this extension.

### 13. Grassland sea / steppe
- **DEM signature:** open rolling downland/plain, slope mostly <12°,
  relief low-to-gentle with long swells (never billiard-flat — mosaic
  lesson), drainage sparse and wide-spaced, big sky; bounded by other
  archetypes (mountain wall, marsh, forest eaves) rather than grading
  into woodland. Absolute elevation is tile-declared (analogue plateau
  lowering declared where applied); the signature is form, not height.
- **Flora:** grassland matrix dominant, in moisture variants — dry
  downland turf/steppe on swells, taller vale meadow on moist ground and
  channel-adjacent flats beyond the gallery; trees only as discrete
  copses/stands in folds (Scott's forest ruling) and gallery lines along
  rivers, thick at the bank thinning outward; juniper/scrub at foothill
  margins; reed/sedge/iris where flats go marshy (feathers into
  archetype 11). Managed grazing pasture is a use overlay on the matrix,
  not a separate scatter; cultivation small, fold townlands only.
  Mallorn hard exclusion stands.
- **Fauna:** horse herds as managed grazing population (arithmetic
  declared per tile, hung off the grazing candidate); mearas
  presence-only, lordly and few — no herd arithmetic, no count;
  cattle/sheep secondary fold stock; wolf and warg predators present
  honestly at wild edges and against herds, fox, hare/coney prey base;
  grassland birds — skylark signature, grey partridge, hawk/kestrel,
  owl; otter/heron/marsh birds on the rivers and flats; eagle over the
  bounding wall. Predators not softened.
- **Settlement/transit:** fold villages and horse-farm steadings spaced
  by water and pasture, not by woodland; a chief town where vale, river
  and plain meet at the foothills (Edoras pattern); fortress vales in
  the bounding wall; great roads cross open — fast riding country,
  waypoints with stables/remounts, host gaps filled by steadings rather
  than inns; marsh crossings by ferry/causeway where rivers spread.
- **Examples:** Rohan Westfold/Folde (ME-R06C06, Edoras/Aldburg/Helm's
  Deep) and Eastfold/Entwash (ME-R06C07) — first instances, draft
  ecology 2026-12-17, areas TBD pending terrain; Wold and Rhovanion
  grasslands expected later instances; northern plateau (archetype 9)
  remains the high, approach-country neighbour, not a synonym.
- **Honesty:** analogue + declared modification (Anatolian plateau
  continuity for Rohan — dry-steppe bones, greener ecology carries the
  colour; plain lowering declared); canon geography first, structure
  Tolkien's, every parameter/placement EverWell-defined; grazing vs
  cultivation percentages computed at preview and ruled at lock, never
  asserted from the archetype; signature bands indicative until
  recomputed from the built Rohan DEMs (same pending-percentile caveat
  as Part 1).

## Update 2026-12-17 — Settlement proximity principle (Scott ruling, standing guidance)

Scott ruled, executing the Anduin bend / Emyn Muil lock: **increase the
average size and occurrence of villages and market towns based on
proximity to water, crossroads, routes to passes or ports**, with
population figures per settlement. Standing guidance for future tiles:
settlement siting is scored by proximity to (1) water, (2) crossroads,
(3) routes to passes, (4) ports/ferries/landings; market towns and
villages occur and grow where those proximities compound (confluences,
fords, portages, lake/river ports, pass-route junctions), hamlets/
steadings/camps remain at wild edges; every settlement record carries
its proximity distances/score and a declared EverWell-defined population
figure (class base scaled by proximity, never presented as canon census);
terrain-scored and land-verified as before; provisional/context places
excluded, not counted. First execution: ME-R05C08+ME-R06C08, 16+16
settlements, populations 9,475/9,455 (lock record in coverage cluster).

## Update 2026-12-18 — Grazing prevalence near larger settlements (Scott ruling, standing guidance)

Scott ruled, executing the west Enedwaith lock (ME-R05C04+ME-R06C04):
**grazing two-tier, with managed grazing more prevalent near larger
settlements**. Standing guidance for future tiles: managed (tier-1)
grazing distribution is weighted by settlement population and proximity
(population-weighted proximity field, e.g. Σ pop·exp(−d/7–12 km)), so
larger settlements carry more managed pasture around them; extensive
(tier-2) range remains the broad pool. Tier percentages are ruled at
lock and held exact through redistribution and mosaic breakup; report
before/after proximity metrics (mean distance to nearest settlement,
mean population-weighted proximity, share within 10/15 km of the
largest settlements) in the lock record, declaring any metric that
moves the other way. First execution: ME-R05C04+ME-R06C04, managed
9.12%/10.00% within extensive 86.54%/75.86% held exact, mean distance
21.04→14.86 km / 18.96→14.93 km, population-weighted proximity
63.0→93.1 / 74.8→130.2.

### Prosperous-times / well-used track note (appended 2026-12-18)

Archetype 10 marsh/vale + archetype 3 downs in prosperous times: looser
cultivation band (climate+population), richer managed grazing
population-weighted + track intensity; well-used track is a maintained
corridor archetype element (grading, fords, drover camps, ferry hamlets),
not a faint trace. Tharbad pair locked 2026-12-18 as worked example.
