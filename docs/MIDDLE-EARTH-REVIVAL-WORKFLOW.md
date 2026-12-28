# The Middle Earth Revival Workflow

**Status:** Step 1 of Scott's approved expansion sequence (ruled 2026-12-16) ·
**Audience:** Scott's circle of fellow builders first (Q9: circle first) ·
**Licence (Scott's standing ruling):** CC BY-SA 4.0 for text/lore/imagery, MIT for code

**Vision (Scott, in his words):** *"I have envisioned this since my days as
SeerBlue on the ME-DEM Project, an avenue for anyone, everyone, to explore and
reimagine their own Middle Earth."*

This document distils the method that built two complete countries in December
2026 — **Anduin Vale** (recovered ME-DEM heightfield) and **Ered
Nimrais–Anfalas** (identified real-world analogue, declared modification) —
into a workflow a fellow builder can run on a new country section themselves.
It is evaluated and refined from both runs, not transcribed from either.
Companion: `TILE-ARCHETYPES.md` (terrain vocabulary + GIS tile scheme) and
`EXPANSION-RESEARCH-PACKET-2026-12-16.md` (the six expansion threads and
Scott's rulings on them).

> **Cardinal law:** *We do not simulate light; we calculate the weight of the
> shadow.*
> **Working law:** *Lock first, then build next. Correction only by
> single-correction pass from a locked master. No silent swaps. No
> overwriting.*

---

## The workflow on one page

| Phase | Work | Output | Gate (ruling required) |
|---|---|---|---|
| **0 — Identification** | Canon brief: what the texts attest, what they don't. Declare the terrain **honesty class**. If analogue: rank candidate real terrains, test data access live. Propose extent, scale, season, crossing, transit shape. | Identification packet + candidate contact sheet | Rulings on each numbered recommendation |
| **1 — Terrain** | Acquire source DEM with attribution. Modify in **declared, scripted, parameterised passes** (M1…Mn ledger). Carve canon rivers; **enforce confluences in the DEM itself** until computed flow agrees — never stream-burning. Erode coasts to reading scale. Check walkability. | Finished DEM + hydrology + terrain record + maps | Hydrology verdicts all true |
| **2 — World compile** | Compile the `.eworld` package: manifest + sha256, entity/environment/worldstate records, declared-derivative rasters, seasonal states, consistency edges with limits stated. Compiler **refuses overwrite**; predecessors preserved. | `v1.eworld` | Independent manifest verification |
| **3 — Ecology** | Flora/fauna databases: habitat rules crossed with rasters for **real computed areas**. Tuning pass: overlaps, cluster coherence. **Computed lock preview** (dominant-layer map). Settlements sited by score from the terrain. | Locked flora, fauna, settlements | **Lock ruling from the preview** — the most important gate |
| **4 — Imagery** | Hero vantages generated from locked parameters. **Clean prompts** (visual description only). Verify every frame against grounding rules; name deviations; regenerate honestly. | Shots + shot records | Deviations accepted or regeneration ordered |
| **5 — Transit** | Route least-cost over the DEM through hosts. Declare the pace model. **Price detours, then rule, then walk.** Views at their days; journal in full. | Transit book (map, profile, chapters, plates) | Duration, detours, journal form, viewpoints |
| **6 — Validation & release** | **Re-derive every claim** from saved data; honesty audit; bundle with manifest; exclusions declared with reasons. Nothing distributed without the owner's word. | Release bundle + light reading pack | Distribution is the owner's call, always |
| **7 — The Way to Osgiliath** *(added 2026-12-17)* | Travellers — groups and individuals — explore locked country visually and in story: hero images, video, journals, songs, art, on journeys converging to commemorate the reconstruction of Osgiliath years after the fall of Sauron. Runs **near the end**, when locked tiles, settlements, ecology and routes exist to ground every step. | Traveller journeys: plates, clips, journals, songs, journey cards | Traveller, route, era framing, and sharing ruled per journey |

**Standing rules (every phase):** honesty labels everywhere · superseded work
parked, never overwritten · single-correction passes · decisions returned as
numbered proposals → terse rulings · licence stated, never newly granted by
anyone but the owner · share file links, never folder links.

---

## Honesty classes — the spine of the method

Every artefact carries its class. Classes never upgrade silently.

**Terrain:** `recovered` (surviving original heightfield — only Anduin Vale
and Mindolluin are known) · `analogue + declared modification` (real DEM,
identified, modified in ledgered passes, source attributed) · `invented`
(archetype-composed synthesis, declared as such).
**Species/places:** `established` (the texts attest it) · `interpreted`
(attested generally, parameters ours) · `EverWell-defined` (our invention,
labelled) · `PROVISIONAL` (interpretive apron country, to be superseded by a
neighbouring core).
**Numbers:** measured/computed values are stated with their derivation;
scenario values (weather, population ratios) are labelled scenario, never
simulation theatre.

The audit test: a stranger reading any record can tell, line by line, what is
found, what is borrowed, and what is made. Both built countries passed that
audit with no label gaps.

## The rulings interface

The workflow is driven by **numbered proposals in, terse rulings out**. The
builder (human, AI, or both) prepares checked options with evidence — previews,
priced detours, computed percentages — and the owner rules. A ruling is
recorded dated, in the owner's words where possible, and executed exactly.
Echoing a proposal back *is* the ruling. Consequential forks never decided
silently: canon, versioning, renaming, publishing, licensing, and sharing are
always the owner's call.

This shape is deliberate, and it is what makes the avenue walkable by anyone:
parameters and choices in, ruled and locked output out.

---

## Phase notes — proven method and friction warnings

### Phase 0 — Identification
- Write the canon brief from the texts first: attested rivers, places, peoples,
  vegetation; explicit unknowns. Scale estimates labelled as estimates.
- For analogue terrain, rank candidates on *bones* (range orientation, coast
  character, drainage) and **test data access live** before recommending —
  Ered Nimrais verified anonymous Copernicus GLO-30 access before Scott ruled.
- Propose, as numbered recommendations: analogue, method (hybrid DEM +
  carved canon rivers), extent, crest cap against known canon heights,
  crossing route, season, transit shape and pace.

### Phase 1 — Terrain
- Preserve raw source untouched, with fetch log and attribution. Every
  modification is a numbered pass (M1…Mn): scripted, seeded, parameterised,
  reversible from the ledger, pre-pass artefacts parked.
- **Hydrology is enforced in the DEM, not painted on.** First Ered Nimrais
  flow computation falsified two canon confluences; the fix was regrading the
  delta and re-applying barriers in correct order until priority-flood + D8
  flow agreed — no stream burning. If computed flow disagrees with canon,
  the terrain is wrong, not the checker.
- ⚠️ **Coasts come out straight.** Twice Scott sent the shore back. Budget an
  erosion pass from the start: multi-scale shoreline displacement, estuary
  funnels at mouths, headlands steepened, bay heads marshy, declared islets
  where the reference shows them — and check at *reading scale* (a zoom at
  the scale of the map crop), not only whole-tile. Protect delta drainage
  while eroding; re-verify hydrology after.
- Cap crests against canon heights (Ered Nimrais 3,121.5 m, honouring
  Mindolluin's ruled 3,188 m). Declare bathymetry, lake softening, warps —
  the straightening warp was the largest distortion and is ledgered as such.
- Prove the crossing walkable on the DEM before promising a transit.

### Phase 2 — World compile
- The `.eworld` is a real format: manifest + sha256 for every artifact,
  entity/environment/worldstate records, rasters as **declared derivatives**
  (e.g. 120 m from 60 m native, stride stated), previews, source index,
  validation report, known-open flags carried honestly.
- Seasonal states carry hashes consistent across files; consistency edges
  (e.g. flora density → mist, k = 0.15) state their limits: internal
  consistency, not terrain or lore correctness.
- **Overwrite refusal is a feature.** New knowledge compiles a new version
  beside the old; predecessors keep verifying. v1→v2→v3 in Ered Nimrais,
  each preserved.

### Phase 3 — Ecology
- A species record is a small machine: `habitat_rule` (zones, elevation,
  slope, moisture, coast distance), `population_3d` (density, cluster radius,
  instances per cluster, placement, exclusion), seasonal hooks, honesty class.
  Cross rules with rasters; report **computed** areas, never asserted ones.
- ⚠️ **Cluster coherence:** check disc coverage ≤ 100%. Tuning caught three
  mathematically impossible records in Anduin (>200% coverage) and a
  cedar/pine overlap of 9.82% of tile in Ered Nimrais. Fix against render
  evidence; overlaps between canopy layers must be designed, not accidental.
- Forest taste (Scott's ruling): discrete copses and isolated stands where
  landscape permits; riverside flora thick at the bank, thinning with distance
  and elevation gain. Edge species (mallorn, elenor, niphredil) hard-excluded
  from cores where ruled; groves only where ruled, bounds in kilometres.
- **The lock preview is computed, not generated** — dominant-layer map from
  locked parameters over the real DEM. The owner locks from evidence. After
  lock, parameters change only by single-correction pass; area percentages
  may recompute when terrain changes, noted dated (cultivation 3.19% →
  3.17% after eastern erosion: same ruled parameters, area shift only).
- Settlements are **sited by score** (flat, water, flood-safe terrace,
  harbour shelter, cultivation support, corridor spacing), verified cell by
  cell. Established places get EverWell-defined siting, declared; invented
  settlements are labelled invented and renameable by the owner.

### Phase 4 — Imagery
- ⚠️ **Clean prompts:** visual description and motion beats only. No record
  ids, hashes, percentages, labels, phase names, hex codes — generators
  render metadata as on-screen text. All labels live in records, never in
  frames.
- Verify every frame against grounding rules before acceptance: locked flora
  bands, edge-species bounds (mallorn only at Edhellond — checked in all 18
  Ered Nimrais frames), feathered vegetation boundaries (⚠️ preview rasters
  draw straight band edges; frames must not), people small and faceless, no
  text or signage, no film likenesses.
- Deviations are named plainly in the shot record — modern antennas, a
  tractor, an uninvited dog — with regeneration where a rule breaks, and
  honest keeping where it doesn't. The analogue showing through is recorded,
  not hidden.

### Phase 5 — Transit
- Route least-cost over the DEM (slope, wetland, scrub, crossings priced by
  catchment), settlement spine as the road, hosts and harvest scenes as the
  point. Declare the pace model in numbers: moving speed, walking hours,
  rest cadence, ford delays.
- ⚠️ **Estimates die here.** Phase 0 guessed 22–34 days for the musicians;
  the built country honestly cost 63, and 71–72 with the ruled Erech detour.
  Never squeeze the party to fit the estimate. Price detours in kilometres
  and days, return them for ruling, then walk the ruled road.
- Journal every day if ruled so; voices may rotate; songs are original;
  party and settlements invented are declared; canon persons do not appear;
  lore landmarks (the Stone of Erech) are noted with respect, history not
  invented. Bind map, profile, chapters, plates, stage table, colophon.

### Phase 6 — Validation & release
- **Re-derive, don't copy.** Checksums, confluences from saved rasters,
  percentages recomputed, settlements re-sampled on land, frame counts and
  dimensions, journal days and songs counted, route arithmetic from staging
  data. Every claim in the release notes traces to a check.
- Honesty audit as its own pass. Defects found are reported for ruling, not
  silently fixed in canon records (a stale at-lock percentage in a package
  flag stays as compiled history until a correction pass is ruled).
- Bundle with a sha256 manifest for every file; verify after packing; check
  zip integrity. Exclusions declared with reasons and where the excluded
  material remains (raw source tiles, parked history, native rasters).
  Include a light reading pack for phones. **Packing is not distribution.**

### Phase 7 — The Way to Osgiliath: traveller journeys *(Scott, 2026-12-17)*

Scott's commission, in his words: *"I like the idea of using a group of
travellers, or an individual traveller, as a method of exploring the Middle
Earth terrain visually, through images and video, story telling through
journals and stories based on the terrain, the travel, and the characters.
I see the travellers headed from the width and breadth of Middle Earth to
commemorate the reconstruction of Osgiliath, years after the fall of
Sauron. Musicians, craftsmen, veterans of the various battles, artists,
historians, traders and the rest. Each would document their journey, their
history, their hopes, on the Way to Osgiliath, in writing, music, art. Etc.
so let's keep that in mind and add it to a step in our workflow, near the
end so we have all the needed data."*

- **Why near the end:** a traveller's journal is only as honest as the
  country under their feet. Phase 7 consumes locked tiles (Phase 1–3),
  hero imagery discipline (Phase 4), routing/pace precedent (Phase 5 — the
  five hobbit musicians' 72-day transit is the worked example), and
  validated packages (Phase 6). Hero images per tile block, with a traveller
  in frame, are the firstfruits and may be made as tiles lock; full journeys
  wait for contiguous locked country.
- **Traveller archetypes:** musician, craftsman, veteran, artist, historian,
  trader — and the rest: healer, herder, sailor, gardener, messenger, pilgrim.
  Each traveller has a home country, a reason to commemorate, a craft or
  burden they carry, and a documentation form native to them: songs, sketches,
  letters, ledgers, carved tallies, pressed flowers, maps.
- **Era framing, declared:** years after the fall of Sauron, Osgiliath under
  reconstruction — an EverWell-defined framing, labelled as such. Travellers
  are invented; canon persons do not appear as principals; lore landmarks
  are noted with respect, history not invented beyond the frame.
- **Inputs required:** locked tile packages along the route, settlements as
  hosts, flora/fauna records for season and sign, least-cost routing with a
  declared pace model, seasonal world-states, interactive parameter cards
  for weather/hour/insolation scenarios.
- **Outputs:** hero images and video clips at their days, journals in the
  traveller's voice, songs with lyrics, art plates, and a **journey card**
  (traveller, route, season, pace, parameter hashes) so any journey is
  reproducible and forkable — the parameter-card discipline applied to story.
- **Fork discipline for the circle:** anyone's traveller may walk the same
  locked country differently. Canon tiles never move; journeys fork. That is
  the avenue: one Middle Earth, many ways to Osgiliath.
- Companion concept document: `WAY-TO-OSGILIATH.md`.

---

## How the coming instruments plug in (roadmap, not promises)

Scott's approved sequence: **(1) this document + tile archetypes → (2)
L-system plates + fauna registry → (3) interactive .eworld → (4) coverage
campaign.** Circle first throughout.

- **L-system flora creator, coupled to a fractal generator** (Q1/Q3): grammar
  grows structure; fractal detail couples in for foliage/bark. Scope ruled:
  *variations* on the Flora of Middle Earth — size, branch structure, age —
  for realism in placement and **multi-tree scenes**, not only single
  specimens. Plugs into Phase 3 records (the empty `render_asset_ref` slot)
  and Phase 4 composition.
- **Fauna registry** (Q4): expansive, true to Middle Earth and real-world
  data, predators present as lore and reality support. Behaviour, seasonal
  state machines, flora coupling by reference, declared population arithmetic.
  Plugs into Phase 3 and the interactive instrument's hour/season layers.
- **Tile archetypes** (`TILE-ARCHETYPES.md`): the terrain vocabulary —
  DEM signatures, flora/fauna couplings, settlement/transit character — plus
  the GIS tile scheme (uniform tiles, world + projection files, seam
  contracts) that full coverage will use (Q6).
- **Interactive .eworld** (Q7): local tool **and** web face. Coverage, flora
  type, season, hour, weather, insolation as knobs; every custom map carries
  its parameter card and parent hash. Canon master stays locked; variants
  are the user's own Middle Earth — the lock law, socialised.
- **Coverage campaign** (Q6): logical GIS tile sequence, uniform tile size,
  world + projection file per tile; define what's needed, then proceed
  section by section under this workflow, each section a full document as
  done twice.

## Rulings still needed (flagged, not decided)

1. Master extent for full coverage (see `TILE-ARCHETYPES.md` — Third Age map
   extent / ME-DEM project extent as remembered / wider).
2. Uniform tile size adoption (recommendation in `TILE-ARCHETYPES.md`).
3. Long-form manual: write after step 2 instruments exist, so they fold in —
   or commission earlier. (Short form = this document.)
4. Any public release of this document beyond the circle — owner's call per
   artefact, as ever.

*Two countries prove the road works. This document is the signpost; the
walking is yours.*

---

## Update 2026-12-17 — Sharing ruling: circle-only lock removed

Scott ruled, 2026-12-17, in his words: "I have received positive
feedback on our little project, and the lock to just my circle can be
removed, and the project can be shared as public, and utilized by you.
It has performed flawlessly in our little group."

This supersedes the circle-first posture (Q9, 2026-12-16) stated in
this workflow's audience line, roadmap note ("Circle first
throughout"), and open ruling 4 (public release beyond the circle).
From 2026-12-17 the project may be shared publicly and utilized by
Bodhi; it is no longer locked to Scott's circle only. Earlier
circle-first statements stand as dated history; this ruling governs.

Recording only in this pass: nothing was published, shared, or
distributed by this update, and no sharing settings were changed. (The
interactive-eworld Space was already public through Scott's own share
in the Muse UI; that is unchanged.) Phase 6 discipline still applies
to execution: bundles are packed with manifests and declared
exclusions, honesty labels travel with every artefact (analogue never
"recovered", variants labelled), and licence is CC BY-SA 4.0 for
imagery/text/video/lore, MIT for code, per Scott's standing ruling.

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

### Prosperous-times + well-used track guidance (appended 2026-12-18, Tharbad lock)

Scott's Tharbad rulings: cultivation alternatives justified by **climate
and population** under **prosperous times** (fertile vale/marsh-edge,
resettlement population incl. hamlet, drover traffic) may take the looser
band reaching historical frontier low end; grazing richer tier1
population-weighted near larger settlements, intensity also raised along
a **well-used track** corridor (declared corridor grading pass with ford
exclusions + ecology intensity terms), % held exact through breakup.
Settlement populations may be held at ruled totals with track effect
carried by hamlet/intensity/corridor, declared plainly. Correction
lesson: non-monotonic channel beds spill D8 traces early — monotonic
levee slot regrades along alignment, old-channel aggradation BEFORE
slots, entry flank barriers; perched mouth-bar aggradation falsified.

## Update 2026-12-18 — Coastal settlement/trade principle (Scott ruling, standing guidance)

Scott ruled, executing the Andrast lock (ME-R07C03+ME-R08C03):
**settlements more numerous along the coast, more prevalent on
sheltered bays and coves; inland communities mostly near crossroads
or natural resources**. Sea-based food sources, fish ponds and
markets support increased coastal population; grazing is set as
needed to support a prosperous coastal trade and population; the
coast track is prosperous and well maintained, with **tea houses a
day's walk apart** servicing the trade. Standing guidance for
future coastal tiles: score coastal siting by shelter (bay/cove/
lagoon/estuary), landing/market/fish-pond potential and track
access; inland siting by crossroads/resource proximity; declare
sea-food records (sea fish, shellfish, fish ponds) and market/tea-
house nodes with spacing in records; populations EverWell-defined.
First execution: Andrast settlements 8/8 pop 730/710 preview ->
18/17 pop 3,355/3,400 locked, market towns at lagoon/strand,
tea houses day-walk spaced (lock record in coverage cluster).

## Update 2026-12-24 — Dale water-town / graded-track / Dwarven-Dalemen character principle (Scott ruling, standing guidance for Dale/Celduin country)

Scott ruled, executing the Dale lock (ME-R02C11+ME-R03C11), in his
words: "Lock questions: cores; mallorn south tile then north, grove
each; character each tile enriched,; settlements vary from towns
built upon the water, for protection and nostalgia, numerous small
hamlets , villages, mines, logging, boat building, etc,and tracks
from narrow mountain paths to cobbled roads built for heavy traffic
, a blend of the Dwarven and Dalemen character; correction first,
mosaic breakup, compile; next pair."

Standing guidance for Dale / Long Lake / Celduin country and
kindred lake/river trade country where ruled: settlement
composition varies — towns and villages built upon the water
(pile houses and causeways over shallows/river for protection and
nostalgia, declared form with shore points land-verified),
numerous small hamlets and villages, and named economy records
for mines, logging, boat building etc.; tracks are graded from
narrow mountain paths (pack-pony only, to mining/foothill
hamlets) through gravel/timber-causeway/grass tracks to cobbled
roads built for heavy traffic (wagon/barge trade roads with
waystation inns and patrol posts), each segment's grade recorded;
character is a blend of Dwarven (stone bridges, causeway piers,
vaults, yard walls, mine-heads, forges) and Dalemen (timber pile
halls, houses, inns) building. First execution: ME-R02C11
15 settlements pop 5,400 (Dale town 2,800) + ME-R03C11
12 settlements pop 2,600, mallorn grove each 144.0/72.0 km²
EverWell-defined, cultivation 7.50/5.20%, grazing 11.50/10.00%
within extensive 46.00/50.00% (lock record in coverage cluster).
Earlier workflow statements stand as dated history; this ruling
governs Dale/Celduin character where it applies.
