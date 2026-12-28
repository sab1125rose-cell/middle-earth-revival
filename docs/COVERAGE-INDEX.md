# ME-DEM Coverage Index — Adopted Record

**Adopted by Scott, 2026-12-17** ("Adopt the packet as drafted — scale, tiles,
phases, first tiles"), step 4 of the approved expansion sequence. Circle first.
Licence: CC BY-SA 4.0 text/lore, MIT code (Scott's standing ruling).
Companions: `coverage-index.csv` / `.json` (108 tiles, machine-readable),
`coverage-index-map.png` (schematic, labelled — not traced artwork),
`templates/` (sidecar templates), `tiles/` (per-tile packets).

## Adopted definitions

- **Master extent:** Third Age NW map, **2,400×1,800 km** (design scale;
  adopting it fixes interpretive placement of built countries, ±1 tile
  uncertainty declared, never their internals).
- **Tiles:** **200×200 km cores, 240×240 km delivered** (20 km apron),
  **60 m native** (declared 120/240 m derivatives), **108 tiles (12×9)**.
- **Grid:** origin NW corner, x east, y south (raster convention),
  **grid-up = north**; naming `ME-R{row:02d}C{col:02d}`, row-major logical
  GIS sequence. Anduin tentative-north remains labelled inside its tile.
- **Phase order:** done/partial → Gondor/Rohan → Eriador → Misty spine →
  Rhovanion → Mordor/Harad/Rhûn/Forodwaith → sea context. Priority within
  phase: distance radiating from finished country.
- **First tiles:** **ME-R07C07 + ME-R08C07** (Gondor, east of Ered Nimrais)
  to prove seams against finished country. Phase 0 identification only until
  Scott rules on analogues.
- **Anduin:** embedded handling as drafted — recovered 61.5 km heart inside
  core ME-R04C06 when that tile builds; surround declared analogue/invented.

## Counts (from final CSV/JSON, recomputed at adoption)

- Status: **partial 7, pending 88, sea 13** (done 0 full cores — honesty:
  no core is wholly locked yet).
- Phase: done-partial 7, Gondor 4, Rohan 2, Eriador 23, Misty 2,
  Rhovanion 29, east-south 17, invented-north 11, sea context 13.
- Honesty expectation: analogue 66, invented 28, sea 13,
  recovered (sub-tile) 1. Class declared per tile in Phase 0, never
  upgraded silently; new tiles are analogue+declared modification or
  invented, **never "recovered"**.

## Partial-credit tiles

Ered Nimrais–Anfalas (480×300 km built) spans cores **R07–R08 × C04–C06**
(partial: build inside a 600×400 km core block; aprons/context remain).
Anduin Vale recovered sub-tile inside **ME-R04C06**; Mindolluin a separate
recovered fragment. Partial credit is not lock: cores lock tile by tile
under the six-phase workflow; aprons PROVISIONAL until neighbour locks.

## Sidecar convention (per tile, templates in `templates/`)

1. **World file** `.tfw`: six-line GIS form, metres in master grid,
   upper-left pixel centre incl. apron offset.
2. **Projection file** `.prj`: WKT declaring **fictional** tangent-plane CRS
   `ME-MASTER-GRID (fictional, km, origin NW)` — fiction declared in-file;
   no real CRS impersonated. Analogue source CRS + attribution recorded
   separately in tile JSON/ledger (Copernicus attribution travels).
3. **Tile JSON** `.tile.json`: extents, resolutions, honesty class, source +
   attribution, modification ledger, archetype mosaic, neighbours,
   seam-contract status, parent hashes, lock state/date, known-open flags.

## Seam contracts (Phase 6, per neighbour pair)

Elevation continuity · basin hand-off (catchment transferred, confluence
truth preserved) · flora feathering (no straight vegetation boundary on a
tile edge) · archetype continuity (locked core wins, recorded) · coast
continuity (erosion seeded across seams, apron-inclusive).

**First-tile seam neighbours:** R07C07 west = R07C06 (Ered Nimrais partial),
north = R06C07 (Rohan/White Mtns north, pending), east = R07C08, south =
R08C07. R08C07 west = R08C06 (Ered Nimrais partial), south = R09C07,
east = R08C08, north = R07C07. The western seams are the proof seams;
see tile identification packets for measurement plan.

## Campaign definition

Per tile full six-phase document (`MIDDLE-EARTH-REVIVAL-WORKFLOW.md`);
tiles may cluster into country sections, cores lock tile by tile.
"Complete coverage" certifies every core locked, seams passing, honesty
declared, index as single source of truth, interactive .eworld rendering
any tile at canon baseline. It does not certify Tolkien's intent or
recovered truth beyond Anduin/Mindolluin. Effort: multi-season, stated plainly.


## Update 2026-12-17 — first cluster terrain-built

ME-R07C07 + ME-R08C07 Phase 1 terrain built as cluster (Taurus/Cilician continuity), seam proof measured (elevation PASS post-feather, basin hand-off PARTIAL), cores not locked. Record: `tiles/cluster-R07C07-R08C07/01-terrain/TERRAIN-RECORD.md`. Status counts now: partial 7, terrain-built 2, pending 86, sea 13.

## Update 2026-12-17 — first cluster ecology preview (Track A rulings)

Scott's rulings executed: Minas Tirith held east (R07C08, NOT sited in
R07C07); Dol Amroth west-peninsula siting; orchard grammar batch yes
(separate track, referenced as pending grammar); y1404 basin hand-off
enforced (pass C10, cluster-side incision, no stream burning) with
over-transfer deviation declared plainly (merged seam-band accumulation
104 → 25,023 km² vs Ered-edge 7,267 km²; comparable partial transfer not
achievable cluster-side only — lock question); garden cultivation % to be
ruled at lock (computed candidate band elev<200 m slope<7°: R07C07 12.46%,
R08C07 20.88% of delivered, vs earlier estimate 12.5/20.2; alternatives in
flora DBs). Phase 2/3 ecology DBs, settlements and dominant-layer lock
previews per tile + cluster in `tiles/ME-R07C07/03-ecology/`,
`tiles/ME-R08C07/03-ecology/`, `tiles/cluster-R07C07-R08C07/03-ecology/`.
Mallorn hard exclusion continues. **Cores NOT locked; no package compile.**
Status counts now: partial 7, ecology-preview 2, pending 86, sea 13.

## Update 2026-12-17 — first cluster LOCKED / COMPILED (Scott lock rulings)

Scott's lock rulings executed: flora locked as previewed (ME-R07C07 21
records, cultivation adopted **12.46%** of delivered; ME-R08C07 19 records,
**20.88%**; mallorn hard-excluded in both), settlements locked as sited
(9 + 8, Dol Amroth west peninsula), orchard batch accepted, Minas Tirith
held east in R07C08. Packages compiled:
`tiles/ME-R07C07/02-worldforge/ME-R07C07-v1.eworld/` (33 artifacts +
manifest, 49.0 MB) and `tiles/ME-R08C07/02-worldforge/ME-R08C07-v1.eworld/`
(33 artifacts + manifest, 45.8 MB), format_version eworld/1.0, delivered
240×240 km @60 m native with declared stride-2 @120 m package rasters,
verbatim locked flora/fauna ENTITY blocks, 4 seasonal world states with
hooks from the locked DBs (hashes consistent across manifest /
worldstates / memory), seam/basin correction record, sidecars.
Compile/verify scripts beside each package (`compile_v1.py` refuses
overwrite without `--force`; `verify_v1.py` independent — all checks pass,
including locked Ered Nimrais manifests v1 27/27, v2 29/29, v3 30/30
re-verified read-only; locked Ered, ecology parameters and terrain
unaltered).

Terrain basis is post-C11: basin seam-band 4,755.3 km² vs target
7,267.3 km² (−34.6%, aim ±25% not reached, declared), mouth 10,580.4 km²,
Edhellond box-max 43,675.6 km² (84% of pre-flip), named rivers unchanged,
seam tolerances pass; works scale (spillway gorge + levees) declared.
Known-open, carried in both packages: Minas Tirith held east; warp seam
lesson (pre-feather overlap median 120.3 m / p95 1,017.9 m, feather
streaks west); ~150.5 m plateau band artefact; basin residual shortfall
+ works scale; Ered v4 fold-in pending a separate Scott ruling (derivative
in coverage space only, v3 canon unchanged); aprons provisional until
neighbour cores lock. **Interactive .eworld country list / web face not
rebuilt at compile — follow-up pending** (these tiles are not yet in the
interactive country list).

**Status counts now (recomputed from CSV/JSON): locked/compiled 2,
partial 7, pending 86, sea 13** (108 total; ecology-preview 0).

## Update 2026-12-17 — basin correction accepted; R07C08+R08C08 identification

Scott accepted the C11 basin correction as carried known-open (seam-band
4,755.3 vs 7,267.3 km², −34.6% residual; works scale declared; Ered v4
fold-in still a separate future ruling) and commissioned identification
of ME-R07C08 next. Phase 0 packets written for ME-R07C08 (Minas Tirith /
Pelennor / Anduin bend; Mindolluin canon 3,188 m; recovered-fragment
embedding flagged as ruling) and its Gondor-phase southern pair ME-R08C08
(Lebennin east / Pelargir / Ethir Anduin delta) as a cluster-efficiency
proposal. Analogue candidates ranked with live Copernicus GLO-30
feasibility (HEAD 200): Taurus/Euphrates continuity recommended vs Danube
/ Po character. No terrain build until Scott rules. **Status counts now:
locked/compiled 2, partial 7, identification 2, pending 84, sea 13**
(108 total).

## Update 2026-12-17 — Gondor C08 cluster terrain-built (Scott rulings)

Scott's rulings executed: Taurus continuity, cluster pair ME-R07C08+ME-R08C08
cores locking separately, Minas Tirith west-third spur, **canon geography
first** from Tolkien artwork/descriptions general structure (structure his,
terrain analogue + declared modification). Mindolluin reference-only
analogue massif summit 3,188.0 m exact (recovered fragment NOT embedded),
Pelennor manufactured plain + Rammas rim, Anduin both banks in-tile,
Pelargir west bank above Ethir Anduin delta (declared invented pattern +
islets), Erui/Sirith/North Tributary confluences true in computed flow
(trace + junction accumulation), coast erosion seed 20261217 family
phase-continuous. Seam west: pre-blend overlap median 275.0 m / p95 642.6 m
reported plainly, post-feather 0/0 locked side wins x1380–1420, feather
1420–1446; basin hand-off PARTIAL, Anduin catchment PARTIAL until R06C08.
Anduin bed below 0 only in delta distributaries/mouths (declared
interpretation). Locked ME-R07C07/R08C07 v1 manifests re-verified 33/33
each, untouched. Record:
`tiles/cluster-R07C08-R08C08/01-terrain/TERRAIN-RECORD.md`.
**Ecology NOT done; cores NOT locked.** Status counts now (recomputed from
CSV/JSON): {'sea': 13, 'pending': 84, 'partial': 7, 'locked/compiled': 2, 'terrain-built': 2} (108 total).

## Update 2026-12-17 — Gondor C08 cluster ecology preview (NOT LOCKED)

Phase 2/3 ecology DBs, settlements and dominant-layer lock previews per tile + cluster in `tiles/ME-R07C08/03-ecology/`, `tiles/ME-R08C08/03-ecology/`, `tiles/cluster-R07C08-R08C08/03-ecology/` (build: `tiles/cluster-R07C08-R08C08/build_ecology.py`). Flora 24 (R07C08) / 18 (R08C08) records, fauna 29 / 28, settlements 13 / 11 (Minas Tirith west-third spur with White Tree settlement record; Pelargir west bank; Osgiliath/Ithilien provisional context, not counted). Mallorn hard exclusion continues. Cultivation raw band 27.55% / 45.03% of delivered at 240 m (terrain report 27.55% / 44.99% at 60 m), ecology candidate (channel core, saltmarsh core, east-bank Ithilien fringe excluded) 24.31% / 36.48%, partitioned garden/orchard/vineyard/grain; % Scott's ruling at lock. Sea R08C08 42.1% of delivered. Flora feathering west seam measured in cluster habitat-stats.json (no straight boundary constructed). **Cores NOT locked; no package compile.** Status counts now (recomputed from CSV/JSON): {'sea': 13, 'pending': 84, 'partial': 7, 'locked/compiled': 2, 'ecology-preview': 2} (108 total).

## Update 2026-12-17 — C08 pair locked/compiled (Scott's lock rulings)

Scott ruled: flora lock as previewed per core separately (ME-R07C08 24 / ME-R08C08 18 records, mallorn excluded area 0, Ithilien provisional excluded from lock claim); cultivation ecology candidate adopted (24.31% / 36.48% of delivered); garden>grain townland intensity accepted in R07C08; settlements as sited (13/11, provisional excluded); mosaic breakup pass before compile; fauna as previewed (29/28). Breakup (declared seeded script `tiles/cluster-R07C08-R08C08/mosaic_breakup.py`, ecology-side only, no terrain change, pre-pass parked hash-verified): garden ellipse fractured with inholdings, gallery bars segmented/gapped, delta reedbed donuts filled/fragmented, east-bank wall softened; cultivation held exact (24.3103% / 36.4827%), counts unchanged, residual segmented gallery dashes along straight enforcement channels declared. Packages compiled + independently verified ALL CHECKS PASS: ME-R07C08-v1.eworld (33 artifacts + manifest, 48.0 MB) and ME-R08C08-v1.eworld (33 artifacts + manifest, 47.0 MB) in each tile's `02-worldforge/`; locked C07 neighbours and Ered Nimrais v1/v2/v3 manifests re-verified untouched. Known-open carried: Anduin bed deviation, catchment partial until upstream locks, Mindolluin reference-only, basin hand-off partial, aprons provisional, analogue honesty never recovered. **Status counts now (recomputed from CSV/JSON): locked/compiled 4, partial 7, pending 84, sea 13** (108 total). Gondor phase (4 tiles) complete. Next proposal for Scott's ruling only: Rohan phase tiles per index.

## Update 2026-12-17 — Rohan pair identification

Scott commissioned Rohan identification. Phase 0 packets written for
ME-R06C06 (Westfold/Edoras approaches, Snowbourn, White Mountains north
face) and ME-R06C07 (Eastfold, Entwash, Fangorn/Emyn Muil context aprons
PROVISIONAL), canon geography first. Analogue candidates ranked with live
Copernicus GLO-30 feasibility (HEAD 200): Anatolian plateau continuity
north of Taurus window recommended vs Pontic steppe / pampas character.
Flagged: twelve archetypes lack a grassland archetype — archetype 13
"Grassland sea" extension proposed. No terrain build until Scott rules.
**Status counts now: locked/compiled 4, partial 7, identification 2,
pending 82, sea 13** (108 total).

## Update 2026-12-17 — Rohan pair terrain-built (Scott adopted recommendations)

Scott adopted the Rohan recommendations: Anatolian plateau continuity,
cluster pair ME-R06C06+R06C07 cores locking separately, Edoras south-central
foothill hill (1105,1143; summit 635.4 m), **canon geography first**
(structure Tolkien's, terrain analogue + declared modification), archetype
13 Grassland sea, Entwash full river with Snowbourn confluence enforced
in-DEM (true in computed flow), Fangorn provisional eaves, grazing-dominant,
Helm's Deep western vale in-core (declared interpretation). Phase 1 terrain
built as cluster x980–1420, y980–1220 @60 m; source window extended north
(N39–N40 downloaded, N38 overlap sha256-identical to locked/Ered raw).
Seam south: pre-blend overlap median 128.2 m / p95 601.5 m reported plainly,
post-feather 0/0 PASS; basin hand-off PARTIAL (25 merged120 crossings,
large built/locked north-edge catchments enter Rohan as context channels);
archetype agreement 1.0; flora feathering deferred ecology. Locked
R07C07/R08C07/R07C08/R08C08 + Ered v1/v2/v3 manifests re-verified untouched.
Record: `tiles/cluster-R06C06-R06C07/01-terrain/TERRAIN-RECORD.md`.
**Ecology NOT done; cores NOT locked.** Status counts now (recomputed from
CSV/JSON, minimal status edit by terrain track): locked/compiled 4,
partial 7, terrain-built 2, pending 82, sea 13 (108 total).

## Update 2026-12-17 — Rohan cluster ecology preview (NOT LOCKED)

Phase 2/3 ecology DBs, settlements and dominant-layer lock previews per tile + cluster in `tiles/ME-R06C06/03-ecology/`, `tiles/ME-R06C07/03-ecology/`, `tiles/cluster-R06C06-R06C07/03-ecology/` (build: `tiles/cluster-R06C06-R06C07/build_ecology.py`). Flora 18 / 18 records, fauna 25 / 30, settlements 14 / 12 (Edoras south-central hill, Aldburg terrace, Helm's Deep in-core west declared interpretation; Fangorn eaves + Ent PROVISIONAL excluded from lock claim; Isengard/Wold/Emyn Muil context not counted). Mallorn hard exclusion area 0; mearas presence-only, no arithmetic; simbelmynë settlement-scale at Edoras mounds. Grazing-dominant archetype 13: managed grazing candidate 49.26% / 45.89% of delivered, cultivation fold-townland candidate 5.32% / 4.12% (raw terrain band ~52% upper bound only); alternatives + horse arithmetic scenarios in cluster habitat-stats.json; % Scott's ruling at lock. Flora feathering south seams sampled in habitat-stats.json (no straight boundary constructed; seam elevation PASS post-feather / pre FAIL and basin PARTIAL carried from terrain). Locked neighbours manifest-verified untouched. **Cores NOT locked; no package compile.** Status counts now (recomputed from CSV/JSON): {'sea': 13, 'pending': 82, 'partial': 7, 'ecology-preview': 2, 'locked/compiled': 4} (108 total).

## Update 2026-12-17 — Rohan pair locked/compiled (Scott's lock rulings)

Scott ruled: flora lock per core (ME-R06C06 18 / ME-R06C07 18 records,
mallorn excluded area 0, Fangorn provisional excluded in C07); grazing
candidate delivered adopted (49.26% / 45.89% of delivered); cultivation
adopted (5.32% / 4.12%); horse mid density frame adopted (0.03 head/ha,
0.40 coverage; ~34,049 C06 / 31,719 C07 head upper frame); settlements as
sited (14/12, incl. Helm's Deep in-core-west declared interpretation,
provisional excluded); fauna 25/30, mearas presence-only; mosaic breakup
before compile as Gondor C08 precedent. Cattle/sheep share was unspecified
in the ecology records (checked: only "split ruled at lock"), so horses
50 / cattle 30 / sheep 20 of the frame is EverWell-defined,
assistant-declared pending Scott correction — C06 horses 17,024 / cattle
10,215 / sheep 6,810; C07 horses 15,859 / cattle 9,516 / sheep 6,344
(sheep = livestock-unit-equivalent head, kept simple as declared).
Breakup (declared seeded script `tiles/cluster-R06C06-R06C07/mosaic_breakup.py`,
ecology-side only, no terrain change, pre-pass parked hash-verified):
meadow amoeba blobs broken up, Entwash marsh donuts filled/fragmented and
uniform band varied, speckled townlands fractured with inholdings,
Edoras/Aldburg pale hill discs given seeded juniper/oak ecology tint, arc
foothill edge softened; grazing and cultivation held exact by cell
compensation (49.2609% / 45.8900% and 5.3244% / 4.1245%), flora areas
exact except turf −0.4 km² C07 declared, residual hill-disc regularity and
foothill arc readability declared. Packages compiled + independently
verified ALL CHECKS PASS: ME-R06C06-v1.eworld (33 artifacts + manifest,
46.8 MB) and ME-R06C07-v1.eworld (33 artifacts + manifest, 47.3 MB) in
each tile's `02-worldforge/`; locked R07C07/R08C07/R07C08/R08C08 neighbours
33/33 each and Ered Nimrais v1/v2/v3 manifests re-verified untouched.
Known-open carried: basin hand-off partial, catchment partial, Fangorn
provisional, Helm's Deep interpretation, Edoras distances, manufactured
plain ponding / unlabelled land, analogue never recovered, cattle/sheep
split assistant-declared pending correction, aprons provisional.
**Status counts now (recomputed from CSV/JSON): locked/compiled 6,
partial 7, pending 82, sea 13** (108 total). Rohan phase complete. Next
proposal for Scott's ruling only: Eriador phase tiles per index.

## Update 2026-12-17 — Eriador entry pair identification

Scott chose Eriador entry via Gap of Rohan + Dunland pair. Phase 0 packets
written for ME-R06C05 (Gap of Rohan, Isengard/Orthanc siting options,
Methedras, Isen/Adorn confluence) and ME-R05C05 (Dunland hills, Enedwaith
approach, Greyflood/Tharbad context), canon geography first. Analogue
candidates ranked with live Copernicus GLO-30 feasibility (HEAD 200):
Anatolian continuity west/north recommended vs Balkan / Scottish Highlands
character. East seam vs locked ME-R06C06, south vs Ered Nimrais partial.
No terrain build until Scott rules. **Status counts now: locked/compiled
6, partial 7, identification 2, pending 80, sea 13** (108 total).

## Update 2026-12-17 — Eriador entry pair terrain-built (Scott adopted rulings)

Scott adopted: Anatolian continuity analogue, cluster pair
ME-R06C05+ME-R05C05 cores locking separately, Isengard north-central
in-core (ring plain x880–920 y1010–1050, tended gardens/works baseline,
ruin scenario variant), **canon geography first** (structure Tolkien's,
terrain analogue + declared modification), Tharbad north-edge PROVISIONAL
context, emptiness framing Dunland, corridor-small grazing/cultivation %
at lock. Phase 1 terrain built as cluster x780–1020, y780–1220 @60 m;
source window extended west/north (E030–E033 × N38–N42; overlap
N38–N40 E032–E033 sha256-identical to locked Rohan raw; N42 E030–E032
absent Black Sea source tiles, nodata declared). Methedras peak box
3,020 m, Gap road saddle max 430.4 m, Isen/Adorn confluence (850,1132)
true in computed flow, Isen continuity across internal seam true.
Seams: east vs locked ME-R06C06 pre-blend median 78.3 m / p95 364.5 m,
south vs Ered partial pre 142.2 / 606.9 m, both post-feather 0/0 PASS;
basin hand-off PARTIAL (11 east + 10 south + 16 internal merged120
crossings >25 km²); archetype agreement 1.0; flora feathering deferred
ecology; coast n/a declared. Locked Rohan/Gondor tiles + Ered v1/v2/v3
manifests re-verified untouched. Record:
`tiles/cluster-R06C05-R05C05/01-terrain/TERRAIN-RECORD.md`.
**Ecology NOT done; cores NOT locked; no package compile.** Status counts
now (recomputed from CSV/JSON): locked/compiled 6, partial 7,
terrain-built 2, pending 80, sea 13 (108 total).

## Update 2026-12-17 — Eriador entry pair ecology-preview (Scott rulings)

Phase 2/3 ecology DBs, settlements and dominant-layer lock previews per
tile + cluster in `tiles/ME-R06C05/03-ecology/`, `tiles/ME-R05C05/03-ecology/`,
`tiles/cluster-R06C05-R05C05/03-ecology/` (build:
`tiles/cluster-R06C05-R05C05/03-ecology/build_ecology.py`). Flora 21 / 20
records, fauna 24 / 25, settlements 10 / 10 (Isengard north-central ring
tended gardens/works baseline, ruin variant; Tharbad north-edge + Fangorn
eaves PROVISIONAL excluded from lock claim, not counted; no great city
R05C05 declared). Mallorn hard exclusion area 0 both; wolf/warg present not
softened, crebain + wild-horse presence-only, horse east fringe only.
Corridor-small: managed grazing candidate 10.78% / 11.51% of delivered,
cultivation candidate 3.20% / 2.77% (raw terrain band upper bound only);
tighter/looser alternatives + livestock arithmetic in cluster
habitat-stats.json; % Scott's ruling at lock. Flora feathering east/south/
internal measured in habitat-stats.json (no straight seam boundary
constructed). Neighbours untouched (no writes outside cluster/tile folders
+ index). **Cores NOT locked; no package compile.** Status counts now
(recomputed from CSV/JSON): {'sea': 13, 'pending': 80, 'partial': 7, 'ecology-preview': 2, 'locked/compiled': 6} (108 total).

## Update 2026-12-17 — Eriador entry pair locked/compiled (Scott's lock rulings)

Scott ruled: cultivation loose-townland adopted (ME-R06C05 **4.53%** /
ME-R05C05 **3.83%** of delivered; historical evidence packet
`tiles/cluster-R06C05-R05C05/HISTORICAL-LANDUSE-EVIDENCE.md`); flora lock
per core as previewed (21/20 records, mallorn excluded area 0, Fangorn
provisional excluded); managed grazing overlay kept (10.78% / 11.51%) +
extensive range second tier declared (62.84% / 71.69%); settlements as
sited 10/10 (Isengard tended gardens/works baseline, ruin variant;
Tharbad provisional excluded); fauna 24/25 as previewed, livestock split
as previewed assistant-declared, density relabelled lightly-stocked
frontier; mosaic breakup before compile per precedent. Breakup (declared
seeded pass in cluster `03-ecology/build_ecology.py`, ecology-side only,
no terrain change, pre-adjust previews/stats/DBs parked hash-verified in
`pre-lock-adjustment/` folders): mere discs irregularised/fragmented,
straight gallery/tributary corridors segmented/gapped, Isengard ring
disc mosaicked/edge-softened, smooth Dunland/Enedwaith plain broken by
seeded heath/meadow/oak patches, townland inholdings fractured; ruled
cultivation/managed grazing/extensive range % held exact by per-zone
cell compensation (extensive compensation fringe + fallow-aftermath/
gallery-edge overlap declared in habitat-stats); residual Methedras
capsule, ring circle readability, heath amoeba blobs, mere water scraps
and tributary dashes declared. Packages compiled + independently
verified ALL CHECKS PASS (100/100): ME-R06C05-v1.eworld (33 artifacts +
manifest, 47.7 MB) and ME-R05C05-v1.eworld (33 artifacts + manifest,
48.2 MB) in each tile's `02-worldforge/`; locked Gondor/Rohan neighbours
33/33 each and Ered Nimrais v1/v2/v3 manifests re-verified untouched.
Known-open carried: basin hand-off partial, Fangorn/Tharbad provisional,
nodata north edge, analogue never recovered, livestock split
assistant-declared, aprons provisional. **Status counts now (recomputed
from CSV/JSON): locked/compiled 8, partial 7, pending 80, sea 13**
(108 total). Next proposal for Scott's ruling only (radiating north/west
per index priority): ME-R04C05 + ME-R04C04 north pair (Eriador/Shire/
Lindon per index; Tharbad locks in R04C05, Greyflood continuity), or
west pair ME-R05C04 + ME-R06C04 (Enedwaith/Isen-to-coast).

## Update 2026-12-17 — Sharing ruling: circle-only lock removed

Scott ruled, 2026-12-17, in his words: "I have received positive
feedback on our little project, and the lock to just my circle can be
removed, and the project can be shared as public, and utilized by you.
It has performed flawlessly in our little group."

This supersedes the "Circle first" note in this index's adopted-record
header (and Q9, 2026-12-16). The coverage campaign and the wider
ME-DEM revival project may be shared publicly and utilized by Bodhi;
no longer locked to Scott's circle only. Tile statuses, counts, and
known-open flags are unchanged by this ruling. Recording only in this
pass: nothing was published, shared, or distributed by this update,
and no sharing settings were changed (the interactive-eworld Space
was already public through Scott's own Muse UI share; unchanged).
Licence as in the header: CC BY-SA 4.0 text/lore, MIT code.

## Update 2026-12-17 — centre-spine cluster R05C06+R05C07 terrain + ecology-preview (Scott ruling)

Scott ruled centre-outward, multi-contact first, smooth blending.
Selection verified: R05C06 3 completed contacts (N R04C06 partial, S
R06C06 + W R05C05 locked) highest pending; pair R05C07 (S R06C07 locked)
total 4 + internal seam. Identification: R05C07 index shorthand declared
differing — in-core Lothlórien/Fangorn/Gladden fringe/Wold, Anduin stem
east of cluster declared interpretation. Analogue Anatolian/Pontic
continuity north (overlap raw sha256 match all 9 vs locked clusters; new
rows downloaded; N42 E032/E036/E037 absent Black Sea declared) — no new
analogue, no stop. Terrain G1–G14: spine Caradhras box 3096.3 m /
Redhorn track max 2406.7 m / Celebdil 2916.5 m, cap 3120 honouring
Mindolluin 3188; Dimrill/Mirrormere, Celebrant 259.8 km + Nimrodel
confluence TRUE, Entwash head joining locked channel TRUE (crosses y1000
x1329.5, box acc 4,276.4 km²), Gladden east exit TRUE; G6b divide regrade
after flow falsification, no burning. Seams: west/south locked overlap
post-feather 0/0 PASS (pre 266.6/1461.1 and 147.9/432.4 m plain), internal
PASS, basin hand-off PARTIAL (74 merged120 crossings listed), **north vs
partial R04C06 not measurable — no master-grid raster, declared**.
Ecology preview: flora 22/18, fauna 23/25 (Ent/Huorn presence-only),
settlements 10/10 provisional excluded, cultivation candidate
1.46%/1.90% delivered (looser 2.84/3.40 alternatives, historical
forest/mountain-realm framing), managed grazing 4.73%/3.80% within
extensive 55.07%/48.38%, **mallorn R05C07 polygon 4,619.9 km² core
(11.55% core), R05C06 area 0**. Heroes per tile with traveller
(Dimrill craftsman, Lothlórien gardener), deviations in HERO-RECORDS.
Locked neighbours + Ered manifests re-verified untouched. **Cores NOT
locked; no compile.** Records:
`tiles/cluster-R05C06-R05C07/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R05C06-R05C07/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered there). **Status counts: locked/compiled 8,
partial 7, ecology-preview 2, pending 78, sea 13** (108 total).

## Update 2026-12-17 — centre-spine pair locked/compiled (Scott's lock rulings)

Scott ruled: flora per core (ME-R05C06 22 / ME-R05C07 18 records);
cultivation candidate adopted (1.46% / 1.90% of delivered); grazing
two-tier (managed tier 1 4.73% / 3.80% within extensive range tier 2
55.07% / 48.38%); settlements 10/10 as sited, provisional excluded
(Anduin east, Gladden main, Moria interior, Ent houses not sited);
fauna 23/25, Ent/Huorn/crebain presence-only; mallorn polygon accepted
(R05C07 4,619.9 km² core, 11.55% core, hard exclusion outside polygon;
R05C06 area 0); mosaic breakup before compile; terrain interpretations
known-open, no correction. Breakup (declared seeded script
`tiles/cluster-R05C06-R05C07/mosaic_breakup.py`, ecology-side only, no
terrain change, pre-pass parked hash-verified, west/south locked-overlap
strips held fixed): exact per-stratum reselection + seeded dominant
swaps; ruled cultivation/grazing tiers/mallorn held exact delivered and
core (1.4612%/1.9000%, 4.7346%/3.8000% within 55.0721%/48.3768%,
mallorn 0 / 4,619.9 km²); mallorn-dominant speckle components 256→0,
turf largest share 0.380→0.248, gallery straight-run cells 6,173→4,599;
residual Dimrill bench block, west feather stripes, Gladden band/mere
discs, spine capsule declared. Packages compiled + independently
verified ALL CHECKS PASS (108/108): ME-R05C06-v1.eworld (33 artifacts +
manifest, 48.5 MB) and ME-R05C07-v1.eworld (33 artifacts + manifest,
47.3 MB) in each tile's `02-worldforge/`; locked neighbours (8 packages)
33/33 each and Ered Nimrais v1/v2/v3 manifests re-verified untouched.
Known-open carried: Anduin main stem east of cluster, Sirannon/Glanduin
west drainage not built, north seam vs partial R04C06 unmeasurable,
basin hand-off partial, analogue never recovered, livestock split
40/50/10 assistant-declared as previewed, aprons provisional.
**Status counts now (recomputed from CSV/JSON): locked/compiled 10,
partial 7, pending 78, sea 13** (108 total; ecology-preview 0).

## Update 2026-12-17 — Anduin bend pair R05C08+R06C08 ecology-preview (Scott-chosen, NOT LOCKED)

Scott-chosen pair built full cycle through ecology preview + heroes, no
lock/compile. Identification: index shorthand declared differing —
R05C08 Anduin bend/Gladden+Celebrant+Limlight mouths/south Mirkwood/
Dead Marshes north/Nen Hithoel north; R06C08 Emyn Muil/Rauros/Tol
Brandir/Amon Hen+Lhaw/Entwash mouth/Dead Marshes/Brown Lands.
Analogue Anatolian/Pontic continuity east (overlap raw sha256 match
7/7 locked, 10 downloaded, N42 E037-E039 Black Sea absent) — no new
analogue. Terrain H1-H14, Anduin stem + Entwash confluence TRUE in
computed flow into locked R07C08/R06C07 (catchment-partial flags
partially retired west/south, north/east partial remains declared);
Dead Marshes confluence true after divide regrade; EntwashTrib/
Ithilien exact-cell false declared. Seams west/south post-feather
0/0 locked wins (pre 175.7/1058.0 and 310.2/1070.4 m plain), south
feather p95 cliff declared, internal PASS, basin PARTIAL.
Ecology flora 18/19, fauna 25/26, settlements 10/10, mallorn 0 both,
cultivation candidate 1.87%/2.20%, managed grazing 5.50%/6.52%
within extensive 57.72%/72.55%, presence-only crebain/marsh-lights.
Heroes per tile traveller in frame, contact sheet 14. Locked
neighbours 10 packages 33/33 + Ered v1/v2/v3 untouched.
Records: `tiles/cluster-R05C08-R06C08/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R05C08-R06C08/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered). **Status counts: locked/compiled 10,
partial 7, ecology-preview 2, pending 76, sea 13** (108 total).

## Update 2026-12-17 — Anduin bend pair R05C08+R06C08 LOCKED/COMPILED (Scott lock rulings)

Scott ruled: flora lock per core (18/19, mallorn 0); cultivation alternatives
interpreted **LOOSER 3.51%/4.00% delivered exact** given settlement increase
(interpretation declared in lock record); grazing two-tier managed
5.50%/6.52% within extensive 57.72%/72.55% exact; settlements **increased
average size + occurrence of villages/market towns by proximity to water,
crossroads, routes to passes or ports** — 16/16 locked (2 market towns +
6-7 villages each), population figures EverWell-defined declared
(9,475 / 9,455), provisional 3+3 excluded; fauna 25/26 crebain/marsh-lights/
eagle presence-only; mosaic breakup seeded ecology-side, ruled % exact,
fixed locked-overlap strips; **terrain SINGLE correction pass** C1-C3
before lock (south feather cliff regrade + Anduin/Ithilien/EntwashTrib
realignment carves, no burning, locked overlaps byte-identical): feather
gradient p95 **689.5→2.1 m** (max 141.2 m channel-bank residual declared),
Anduin stem + Entwash confluence TRUE held, EntwashTrib + IthilienStream
exact-cell FALSE→TRUE, all confluences TRUE; catchment wording corrected —
**partial retirement: west/south built+computed, north/east partial**.
Packages compiled + independently verified **ALL CHECKS PASS 118/118**:
ME-R05C08-v1.eworld (33 artifacts + manifest, 47.5 MB) and
ME-R06C08-v1.eworld (33 + manifest, 49.2 MB) in each tile's
`02-worldforge/`; locked neighbours 10 packages 33/33 each and Ered
Nimrais v1/v2/v3 untouched. Known-open carried: Limlight lower only,
portage 937 m artefact, Tol Brandir reading, catchment/basin partial
north/east, correction residual + gorge works scale, analogue never
recovered, livestock split + population declared, aprons provisional,
interactive country list follow-up. Record:
`tiles/cluster-R05C08-R06C08/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts now (recomputed CSV/JSON): locked/compiled 12, partial 7,
pending 76, sea 13** (108 total; ecology-preview 0).

Next multi-contact pair proposal (centre-out arithmetic, proposal only,
Scott's ruling): pending tiles with most completed contacts = 2
(ME-R06C04, ME-R04C07, ME-R04C05); adjacent pending pairs totalling 3
contacts + internal seam: **ME-R04C07+ME-R04C08** (R04C07 S locked R05C07 +
W partial R04C06; R04C08 S locked R05C08; priority-km sum 200+400=600) vs
ME-R05C04+ME-R06C04 (E locked R05C05/R06C05 + S partial R07C04; sum
447+361=808). Centre-out + lower priority sum proposes **R04C07+R04C08**
(Rhovanion/Mirkwood north + Anduin inflow, retiring north catchment
partial of R05C08) first; west Enedwaith pair named alternative.

## Update 2026-12-17 — Rhovanion pair R04C07+R04C08 ecology-preview (Scott-chosen, NOT LOCKED)

Scott-chosen pair built full cycle through ecology preview + heroes, no
lock/compile. Identification: index shorthand declared differing —
R04C07 upper Gladden/Gladden Fields west/Wold/Misty foothills west
fringe; R04C08 Anduin inflow/Gladden Fields east/Mirkwood central-south
fringe/Brown Lands north fringe; Dale/Erebor far context only.
Analogue Anatolian/Pontic continuity north (overlap raw sha256 match
2/2 locked, 7 downloaded, 9 Black Sea absent; **nodata 93.98% declared
— weakest analogue texture yet, base shaping carries country**) — no
new analogue. Terrain I1-I13, Anduin stem + Gladden to locked exit TRUE
in computed flow south into locked R05C07/R05C08 (**R05C08 north
catchment partial further retired; partial moves north/east**);
Rhovanion/Mirkwood stream confluences TRUE, GladdenTrib/Foothill
exact-cell FALSE + MirkwoodSouthHead east exit declared after I13
regrade. Seams south post-feather 0/0 locked wins (pre 93.4/613.7 m
plain, feather max 892.6 m at locked cliff column declared), internal
PASS, west vs partial R04C06 not measurable declared, basin PARTIAL.
Ecology flora 19/20, fauna 29/30, settlements 16/16 proximity-scored
population 7,415/8,180 EverWell-defined, mallorn 0 both, cultivation
candidate 3.20%/2.66%, managed grazing 8.00%/6.06% within extensive
73.50%/60.31%, presence-only crebain/eagle/great-spider. Heroes per
tile traveller in frame, contact sheet 16. Locked neighbours 12
packages 33/33 + Ered v1/v2/v3 untouched. Records:
`tiles/cluster-R04C07-R04C08/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R04C07-R04C08/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered). **Status counts: locked/compiled 12,
partial 7, ecology-preview 2, pending 74, sea 13** (108 total).

## Update 2026-12-17 — Rhovanion pair R04C07+R04C08 LOCKED/COMPILED (Scott lock rulings)

Scott's lock rulings executed, terrain correction FIRST: merged
multiple live-verified Copernicus GLO-30 donor candidates (20 HEAD
checked, 8 tiles / 4 landscapes: Pontic interior, Anatolian plateau,
Rhodope, Danube plain + central Anatolia; MD5=ETag) as J1–J4 donor
high-pass texture — nodata 93.98% → donor-dominant **71.17%** of
cluster; river beds, settlement elevations and locked south overlap
unchanged exactly; hydrology re-proof verdicts all held (Anduin +
Gladden TRUE south, 3 confluences TRUE, GladdenTrib/Foothill
exact-cell FALSE + MirkwoodSouthHead east exit known-open, catchment
further partial retirement wording). Ecology locked as previewed:
flora 19/20 mallorn 0, fauna 29/30 presence-only, cultivation
**3.20%/2.66%**, grazing managed **8.00%/6.06%** within extensive
**73.50%/60.31%** exact after seeded mosaic breakup. Settlements as
previewed **plus Mirkwood woodland populations**: R04C08 +6 woodland
records +1,650 pop → **22 settlements pop 9,830**; R04C07 no fringe,
**16 pop 7,415** EverWell-defined. Packages compiled + independently
verified ALL CHECKS PASS: `tiles/ME-R04C07/02-worldforge/ME-R04C07-v1.eworld`
(33 artifacts + manifest, 49.3 MB) and
`tiles/ME-R04C08/02-worldforge/ME-R04C08-v1.eworld` (33 + manifest,
48.7 MB); refuse-overwrite tested; locked neighbours 12 packages
33/33 each and Ered v1 27/27 v2 29/29 v3 30/30 untouched. Records:
`tiles/cluster-R04C07-R04C08/03-ecology/ECOLOGY-LOCK-RECORD.md`,
terrain record J1–J4 section. **Status counts now (recomputed
CSV/JSON): locked/compiled 14, partial 7, pending 74, sea 13**
(108 total; ecology-preview 0).

Next pair proposal (centre-out multi-contact arithmetic, proposal
only, Scott's ruling): highest-contact adjacent pending pair =
**ME-R05C04+ME-R06C04** (3 external contacts — E locked R05C05/R06C05,
S partial R07C04 — + internal seam = 4; priority-km sum 447+361=808).
Centre-out alternatives with 2 external + internal and lower priority
sum 483: ME-R03C06+ME-R03C07 (S partial R04C06 / S locked R04C07,
Misty spine + Rhovanion north) and ME-R03C05+ME-R04C05 (R04C05 S
locked R05C05 + E partial R04C06, Tharbad/Eriador north). Multi-contact
rule proposes the Enedwaith west pair first; north pairs named
alternatives.

## Update 2026-12-18 — west Enedwaith pair R05C04+R06C04 ecology-preview (Scott-chosen, NOT LOCKED)

Scott-chosen pair (multi-contact proposal adopted) built full cycle through
ecology preview + heroes, no lock/compile. Identification: index shorthand
declared deviating — R05C04 northern Enedwaith/Greyflood south bank,
R06C04 southern Enedwaith/lower Isen to estuary approach; no great city,
emptiness character. Analogue Anatolian/Pontic continuity west (overlap
raw sha256 8/8 locked, 9 downloaded, 3 Black Sea absent; **nodata 36.79%
cluster, R05C04 core 68.59%** — donor texture correction G3b proactively,
donor-dominant 28.21%). Terrain G1–G12, Greyflood continuity native TRUE
to west exit, Isen native FALSE (domain truncation) / merged120 TRUE
acc 59,942 km² to sea, 7 confluences reach TRUE exact-cell FALSE,
catchments PARTIAL. Seams east/south post-feather 0/0 (pre 79.6/162.6 m
and 113.7/570.5 m plain), south x580–720 unmeasurable provisional, coast
west apron roughness 1.169 provisional. Ecology flora 18/19, fauna 26/27,
settlements 11/12 proximity-scored population 1,830/2,110 EverWell-defined,
mallorn 0 both, cultivation candidate 2.43%/2.80%, managed grazing
9.12%/10.00% within extensive 86.54%/75.86%. Heroes per tile traveller in
frame, contact sheet 18. Locked neighbours 14 packages 33/33 + Ered
v1/v2/v3 untouched. Records:
`tiles/cluster-R05C04-R06C04/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R05C04-R06C04/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered). **Status counts: locked/compiled 14, partial 7,
ecology-preview 2, pending 72, sea 13** (108 total).

## Update 2026-12-18 — west Enedwaith pair R05C04+R06C04 LOCKED/COMPILED (Scott lock rulings)

Scott's lock rulings executed, terrain correction FIRST: K1 connector
regrades through declared junctions onto meandered stems + K1b slots —
**exact-cell confluences TRUE ×7** (reach TRUE ×7, no stream burning);
K2 Isen approach west of sill — **Isen native trace from east of sill
FALSE residual declared plainly** (sill x780 min 289 m inside protected
locked east overlap, preserved byte-identical), merged120 TRUE
(acc 59,942 km² → sea) and west-of-sill native TRUE; Greyflood
continuity TRUE. K3 coast erosion roughening: shoreline roughness
actual-mask **1.828 → 2.398**, boundary cells 5,740 → 7,657, sea cells
+1, placement/estuary unchanged in substance (Scott: placement good),
reading-scale checked. Protected east/south overlaps byte-identical;
settlements frozen as previewed, no re-siting, all land-verified.
Ecology locked as previewed: flora 18/19 mallorn 0, fauna 26/27
presence-only, cultivation candidate **2.43%/2.80%**, grazing two-tier
managed **9.12%/10.00%** within extensive **86.54%/75.86%** exact after
seeded mosaic breakup. **New standing principle (Scott 2026-12-18):
managed grazing more prevalent near larger settlements** — tier1
redistributed population-weighted, % held exact; mean distance to
nearest settlement 21.04→14.86 km / 18.96→14.93 km, population-weighted
proximity 63.0→93.1 / 74.8→130.2 (R05C04 within-10 km-largest3 dip
5.8→5.0% declared). Settlements **11 pop 1,830 / 12 pop 2,110**
EverWell-defined. Old road western trace accepted. Packages compiled +
independently verified ALL CHECKS PASS: `tiles/ME-R05C04/02-worldforge/ME-R05C04-v1.eworld`
(33 artifacts + manifest, 47.6 MB) and
`tiles/ME-R06C04/02-worldforge/ME-R06C04-v1.eworld` (33 + manifest,
48.9 MB); refuse-overwrite tested; locked neighbours 14 packages
33/33 each and Ered v1 27/27 v2 29/29 v3 30/30 untouched. Records:
`tiles/cluster-R05C04-R06C04/03-ecology/ECOLOGY-LOCK-RECORD.md`,
terrain record K1–K3 section. **Status counts now (recomputed
CSV/JSON): locked/compiled 16, partial 7, pending 72, sea 13**
(108 total; ecology-preview 0).

Next pair proposal (centre-out multi-contact arithmetic from updated
index, proposal only, Scott's ruling): highest-contact adjacent pending
pair = **ME-R04C04+ME-R04C05** (3 external contacts — S locked
ME-R05C04, S locked ME-R05C05, E partial ME-R04C06 — + internal seam
= 4; priority-km sum 400+200=600; Tharbad/Greyflood north bank +
Eriador south). Alternatives, 2 external + internal: **ME-R03C06+
ME-R03C07** Misty spine north (S partial R04C06 / S locked R04C07,
sum 483) and **ME-R03C05+ME-R04C05** Tharbad north vertical (S locked
R05C05 + E partial R04C06, sum 483); coast pair **ME-R05C03+ME-R06C03**
(2 external E locked R05C04/R06C04 + internal, sum 1132) would lock
the provisional coast/estuary. Multi-contact rule proposes
R04C04+R04C05 first.

## Update 2026-12-18 — Tharbad pair R04C04+R04C05 terrain-built (Scott-chosen, NOT LOCKED)

Scott-chosen pair (multi-contact proposal adopted) built through
identification, terrain, hydrology, seam proof — **NO ecology lock, NO
compile**. Identification: index shorthand declared deviating —
R04C04 Minhiriath/Cardolan fringe + Greyflood north bank west,
R04C05 Tharbad bridge plain/ruin terrace (900,766) over locked
crossing (900,794), Greenway corridor north, Mitheithel lower course,
Swanfleet marsh east; Tharbad ruined/deserted baseline, small
resettlement presence declared ecology/lock option; era framing
post-Sauron reconstruction declared. Analogue Anatolian/Pontic
continuity north (overlap raw sha256 2/2 locked, live HEAD 18: 6
present, 12 absent Black Sea 404; **nodata 98.51% cluster, cores
99.97%/100% — weakest yet** — donor texture T3b merged 4 locked-raw
donor tiles, donor-dominant 73.95%). Terrain T1–T13, Greyflood
continuity TRUE (native south-edge exit + merged120 west exit),
Mitheithel confluence reach-stem TRUE but first stem cell 25.1 km east
of declared junction (protected-flat spill, T13 connectors tried,
declared), confluences reach TRUE ×5 / FALSE ×2 native (merged
Greyflood exit), **exact-cell FALSE ×7**. Seams south post-feather
0/0 locked wins (pre 22.9/127.5 m plain), internal PASS, east vs
partial R04C06 unmeasurable declared, basin PARTIAL. Locked neighbours
16 packages 33/33 + Ered v1/v2/v3 untouched. Record:
`tiles/cluster-R04C04-R04C05/01-terrain/TERRAIN-RECORD.md`.
**Status counts: locked/compiled 16, partial 7, terrain-built 2,
pending 70, sea 13** (108 total). Next: ecology preview for this pair
(lock questions: exact-cell/Mitheithel displacement correction,
Tharbad resettlement, cultivation/grazing %), or next pair Scott's call.

## Update 2026-12-18 — Tharbad pair R04C04+R04C05 ecology-preview (NOT LOCKED)

Ecology preview + heroes built, **NO lock, NO compile**. R04C04
Minhiriath/Cardolan fringe: flora 18, fauna 26, settlements 11 pop
1,615 EverWell-defined, mallorn 0, cultivation candidate 1.93%
delivered (looser 2.91/tighter 0.96), grazing managed 7.51% within
extensive 87.01%. R04C05 Tharbad/Greenway/Swanfleet: flora 20, fauna
27, settlements 12 records (11 inhabited + Tharbad ruin-option), pop
1,600 baseline / 1,715 with small resettlement hamlet option (+115,
larger town not recommended), mallorn 0, cultivation 2.30% (looser
3.45/tighter 1.15), grazing 8.50% within extensive 86.65%. Candidates
below frontier-Anatolia low end, desertion/ruin-justified; managed
grazing population-weighted near larger settlements (Scott
2026-12-18) already at preview; swan/crane/marsh-lights/crebain/eagle
presence-only. Heroes drover north bank + historian at Tharbad ruined
bridge, contact sheet 20 (18 parked). Lock questions numbered in
`tiles/cluster-R04C04-R04C05/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(Tharbad resettlement size, percentages, terrain correction
exact-cell FALSE ×7 / Mitheithel displacement 25.1 km east, mosaic
breakup, compile). **Status counts: locked/compiled 16, partial 7,
ecology-preview 2, pending 70, sea 13** (108 total; CSV/JSON synced).
Next: Scott lock ruling.

## Update 2026-12-18 — Tharbad pair R04C04+R04C05 LOCKED/COMPILED (Scott lock rulings)

Scott's lock rulings executed, terrain correction FIRST: L1–L4 slot
regrades/old-channel aggradation/entry barriers/track grading/de-mottle
(laplacian 4.07→2.89)/SE spike easing — **reach-stem TRUE ×6** (was ×5,
NorthBank_C distributary fixed), **Mitheithel displacement 25.1→5.9 km
first-stem / 0.22 km trace-to-junction**, NorthBank_E/C near-exact
cheb 2–3 cells; **residuals declared plainly: exact-cell FALSE ×7**
(protected-strip routing limit), **NorthBank_W reach FALSE** marsh exit
west, SE spike crest in protected strip. Greyflood continuity TRUE,
south seam post-feather 0/0, protected strip byte-identical,
settlements frozen land-verified. **Tharbad ruined baseline WITH
ferry-keepers'/road-menders' hamlet pop 115** declared interpretation
(R04C05 pop **1,715**, R04C04 **1,615**). **Cultivation looser
2.91%/3.45%** climate+population prosperous-times (frontier arable
3–10% packet); **grazing richer tier1 9.50%/10.50%** within extensive
87.01%/86.65% exact after seeded mosaic breakup, population-weighted
near larger settlements + well-used track (mean dist 18.31→14.52 /
18.41→14.56 km; within-10km-any dip declared), frame 6,566/7,258.
**North-bank track well used** corridor L3 + ecology intensity,
populations held at ruled totals. Flora 18/20 mallorn 0, fauna 26/27
presence-only. Packages compiled + independently verified ALL CHECKS
PASS (57 checks): `tiles/ME-R04C04/02-worldforge/ME-R04C04-v1.eworld`
(33 artifacts + manifest, 47.5 MB) and
`tiles/ME-R04C05/02-worldforge/ME-R04C05-v1.eworld` (33 + manifest,
47.7 MB); refuse-overwrite tested; locked neighbours 16 packages
33/33 each and Ered v1 27/27 v2 29/29 v3 30/30 untouched. Records:
`tiles/cluster-R04C04-R04C05/03-ecology/ECOLOGY-LOCK-RECORD.md`,
terrain record correction L section. **Status counts now (recomputed
CSV/JSON): locked/compiled 18, partial 7, pending 70, sea 13**
(108 total; ecology-preview 0).

Next pair proposal (centre-out multi-contact arithmetic from updated
index, proposal only, Scott's ruling; no pending tile has ≥2 contacts,
best adjacent pending pairs have 2 external + internal seam = 3):
**ME-R03C05+ME-R03C06** (S locked R04C05 + S partial R04C06, priority-km
sum 483; Greenway north/Bree context + Misty spine/Mitheithel
headwaters) and **ME-R03C06+ME-R03C07** (S partial R04C06 + S locked
R04C07, sum 483; Misty spine + Rhovanion north) tie on contacts/sum;
alternatives 2 external + internal: **ME-R03C04+ME-R03C05** north
Eriador (S locked R04C04/R04C05, sum 730), **ME-R03C07+ME-R03C08**
Rhovanion north (S locked R04C07/R04C08, sum 730), coast pair
**ME-R05C03+ME-R06C03** (E locked R05C04/R06C04, sum 1132) would lock
provisional Enedwaith coast/estuary. Nothing started.

## Update 2026-12-18 — Misty spine north pair R03C06+R03C07 ecology-preview (Scott-chosen, NOT LOCKED)

Scott chose "Misty spine north pair"; selection arithmetic declared:
R03C05+R03C06 vs R03C06+R03C07 tie (2 external completed + internal
seam = 3, priority-km sum 483, 1 locked + 1 partial each), tie broken
centre-outward centroid 400 vs 447 km — **R03C06+R03C07 built** full
cycle through ecology preview + heroes, no lock/compile.
Identification: R03C06 spine/High Pass shorthand holds (Rivendell west
context, Goblin Town underground only); R03C07 shorthand declared
deviating — Beorning country/upper Anduin vale west bank, Carrock east
context, Mirkwood proper east of Anduin. Analogue Anatolian/Pontic
continuity north (overlap raw sha256 match 2/2 locked, 14 downloaded,
8 Black Sea absent; **nodata 68.74% cluster, cores 44.08%/83.77%** —
donor texture M3b proactively, donor-dominant 54.56%). Terrain M1–M13,
crest 2,969.7 m cap 3,120, High Pass saddle cell 1,730.3 m / track max
2,459.6 m declared; Bruinen + EastTrib_N/C exits TRUE, BruinenTrib/
WestTrib_S/EastTrib_S/GladdenTribHead FALSE + RhovanionHead first stem
60.1 km east exact FALSE declared after M13 enforcement, catchments
PARTIAL. Seams south-east post-feather 0/0 locked wins (pre 91.2/544.6 m
plain), internal PASS, south-west vs partial R04C06 unmeasurable,
basin PARTIAL (96 merged120 crossings). Ecology flora 21/21, fauna
25/26 presence-only, settlements 10 pop 1,755 / 14 pop 6,545
EverWell-defined proximity-scored, mallorn 0 both, cultivation
candidate 0.90%/3.41%, managed grazing 5.50%/8.50% population-weighted
within extensive pool. Heroes per tile traveller in frame, contact
sheet 22 (20 parked). Locked neighbours 18 packages 33/33 + Ered
v1/v2/v3 untouched. Records:
`tiles/cluster-R03C06-R03C07/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R03C06-R03C07/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered). **Status counts: locked/compiled 18,
partial 7, ecology-preview 2, pending 68, sea 13** (108 total).

## Update 2026-12-18 — Misty spine north pair R03C06+R03C07 LOCKED/COMPILED (Scott lock rulings)

Scott's lock rulings executed, terrain correction FIRST: N0 vale
de-mottle (laplacian 16.26→14.13), N1 leveed monotonic slot regrades,
N2 entry barriers, N3 High Pass bench grading — **BruinenTrib_N
reach+exact FALSE→TRUE** (trace-to-junction 0.11 km), **WestTrib_S
south trace→west exit TRUE**, **EastTrib_S south spill→east exit
TRUE**, Bruinen/EastTrib_N/C TRUE held; Rhovanion/Gladden north
segments join EastTrib_S at crossings (1265,557)/(1296,558) declared
confluences, south distributaries enter locked strip x1300/x1328;
**residuals declared plainly: Rhovanion exact-cell FALSE** (first
locked stem (1353,607.8) 60.1 km east, entry scan — every protected
entry routes there), **GladdenTrib stub reach FALSE** (25.22 km),
south-west seam vs partial R04C06 unmeasurable, donor-dominant
54.56% / nodata 68.74%. **Pass track max 2,459.6→1,777.7 m** vs
saddle cell 1,729.3 m, bench works scale declared (max cut 809.4 m).
Protected south-east overlap byte-identical, settlements frozen
unchanged. Ecology locked as previewed: flora **21/21 mallorn 0**,
fauna **25/26** presence-only, cultivation **candidate
0.90%/3.41%**, grazing two-tier managed **5.50%/8.50%** within
extensive **53.77%/94.25%** exact after seeded mosaic breakup,
population-weighted near larger settlements, split 45/35/20 ruled
good (frame 3,802/5,875; R03C07 frame recomputed on exact grazing,
preview 6,286 overlap-inflated declared). Settlements **10 pop
1,755 / 14 incl market town pop 6,545** EverWell-defined. Heroes
unchanged contact sheet 22 (correction does not invalidate,
declared). Packages compiled + independently verified ALL CHECKS
PASS (61 checks): `tiles/ME-R03C06/02-worldforge/ME-R03C06-v1.eworld`
(33 artifacts + manifest, 49.6 MB) and
`tiles/ME-R03C07/02-worldforge/ME-R03C07-v1.eworld` (33 + manifest,
47.8 MB); refuse-overwrite tested; locked neighbours 18 packages
33/33 each and Ered v1 27/27 v2 29/29 v3 30/30 untouched. Records:
`tiles/cluster-R03C06-R03C07/03-ecology/ECOLOGY-LOCK-RECORD.md`,
terrain record correction N section. **Status counts now
(recomputed CSV/JSON): locked/compiled 20, partial 7, pending 68,
sea 13** (108 total; ecology-preview 0).

Next pair proposal (centre-out multi-contact arithmetic from updated
index, proposal only, Scott's ruling; two pending tiles have 2
completed contacts: ME-R03C05 S locked R04C05 + E locked R03C06, and
ME-R03C08 S locked R04C08 + W locked R03C07): highest-contact
adjacent pending pair = **ME-R03C04+ME-R03C05** (3 external contacts
— S locked R04C04, S locked R04C05, E locked R03C06 — + internal
seam = 4; priority-km sum 447+283=730; centroid 566 km from master
centre; north Eriador/Greenway-to-Bree + Rivendell west context,
retiring Bruinen west-exit catchment partial). Alternatives, 2
external + internal: **ME-R02C06+ME-R02C07** Misty spine further
north (S locked R03C06/R03C07, sum 847, centroid 600 km),
**ME-R03C08+ME-R03C09** Rhovanion east (R03C08 S locked R04C08 + W
locked R03C07, sum 1,079, centroid 566 km; Anduin stem/Carrock/
Mirkwood proper), coast pair **ME-R05C03+ME-R06C03** (E locked
R05C04/R06C04, sum 1,132) would lock provisional Enedwaith
coast/estuary. Multi-contact rule proposes R03C04+R03C05 first.
Nothing started, nothing distributed.

## Update 2026-12-18 — Greenway to Bree + Rivendell west pair R03C04+R03C05 ecology-preview (Scott-chosen, NOT LOCKED)

Scott chose "Greenway to Bree + Rivendell west pair" (3 external
completed contacts — S locked R04C04, S locked R04C05, E locked
R03C06 — + internal seam = 4, priority-km sum 730); built full cycle
through ecology preview + heroes, **NO lock, NO compile**.
Identification: index shorthand Eriador/Shire/Lindon declared
deviating both tiles — R03C04 Bree-land/Weather Hills west/Greenway,
R03C05 Bruinen/Rivendell west approaches/Trollshaws fringe; Bree
established place EverWell-defined siting (786,502), Rivendell
options declared (recommendation A in-core east-edge vale (970,494)
provisional excluded, B east context locked fringe), no canon
persons. Analogue Anatolian/Pontic continuity (overlap raw sha256
match 8/8 locked, 15 present, 9 Black Sea absent HEAD 404; **nodata
79.19% cluster, cores 71.86%/96.02%** — donor texture P3b
proactively, donor-dominant 47.93%). Terrain P1–P13, cores max
539.6/840.4 m land 100% sea 0; seams south+east post-feather 0/0
locked wins (pre-blend 44.5/139.5 m and 101.7/278.7 m FAIL plain),
**SE corner locked-neighbour conflict south wins** (median 91.2 m,
p95 221.2 m, max 477.9 m), internal gradient 1.01/3.5 m, basin
PARTIAL (merged120 crossings south 26/east 21/internal 19/north
29/west 16). Hydrology reach-stem TRUE ×2 (Bruinen confluence,
SouthBree locked head), exact-cell FALSE (Troll_N exact TRUE), reach
FALSE ×8 incl LowerMitheithel locked entry + Midgewater locked head
protected-strip spill after P13 re-carves, falsification history
plain. Ecology flora 18/21, fauna 24/26 presence-only, settlements
13 pop 5,263 incl Bree market town 1,850 / 12 records pop 3,142
(Rivendell provisional 900 excluded) EverWell-defined
proximity-scored, mallorn 0 both, cultivation candidate
7.20%/4.16% (Bree-land settled, historical packet), managed grazing
12.50%/9.95% population-weighted within extensive 98.40%/91.89%.
Heroes per tile traveller in frame, contact sheet 24 (22 parked).
Locked neighbours 20 packages 33/33 + Ered v1/v2/v3 untouched.
Records: `tiles/cluster-R03C04-R03C05/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R03C04-R03C05/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered incl Rivendell siting, Bree size,
cultivation/grazing, terrain correction vs carried, corner conflict,
mosaic breakup, compile, next pair). **Status counts:
locked/compiled 20, partial 7, ecology-preview 2, pending 66, sea 13**
(108 total; CSV/JSON synced). Next: Scott lock ruling. Nothing
distributed.

## Update 2026-12-18 — Bree-land / Bruinen west pair R03C04+R03C05 LOCKED / COMPILED (Scott lock rulings)

Scott's lock rulings executed (echo = ruling): cores as previewed;
Rivendell option A in-core east-edge vale (970,494) **PROVISIONAL
excluded from lock claim/totals** (pop 900 option only, 4,042 option
figure; locked pop 3,142); Bree market town 1,850 accepted;
cultivation based on **ales, grains, vineyards** for inns/taverns;
**rotational grazing**; **terrain correction first**; mosaic breakup;
compile go. Correction Q0–Q2 cluster-side only (pre-state parked
hash-verified, protected south y≥580 + east x≥980 strips
byte-identical, settlements unchanged, no burning): downs de-mottle
laplacian 10.69→8.17, leveed monotonic slots, mouth barriers;
**reach-stem TRUE ×7** (was ×2), exact-cell FALSE all, residuals
MitheithelUpper 16.8 km / Chetwood 0.24 km near-miss /
LowerMitheithel + Midgewater protected-routing (entry scan: no
protected entry hits locked Mitheithel corner stem, NorthBank_E stem
0 cells in domain — refused cluster-side) and SE corner south-wins
conflict (median 91.2 m) carried known-open; seams south+east
post-feather 0/0, basin PARTIAL. Ecology locked: flora 18/21
mallorn 0, fauna 24/26 presence-only, settlements 13 pop 5,263 /
12 pop 3,142 EverWell-defined frozen; cultivation **7.20%/4.16%**
exact, composition cluster shares barley 38 / wheat-oat 23 /
garden-orchard 22 / vineyard 10 / hops 7 (hops NEW declared
sub-type in garden record; per-tile barley 2.46/1.56, vineyard
0.99/0.69, hops 0.32/0.38 delivered %); inn/tavern records generic
declared (Bree 4 inns + 6 taverns/alehouses, companion/road/ford
1+1s, supply-linked, no canon establishment names/persons);
rotational grazing managed **12.50%/9.95%** within extensive
98.40%/91.89% exact, population-weighted, 4–6 paddocks graze
21–35 d / rest 60–90 d seasonal movement declared, frame
8,640/6,877. Mosaic breakup seeded % exact, previews viewed.
Heroes unchanged contact sheet 24. Packages compiled +
independently verified **ALL CHECKS PASS (68 checks)**:
`tiles/ME-R03C04/02-worldforge/ME-R03C04-v1.eworld` (33 artifacts +
manifest, 47.1 MB) and `tiles/ME-R03C05/02-worldforge/
ME-R03C05-v1.eworld` (33 + manifest, 47.7 MB); refuse-overwrite
tested; locked neighbours 20 packages 33/33 each and Ered v1 27/27
v2 29/29 v3 30/30 untouched. Records:
`tiles/cluster-R03C04-R03C05/03-ecology/ECOLOGY-LOCK-RECORD.md`,
terrain record correction Q section. **Status counts now
(recomputed CSV/JSON): locked/compiled 22, partial 7, pending 66,
sea 13** (108 total; ecology-preview 0). Nothing distributed.

Next pair proposal (centre-out multi-contact arithmetic from updated
index, proposal only, Scott's ruling; ME-R03C08 is the only pending
tile with 2 locked contacts — S locked R04C08 + W locked R03C07):
highest-contact adjacent pending pairs all carry 2 external locked
contacts + internal seam = 3 — **ME-R02C05+ME-R02C06** (S locked
R03C05/R03C06, priority-km sum 447+400=847; northern Eriador/
Ettenmoors + Misty spine north-west) and **ME-R02C06+ME-R02C07**
(S locked R03C06/R03C07, sum 847; Misty spine further north),
then **ME-R02C04+ME-R02C05** (S locked this pair, sum 1,013;
Fornost/northern Eriador), **ME-R03C08+ME-R03C09** Rhovanion east
(sum 1,079; Anduin stem/Carrock/Mirkwood proper), coast
**ME-R05C03+ME-R06C03** (E locked R05C04/R06C04, sum 1,132).
**Shire proximity:** ME-R03C03 (W of Bree-land, E locked R03C04) +
ME-R04C03 (E locked R04C04) form a Shire pair with 2 external
locked contacts + internal (sum 632+600=1,232) — available as the
very next pair, one pair away; Lindon coast lies further west
(C02/C01). Nothing started, nothing distributed.

## Update 2026-12-18 — Shire pair R03C03+R04C03 ecology-preview (Scott-chosen, NOT LOCKED)

Scott chose the Shire pair (2 external locked contacts E R03C04/R04C04
+ internal seam = 3, priority-km sum 1,232; lower-sum centre-out
alternatives declared) — built full cycle through ecology preview +
heroes, **NO lock, NO compile, NO mosaic breakup**. Identification:
index shorthand partly deviating — R03C03 North/East/West farthings
(Hobbiton/Bywater, Michel Delving, Brandywine bridge), R04C03
Southfarthing (Longbottom pipe-weed, Shirebourn, Sarn Ford), no
coast, Lindon west context; established places EverWell-defined
siting, no canon persons. Analogue continuity (live HEAD 15/15
present, 5 E028 overlap sha256 match locked raw, 10 downloaded
size-verified; **nodata 15.34% cluster, cores 0.07%/23.39%** —
donor texture proactively, donor-dominant 4.61% cluster / 10.41%
R04C03 core). Terrain S1–S13 (S13 enforcement after falsification,
pre-state parked hash-verified), cores max 570.1/550.8 m land 100%
sea 0; east seam pre-blend 63.8/129.1 m FAIL plain, post-feather
0/0 locked wins x580–620 corner identical, feather-edge gradient
p95 175.4 m declared; Brandywine start trace south TRUE, locked
Baranduin entry + mid-stem protected-strip diversion + confluence
reach TRUE ×6 / exact-cell FALSE residuals declared, basin PARTIAL.
Ecology flora 21/21, fauna 24/24 presence-only, settlements 19 pop
8,105 / 15 pop 3,879 EverWell-defined proximity-scored (Buckland
provisional in protected overlap excluded), mallorn 0 both,
cultivation candidate **15.01%/12.00%** (barley/garden/wheat/
pipe-weed 12% cluster share, R04 pipe-weed 3.00% delivered),
rotational managed grazing **17.52%/14.00%** within extensive
97.05%/92.87% population-weighted. Heroes per tile traveller in
frame, contact sheet 26 (24 parked). Locked neighbours 22 packages
33/33 + Ered v1/v2/v3 untouched. Records:
`tiles/cluster-R03C03-R04C03/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R03C03-R04C03/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered incl. population/cultivation richness,
pipe-weed extent, Brandywine/Buckland treatment, terrain
correction vs known-open). **Status counts: locked/compiled 22,
partial 7, ecology-preview 2, pending 64, sea 13** (108 total;
CSV/JSON synced). Next: Scott lock ruling. Nothing distributed.

## Update 2026-12-18 — Shire pair R03C03+R04C03 LOCKED / COMPILED (Scott lock rulings)

Scott's lock rulings executed: cores as previewed; population/
cultivation accept with **south population increased**; **pipe-weed
bumper season**; **Saerian smokey blue Tabac** western edge +
**William's home** western Shire; Buckland provisional excluded;
**terrain correction first**; **clover grazing best herd**; mosaic
breakup; compile go. **Shire reached — milestone M2 country
locked** (announcement/destination still Scott's, nothing
distributed). Correction R0–R1 cluster-side only (pre-state parked
hash-verified, protected x≥580 strip byte-identical, settlements
unchanged, no burning): east-bank bluff ramp **feather cliff p95
175.4→52.5 m**, leveed slots Brandywine west-bank/south +
tributaries; Brandywine start+mid trace south TRUE, **reach-stem
TRUE ×6**, exact-cell FALSE all, residuals Overbourn 0.31 km
near-miss / locked Baranduin entry protected sill (refused
cluster-side) carried known-open; seams east post-feather 0/0,
basin PARTIAL. Ecology locked: flora 21/21 mallorn 0, fauna 24/24
presence-only, settlements **20 pop 8,390** (north frozen 8,105 +
William's home (434,556) hamlet pop 285 EverWell-defined) / **15
pop 5,241 south increased 3,879→5,241 (+35.1%)**; cultivation
**15.01%/12.00%** exact, pipe-weed **bumper cluster share 18%**
(leaf total 0.79%/3.79% delivered) + Tabac cultivar western edge
exact 7,500 cells (0.75%/0.04% delivered); clover rotational
grazing managed **17.52%/14.00%** within extensive 97.05%/92.87%
exact, sweetest-clover quartile 25.00% of grazing, herd quality
index 81.1/82.2, frame 12,110/9,677. Mosaic breakup seeded %
exact, previews viewed. Heroes unchanged contact sheet 26.
Packages compiled + independently verified **ALL CHECKS PASS**:
`tiles/ME-R03C03/02-worldforge/ME-R03C03-v1.eworld` (33 artifacts
+ manifest, 47.4 MB) and `tiles/ME-R04C03/02-worldforge/
ME-R04C03-v1.eworld` (33 + manifest, 47.3 MB); refuse-overwrite
tested; locked neighbours 22 packages 33/33 each and Ered v1
27/27 v2 29/29 v3 30/30 untouched. Records:
`tiles/cluster-R03C03-R04C03/03-ecology/ECOLOGY-LOCK-RECORD.md`,
terrain record correction R section. **Status counts now
(recomputed CSV/JSON): locked/compiled 24, partial 7, pending 64,
sea 13** (108 total; ecology-preview 0). Nothing distributed.

Next pair proposal (centre-out multi-contact arithmetic from
updated index, proposal only, Scott's ruling): highest-contact
adjacent pending pair **ME-R05C03+ME-R06C03** (3 external locked
contacts — N locked R04C03, E locked R05C04/R06C04 — + internal
seam = 4, priority-km sum 632+500=1,132; Brandywine mouth/coast
south, following the Shire stem to the sea); then
**ME-R02C05+ME-R02C06** and **ME-R02C06+ME-R02C07** (2 external +
internal = 3, sum 847 each; northern Eriador/Ettenmoors + Misty
spine north), **ME-R02C03+ME-R02C04** Evendim/northern Eriador
(sum 1,287), **ME-R03C08+ME-R03C09** Rhovanion east (sum 1,079),
and Lindon west **ME-R03C02+ME-R04C02** (2 external + internal,
sum 1,625; Tower Hills/Lindon coast approach, completing the
Shire's western context). Nothing started, nothing distributed.

## Update 2026-12-18 — Coast south pair ecology-preview (Scott ruling, NOT LOCKED)

Scott chose **ME-R05C03+ME-R06C03** (highest-contact pair, 3 external
locked + internal = 4, sum 1,132). Built full cycle through ecology
preview + heroes, **NO lock, NO compile**. Canon Minhiriath (Brandywine
mouth (428,918) + Greyflood mouth (458,965), Ered Luin southern foothill
headland NW) / Enedwaith coast (Isen estuary continuity) governs; index
shorthand declared deviating. Analogue Copernicus E026–E028×N38–N42,
live HEAD 15/15, overlap sha256 7/7, donor-dominant 12.9/12.8% core;
coast erosion budgeted from start, actual roughness 1.734, shoreline
meets locked provisional coast exact in east overlap (sea-mask agreement
1.0 — provisional shoreline locks by continuity at lock ruling). R05
core land 82.7% max 419.8 m; **R06 core land 15.6%, delivered sea
78.6%** (locked shoreline trend consequence, lock question). Seams
north/east post-feather 0/0 (pre 56.5/134.5, 51.8/466.0 plain), basin
PARTIAL (merged120 Brandywine acc 100,325, Greyflood acc 54,167, both
to sea TRUE native), exact-cell confluences FALSE ×4 reach TRUE.
Ecology: flora 20/19 mallorn 0, fauna 28/27 presence-only, settlements
11 pop 1,885 / 8 pop 735 EverWell-defined; cultivation candidate
2.29/0.90% delivered (2.91/4.22% of land); grazing two-tier rotational
population-weighted managed 8.64/3.00% delivered within extensive
66.36/19.90%. Heroes 2560×1440, contact sheet 28 (26 parked).
Neighbours 24 packages 33/33 + Ered v1/v2/v3 untouched. Record:
`tiles/cluster-R05C03-R06C03/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered). **Status counts now (recomputed CSV/JSON):
locked/compiled 24, ecology-preview 2, partial 7, pending 62, sea 13**
(108 total). Nothing distributed.

## Update 2026-12-18 — Coast south pair R05C03+R06C03 LOCKED / COMPILED (Scott lock rulings)

Scott's lock rulings executed: cores as previewed; **BEND COAST WEST
for more land in R06C03**; **cultivation lore and seasonal
variations/alternatives**; **grazing accept**; **terrain correction
first**; **coast track very varied well maintained to disrepair**;
mosaic breakup; compile go; next pair propose centre-out. Correction
R0–R2 cluster-side only (pre-state parked hash-verified, protected
north/east overlaps byte-identical, settlements unchanged, no
burning): cape/spit shoreline x438@y1070 + lagoon shore east into
locked sea channel (EverWell-defined declared, lagoon opens south
provisional), Isen re-cut west to mouth ~(488,1181), cape streams,
tongue/feather/mottling easing, tributary slots. **Sea share:
R06C03 core sea 84.37 -> 39.19% (land 15.63 -> 60.81%, majority
achieved), delivered sea 78.62 -> 45.24%; R05C03 core sea
17.28 -> 17.21%, delivered sea 21.41 -> 19.82%.** Roughness
west-coast 2.014 -> 2.752; feather p95 north 50.8 -> 6.4 m, east
80.9 -> 52.3 m; seams north/east post-feather 0/0; Brandywine/
Greyflood/Isen to sea TRUE, reach-stem TRUE x4, exact-cell FALSE x4
residual, basin PARTIAL (58 merged120 crossings). Ecology locked:
flora 20/19 mallorn 0, fauna 28/27 presence-only, settlements
**11 pop 1,885 / 10 pop 875** (existing frozen as previewed + 2
declared cape additions); cultivation intent exact + lore/seasonal
(R05 **2.29%** delivered, R06 **4.22% of new delivered land =
2.31% delivered**; composition garden 34/barley 26/wheat-oat 20/
legume-fallow 12/flax-hemp 8, seasonal calendar + wet/dry/flood/
bumper/poor alternatives); grazing rotational population-weighted
(R05 **8.64/66.36%** delivered exact, R06 **14.07% of land =
7.70% delivered** within extensive **49.94%** exact, split 45/45/10
assistant-declared, frame 5,972/5,321); coast track segments CT-1
well maintained → CT-6/CT-9 disrepair/seasonal. Mosaic breakup
seeded % exact, previews viewed. Heroes unchanged contact sheet 28.
Packages compiled + independently verified **ALL CHECKS PASS**:
`tiles/ME-R05C03/02-worldforge/ME-R05C03-v1.eworld` (33 artifacts
+ manifest, 48.4 MB) and `tiles/ME-R06C03/02-worldforge/
ME-R06C03-v1.eworld` (33 + manifest, 47.3 MB); refuse-overwrite
tested; locked neighbours 24 packages 33/33 each and Ered v1
27/27 v2 29/29 v3 30/30 untouched. Records:
`tiles/cluster-R05C03-R06C03/03-ecology/ECOLOGY-LOCK-RECORD.md`,
terrain record correction R section. **Status counts now
(recomputed CSV/JSON): locked/compiled 26, partial 7, pending 62,
sea 13** (108 total; ecology-preview 0). Nothing distributed.

Next pair proposal (centre-out multi-contact arithmetic from
updated index, proposal only, Scott's ruling; all top pairs 2
external locked contacts + internal seam = 3): tied lowest
priority-km sum **ME-R02C05+ME-R02C06** (S locked R03C05/R03C06,
sum 847; northern Eriador/Ettenmoors) and **ME-R02C06+ME-R02C07**
(S locked R03C06/R03C07, sum 847; Eriador/Misty spine north); then
**ME-R02C04+ME-R02C05** (sum 1,013) and **ME-R02C08+ME-R03C08**
(R03C08 contacts S R04C08 + W R03C07, sum 1,013; Rhovanion east),
**ME-R03C08+ME-R03C09** (sum 1,079), **ME-R02C03+ME-R02C04**
Evendim/northern Eriador (sum 1,287), west coast **ME-R05C02+
ME-R06C02** (E locked bent-coast pair, sum 1,452; Lindon/Belegaer
approach), and Lindon **ME-R03C02+ME-R04C02** (sum 1,625; Tower
Hills/Lindon completing Shire western context). Nothing started,
nothing distributed.

## Update 2026-12-18 — Lindon west pair R03C02+R04C02 ecology-preview (Scott-chosen, NOT LOCKED)

Scott chose Lindon west pair (2 external locked contacts E Shire
R03C03/R04C03 + internal seam = 3, priority-km sum 1,625; centre-out
north alternatives sum 847 declared) — built full cycle through
ecology preview + heroes, **NO lock, NO compile, NO mosaic breakup**.
Identification: index shorthand partly deviating — R03C02 Forlindon /
Ered Luin north / Tower Hills west / Gulf of Lune north shore,
R04C02 Harlindon / Gulf of Lune / Grey Havens (Mithlond) / Lune
mouth; no canon persons. Analogue continuity E023–E026×N42–N46,
live HEAD 20/20, E026 overlap sha256 5/5 vs locked Shire raw,
**nodata 0.00%, donor-dominant 0.00%**. Terrain L1–L11, max
1,649.3 m, delivered sea 26.0%/30.1%, coast+gulf erosion roughness
1.789 (straight-gulf-wedge + signed-distance falsifications fixed
pre-preview, declared); east seam pre-blend 69.7/224.9 m plain,
post-feather 0/0, feather p95 5.4 m, archetype/sea agreement 1.0,
basin PARTIAL. Hydrology all 11 stems to sea TRUE, confluence reach
TRUE ×3 / exact-cell FALSE ×4, LuneTrib_S reach FALSE residual.
Ecology flora 21/21, fauna 27/28 presence-only, settlements 12 pop
1,700 / 13 pop 3,515 incl. Grey Havens port town 1,500
EverWell-defined, cultivation candidate 6.05%/6.40% delivered
(looser 8.70/9.60, tighter 2.90/3.20), grazing rotational
population-weighted 11.00%/11.14% within extensive 56.37%/55.19%.
**Mallorn options: A zero / B small grove polygon previewed
(563.3 km² R04 core 1.41%, R03 core 0) / C wider — Scott rules at
lock.** Heroes per tile traveller in frame, contact sheet 30
(28 parked). Locked neighbours 26 packages 33/33 + Ered v1/v2/v3
untouched. Records:
`tiles/cluster-R03C02-R04C02/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R03C02-R04C02/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered). **Status counts: locked/compiled 26,
partial 7, ecology-preview 2, pending 60, sea 13** (108 total;
CSV/JSON synced). Next: Scott lock ruling. Nothing distributed.

## Update 2026-12-18 — Lindon west pair R03C02+R04C02 LOCKED / COMPILED (Scott lock rulings)

Scott's lock rulings executed: cores as previewed; **mallorn B small
grove**; **Grey Havens LARGER but peaceful and merging with terrain
for aesthetics**; cultivation candidate; grazing accept; settlements
accept; **terrain correction first**; mosaic breakup; compile go;
next pair propose centre-out. Correction R1–R2 cluster-side only
(pre-state parked hash-verified, protected east x≥380 byte-identical,
settlements unchanged, no burning): gulf-wedge/ridge-capsule easing
(sea shares unchanged), LuneTrib_S slot north-east of Grey Havens +
exact-cell slots (falsified meander/rounding variants corrected from
parked, declared); all 11 stems to sea TRUE, reach TRUE ×3,
**LuneTrib_S reach FALSE residual** (joins Lune mouth sea cell),
exact-cell FALSE ×4, east seam 0/0, basin PARTIAL. Ecology locked:
flora 21/21, fauna 27/28 presence-only, **mallorn B exact R04 core
563.3 km² (1.41%) + R03 apron 176.7 km² core 0**, exclusion
elsewhere; settlements 12 pop 1,700 / 13 pop **5,015** (**Grey
Havens 1,500 → 3,000 terraced terrain-merged harbour town**,
contour tiers/quays/orchard terraces/no sprawl/peaceful; hero
harbour scale deviation declared, heroes unchanged contact sheet
30); cultivation candidate **6.05%/6.40%** delivered exact;
grazing rotational population-weighted **11.00%/11.14% within
extensive 56.37%/55.19%** exact, split 45/35/20. Mosaic breakup
seeded % exact, previews viewed. Packages compiled + independently
verified **ALL CHECKS PASS**: `tiles/ME-R03C02/02-worldforge/
ME-R03C02-v1.eworld` (33 artifacts + manifest, 48.1 MB) and
`tiles/ME-R04C02/02-worldforge/ME-R04C02-v1.eworld` (33 + manifest,
47.7 MB); refuse-overwrite tested; locked neighbours 26 packages
33/33 each and Ered v1 27/27 v2 29/29 v3 30/30 untouched. Records:
`tiles/cluster-R03C02-R04C02/03-ecology/ECOLOGY-LOCK-RECORD.md`,
terrain record correction R section. **Status counts now
(recomputed CSV/JSON): locked/compiled 28, partial 7, pending 60,
sea 13** (108 total; ecology-preview 0). Nothing distributed.

Next pair proposal (centre-out multi-contact arithmetic from
updated index, proposal only, Scott's ruling): highest-contact
adjacent pending pairs have 3 external contacts + internal seam =
4 — **ME-R07C03+ME-R08C03** (N locked R06C03 bent coast, E partial
Ered Nimrais R07C04/R08C04; priority-km sum 824, lowest; Anfalas
coast south, lagoon opens into R07C03; index region shorthand
deviating) and **ME-R05C02+ME-R06C02** (3 external *locked* — N
locked R04C02 Lindon, E locked R05C03/R06C03 coast — sum 1,452;
south Lindon/Belegaer completing west coast); then 2-external +
internal pairs **ME-R02C05+ME-R02C06** and **ME-R02C06+ME-R02C07**
(sum 847 each, northern Eriador/Ettenmoors + Misty spine north),
**ME-R02C04+ME-R02C05** / **ME-R02C08+ME-R03C08** (sum 1,013),
**ME-R03C08+ME-R03C09** (sum 1,079), **ME-R02C03+ME-R02C04**
Evendim (sum 1,287). Nothing started, nothing distributed.

## Update 2026-12-18 — Anfalas coast south pair R07C03+R08C03 ecology-preview (Scott-chosen, NOT LOCKED)

Scott chose the proposed pair; built full cycle through ecology
preview + heroes, **NO lock, NO compile, NO mosaic breakup**.
Canon geography first: **Andrast / Drúwaith Iaur west of the Lefnui**
governs — index shorthand "Northern Eriador / Angmar" deviates
completely; Anfalas proper east of Lefnui (mouth Ered partial
~(799,1446)) declared. Lagoon opens south from locked R06C03 cape
to marsh head y~1345–1360; Ras Morthil cape ~(442,1485)
EverWell-defined. Analogue Copernicus continuity E026–E028 ×
N34–N38, live HEAD 12/15 (3 absent ocean declared), N38 overlap
sha256 3/3 vs locked coast raw, 9 downloaded size-verified; nodata
core 29.75%/91.01%, donor-dominant core 26.86%/91.21% declared.
Terrain core max 694.1/678.0 m, land core 38.34%/39.23%, delivered
sea 63.51%/64.58% (cape/sea country). Hydrology priority-flood+D8:
all main stems to sea TRUE, lagoon continuity TRUE, confluence
reach TRUE ×1 / FALSE ×2, exact-cell FALSE, basin PARTIAL
(20 merged120 crossings). Seam north locked post-feather **0/0**,
sea-mask 1.0, pre-blend 153.9/662.4 m plain; east Ered partial
x720+ **no overlap** (100 km gap) trend only, declared. Ecology:
flora 20/20, **mallorn 0**, fauna 29/27 presence-only, settlements
8/8 pop 730/710 EverWell-defined; cultivation candidate actual
**2.29%/2.85%** delivered (6.29%/8.05% of land; looser
3.15/4.28, tighter 1.36/1.85, frontier framing); grazing
rotational population-weighted **6.80%/7.60% within extensive
30.00%/30.51%**, split 35/50/15 assistant-declared. Heroes
traveller in frame, contact sheet **32** (30 parked). Locked
neighbours 28 packages 33/33 + Ered v1 27/27 v2 29/29 v3 30/30
untouched. Records:
`tiles/cluster-R07C03-R08C03/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R07C03-R08C03/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered). **Status counts: locked/compiled 28,
partial 7, ecology-preview 2, pending 58, sea 13** (108 total;
CSV/JSON synced). Next: Scott lock ruling. Nothing distributed.

## Update 2026-12-18 — Andrast pair R07C03+R08C03 LOCKED/COMPILED (Scott lock rulings)

Scott rulings executed: cores/land share and lagoon/cape sitings
accepted; populations increased via sea-based food, fish ponds,
markets; cultivation alternatives with sea-food records; grazing
for prosperous coastal trade/population; settlements more numerous
along coast (sheltered bays/coves), inland crossroads/resources;
terrain correction first S1–S3 (LagoonTrib reach FALSE→TRUE,
EastTrib residual, protected north overlap byte-identical, sea
mask unchanged); coast track prosperous well maintained, tea
houses a day's walk apart; mosaic breakup; compile go. Coastal
settlement/trade principle recorded dated in workflow standing
guidance. Settlements **18/17, pop 3,355/3,400** EverWell-defined
(preview 8/8, 730/710), market towns lagoon 860 / strand 880,
7 tea-house waystations + market tea houses. Flora 21/21 mallorn
0, fauna 31/29 presence-only; cultivation looser post-breakup
**2.91%/3.73%** delivered, fish ponds 237.5/223.9 km²; grazing
**9.50%/10.50% within extensive 34.00%/33.89%**, split 35/50/15.
Packages `ME-R07C03-v1.eworld` + `ME-R08C03-v1.eworld` (33
artifacts + manifest each, refuse-overwrite tested, independently
verified); neighbours 28 packages 33/33 + Ered v1/v2/v3 untouched.
Records: `tiles/cluster-R07C03-R08C03/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts: locked/compiled 30, partial 7, pending 58,
sea 13** (108; ecology-preview 0; CSV/JSON synced). Nothing
distributed; announcement/destination Scott's.

Next pair proposal (centre-out multi-contact, proposal only):
**ME-R05C02+ME-R06C02** south Lindon/west coast — 3 external
locked contacts + internal seam, highest on board (priority sum
1,452); then northern pairs ME-R02C05+R02C06 / ME-R02C06+R02C07
(2 external + internal, sum 847). Nothing started.

## Update 2026-12-18 — South Lindon coast pair R05C02+R06C02 ECOLOGY-PREVIEW (NOT LOCKED)

Scott chose the pair 2026-12-18 (3 external locked contacts N R04C02,
E R05C03+R06C03 + internal seam; south R07C02 pending, Andrast R07C03
south-east context not a direct seam — declared). Built full cycle
through ecology preview + heroes, **NO lock, NO compile, NO mosaic
breakup**, nothing distributed. Canon south Harlindon below Gulf of
Lune (index shorthand partly deviates, declared); promontory/bay
siting EverWell-defined (single diagonal coast would make R06C02 core
~100% sea; Scott R06C03 bend-west precedent), cores land 46.2%/32.3%.
Analogue continuity E023–E026 × N38–N42 live HEAD 20/20, overlap
N42+E026 sha256 8/8 vs locked raw, nodata cores 18.33%/88.32%,
donor-dominant 16.77%/76.53% (much designed sea, declared). Terrain
P1–P12, coast erosion both shores budgeted + reading-scale zooms,
seams north/east post-feather **0/0** (pre-blend plain), all 10 stems
to sea TRUE, confluence reach TRUE ×2 exact-cell FALSE ×2, basin
PARTIAL (merged120 16 crossings). Ecology: flora 21/21, fauna 29/28
presence-only, **mallorn A zero / B small north-R05 extension
233.5 km² previewed (R06 zero) / C wider**, settlements 12/11 pop
2,285/1,150 coastal coves + inland crossroads/resources, tea houses a
day's walk apart, sea food/fish ponds 38.6/57.4 km²/markets,
cultivation candidate 2.60%/2.34% delivered (looser/tighter in
record), grazing rotational pop-weighted 7.50%/7.00% within extensive
32.00%/22.80% actual split 40/45/15. Heroes PASS viewed from saved
files (R05 golden trees = option B preview; R06 green only, golden
attempts parked), contact sheet **34**. Neighbours **30 packages
33/33** + Ered v1/v2/v3 untouched. Records:
`tiles/cluster-R05C02-R06C02/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R05C02-R06C02/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions 1–11 numbered for Scott).
**Status counts: locked/compiled 30, partial 7, ecology-preview 2,
pending 56, sea 13** (108 total; CSV/JSON synced). Next: Scott lock
ruling. Nothing distributed.

## Update 2026-12-19 — South Lindon pair R05C02+R06C02 LOCKED/COMPILED (Scott lock rulings)

Scott rulings executed: cores/land 46.2%/32.3% and promontory
siting accepted; **mallorn A ZERO both** — preview B grove
233.5 km² removed, habitat reassigned declared (sedge/reed/
garden/grain/turf/pine etc.), mallorn verified 0.0 km² both;
hero R05 bay-landing edited clean (golden trees → ordinary
spring-green, viewed PASS, preview-B hero parked, contact sheet
left 34 that round declared); populations **2,285/1,150**;
cultivation candidate **2.60%/2.34%** delivered exact + fish
ponds 39.1/57.5 km²; grazing rotational pop-weighted
**7.50%/7.00% within extensive 32.00%/22.80%**, split 40/45/15;
settlements 12/11 + tea houses accepted; terrain correction
first S1–S3 (protected north/east byte-identical, sea mask
unchanged, hydrology 10 stems to sea TRUE, confluence reach
TRUE ×2 exact-cell FALSE ×2 residual, basin PARTIAL 16);
coast track **well maintained, blends with terrain**, 5 segments
recorded; mosaic breakup 3,330 swaps class counts exact;
compile v1 each (33 artifacts + manifest, 46.9/45.8 MB,
refuse-overwrite tested, independently verified ALL CHECKS
PASS); neighbours 30 packages 33/33 + Ered v1/v2/v3 untouched.
Records: `tiles/cluster-R05C02-R06C02/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts: locked/compiled 32, partial 7, pending 56,
sea 13** (108; ecology-preview 0 that stage; CSV/JSON synced).
Nothing distributed; announcement/destination Scott's.

## Update 2026-12-19 — Northern Eriador pair R02C05+R02C06 ECOLOGY-PREVIEW (NOT LOCKED)

Pair chosen centre-out multi-contact declared (all row-2 pairs
2 external + internal; priority sums C02+C03 1615, C03+C04
1287, C04+C05 1013, **C05+C06 847 = C06+C07 847 tie**, C07+C08
1013; tie-break both Northern Eriador/Angmar, C07 Rhovanion
across Misty crest). Full cycle identification→terrain→seam→
ecology preview→heroes, **NO lock, NO compile, NO mosaic
breakup**, nothing distributed. Canon Ettenmoors/Angmar/Carn
Dûm ruined approach (presence-only, unpeopled)/Misty north
foothills; Hoarwell to locked Mitheithel, Bruinen headwaters.
Analogue continuity E030–E035 × N45–N47 live HEAD **17/18**
(N45E031 absent Black Sea), overlap sha256 11/11 vs locked raw,
nodata cores 27.82%/12.51%, donor-dominant 11.24%/1.61%
(repetition declared), base shaping carries relief (source
steppe median 71 m). Terrain P1–P14, no coast/sea, south seam
post-feather **0/0** (pre-blend plain), fill 25.29% manufactured
ponding + confluence reach FALSE residuals declared plainly,
catchments PARTIAL. Ecology sparse baseline built: flora 21/21,
**mallorn zero proposed both**, fauna 28/27 presence-only,
settlements 7/6 pop **295/160** EverWell-defined (resettlement
variant 12/10 pop ~950/720 declared not built), cultivation
candidate **0.62%/0.45%** delivered (resettlement 1.50/1.20,
tighter 0.35/0.26), grazing rotational pop-weighted
**4.50%/4.00% within extensive 48.00%/42.00%**, split 35/50/15.
Heroes PASS viewed from saved files (ordinary green only, no
text), contact sheet **36** (34 parked). Neighbours **32
packages 33/33** + Ered v1/v2/v3 untouched. Records:
`tiles/cluster-R02C05-R02C06/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R02C05-R02C06/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions 1–11 numbered for Scott).
**Status counts: locked/compiled 32, partial 7, ecology-preview
2, pending 54, sea 13** (108 total; CSV/JSON synced). Next:
Scott lock ruling. Nothing distributed.

## Update 2026-12-19 — Northern Eriador pair R02C05+R02C06 LOCKED/COMPILED (Scott resettlement rulings)

Scott rulings executed: cores as previewed (land 100%/100%, core max
1,824.7/2,742.3 m); Angmar/Carn Dûm siting accepted, ruin
presence-only unpeopled, Gundabad excluded; **mallorn zero both**;
**RESETTLEMENT variant (not sparse)** — settlements **12/10, pop
950/720** EverWell-defined, peaceful secure settlements well
patrolled, north track with ancient guard towers (2+2 waystations,
patrols declared EverWell-defined, segments recorded); cultivation
**1.50%/1.20%** delivered exact + mere fishery (4 meres 63.7 km²,
no fish ponds); grazing managed **7.00%/6.50% within extensive
48.00%/42.00%** exact, split 35/50/15 as previewed; flora 21/21,
fauna 28/27 presence-only troll/wolf/crebain/eagle; terrain
correction first T1–T3 (protected south rows≥3333 byte-identical,
sea mask unchanged, changed 13,270,655 cells max 18.0 m, fill
25.29%→25.21%; **confluence reach FALSE ×6, exact-cell FALSE ×5
residual known-open plainly**, CarnDum exact TRUE, Bruinen protected
2,237 m entry cliff uncorrectable without touching locked ground;
catchments PARTIAL accepted, 103 crossings); mosaic breakup 7,635
swaps class counts/% exact, previews viewed; heroes rechecked vs
locked (understate villages/guard towers, ruin fuller — declared,
contact sheet 36 stands). Packages compiled + independently verified
**ALL CHECKS PASS** (88 checks): `tiles/ME-R02C05/02-worldforge/
ME-R02C05-v1.eworld` (33 artifacts + manifest, 47.8 MB) and
`tiles/ME-R02C06/02-worldforge/ME-R02C06-v1.eworld` (33 + manifest,
48.6 MB); refuse-overwrite tested exit 2; neighbours **32 packages
33/33 each** + Ered v1 27/27 v2 29/29 v3 30/30 untouched. Records:
`tiles/cluster-R02C05-R02C06/03-ecology/ECOLOGY-LOCK-RECORD.md`,
terrain record correction T section. **Status counts now
(recomputed CSV/JSON/map): locked/compiled 34, partial 7, pending
54, sea 13** (108 total; ecology-preview 0). Nothing distributed;
announcement/destination Scott's.

Next pair proposal (centre-out multi-contact arithmetic from updated
index, options only, nothing started): **ME-R02C03+ME-R02C04** —
3 external locked contacts (R02C03 S locked R03C03; R02C04 S locked
R03C04, E locked R02C05) + internal seam = 4, priority-km sum
721+566=1,287, highest contact count; then 2-external + internal
**ME-R02C07+ME-R02C08** (R02C07 S locked R03C07, W locked R02C06;
sum 447+566=1,013, Rhovanion/Gundabad context), ME-R02C08+ME-R03C08
(sum 1,013), ME-R01C05+ME-R01C06 invented-north (sum 1,232), south
partial-contact ME-R09C04+R09C05 / R09C05+R09C06 (2 partial contacts,
sum 661, weaker seam proof).

## Update 2026-12-19 — Rhovanion/Gundabad pair R02C07+R02C08 ECOLOGY-PREVIEW (Scott-chosen, NOT LOCKED)

Scott chose the pair 2026-12-19 (2 external locked contacts
W R02C06, S R03C07 + internal seam; priority sum 1,013).
Built full cycle identification→terrain→seam→ecology
preview→heroes, **NO lock, NO compile, NO mosaic breakup**,
nothing distributed. Canon northern Misty/Gundabad massif
+ Grey Mountains western fringe/Anduin source confluence/
Withered Heath context NE/northern Mirkwood fringe SE
governs — index shorthand "Rhovanion/Mirkwood/Dale"
deviates, declared. Gundabad underground/context,
ruin/gate presence-only unpeopled EverWell-defined;
**Scott's teenage RPG dungeon maps are NOT terrain data**;
Dale/Erebor far context only. Analogue continuity
E035–E040 × N45–N47 live HEAD **18/18**, overlap sha256
7/7 vs locked raw, 11 downloaded size-verified, nodata
cores 47.42%/23.72%, donor-dominant 26.09%/20.99%
declared, base shaping carries relief (source median
31.7 m). Terrain P1–P12, cores land 100%/100%, max
2,682.3/1,969.6 m, seams west/south post-feather **0/0**
(pre-blend west 341.6/982.6 m, south 121.8/723.6 m plain;
west feather p95 286.5 m cliff residual), fill 24.99%,
Greylin confluence exact TRUE, Langwell/MistyEast reach
FALSE (P13 enforcement falsified + restored byte-identical,
declared), basin PARTIAL (87 merged120 crossings).
Ecology sparse baseline built: flora 22/22, **mallorn zero
expected both**, fauna 28/29 presence-only
troll/wolf/crebain/eagle/spider/dragon-sign, settlements
7/7 pop **290/355** EverWell-defined (resettlement/
prosperous variant 13/12 pop ~1,650/1,450 declared not
built), cultivation candidate **0.85%/1.11%** delivered
(resettlement 2.20/2.60, tighter 0.49/0.61), grazing
rotational pop-weighted **5.00%/6.22% within extensive
44.00%/41.42%**, split 35/50/15. Heroes PASS viewed from
saved files (ordinary green only, no text), contact sheet
**38** (36 parked). Neighbours **34 packages 33/33** +
Ered v1/v2/v3 untouched. Records:
`tiles/cluster-R02C07-R02C08/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R02C07-R02C08/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions 1–11 numbered for Scott, terrain
correction first/mosaic/compile as planned lock steps).
**Status counts: locked/compiled 34, partial 7,
ecology-preview 2, pending 52, sea 13** (108 total;
CSV/JSON/map synced, previous map parked). Next: Scott
lock ruling. Nothing distributed.

## Update 2026-12-19 — Gundabad pair R02C07+R02C08 LOCKED/COMPILED (Scott lock rulings)

Scott echoed: cores; Gundabad siting; mallorn zero; resettlement;
cultivation small plot farms and vineyards, grazing; settlements
and track expanding but still roughshod and basic; terrain
correction first; exits partial; mosaic breakup and compile; next
pair yes. Executed: settlements **13 pop 1,650 / 12 pop 1,450**
EverWell-defined, basic waystations 2+2, rough track; cultivation
**2.20%/2.60%** exact composition small-plot/vineyard/garden/grain
(actual R07 41.45/14.53/17.50/26.53, R08 48.04/9.70/18.56/23.69);
grazing managed **7.50%/8.00% within extensive 44.00%/41.42%**
exact split 35/50/15; flora 24/24 (composition records declared),
fauna 28/29 presence-only, mallorn 0.0 verified. Terrain T1–T3
first: protected west/south byte-identical, **Greylin exact TRUE
preserved**, Langwell d2.12 + MistyEast reach FALSE + west feather
p95 286.5 m residual known-open, fill 24.92%, exits/catchments
partial. Mosaic breakup 6,995 swaps % exact. Packages
ME-R02C07-v1.eworld 48.5 MB + ME-R02C08-v1.eworld 47.7 MB
(33 artifacts + manifest each), refuse-overwrite tested, verified
ALL CHECKS PASS, neighbours 34×33/33 + Ered untouched. Record:
`tiles/cluster-R02C07-R02C08/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts: locked/compiled 36, partial 7, ecology-preview 0,
pending 52, sea 13** (108; CSV/JSON/map synced, previous map
parked). Next pair preview R02C03+R02C04 same round. Nothing
distributed.

## Update 2026-12-19 — Evendim/North Downs pair R02C03+R02C04 ecology-preview (Scott next pair, NOT LOCKED)

Full cycle identification→terrain→hydrology/seams→ecology
preview→heroes, **NO lock/compile/mosaic breakup**, nothing
distributed. Canon Lake Evendim/Annúminas ruin + North
Downs/Fornost ruin presence-only governs; index shorthand
deviating declared; no sea coast, lake inland. Analogue
E026–E031×N45–N47 HEAD 17/18, overlap sha256 13/13, nodata
cores 0.00%/7.01%, donor-dominant 0.00%/0.56%. Cores land
100%/100% max 1,125.4/1,454.2 m, seams south post median 0
p95 0.84 m / east 0/0 (pre plain), fill 28.88%, lake trib
confluences FALSE + Brandywine south TRUE exit offset declared,
catchments PARTIAL (118 crossings). Ecology flora 22/22,
fauna 28/29 presence-only, mallorn A zero proposed (B option),
settlements sparse 7/7 pop 295/250 (resettlement 12/12
~2,400/2,600 declared), cultivation 2.71%/3.00%, grazing
8.50%/9.14% within 62.00%/58.83%. Heroes PASS, contact sheet
**40**. Neighbours 36 packages + Ered untouched. Records:
`tiles/cluster-R02C03-R02C04/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R02C03-R02C04/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions 1–11). **Status counts: locked/compiled 36,
partial 7, ecology-preview 2, pending 50, sea 13** (108;
CSV/JSON/map synced, previous map parked). Next: Scott lock
ruling; next-pair proposal R03C08+R03C09. Nothing distributed.

## Update 2026-12-19 — NW Eriador R02C03+R02C04 LOCKED (Scott HARDY rulings)

Cores accepted; Annúminas/Fornost **DRAMATIC SITING** declared
(lake-shore headland / Downs crest prominence, presence-only,
unpeopled, no canon persons); lake Evendim level accepted;
**mallorn B** small Lindon extension built SW R02C03 216.0 km²
delivered = core, exclusion elsewhere, R02C04 zero, grove
outside hero frame declared; **HARDY resettlement** 12/12
pop 2,400/2,600 EverWell-defined, robust steadings, lake
fishery, Downs pastoral, weather-hardy; cultivation
4.50%/5.00% with lake fish records; grazing managed
11.00%/11.50% within extensive 62.00%/58.83% exact,
rotational population-weighted, split 35/50/15 declared.
Terrain correction T1–T4 first, pre-lock parked hash-verified,
protected south/east overlaps byte-identical, no stream
burning; fill 28.88%→28.79%, lake trib confluences FALSE
(23.98/6.16 km), NorthDownsSouthTrib FALSE 0.99 km,
Brandywine exit x605.7 vs locked 578 protected-apron
residual, lake disc residual — known-open plainly.
Exits/catchments partial accepted (118 crossings). Seeded
mosaic breakup (seed 20261219, 8,096 swaps) percentages
exact. Compiled ME-R02C03-v1.eworld (47.9 MB) +
ME-R02C04-v1.eworld (47.5 MB), 33 artifacts + manifest each,
refuse-overwrite tested, independent verification ALL PASS,
neighbours 36 prior + Ered untouched. Heroes unchanged,
contact sheet 40 stood at lock. Record:
`tiles/cluster-R02C03-R02C04/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts after lock: locked/compiled 38, partial 7,
ecology-preview 0, pending 50, sea 13** (108). Nothing
distributed.

## Update 2026-12-19 — Upper Anduin/Northern Mirkwood R03C08+R03C09 ecology-preview (Scott next pair, NOT LOCKED)

Full cycle identification→terrain→seams→hydrology→ecology
preview→heroes, **NO lock/compile/mosaic breakup**, nothing
distributed. Canon upper Anduin/northern Mirkwood/Forest
River governs; Dale/Erebor/Long Lake far NE context only,
index shorthand deviating declared. Contacts R03C08 3 locked
+ internal, R03C09 0 external; priority-km 447+632=1,079.
Analogue E037–E042×N43–N46 HEAD 22/24 (N43 E037–E038
absent), 14 copied sha256, 8 downloaded size-verified;
nodata cores 14.39%/0.0%, donor-dominant 0.73%/0.0%.
Cores land 100%/100% max 957.6/1,354.8 m; seams N/W/S post
0/0 (pre plain, west feather p95 297.8 m declared); fill
26.55%; Anduin locked-to-locked **retiring Gundabad exit
partial** (exit x1445 vs 1442 protected residual);
Beorning/Vale reach TRUE exact FALSE; MirkwoodFringe FALSE
11.57 km; ForestRiver east exit FALSE (trace north
1611.2,380) headline residual; Enchanted FALSE 48.77 km;
catchments PARTIAL (102 crossings). Ecology flora 22/22,
fauna 29/27 presence-only, mallorn zero proposed,
settlements sparse 7/7 pop 290/305 (resettlement/prosperous
12/11 ~2,600/1,800 declared), cultivation 3.20%/2.46%
(variant 4.80%/3.60%), grazing 9.00%/6.00% within
55.00%/45.84% rotational population-weighted. Heroes PASS,
contact sheet **42**, previous 40 parked. Neighbours 38
locked packages + Ered untouched (41 manifest entries
clean). Records:
`tiles/cluster-R03C08-R03C09/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R03C08-R03C09/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions 1–11, next-pair proposal R04C09+R05C09).
**Status counts: locked/compiled 38, partial 7,
ecology-preview 2, pending 48, sea 13** (108; CSV/JSON/map
synced, previous map parked). Nothing distributed.

## Update 2026-12-19 — Upper Anduin/Northern Mirkwood R03C08+R03C09 LOCK + compile (Scott rulings)

PROSPEROUS variant locked: settlements 12/11 pop 2,600/1,800,
Anduin landing village 705 + Forest River landing village
525, waystations, cultivation 4.80%/3.60% exact, managed
grazing 11.00%/8.00% within 55.00%/45.84%, mallorn zero,
flora 22/22 fauna 29/27 presence-only. Terrain correction
T1–T4 first, pre-state parked hash-verified 8/8, protected
overlaps byte-identical, no stream burning; fill 26.38%,
ForestRiver east exit FALSE, Enchanted FALSE,
MirkwoodFringe FALSE known-open plainly, Anduin exit x1445
vs 1442 residual, catchments PARTIAL accepted. Mosaic
breakup seed 20261219, 7,684 swaps, percentages exact.
ME-R03C08-v1.eworld + ME-R03C09-v1.eworld, 33 artifacts +
manifest each, refuse-overwrite tested, independent verify
99 PASS, neighbours untouched. Heroes rechecked by eye,
hamlet scale understates prosperous declared. Record:
`tiles/cluster-R03C08-R03C09/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts after lock: locked/compiled 40, partial 7,
ecology-preview 0, pending 48, sea 13** (108). Nothing
distributed.

## Update 2026-12-19 — Central/Southern Mirkwood R04C09+R05C09 ecology-preview (NOT LOCKED)

Full cycle identification→terrain→seams→hydrology→ecology
preview→heroes, **NO lock/compile/mosaic breakup**, nothing
distributed. Canon central/southern Mirkwood, Old Forest
Road, Woodmen, east/southern eaves, Dol Guldur ruin
presence-only unpeopled; Dale far NE context only, not
south. Contacts 3 locked + internal, priority-km 1,232.
Analogue E039–E042×N39–N43 HEAD 19/20 (N42 E039 absent),
11 copied sha256, 8 downloaded size-verified; nodata cores
36.53%/50.21%, donor-dominant 22.88%/40.05% declared.
Cores land 100%/100% max 1,377.2/990.1 m; seams N/W post
0/0 (west feather p95 266.1 m declared); fill 26.05%;
EastEaves east exit FALSE, SouthForest east exit FALSE,
confluences FALSE known-open; catchments PARTIAL (105
crossings). Ecology flora 22/22, fauna 28/27 presence-only,
mallorn A zero built, settlements sparse 7/7 pop 285/255
(prosperous 11/10 ~1,900/1,500 declared), cultivation
2.20%/1.85% (variant 3.40%/2.80%), grazing 6.00%/5.04%
within 48.00%/44.06% rotational population-weighted.
Heroes PASS, contact sheet **44**, previous 42 parked.
Neighbours 40 locked + Ered untouched (43 manifest entries
clean). Records:
`tiles/cluster-R04C09-R05C09/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R04C09-R05C09/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions 1–11, next-pair proposal R06C09+R06C10).
**Status counts: locked/compiled 40, partial 7,
ecology-preview 2, pending 46, sea 13** (108; CSV/JSON/map
synced, previous map parked). Nothing distributed.

## Update 2026-12-19 — Central/Southern Mirkwood R04C09+R05C09 LOCK + compile (Scott rulings)

PROSPEROUS variant + **MALLORN GROVE option B** locked: grove exact
**144.0 km²** delivered=core R04C09 east eaves Woodmen/Old Forest Road
centroid (1773.2,687.9), hard exclusion elsewhere, R05C09 zero,
EverWell-defined declared plainly (Mirkwood grove is Scott's ruling,
not a canon claim), hero grove outside frame declared. Settlements
11/10 pop 1,900/1,500, Old Forest Road + south eaves villages,
waystations, Woodmen clearings enlarged, Dol Guldur ruin
presence-only unpeopled excluded, cultivation 3.40%/2.80% exact
river/mere fish, grazing managed 8.00%/7.00% within extensive
48.00%/44.06% rotational population-weighted, flora 22/22 fauna
28/27 presence-only. Terrain correction T1–T3 first, pre-state parked
hash-verified, protected north/west overlaps byte-identical, no
stream burning; fill 26.05%→25.79%, EastEaves/SouthForest east exits
FALSE, confluences FALSE (d0.86/0.88/63.47 km) known-open plainly,
core max eased 1,377.2→1,353.7 / 990.1→983.9 m declared, catchments
PARTIAL accepted. Mosaic breakup seed 20261219, 8,419 swaps,
percentages exact. ME-R04C09-v1.eworld (48.7 MB) +
ME-R05C09-v1.eworld (48.8 MB), 33 artifacts + manifest each,
refuse-overwrite tested, independent verify 101 PASS, neighbours 40
prior locked + Ered v1/v2/v3 untouched. Heroes rechecked by eye,
hamlet scale understates prosperous declared, contact sheet 44
stands. Record:
`tiles/cluster-R04C09-R05C09/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Chart `tile-status-2026-12-19-42-locked.png` (40-chart untouched).
**Status counts after lock: locked/compiled 42, partial 7,
ecology-preview 0, pending 46, sea 13** (108; CSV/JSON/map synced,
previous map parked). Nothing distributed.

Next pair proposal (centre-out multi-contact arithmetic vs 42 board,
proposal only, nothing started): **ME-R06C09+ME-R07C09** — 3 external
locked contacts (R06C09 N locked R05C09 + W locked R06C08; R07C09 W
locked R07C08) + internal seam = 4, priority-km sum 721+806=1,527,
highest contact count. Alternatives 2 external + internal:
ME-R06C09+R06C10 (sum 1,615, previous proposal), ME-R02C09+R02C10
(sum 1,615), ME-R03C10+R04C10 east eaves (sum 1,625). Scott rules.

## Update 2026-12-19 — Dead Marshes/Ithilien R06C09+R07C09 ecology preview (NOT LOCKED)

Scott next pair, full cycle preview+heroes, NO lock/compile/mosaic
breakup, nothing distributed. R06C09 Dead Marshes east/Brown Lands/
north Ithilien fringe; R07C09 Ithilien/Ephel Duath/Morgul approach,
Minas Morgul ruin presence-only unpeopled ~(1765,1285), Mordor plateau
east of wall not in core, index shorthand deviations declared.
Osgiliath provisional (1563.15,1229.23) west of R07C09 apron, in locked
R07C08 record excluded, not locked core, not in pair. Contacts 3 locked
+ internal, priority-km 1,527. Analogue E039-E042xN36-N40 HEAD 20/20,
14 copied sha256, 6 downloaded size-verified; nodata 0%, donor-dominant
0%. Cores land 100%/100% max 2,600/2,600 m cap declared; seams N/W post
0/0 (pre north 143.9/2,209.2, west 123.4/348.6 plain; west feather p95
60.5 m); fill 26.74%; confluences/exits FALSE known-open; catchments
PARTIAL (110 crossings). Ecology flora 22/22, fauna 26/28 presence-only,
mallorn A zero built, settlements sparse 6/8 pop 335/610 (resettlement
10/13 ~1,600/2,800 declared), cultivation 1.95%/6.50% (variant
2.80%/11.00%), grazing 5.00%/7.02% within 38.00%/43.89% rotational
population-weighted. Heroes PASS, contact sheet **46**, previous 44
parked. Neighbours 42 locked + Ered untouched (45 manifest entries
clean). Records: `tiles/cluster-R06C09-R07C09/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R06C09-R07C09/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions 1-11, next-pair proposal R06C10+R07C10).
Chart `tile-status-2026-12-19-42-locked-2-preview.png` (42-chart untouched).
**Status counts: locked/compiled 42, partial 7, ecology-preview 2,
pending 44, sea 13** (108; CSV/JSON synced, previous map parked).
Nothing distributed.

## Update 2026-12-19 — Dead Marshes/Ithilien R06C09+R07C09 LOCK + compile (Scott rulings)

HARDY resettlement + **EXPANSIVE MALLORN GROVE** locked: grove exact
**576.0 km²** delivered=core R07C09 central Ithilien centroid
(1688.0,1308.4), hard exclusion elsewhere, R06C09 zero verified,
EverWell-defined declared plainly (Ithilien grove is Scott's ruling,
not a canon claim), hero regenerated with golden grove in frame,
preview ordinary-green parked. Settlements 10/13 pop 1,600/2,800,
marsh-edge/north Ithilien + garden villages, east-road
waystations/inns, Minas Morgul ruin + marsh pools unpeopled,
Osgiliath provisional west excluded, cultivation 2.80%/11.00% exact
river/marsh fish, grazing managed 7.00%/9.00% within extensive
38.00%/43.89% rotational population-weighted, flora 22/22 fauna
26/28 presence-only. Terrain correction T1–T3 first, pre-state parked
hash-verified 8/8, protected north/west overlaps byte-identical, no
stream burning; fill 26.74%→26.56%, confluences FALSE
(d9.02/44.19/1.18/74.57 km), Morgul/South/Poros south-exit FALSE
known-open plainly, core max 2,600/2,600 m cap artefact, catchments
PARTIAL accepted. Mosaic breakup seed 20261219, 9,017 swaps,
percentages exact. ME-R06C09-v1.eworld (49.2 MB) +
ME-R07C09-v1.eworld (48.7 MB), 33 artifacts + manifest each,
refuse-overwrite tested, independent verify 102 PASS, neighbours 42
prior locked + Ered v1/v2/v3 untouched. Heroes rechecked by eye,
village scale understates hardy declared, contact sheet 46 stands.
Record: `tiles/cluster-R06C09-R07C09/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Chart `tile-status-2026-12-19-44-locked.png` (42+2 chart untouched).
**Status counts after lock: locked/compiled 44, partial 7,
ecology-preview 0, pending 44, sea 13** (108; CSV/JSON/map synced,
previous map parked). Nothing distributed.

Next pair (Scott ruling): **ME-R06C10+ME-R07C10** east into Mordor
fringe — 2 external locked west contacts + internal seam,
priority-km 894+1,000=1,894, preview only.

## Update 2026-12-19 — Mordor fringe preview ME-R06C10 + ME-R07C10 (NOT LOCKED)

Scott next pair east previewed full cycle, NO lock/compile/mosaic breakup.
Counts: locked/compiled 44, partial 7, ecology-preview 2, pending 42, sea 13 (108).
R06C10 Morannon ruin presence-only/Udun/Ered Lithui fringe/Gorgoroth north plateau;
R07C10 Ephel-east/Morgul pass context/Gorgoroth west plateau. Analogue Copernicus
E041-E044 x N36-N40 HEAD 17/20 absent NE tiles 404, nodata core 27.16%/0.00%,
donor-dominant 27.10%/0.00% declared, never recovered. Land 100/100%, core max
2,600.0/2,600.0 m cap artefact, west overlaps locked identical, fill 17.51%,
crossings 104, residuals known-open. Flora 22/22, fauna 18/19 presence-only,
mallorn A zero proposed both. Sparse settlements 5/5 pop 255/210, cultivation
0.60%/0.45% no fish, grazing 2.00%/1.60% within 18.00%/16.24%; resettlement
variant 8/8 ~900/750, 1.40%/1.10%, 3.50%/3.00% quantified not built.
Heroes ash plateau no golden trees, contact sheet 48 frames, tile-status chart
44 locked + 2 preview. Lock questions 1-11 in
tiles/cluster-R06C10-R07C10/03-ecology/ECOLOGY-PREVIEW-RECORD.md; next pair
proposed R08C09+R08C10 (3 external + internal, priority 806+1,005=1,811).
Nothing distributed/published/shared.

## Update 2026-12-20 — Mordor fringe R06C10+R07C10 LOCK + compile (Scott rulings)

RESETTLEMENT prosperity/pride + **SMALL MALLORN GROVE** locked: grove exact
**72.0 km²** delivered=core R07C10 sheltered Ephel-east vale centroid
(1906.7,1268.6), hard exclusion elsewhere, R06C10 zero verified,
EverWell-defined declared plainly (not a canon claim), hero regenerated
with golden grove + proud village in frame, preview sparse parked.
Settlements 8/8 pop 900/750, proud stone/timber villages, gate-road/
plateau waystations 2+2, markets/gardens reclaimed declared, Morannon
ruin + Morgul pass + ash meres unpeopled, cultivation 1.40%/1.10% exact
no fish, grazing managed 3.50%/3.00% within extensive 18.00%/16.24%
rotational population-weighted, flora 22/22 fauna 18/19 presence-only.
Terrain correction T1–T3 first, pre-state parked hash-verified 8/8,
protected west byte-identical, no stream burning; fill 17.51%→17.39%,
crossings 104, Ered confluence FALSE d7.99 km, Slag exact FALSE
d1.24 km, south exit (1991.0,1419.9), west feather p95 1.3→10.3 m
known-open plainly, catchments PARTIAL accepted. Mosaic breakup seed
20261220, 6,105 swaps, percentages exact. ME-R06C10-v1.eworld (47.9 MB)
+ ME-R07C10-v1.eworld (48.8 MB), 33 artifacts + manifest each,
refuse-overwrite tested, independent verify 103 PASS, neighbours 44
prior locked + Ered v1/v2/v3 untouched. Heroes regenerated proud
settlements in frame, lusher than ash stats declared, contact sheet 48
stands at lock. Record:
`tiles/cluster-R06C10-R07C10/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Chart `tile-status-2026-12-20-46-locked.png` (44+2 chart untouched).
**Status counts after lock: locked/compiled 46, partial 7,
ecology-preview 0, pending 42, sea 13** (108; CSV/JSON/map synced,
previous map parked). Nothing distributed.

Next pair (Scott ruling): **ME-R08C09+ME-R08C10** south Mordor fringe —
3 external locked contacts + internal seam, priority-km 806+1,005=1,811,
preview only.

## Update 2026-12-20 — South Mordor fringe R08C09+R08C10 ECOLOGY-PREVIEW (NOT LOCKED)

Preview only, no lock/compile/mosaic. R08C09 south Ithilien/Poros/
Harondor/Ephel southern wall; R08C10 Ephel east/Gorgoroth south/Nurn
fringe; index shorthand deviation declared, analogue never recovered,
HEAD 24/24 nodata/donor 0%. Sparse 6/5 pop 585/225 cultivation
3.20%/0.51% grazing 4.00%/1.80%; enriched 10/8 pop ~2,400/~800
cultivation 6.50%/1.20% grazing 6.00%/3.20% quantified. Mallorn A zero
previewed, B small grove 144.0 km² R08C09 option. Heroes enriched
variant traveller in frame, no golden trees, contact sheet 50.
Record: `tiles/cluster-R08C09-R08C10/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Chart `tile-status-2026-12-20-46-locked-2-preview.png`.
**Status counts: locked/compiled 46, partial 7, ecology-preview 2,
pending 40, sea 13** (108; CSV/JSON/map synced, previous map parked).
Nothing distributed.

## Update 2026-12-23 — South Mordor fringe R08C09+R08C10 LOCK + compile (Scott ruling 2026-12-20 executed)

Scott's 2026-12-20 lock ruling executed exactly after usage-limit
reset, not re-asked: cores; **mallorn small grove west only**;
**prosperous**; settlements/tracks prosperity and pride; correction
first, mosaic breakup, compile. Grove exact **144.0 km²**
delivered=core R08C09 south Ithilien vale centroid (1705.8,1494.4),
hard exclusion elsewhere, R08C10 zero verified, EverWell-defined
declared plainly (not canon), west hero regenerated with golden
grove + Poros ford market/inn/ferry in frame, preview parked.
Settlements 10/8 pop 2,400/800, Harad road + plateau waystations,
gardens/orchards/fish west, reclaimed gardens east, ash meres +
Nurnen context unpeopled, cultivation 6.50%/1.20% exact, grazing
managed 6.00%/3.20% within extensive 22.00%/16.04% rotational
population-weighted, flora 22/22 fauna 18/19 presence-only.
Terrain correction T1–T3 first, pre-state parked hash-verified 8/8,
protected north/west byte-identical, no stream burning; fill
17.70%→17.43%, crossings 86, confluences reach TRUE exact FALSE
d1.06/d0.55 km, Poros west sink + plateau south exit known-open,
catchments PARTIAL accepted. Mosaic breakup seed 20261223, 7,259
swaps, percentages exact. ME-R08C09-v1.eworld (46.5 MB) +
ME-R08C10-v1.eworld (47.2 MB), 33 artifacts + manifest each,
refuse-overwrite tested, independent verify 105 PASS, neighbours
46 prior locked + Ered v1/v2/v3 untouched. Contact sheet rebuilt
50 frames (48 locked + 2 partial), previous parked. Index JSON
counts_status stale 44/42/2 corrected to 48/40/0 declared.
Record: `tiles/cluster-R08C09-R08C10/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Chart `tile-status-2026-12-23-48-locked.png` (46+2 chart untouched).
**Status counts after lock: locked/compiled 48, partial 7,
ecology-preview 0, pending 40, sea 13** (108; CSV/JSON/map synced,
previous map parked). Nothing distributed.

Next pair **UNCHOSEN** (Scott echoed "south or east"): south
ME-R09C09+ME-R09C10 (2 locked north contacts + internal, 600 km
seam proof, priority-km 854+1,044=1,898, Harad road + plateau
south exit hand-off) or east ME-R07C11+ME-R08C11 (2 locked west
contacts + internal, 600 km, priority-km 1,166+1,204=2,370).
Recommendation only: south. Scott rules; no preview built.

## Update 2026-12-24 — East Mordor fringe R07C11+R08C11 ECOLOGY-PREVIEW (NOT LOCKED)

Scott chose continue East over south Harad. Preview only, no
lock/compile/mosaic, nothing distributed. R07C11 eastern
Gorgoroth/Doom cone + Barad-dûr ruin presence-only unpeopled/Lithlad;
R08C11 Nurn fields/Sea of Nurnen west shore; index Rhûn/Khand
shorthand deviation declared (Rhûn/Khand far context, in-core sea is
Nurnen), analogue never recovered, HEAD 13/15 nodata core
28.53%/0.00% donor-dominant 28.49%/0.00% merged proactively. West
overlap locked identical post-feather 0/0 (pre 117.4/534.0 plain),
fill 19.29%, crossings 101, SlagTrib reach TRUE exact FALSE d0.59,
NurnStream confluence FALSE d34.53 known-open, catchments PARTIAL.
Sparse 5/6 pop 325/585 cultivation 0.69%/3.80% grazing 1.60%/4.50%;
enriched prosperous/pride 8/11 pop ~750/~2,600 cultivation
1.10%/7.50% grazing 3.00%/6.50% quantified not built. Mallorn A zero
previewed both, B grove 72.0 km² R07 / 144.0 km² R08 options
EverWell-defined not canon. Heroes enriched traveller+pony, no golden
trees, contact sheet 52 (50 parked). Neighbours 48 locked + Ered
untouched (51 manifest entries clean). Records:
`tiles/cluster-R07C11-R08C11/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R07C11-R08C11/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions, planned steps, next-pair choice separated there).
Chart `tile-status-2026-12-24-48-locked-2-preview.png` (48-chart
untouched). **Status counts: locked/compiled 48, partial 7,
ecology-preview 2, pending 38, sea 13** (108; CSV/JSON/map synced,
previous map parked). Nothing distributed.

## Update 2026-12-24 — East Mordor fringe R07C11+R08C11 LOCK + compile (Scott ruling)

Scott's lock ruling executed exactly: cores accepted; **mallorn
grove north then south** — R07C11 grove exact **72.0 km²**
delivered=core plateau vale centroid (2085.1,1346.6), R08C11
grove exact **144.0 km²** delivered=core Nurn shore vale
centroid (2098.0,1490.1), hard exclusion elsewhere,
EverWell-defined declared plainly (not canon), heroes edited
with golden groves + prosperous settlements, previews parked.
**Prosperous** prosperity/pride: settlements 8/11 pop 750/2,600,
Doom road waystations (2) + Nurn shore market/port/fish ponds +
field waystation, gardens reclaimed north, gardens/orchards/
fish south, Doom cone + Barad-dûr ruin unpeopled, cultivation
1.10%/7.50% exact, grazing managed 3.00%/6.50% within extensive
16.00%/20.00% rotational population-weighted, flora 22/22 fauna
19/19 presence-only. Terrain correction T1–T3 first, pre-state
parked hash-verified 8/8, protected west x<2020 byte-identical,
no stream burning; fill 19.29%→19.29%, crossings 101, SlagTrib
reach TRUE exact FALSE d0.59 held, NurnStream confluence FALSE
d34.53, Lithlad east exit, Doom/Nurn to Nurnen sea, west feather
p95 1.5→10.6 m, core max 2,527.3/1,636.0 m known-open plainly,
exits/catchments PARTIAL accepted. Mosaic breakup seed 20261224,
7,731 swaps, percentages exact. ME-R07C11-v1.eworld (48.3 MB) +
ME-R08C11-v1.eworld (48.3 MB), 33 artifacts + manifest each,
refuse-overwrite tested, independent verify 107 PASS, neighbours
48 prior locked + Ered v1/v2/v3 untouched. Contact sheet rebuilt
52 frames (50 locked + 2 partial), previous parked. Record:
`tiles/cluster-R07C11-R08C11/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Chart `tile-status-2026-12-24-50-locked.png` (48+2 chart
untouched). **Status counts after lock: locked/compiled 50,
partial 7, ecology-preview 0, pending 38, sea 13** (108;
CSV/JSON/map synced, previous map parked). Nothing distributed.

Next pair proposal only (separate choice, nothing started):
south ME-R09C09+ME-R09C10 Harad (2 locked north contacts +
internal, priority-km 854+1,044=1,898) vs east
ME-R07C12+ME-R08C12 Rhûn/Khand proper (2 locked west contacts +
internal, 1,342+1,404=2,746) vs north ME-R04C10+ME-R05C10 east
eaves (3 locked contacts + internal, 800+825=1,625; single
ME-R06C11 alternative 2 contacts, 1,077). Recommendation:
north/east-eaves pair by centre-out multi-contact rule; south
Harad if Scott prefers the Mordor/Harad road. Scott rules.

## Update 2026-12-24 — East eaves pair R04C10+R05C10 ECOLOGY-PREVIEW (NOT LOCKED)

Scott chose east eaves pair (centre-out multi-contact recommendation).
Preview only, no lock/compile/mosaic, nothing distributed. R04C10 east
eaves/Wilderland/Old Forest Road east/Celduin tributary exit; R05C10
southern east eaves/Brown Lands east/Dagorlad approach; index
Rhovanion/Mirkwood/Dale shorthand deviation declared (Dale/Erebor far
NE context, Celduin main stem east pending), analogue never recovered,
HEAD 16/20 nodata core 0.00%/51.85% donor-dominant 0.00%/43.44%
merged proactively. West/south overlaps locked identical post-feather
0/0 (pre west 98.1/264.5 m, south 1,014.7/1,916.7 m plain), fill
23.65%, crossings 98, EavesHead confluence TRUE exact, NorthWilderland
reach TRUE exact FALSE d1.41, Brown/Dagorlad/BrownFringe reach FALSE
d0.82/1.54/8.73, south feather gorge max 1,919.0 m, catchments PARTIAL.
Sparse 7/6 pop 600/360 cultivation 2.60%/2.01% grazing 7.00%/6.00%
within 52.00%/46.27%; enriched prosperous/pride 11/10 pop
~1,900/~1,500 cultivation 4.20%/3.00% grazing 9.00%/8.00% quantified
not built. Mallorn A zero previewed both, B grove 144.0 km² R04 /
72.0 km² R05 options EverWell-defined not canon. Heroes enriched
traveller+pony, no golden trees, contact sheet 54 (52 parked).
Neighbours 50 locked + Ered untouched (53 manifest entries clean).
Records: `tiles/cluster-R04C10-R05C10/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R04C10-R05C10/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions, planned steps, next-pair choice separated there).
Chart `tile-status-2026-12-24-50-locked-2-preview.png` (50-chart
untouched). **Status counts: locked/compiled 50, partial 7,
ecology-preview 2, pending 36, sea 13** (108; CSV/JSON/map synced,
previous map parked). Nothing distributed.

## Update 2026-12-24 — East eaves R04C10+R05C10 LOCK + compile (Scott ruling)

Scott's lock ruling executed exactly: cores accepted; **mallorn
grove north then south** — R04C10 grove exact **144.0 km²**
delivered=core sheltered eaves vale centroid (1863.7,665.6),
R05C10 grove exact **72.0 km²** delivered=core south eaves vale
centroid (1867.5,866.1), hard exclusion elsewhere,
EverWell-defined declared plainly (not canon), heroes edited
with golden groves + rural prosperity, previews parked.
**Beginning to be prosperous** intermediate declared midpoints
between sparse and prosperous: settlements 9/8 pop 1,250/930,
ford markets/inns/ferry + eaves/Dagorlad waystations,
gardens/orchards/ale grain/fish north, gardens/fish/dry grain
south, settlements/tracks rural prosperity and pride,
cultivation 3.40%/2.50% exact, grazing managed 8.00%/7.00%
within extensive 52.00%/46.27% rotational population-weighted,
flora 22/22 fauna 19/20 presence-only. Terrain correction
T1–T3 first, pre-state parked hash-verified 8/8, protected
west x<1820 + south y>=980 byte-identical, no stream burning;
fill 23.65%→23.02%, crossings 97, EavesHead TRUE exact held,
North reach TRUE exact FALSE d1.16, Brown/Dagorlad/BrownFringe
reach FALSE d0.82/1.54/9.17, south feather gorge max
1,889.0 m, core max 1,082.0/2,600.0 m cap artefact south,
catchments PARTIAL accepted. Mosaic breakup seed 20261224,
8,646 swaps, percentages exact. ME-R04C10-v1.eworld (48.5 MB)
+ ME-R05C10-v1.eworld (48.4 MB), 33 artifacts + manifest each,
refuse-overwrite tested, independent verify 109 PASS,
neighbours 50 prior locked + Ered v1/v2/v3 untouched.
Contact sheet rebuilt 54 frames (52 locked + 2 partial),
previous parked. Record:
`tiles/cluster-R04C10-R05C10/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Chart `tile-status-2026-12-24-52-locked.png` (50+2 chart
untouched). **Status counts after lock: locked/compiled 52,
partial 7, ecology-preview 0, pending 36, sea 13** (108;
CSV/JSON/map synced, previous map parked). Nothing distributed.

Next pair (Scott ruling): **north toward Dale
ME-R03C10+ME-R02C10** preview after lock — 2 external locked
contacts (R03C10 W R03C09 + S R04C10) + internal seam,
priority-km 825+894=1,719; alternatives R03C10+R03C11 east
2+internal 1,845, R02C09+R02C10 2+internal 1,615 leaving
R03C10 hole. Preview only, no lock.

## Update 2026-12-24 — North toward Dale R03C10+R02C10 ECOLOGY-PREVIEW (Scott ruling)

After east eaves lock (52 locked), Scott north toward Dale
preview executed: ME-R03C10 northern east eaves/Forest River
east + ME-R02C10 Dale approach/Long Lake south-west shore
provisional. Selection: R03C10 2 external locked contacts
(W R03C09, S R04C10), R02C10 0 + internal seam = 2 + internal,
priority 825+894=1,719; alternatives R03C10+R03C11 east
2+internal 1,845, R02C09+R02C10 2+internal 1,615 leaving hole.
Analogue Copernicus GLO-30 E041–E044 × N43–N47 HEAD 20/20,
nodata 0.00% donor-dominant 0.00% both cores, never recovered;
west/south locked overlaps post-feather 0/0, pre-blend
115.3/359.2 + 48.2/140.1 m plain; fill 26.11%, crossings 91,
catchments PARTIAL, all 8 streams reach, NorthEavesTrib exact
TRUE, others exact FALSE d0.11–1.17 km. Dale town/Erebor NE
context not sited, no canon persons, ruins presence-only;
Long Lake shore provisional, Celduin main stem east pending.
Sparse built: R03C10 flora22 fauna19 settlements7 pop640
cult2.72% grazing7.50% extensive52.00%; R02C10 flora22 fauna20
settlements8 pop585 cult3.20% grazing8.00% extensive49.59%.
Enriched quantified not built: 11 pop~2,100 cult4.60%
grazing9.50% / 13 pop~3,200 cult6.00% grazing10.50%.
Mallorn A zero previewed/heroes no golden trees; B grove
144.0 km² R03C10 / 72.0 km² R02C10 EverWell-defined not canon.
Heroes enriched variant traveller+pony verified by eye;
contact sheet 56 frames, Tile Status chart 52 locked +
2 preview dated new file, previous parked. Neighbour manifest
proof 55 clean. NOT LOCKED, no compile, no mosaic breakup.
Counts: locked/compiled 52, partial 7, ecology-preview 2,
pending 34, sea 13 (108). Nothing distributed.
Record: `tiles/cluster-R03C10-R02C10/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Lock questions / planned lock steps / next-pair arithmetic
separated in that record. Next-pair recommendation east Dale
proper R02C11+R03C11 (2+internal if preview locks, priority
2,097) vs south-east R05C11+R06C11 highest contacts
(3+internal, 2,097); Scott rules, nothing started.

## Update 2026-12-24 — Dale approach R03C10+R02C10 LOCK + compile (Scott ruling)

Scott's lock ruling executed exactly: cores accepted; **mallorn
grove each, south tile then north** — R03C10 grove exact
**144.0 km²** delivered=core sheltered Forest River vale centroid
(1855.5,464.8), R02C10 grove exact **72.0 km²** delivered=core
lake-shore vale centroid (1922.4,349.7), hard exclusion elsewhere,
EverWell-defined declared plainly (not canon), heroes edited with
golden groves + prosperous trade/patrols, previews parked.
**Enriched each tile** as previewed: settlements 11/13 pop
2,100/3,200, Forest River ford + Long Lake landing
markets/inns/ferry/boats, crossroads accommodations
inns/waystations at crossroads/fords/landing with patrol posts,
well-patrolled tracks declared, gardens/orchards/ale grain/fish
south, gardens/orchards/grain/fish north, settlements/tracks
prosperous trade, cultivation 4.60%/6.00% exact, grazing managed
9.50%/10.50% within extensive 52.00%/49.59% rotational
population-weighted, flora 22/22 fauna 19/20 presence-only.
Dale town/Erebor NE context only not sited, no canon persons,
ruins presence-only. Terrain correction T1–T3 first, pre-state
parked hash-verified 8/8, protected west x<1820,y>=380 + south
y>=580 byte-identical, no stream burning; fill 26.11%→25.83%,
crossings 92, NorthEavesTrib TRUE exact held d0.06, other
confluences reach TRUE exact FALSE residuals known-open,
catchments PARTIAL accepted. Mosaic breakup seed 20261224,
9,127 swaps, percentages exact. ME-R03C10-v1.eworld (46.8 MB)
+ ME-R02C10-v1.eworld (46.6 MB), 33 artifacts + manifest each,
refuse-overwrite tested, independent verify 111 PASS,
neighbours 52 prior locked + Ered v1/v2/v3 untouched.
Contact sheet rebuilt 56 frames (54 locked + 2 partial),
previous parked. Record:
`tiles/cluster-R03C10-R02C10/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Chart `tile-status-2026-12-24-54-locked.png` (52+2 chart
untouched). **Status counts after lock: locked/compiled 54,
partial 7, ecology-preview 0, pending 34, sea 13** (108;
CSV/JSON/map synced, previous map parked). Nothing distributed.

Next pair proposal only (recomputed against 54 board, nothing
started): east Dale proper ME-R02C11+ME-R03C11 2 external locked
contacts + internal, priority-km 1,077+1,020=2,097; south-east
ME-R05C11+ME-R06C11 3 + internal, 1,020+1,077=2,097; west
ME-R02C09+ME-R01C09 3 + internal (R02C09 W/S/E locked),
721+849=1,570. Recommendation west by centre-out multi-contact
rule; east if Dale pull continues. Scott rules.

## Update 2026-12-24 — Dale proper R02C11+R03C11 ECOLOGY-PREVIEW (Scott chose pair)

Scott chose Dale proper pair — Dale pull over centre-out
multi-contact recommendation (west R01C09+R02C09 3+internal,
1,570), declared plainly. Preview only, no lock/compile/mosaic,
nothing distributed. R02C11 Erebor (2105,248) + Dale town
(2108,298) + Long Lake centre (2112,364) in-core declared
interpretation/EverWell-defined, River Running, Iron Hills east
context; R03C11 Celduin south + Forest River bend to Long Lake
south shore declared interpretation, Wilderland east; index
shorthand deviation declared, analogue never recovered, HEAD
15/15 E044–E046×N43–N47 nodata core 54.84%/38.06%
donor-dominant 55.78%/38.12% merged proactively (weak Caspian
window, base shaping carries relief). West overlap locked
identical post-feather 0/0 (pre 55.6/184.2 plain), fill 24.80%,
crossings 102, WestTrib flow exits west residual, confluences
reach TRUE exact FALSE d0.16–0.68, catchments PARTIAL.
Sparse built: R02C11 flora22 fauna20 settlements9 pop1,620
(Dale 825) cult4.20% (4.43% land) grazing8.50% within46.00%;
R03C11 flora22 fauna19 settlements7 pop700 cult3.19% (3.24%
land) grazing8.00% within50.00%. Enriched prosperous trade /
well patrolled / crossroads accommodations quantified not
built: 15 pop~5,400 (Dale~2,800) cult7.50% grazing11.50% /
12 pop~2,600 cult5.20% grazing10.00%. Mallorn A zero
previewed/heroes no golden trees; B grove 144.0 km² R02C11 /
72.0 km² R03C11 EverWell-defined not canon. Heroes enriched
traveller+pony verified by eye; contact sheet 58 frames,
Tile Status chart 54 locked + 2 preview dated new file,
previous parked. Neighbour manifest proof 57 clean (54 locked
+ Ered v1/v2/v3). No .eworld/mosaic artefacts for preview tiles.
Counts: locked/compiled 54, partial 7, ecology-preview 2,
pending 32, sea 13 (108; CSV/JSON/map synced, previous map
parked). Nothing distributed.
Record: `tiles/cluster-R02C11-R03C11/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Lock questions / planned lock steps / next-pair arithmetic
separated in that record. Next-pair recommendation west
R01C09+R02C09 centre-out (3+internal, 1,570) vs Celduin south
R04C11+R05C11 (3+internal, 2,020); Scott rules, nothing started.

## Update 2026-12-24 — Dale pair R02C11+R03C11 LOCKED/COMPILED (Scott lock ruling)

Scott ruling verbatim in lock record: cores; mallorn grove each
(R02C11 144.0 km² Dale vale/lake shore, R03C11 72.0 km² Celduin
vale, EverWell-defined not canon, exclusion elsewhere); character
each ENRICHED — settlements vary from towns built upon the water
for protection and nostalgia (pile/causeway water-towns declared,
shore points land-verified), numerous small hamlets/villages,
mines, logging, boat building etc named records, tracks narrow
mountain paths to cobbled heavy-traffic roads, Dwarven+Dalemen
blend (principle appended dated to workflow); correction first,
mosaic breakup, compile. Terrain T1–T3 protected west x<2020
byte-identical, sea/lake mask unchanged, true stems held,
WestTrib west-exit residual, fill 24.31%, crossings 102,
catchments PARTIAL, abort/restore not triggered. Locked:
R02C11 flora22 fauna20 settlements15 pop5,400 (Dale 2,800)
cult7.50% grazing11.50% within46.00% grove144.0; R03C11
flora22 fauna19 settlements12 pop2,600 cult5.20% grazing10.00%
within50.00% grove72.0. Mosaic seed20261224 9,161 swaps %
exact. Packages ME-R02C11-v1.eworld (33+manifest, 47.7 MB) +
ME-R03C11-v1.eworld (33+manifest, 47.2 MB), refuse-overwrite
exit 2 both, verify 112 PASS, neighbours 54 + Ered untouched
(first compile superseded pre-index for missing settlement-form
fields, parked; declared in lock record). Heroes edited golden
groves/water towns/cobbled roads, previews parked; contact
sheet 58 locked, Tile Status chart 56 locked Scott style,
index map rebuilt, previous parked. **Status counts now
(recomputed CSV/JSON): locked/compiled 56, partial 7,
ecology-preview 0, pending 32, sea 13** (108 total). Record:
`tiles/cluster-R02C11-R03C11/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Nothing distributed.

Next pair proposal (separate, centre-out arithmetic vs 56
board): west ME-R01C09+ME-R02C09 — 3 external locked +
internal, priority-km 849+721=1,570, recommended; Celduin
south ME-R04C11+ME-R05C11 — 3 + internal, 2,020, if Dale pull
continues; south-east ME-R05C11+ME-R06C11 — 3 + internal,
2,097; east Iron Hills ME-R02C12+ME-R03C12 — 2 + internal,
2,482. Scott rules; nothing started.

## Update 2026-12-24 — North hole R01C09+R02C09 ECOLOGY-PREVIEW (Scott chose pair)

Scott chose north hole pair — preview only, no lock/compile/mosaic,
nothing distributed. R01C09 invented-north/Forodwaith fringe beyond
canon map detail declared plainly, analogue+declared never recovered,
invented elements EverWell-defined; R02C09 northern Wilderland/Grey
Mountains east fringe/Withered Heath west/Forest River headwaters,
canon geography first paraphrase only, no canon persons, dragon-sign
presence-only. Selection 3 external locked contacts (R02C09 W/S/E) +
internal, priority-km 849+721=1,570, closes northern hole. Analogue
Copernicus GLO-30 E039–E042×N45–N49, 12 copied sha256 matched + 8
downloaded HEAD 8/8, nodata core 0.00%/0.09% donor-dominant
0.00%/0.00% merged proactively declared; west/east/south locked
overlaps post-feather 0/0, pre-blend west 112.6/535.6, east
319.8/764.2, south 459.6/590.2 m plain; fill 23.07%, crossings 107,
catchments PARTIAL, trace/confluence residuals known-open, no stream
burning. Sparse built: R01C09 flora24 fauna17 settlements4 pop95
cult0.42% grazing3.50% within38.00%; R02C09 flora24 fauna21
settlements6 pop480 cult1.80% grazing6.00% within44.83%, rotational
population-weighted. Enriched hardy outpost/heath-edge resettlement
quantified not built: 7 pop~480 cult0.90% grazing5.50% within42% /
10 pop~1,450 cult3.20% grazing8.00% within48%. Mallorn A zero
previewed/heroes no golden trees; B grove in order R01 36.0 km²
invented marginal / R02 72.0 km² EverWell-defined not canon. Heroes
enriched traveller+pony verified by eye; contact sheet 60 frames,
Tile Status chart 56 locked + 2 preview dated new file, previous
parked. Neighbour manifest proof 59 clean. No .eworld/mosaic
artefacts. Counts: locked/compiled 56, partial 7, ecology-preview 2,
pending 30, sea 13 (108; CSV/JSON/map synced, previous map parked).
Record: `tiles/cluster-R01C09-R02C09/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Lock questions / planned lock steps / next-pair arithmetic separated
in that record. Next-pair recommendation Celduin south
R04C11+R05C11 (3+internal, 2,020) vs invented-north west
R01C07+R01C08 (2+internal if preview locks, 1,353); Scott rules,
nothing started.

## Update 2026-12-24 — North hole R01C09+R02C09 LOCKED/COMPILED (Scott lock ruling)

Scott ruling verbatim in lock record: cores; mallorn north then
south each a small grove wrapped by a willow grove; character each
enriched; settlements and tracks character expansion in process,
improved farming and herds; correction first, mosaic breakup,
compile; next pair. Executed exactly: R01C09 grove exact 36.0 km²
wrapped willow ring 43.2 km², R02C09 grove 72.0 km² wrapped willow
ring 57.6 km², delivered=core, wrap boundary adjacency 1.0 both,
hard exclusion elsewhere, EverWell-defined not canon, heroes edited
golden grove wrapped willow + expansion, previews parked. Enriched
each: settlements 7/10 pop 480/1,450, cultivation 0.90/3.20,
grazing 5.50/8.00 within extensive 42.00/48.00 exact, expansion in
process (new/expanding hamlets, waystations, improving tracks),
improved farming/herds (split R01 25/60/15, R02 35/50/15). R01
invented-north declared, dragon-sign/ruins presence-only, no canon
persons, analogue/invented never recovered. Terrain T1–T3 protected
locked overlaps byte-identical, sea mask unchanged, no true stems
(all traces exit edges, DaleWest FALSE d22.11 held), fill 23.00%,
crossings 105, catchments PARTIAL, abort/restore not triggered
(first untapered attempt restored + rerun tapered, declared).
Mosaic seed20261224 8,332 swaps % exact grove/ring fixed. Packages
ME-R01C09-v1.eworld (33+manifest, 46.7 MB) + ME-R02C09-v1.eworld
(33+manifest, 46.9 MB), refuse-overwrite exit 2 both, verify 115
PASS, neighbours 56 + Ered untouched. Contact sheet 60 locked,
Tile Status chart 58 locked Scott style, index map rebuilt,
previous parked. **Status counts now (recomputed CSV/JSON):
locked/compiled 58, partial 7, ecology-preview 0, pending 30,
sea 13** (108 total). Record:
`tiles/cluster-R01C09-R02C09/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Nothing distributed.

Next pair proposal (separate, centre-out arithmetic vs 58 board):
invented-north west ME-R01C07+ME-R01C08 — 3 external locked +
internal, priority-km 632+721=1,353, recommended; Celduin south
ME-R04C11+ME-R05C11 — 3 + internal, 2,020; south-east
ME-R05C11+ME-R06C11 — 3 + internal, 2,097; north-east
ME-R01C10+ME-R01C11 — 3 + internal, 2,166; east Iron Hills
ME-R02C12+ME-R03C12 — 2 + internal, 2,482. Scott rules; nothing
started.

## Update 2026-12-24 — Iron Hills R02C12+R03C12 ECOLOGY-PREVIEW (Scott chose pair)

Scott chose Iron Hills pair — Iron Hills pull over centre-out
multi-contact recommendation (invented-north west
R01C07+R01C08 3+internal, 1,353), declared plainly; this
pair 2 external locked west + internal, priority-km
1,265+1,217=2,482. Preview only, no lock/compile/mosaic,
nothing distributed. R02C12 Iron Hills proper north/central
Dwarven mining range east of Dale/Erebor/Long Lake; R03C12
Iron Hills south, west tributaries to Celduin, east
Wilderland/Rhûn fringe at extent edge; index shorthand
deviating declared, analogue+declared never recovered, no
canon persons, ruins/gates presence-only. HEAD 20/20
E046–E049×N43–N47, overlap sha256 5/5, **nodata 99.38%
cluster cores 99.58/100.00% donor-dominant 80.32%
(86.47/86.50 cores) weakest analogue yet**, base shaping
carries relief. Core land 100/100, max 1,911.9/1,632.7 m, no
sea coast n/a. West seam pre 70.4/165.6 post-feather 0/0
locked wins, fill 17.07%, crossings 95, catchments PARTIAL,
confluences FALSE ×2 + west exit offsets known-open.
Sparse built: R02C12 flora22 fauna18 settlements9 pop755
cult3.60% grazing8.00% within44.00%; R03C12 flora22 fauna19
settlements9 pop855 cult3.01% grazing7.50% within48.01%.
Enriched Dwarven–Dalemen quantified not built: 16 pop~4,600
cult6.00% grazing10.50% / 14 pop~3,400 cult5.00%
grazing10.00%, water-towns built upon water, numerous small
hamlets/villages/mines/logging/boat building, tracks narrow
paths to cobbled heavy-traffic roads. Mallorn A zero
previewed/heroes no golden trees; B grove each in order
R02C12 72.0 km² / R03C12 72.0 km² EverWell-defined not
canon. Heroes enriched traveller+pony verified by eye;
contact sheet 62 frames, Tile Status chart 58 locked + 2
preview dated new file, previous parked. Neighbour manifest
proof 61 clean (58 locked + Ered v1/v2/v3). No
.eworld/mosaic artefacts for preview tiles. Counts:
locked/compiled 58, partial 7, ecology-preview 2, pending
28, sea 13 (108; CSV/JSON/map synced, previous map parked).
Nothing distributed.
Record: `tiles/cluster-R02C12-R03C12/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Lock questions / planned lock steps / next-pair arithmetic
separated in that record. Next-pair recommendation
invented-north west R01C07+R01C08 centre-out (3+internal,
1,353) vs Celduin south R04C11+R05C11 (3+internal, 2,020);
Scott rules, nothing started.

## Update 2026-12-24 — Iron Hills R02C12+R03C12 LOCKED/COMPILED (Scott lock ruling)

Scott ruling verbatim in lock record: cores; mallorn north then
south grove, Pine-wrapped, multiple species; character hardy
Dwarven, Free Folk, Men blend, peaceful but well trained
militias; settlements and tracks, expanding out from natural
resources; correction first, mosaic breakup, compile; next pair.
Executed exactly: R02C12 north grove 72.0 km² pine wrap 57.6 km²
(Scots 28.8 / black 17.28 / mountain 11.52), R03C12 south grove
72.0 km² pine wrap 57.6 km² (Scots 23.04 / black 23.04 /
mountain 11.52), delivered=core, wrap adjacency 1.0 both
enclosed, hard exclusion elsewhere, EverWell-defined not canon.
Hardy each: settlements 16/14 pop 4,600/3,400 (water-town 1,900 /
water-village 1,400 built upon mere water), expanding out from
mines/logging/boatbuilding/water/grazing/roads, tracks narrow
mountain paths to cobbled heavy-traffic roads, militia muster
approx 360/275 peaceful well-trained, cultivation 6.00/5.00,
grazing 10.50/10.00 within extensive 44.00/48.00 exact. Terrain
T1–T4 protected west x<2220 byte-identical, sea mask unchanged,
true stems held (EastDrainSouth exit shift 1.4 km declared),
confluences FALSE held, fill 16.60%, crossings 95, catchments
PARTIAL, abort/restore not triggered (first taper attempt
restored + rerun tapered, declared). Mosaic seed20261224 8,959
swaps % exact grove/wrap fixed. Packages ME-R02C12-v1.eworld
(33+manifest, 47.9 MB) + ME-R03C12-v1.eworld (33+manifest,
47.8 MB), refuse-overwrite exit 2 both, verify 116 PASS,
neighbours 58 + Ered untouched (first compile superseded
willow-text parked, declared). Heroes edited golden grove
Pine-wrapped/water towns/militia, previews parked; contact
sheet 62 locked, Tile Status chart 60 locked Scott style, index
map rebuilt, previous parked. **Status counts now (recomputed
CSV/JSON): locked/compiled 60, partial 7, ecology-preview 0,
pending 28, sea 13** (108 total). Record:
`tiles/cluster-R02C12-R03C12/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Nothing distributed.

Next pair proposal (separate, centre-out arithmetic vs 60
board): invented-north west ME-R01C07+ME-R01C08 — 3 external
locked + internal, priority-km 632+721=1,353, recommended;
Celduin south ME-R04C11+ME-R05C11 — 3 + internal, 2,020;
south-east ME-R05C11+ME-R06C11 — 3 + internal, 2,097;
north-east ME-R01C10+ME-R01C11 — 3 + internal, 2,166;
east-south ME-R04C11+ME-R04C12 — 3 + internal, 2,200. Scott
rules; nothing started.

## Update 2026-12-24 — Invented-north west R01C07+R01C08 ECOLOGY-PREVIEW (Scott chose pair)

Scott chose invented-north west pair — preview only, no
lock/compile/mosaic, nothing distributed. Board before verified
locked 60, partial 7, preview 0, pending 28, sea 13. Both tiles
invented-north/Forodwaith fringe beyond canon map detail declared
plainly, analogue+declared never recovered, EverWell-defined, no
canon persons, presence-only lore. Selection 3 external locked
(S R02C07, S R02C08, E R01C09) + internal, priority-km
632+721=1,353. HEAD 18/18 E035–E040×N47–N49, 10 copied sha256
matched + 8 downloaded size-verified, nodata cores 0.00%/0.00%
donor-dominant 0.00%/0.00% merged proactively (weak low-plain
source, base shaping carries). Core land 100/100, max
2,402.0/1,423.3 m, south/east overlaps post-feather 0/0 (pre south
251.0/825.9, east 82.7/284.6 m plain), fill 26.45%, crossings 93,
catchments PARTIAL, trace/confluence residuals known-open, no
stream burning.
Sparse built: R01C07 flora24 fauna17 settlements4 pop110
cult0.40% grazing3.50% within38.00%; R01C08 flora24 fauna17
settlements5 pop220 cult0.55% grazing4.00% within40.00%,
rotational population-weighted, percentages delivered-calibrated.
Enriched hardy outpost/expansion, improved farming/herds
quantified not built: 7 pop~520 cult0.90% grazing5.50% within42% /
8 pop~760 cult1.10% grazing6.00% within44%, split 25/60/15.
Mallorn A zero previewed/heroes no golden trees; B grove each in
order R01C07 36.0 km² / R01C08 36.0 km², willow-wrapped option
precedent, EverWell-defined not canon. Heroes enriched
traveller+pony verified by eye; contact sheet 64 frames, Tile
Status chart 60 locked + 2 preview dated new file, previous
parked. Neighbour manifest proof 63 clean (60 locked + Ered
v1/v2/v3). No .eworld/mosaic artefacts. Counts:
locked/compiled 60, partial 7, ecology-preview 2, pending 26,
sea 13 (108; CSV/JSON/map synced, previous map parked). Nothing
distributed.
Record: `tiles/cluster-R01C07-R01C08/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Lock questions / planned lock steps / next-pair arithmetic
separated in that record. Next-pair recommendation
invented-north further west R01C05+R01C06 centre-out
(3+internal if preview locks, 1,232) vs Celduin south
R04C11+R05C11 (3+internal, 2,020); Scott rules, nothing started.

## Update 2026-12-24 — Invented-north west R01C07+R01C08 LOCKED/COMPILED (Scott lock ruling)

Scott's lock ruling executed: cores accepted; mallorn **2 spiral
groves, one per tile west then east, pine-and-aspen-wrapped, spiral
geometry declared exact** (`u=(theta/2pi+r/3.6km) mod 1`, pitch
3.6 km/turn, 1.46 turns; mallorn arm exact 36.0 km², pine wrap
28.8 km², aspen wrap 21.6 km² each tile core=delivered, enclosed,
boundary wrap adjacency 1.0, outside adjacency 0, EverWell-defined
not canon, exclusion elsewhere); character **multi-peoples blend as
prosperity spreads** (enriched variant), settlements/tracks
**sturdy, low walls**. Terrain correction T1–T3 first, protected
south/east locked overlaps byte-identical, sea mask unchanged, true
stem MereOutletWest reach TRUE held (exact FALSE d1.80 km residual),
fill 26.36%, crossings 94, catchments PARTIAL, abort/restore not
triggered, pre-state parked hash-verified. Locked R01C07 flora26
fauna17 settlements7 pop520 cult0.90% grazing5.50% within42.00%;
R01C08 flora26 fauna17 settlements8 pop760 cult1.10% grazing6.00%
within44.00%, split 25/60/15. Mosaic seed20261224 8,268 swaps %
exact, spiral fixed. Packages v1 33+manifest each (47.2/46.9 MB),
refuse-overwrite exit 2, independent verify **119 PASS**, neighbours
60 packages 33/33 + Ered v1/v2/v3 untouched. Heroes edited spiral
grove pine/aspen + sturdy low walls, previews parked, contact sheet
64 locked, Tile Status chart 62 locked dated new file previous
parked, map synced previous parked. **Status counts: locked/
compiled 62, partial 7, ecology-preview 0, pending 26, sea 13**
(108; CSV/JSON/map synced). Nothing distributed. Record:
`tiles/cluster-R01C07-R01C08/03-ecology/ECOLOGY-LOCK-RECORD.md`.

Next pair proposal only (separate choice, centre-out multi-contact
arithmetic, nothing started): **ME-R01C05+ME-R01C06** invented-north
further west — 3 external locked (S R02C05, S R02C06, E R01C07) +
internal, priority-km 632+600=1,232, recommended; alternatives
Celduin south ME-R04C11+ME-R05C11 3+internal 2,020, south-east
ME-R05C11+ME-R06C11 3+internal 2,097, invented-north east
ME-R01C10+ME-R01C11 3+internal 2,166. Scott rules.

## Update 2026-12-24 — Invented-north further west R01C05+R01C06 ECOLOGY-PREVIEW (Scott chose pair)

Scott chose invented-north further west pair — preview only, no
lock/compile/mosaic, nothing distributed. Board before verified
locked 62, partial 7, preview 0, pending 26, sea 13. Both tiles
invented-north/Forodwaith fringe beyond canon map detail declared
plainly, analogue+declared never recovered, EverWell-defined, no
canon persons, presence-only lore. Selection 3 external locked
(S R02C05, S R02C06, E R01C07) + internal, priority-km
632+600=1,232. HEAD 18/18 E030–E035×N47–N49, 8 copied sha256
matched + 10 downloaded size-verified, nodata cores 0.00%/0.07%
donor-dominant 0.00%/0.00% merged proactively (weak low-plain
source, base shaping carries; south crest amplitude reduced after
first build, declared in terrain record). Core land 100/100, max
1,389.2/1,748.7 m, south/east overlaps post-feather 0/0 (pre south
160.2/894.1, east 86.8/633.0 m plain), fill 25.84%, crossings 102,
catchments PARTIAL, trace/confluence residuals known-open, no
stream burning.
Sparse built: R01C05 flora24 fauna17 settlements4 pop110
cult0.35% grazing3.25% within36.00%; R01C06 flora24 fauna17
settlements5 pop220 cult0.50% grazing3.75% within39.00%,
rotational population-weighted, percentages delivered-calibrated.
Enriched hardy outpost/expansion, multi-peoples blend prosperity
spreads, sturdy low walls quantified not built: 7 pop~470 cult0.85%
grazing5.25% within40% / 8 pop~700 cult1.05% grazing5.75% within43%,
split 25/60/15. Mallorn A zero previewed/heroes no golden trees;
B grove each in order R01C05 36.0 km² / R01C06 36.0 km², spiral
pine/aspen-wrapped or willow-wrapped options, EverWell-defined not
canon. Heroes enriched traveller+pony verified by eye; contact
sheet 66 frames, Tile Status chart 62 locked + 2 preview dated new
file, previous parked. Neighbour manifest proof 65 clean (62 locked
+ Ered v1/v2/v3). No .eworld/mosaic artefacts. Counts:
locked/compiled 62, partial 7, ecology-preview 2, pending 24,
sea 13 (108; CSV/JSON/map synced, previous map parked). Nothing
distributed.
Record: `tiles/cluster-R01C05-R01C06/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Lock questions / planned lock steps / next-pair arithmetic
separated in that record. Next-pair recommendation invented-north
further west R01C03+R01C04 centre-out (3+internal if preview locks,
1,570) vs Celduin south R04C11+R05C11 (3+internal, 2,020); Scott
rules, nothing started.

## Update 2026-12-24 — Invented-north further west R01C05+R01C06 LOCKED/COMPILED (Scott lock ruling)

Scott's lock ruling executed: cores accepted; mallorn **west then
east 2 cymatic-defined groves, cymatic pattern geometry declared
exact** (Chladni-style `F(r,theta)=sin(2pi*r/2.4km)*cos(3theta)`,
nodal-ring wavelength 2.4 km, 3-fold angular mode; mallorn nodal
bands exact 36.0 km², pine wrap 28.8 km², aspen wrap 21.6 km² each
tile core=delivered, enclosed, boundary wrap adjacency 1.0,
outside adjacency 0, EverWell-defined not canon, hard exclusion
elsewhere, wrap fitting declared); character **each enriched hardy
outpost/expansion, multi-peoples prosperity**; settlements
**sturdy low walls, berms and fortified manors, regular large-scale
patrols, militia encampments and Rangers** (defence forms/patrols
declared per settlement/track). Terrain correction T1–T3 first,
protected south/east locked overlaps byte-identical, sea mask
unchanged, true stem MereOutletWest reach TRUE held (exact FALSE
d1.80 km residual), fill 25.84% -> 25.88% slight increase declared,
crossings 102 -> 99, catchments PARTIAL, abort/restore not
triggered, pre-state parked hash-verified. Locked R01C05 flora26
fauna17 settlements7 pop470 cult0.85% grazing5.25% within40.00%;
R01C06 flora26 fauna17 settlements8 pop700 cult1.05% grazing5.75%
within43.00%, split 25/60/15. Mosaic seed20261224 8,299 swaps %
exact, cymatic fixed. Packages v1 33+manifest each (46.9/47.0 MB),
refuse-overwrite exit 2, independent verify **120 PASS**,
neighbours 62 packages 33/33 + Ered v1/v2/v3 untouched (first
compile superseded parked declared). Heroes edited cymatic grove
pine/aspen + sturdy low walls/berms/militia/patrol, previews parked,
contact sheet 66 locked, Tile Status chart 64 locked dated new file
previous parked, map synced previous parked. **Status counts:
locked/compiled 64, partial 7, ecology-preview 0, pending 24,
sea 13** (108; CSV/JSON/map synced). Nothing distributed. Record:
`tiles/cluster-R01C05-R01C06/03-ecology/ECOLOGY-LOCK-RECORD.md`.

Next pair proposal only (separate choice, centre-out multi-contact
arithmetic recomputed on locked-64 board, nothing started):
**ME-R01C03+ME-R01C04** invented-north further west — 3 external
locked (S R02C03, S R02C04, E R01C05) + internal, priority-km
849+721=1,570, recommended; alternatives Celduin south
ME-R04C11+ME-R05C11 3+internal 2,020, south-east
ME-R05C11+ME-R06C11 3+internal 2,097, invented-north east
ME-R01C10+ME-R01C11 3+internal 2,166, east-south
ME-R04C11+ME-R04C12 3+internal 2,200. Scott rules.

## Update 2026-12-24 — Invented-north further west R01C03+R01C04 ECOLOGY-PREVIEW (Scott chose pair)

Scott chose invented-north further west pair — preview only, no
lock/compile/mosaic, nothing distributed. Board before verified
locked 64, partial 7, preview 0, pending 24, sea 13. Both tiles
invented-north/Forodwaith fringe beyond canon map detail declared
plainly, analogue+declared never recovered, EverWell-defined, no
canon persons, presence-only lore. Selection 3 external locked
(S R02C03, S R02C04, E R01C05) + internal, priority-km
849+721=1,570. HEAD 18/18 E026-E031 x N47-N49, 6 copied sha256
matched + 12 downloaded size-verified, nodata cores 0.00%/0.00%
donor-dominant 0.00%/0.00% merged proactively (weak low-plain
source, base shaping carries). Core land 100/100, max
1,398.8/1,432.7 m, south/east overlaps post-feather 0/0 (pre south
169.5/358.7, east 81.0/184.0 m plain), fill 23.50%, crossings 97,
catchments PARTIAL, trace/confluence residuals known-open, no
stream burning.
Sparse built: R01C03 flora24 fauna17 settlements4 pop110
cult0.30% grazing3.00% within34.00%; R01C04 flora24 fauna17
settlements5 pop220 cult0.40% grazing3.50% within37.00%,
rotational population-weighted, percentages delivered-calibrated.
Enriched hardy outpost/expansion, multi-peoples blend prosperity
spreads, sturdy low walls/berms/fortified manors, patrols/militia/
Rangers quantified not built: 7 pop~420 cult0.75% grazing5.00%
within38% / 8 pop~640 cult0.95% grazing5.50% within41%, split
25/60/15. Mallorn A zero previewed/heroes no golden trees; B grove
each in order R01C03 36.0 km2 / R01C04 36.0 km2, spiral
pine/aspen-wrapped, willow-wrapped or cymatic-defined options,
EverWell-defined not canon. Heroes enriched traveller+pony verified
by eye; contact sheet 68 frames, Tile Status chart 64 locked + 2
preview dated new file, previous parked. Neighbour manifest proof
67 clean (64 locked + Ered v1/v2/v3). No .eworld/mosaic artefacts.
Counts: locked/compiled 64, partial 7, ecology-preview 2,
pending 22, sea 13 (108; CSV/JSON/map synced, previous map parked).
Nothing distributed.
Record: `tiles/cluster-R01C03-R01C04/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Lock questions / planned lock steps / next-pair arithmetic
separated in that record. Next-pair recommendation west edge
R01C02+R02C02 centre-out (3+internal if preview locks, 1,894) vs
Celduin south R04C11+R05C11 (3+internal, 2,020); Scott rules,
nothing started.

## Update 2026-12-24 — Invented-north further west R01C03+R01C04 LOCKED/COMPILED (Scott lock ruling)

Scott's lock ruling executed: cores accepted; mallorn **west then
east grove each, form BLEND of 3: spiral + cymatic + willow** (blend
all three forms in each grove, geometry declared exact
`B = 0.5*(1-|F|) + 0.5*S`, cymatic
`F(r,theta)=sin(2pi*r/2.4km)*cos(3theta)`, spiral
`S=(cos(theta-2pi*r/3.6km)+1)/2` pitch 3.6 km/turn; mallorn blended
bands exact 36.0 km², willow wrap 50.4 km² each tile core=delivered,
enclosed, boundary wrap adjacency 1.0, outside adjacency 0,
EverWell-defined not canon, hard exclusion elsewhere); character
**each enriched**; settlements **sturdy walls, berms, fortified
manors, patrols** (plus militia/Rangers per enriched character,
defence forms/patrols declared per settlement/track). Terrain
correction T1–T3 first, protected south/east locked overlaps
byte-identical, sea mask unchanged, true stem MereOutletWest reach
TRUE held (exact FALSE d1.80 km residual), fill 23.50% -> 23.54%
slight increase declared, crossings 97 -> 97, catchments PARTIAL,
DownsNorthTrib trace-end shift declared, abort/restore not
triggered, pre-state parked hash-verified. Locked R01C03 flora25
fauna17 settlements7 pop420 cult0.75% grazing5.00% within38.00%;
R01C04 flora25 fauna17 settlements8 pop640 cult0.95% grazing5.50%
within41.00%, split 25/60/15. Mosaic seed20261224 8,354 swaps %
exact, blend fixed. Packages v1 33+manifest each (47.2/47.0 MB),
refuse-overwrite exit 2, independent verify **122 PASS**,
neighbours 64 packages 33/33 + Ered v1/v2/v3 untouched. Heroes
edited blended grove willow + sturdy walls/berms/manor/militia/
patrol, previews parked, contact sheet 68 locked, Tile Status chart
66 locked dated new file previous parked, map synced previous
parked. **Status counts: locked/compiled 66, partial 7,
ecology-preview 0, pending 22, sea 13** (108; CSV/JSON/map synced).
Nothing distributed. Record:
`tiles/cluster-R01C03-R01C04/03-ecology/ECOLOGY-LOCK-RECORD.md`.

Next pair proposal only (separate choice, centre-out multi-contact
arithmetic recomputed on locked-66 board, nothing started):
**ME-R01C02+ME-R02C02** west edge — 3 external locked (R01C02
E R01C03; R02C02 E R02C03, S R03C02) + internal, priority-km
1000+894=1,894, recommended (sea-context country noted);
alternatives Celduin south ME-R04C11+ME-R05C11 3+internal 2,020,
south-east ME-R05C11+ME-R06C11 3+internal 2,097, invented-north
east ME-R01C10+ME-R01C11 3+internal 2,166, east-south
ME-R04C11+ME-R04C12 3+internal 2,200. Scott rules.

## Update 2026-12-24 — west edge pair ecology preview (NOT LOCKED)

ME-R01C02 + ME-R02C02 preview + heroes only: NO lock, NO compile, NO
mosaic breakup, nothing distributed. R01C02 invented-north /
Forodwaith fringe cold bay EverWell-defined declared; R02C02 north
Lindon coast canon structure; analogue+declared, never recovered.
Core land 69.97%/78.25%, core max 1,369.9/1,604.3 m, delivered sea
31.76%/26.33%, nodata 0.00%/0.00%, donor-dominant 0.00%/0.00%
merged proactively. Seams east/south post-feather 0/0, pre-blend
east 269.4/577.9 m and south 153.5/530.3 m plain; fill 13.89%,
crossings 64, catchments PARTIAL, confluence/basin residuals
known-open, no stream burning. Sparse built: flora 29/29, fauna
22/29, settlements 4/5, pop 105/470, cultivation 0.30%/2.20%
delivered (0.44%/2.99% of land), grazing 3.00%/7.00% within
34.00%/48.00% rotational population-weighted split 25/60/15.
Enriched quantified not built (heroes show it): R01 hardy outpost
7 pop ~420 cult 0.75% grazing 5.00/38.00 sturdy walls/berms/manors/
patrols/militia/Rangers; R02 prosperous coastal trade 9 pop ~1,650
cult 4.50% grazing 10.00/54.00 sheltered bays/fish ponds/markets/
tea houses a day's walk/prosperous coast track. Mallorn zero
previewed; option B per tile in order R01C02 then R02C02 grove
36.0/72.0 km² spiral pine/aspen-wrapped, willow-wrapped,
cymatic-defined or blend, EverWell-defined not canon. Heroes
2560×1440 verified by eye, contact sheet 70, Tile Status chart
66 locked + 2 preview dated new file previous parked, map synced
previous parked. Neighbour manifest proof 69 clean, neighbours
untouched, no .eworld/mosaic artefacts. **Status counts:
locked/compiled 66, partial 7, ecology-preview 2, pending 20,
sea 13** (108; CSV/JSON/map synced). Record:
`tiles/cluster-R01C02-R02C02/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered; planned lock steps correction first,
mosaic breakup, compile; next pair separate choice Celduin south
ME-R04C11+ME-R05C11 recommended 3+internal priority-km 2,020).
Nothing distributed.

## Update 2026-12-24 — west edge pair R01C02+R02C02 LOCKED/COMPILED (Scott lock ruling)

Scott's lock ruling executed: cores accepted; mallorn north then south
**"start of grove" young/small starting grove each** (R01C02 exact
14.4 km² nurse wrap 20.16, R02C02 exact 28.8 km² nurse wrap 40.32;
40% of previewed 36.0/72.0, half-option not integer 240 m cells north
declared; EverWell-defined not canon, hard exclusion elsewhere,
enclosed wrap adjacency 1.0 outside 0); character **enriched each**;
**colorful settlements, high walls, fortified manors, patrols north;
coastal trade south** sheltered bays/fish ponds/markets/tea houses a
day's walk apart/prosperous coast track. Terrain correction T1–T3
first, protected east/south locked overlaps byte-identical, sea mask
unchanged, true stem NorthLindonTrib reach TRUE held (exact FALSE
d0.45 km), BayTrib reach TRUE d0.58, MereOutlet FALSE residual, fill
13.89% -> 13.76%, crossings 64 -> 61, catchments PARTIAL, pre-state
parked hash-verified (duplicate correction caught, restored
byte-identical, single pass re-run declared). Locked R01C02 flora30
fauna22 settlements7 pop420 cult0.75% graz5.00% within38.00%;
R02C02 flora30 fauna29 settlements9 pop1650 cult4.50% graz10.00%
within54.00%, split 25/60/15. Mosaic seed20261224 6,410 swaps %
exact, grove fixed. Packages v1 33+manifest each (46.9/48.0 MB),
refuse-overwrite exit 2, independent verify **124 PASS**, neighbours
66 packages 33/33 + Ered v1/v2/v3 untouched. Heroes edited colorful
high walls/fortified manors/patrols north, fish ponds/markets/tea
house south, young golden saplings in nurse wrap, previews parked,
contact sheet 70 locked, Tile Status chart 68 locked dated new file
previous parked, map synced previous parked. **Status counts:
locked/compiled 68, partial 7, ecology-preview 0, pending 20,
sea 13** (108; CSV/JSON/map synced). Nothing distributed. Record:
`tiles/cluster-R01C02-R02C02/03-ecology/ECOLOGY-LOCK-RECORD.md`.

Next pair proposal only (separate choice, centre-out multi-contact
arithmetic recomputed on locked-68 board, nothing started):
**ME-R04C11+ME-R05C11** Celduin south — 3 external locked
(N R03C11, W R04C10, W R05C10) + internal, priority-km 2,020,
recommended; alternatives south-east ME-R05C11+ME-R06C11
3+internal 2,097, invented-north east ME-R01C10+ME-R01C11
3+internal 2,166, east-south ME-R04C11+ME-R04C12 3+internal 2,200.
Scott rules.

## Update 2026-12-24 — Celduin south pair R04C11+R05C11 ECOLOGY-PREVIEW (Scott chose pair)

Scott chose Celduin south pair over south-east — preview only, no
lock/compile/mosaic, nothing distributed. Board before verified
locked 68, partial 7, preview 0, pending 20, sea 13. R04C11
Celduin main south/Wilderland east/east-eaves fringe/Iron Hills
foothills context; R05C11 Celduin south Rhun approach (no sea in
core, land 100% both), Brown Lands fringe, Dagorlad/Dorwinion far
context presence-only; index shorthand deviating declared,
analogue+declared never recovered, no canon persons, ruins/gates
presence-only. Selection 3 external locked (N R03C11, W R04C10,
W R05C10) + internal, priority-km 1000+1020=2,020. HEAD 9/15
E044-E046 x N40-N44, 6 absent Caspian, 7 copied sha256 matched +
2 downloaded size-verified, nodata cores 3.75%/83.35%
donor-dominant 1.14%/72.07% merged proactively. Core max
910.3/1726.7 m (south max feather artefact declared), seams
north/west post-feather 0/0 (pre north 81.0/286.7, west
65.7/1140.5 m plain), fill 26.58%, crossings 93, catchments
PARTIAL, confluence reach TRUE x4/FALSE x2 exact FALSE x6
known-open, no stream burning.
Sparse built: R04C11 flora22 fauna19 settlements8 pop965
cult3.20% grazing8.00% within48.00%; R05C11 flora22 fauna18
settlements7 pop760 cult2.64% grazing7.50% within50.85%,
rotational population-weighted split 35/50/15, delivered-
calibrated (south drift declared). Enriched Dwarven+Dalemen
water-town prosperous trade/well patrolled/crossroads
accommodations quantified not built: 13 pop~2400 cult5.40%
grazing10.50/52.00 / 11 pop~1750 cult4.40% grazing9.50/54.00.
Mallorn A zero previewed/heroes no golden trees; B grove each
in order R04C11 72.0 km2 / R05C11 72.0 km2 plain/willow/
pine-aspen/spiral/cymatic/blend/start-of-grove options,
EverWell-defined not canon. Heroes enriched traveller+pony
verified by eye; contact sheet 72 frames, Tile Status chart
68 locked + 2 preview dated new file, previous parked.
Neighbour manifest proof 71 clean (68 locked + Ered v1/v2/v3).
No .eworld/mosaic artefacts. Counts: locked/compiled 68,
partial 7, ecology-preview 2, pending 18, sea 13 (108;
CSV/JSON/map synced, previous map parked). Nothing distributed.
Record: `tiles/cluster-R04C11-R05C11/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Lock questions / planned lock steps / next-pair arithmetic
separated in that record. Next-pair recommendation
invented-north east R01C10+R01C11 centre-out (3+internal if
preview locks, 2,166) vs Celduin continuation R06C11+R06C12
(3+internal, 2,342); Scott rules, nothing started.

## Update 2026-12-24 — Celduin south pair locked/compiled (Scott lock ruling)

Scott ruled: cores accepted; mallorn simple grove each
R04C11 72.0 km2 / R05C11 72.0 km2 exact EverWell-defined not
canon, exclusion elsewhere; enriched each (R04C11 settlements
13 pop 2,400 cultivation 5.40% grazing 10.50/52.00; R05C11
11 pop 1,750 cultivation 4.40% grazing 9.50/54.00);
settlements water towns/mines/logging/boatbuilding/patrols
colourful sturdy; terrain correction first, seeded mosaic
breakup percentages exact, compile .eworld v1 refuse-overwrite
33+manifest; heroes edited golden grove verified by eye,
contact sheet + Tile Status chart 70 locked in Scott style,
previous parked; neighbours untouched verified. Nothing
distributed. Flora 22/22, fauna 19/18, land 100/100%, core
max 902.0/1716.6 m. Correction T1-T3 protected north y<620 +
west x<2020 byte-identical, sea mask unchanged, changed
21,900,752 cells max |Δ| 30.0 m, fill 26.58→26.08%,
crossings 93→94, reach TRUE x4 held (EastStreamSouth
d1.40→1.92 worsened declared), reach FALSE x2 held, exact
FALSE x6, catchments PARTIAL known-open. Mosaic seed
20261224, 9,210 swaps, percentages exact. Packages
ME-R04C11-v1.eworld 48.4 MB + ME-R05C11-v1.eworld 48.2 MB,
refuse-overwrite exit 2, independent verification 128 PASS,
neighbours 68 locked + Ered v1/v2/v3 untouched. Contact
sheet 72 frames (70 locked + 2 partial), chart
tile-status-2026-12-24-70-locked.png, index map synced,
previous parked. Status: locked/compiled 70, partial 7,
ecology-preview 0, pending 18, sea 13 (108; CSV/JSON/map
synced). Record:
`tiles/cluster-R04C11-R05C11/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Next pair proposal (Scott rules): invented-north east
ME-R01C10+ME-R01C11, 3 external locked + internal,
priority-km 1000+1166=2,166, recommended centre-out
multi-contact; alternatives Celduin continuation
ME-R06C11+ME-R06C12 3+internal 2,342, east
ME-R04C12+ME-R05C12 3+internal 2,417. Nothing started.

## Update 2026-12-24 — Invented-north east pair R01C10+R01C11 ECOLOGY-PREVIEW

Preview only, no lock/compile/mosaic, nothing distributed. Board
before verified locked 70, partial 7, preview 0, pending 18, sea 13.
Both invented-north/Forodwaith fringe beyond canon map detail
declared, analogue+declared never recovered, Dale approach/Long
Lake north + Erebor/Dale north fringe south context only, no canon
persons/river. Selection 3 external locked (W R01C09, S R02C10,
S R02C11) + internal, priority-km 1000+1166=2,166. HEAD 18/18
E041-E046 x N47-N49, 10 copied sha256 matched + 8 downloaded
size-verified (truncated transfers resumed, declared), nodata
cores 0.00%/14.68% donor-dominant 0.00%/12.82% merged
proactively. Core land 100%/100%, max 1,474.8/1,248.9 m, seams
west/south post-feather 0/0 (pre south median 314.5, west 107.9 m
plain), fill 22.78%, crossings 96, catchments PARTIAL, confluence
reach TRUE exact FALSE d1.12 km, trace residuals known-open, no
stream burning.
Sparse built: R01C10 flora24 fauna17 settlements5 pop230
cult0.61% grazing4.00% within40.00%; R01C11 flora24 fauna17
settlements6 pop235 cult0.75% grazing4.50% within42.00%,
rotational population-weighted split 25/60/15, delivered-
calibrated (west drift declared). Enriched hardy outpost/
expansion quantified not built: 8 pop~640 cult1.10% graz6.00/44.00
/ 9 pop~900 cult1.40% graz6.50/46.00, sturdy walls/berms/
fortified manors/patrols/militia, multi-peoples blend from Dale.
Mallorn A zero previewed/heroes no golden trees; B grove each
36.0 km2 plain/willow/pine-aspen/spiral/cymatic/blend/start14.4
options, EverWell-defined not canon. Heroes enriched traveller+
pony verified by eye; contact sheet 74 frames, Tile Status chart
70 locked + 2 preview dated new file, previous parked.
Neighbour manifest proof 73 clean (70 locked + Ered v1/v2/v3).
No .eworld/mosaic artefacts. Counts: locked/compiled 70,
partial 7, ecology-preview 2, pending 16, sea 13 (108;
CSV/JSON/map synced, previous map parked). Nothing distributed.
Record: `tiles/cluster-R01C10-R01C11/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Lock questions / planned lock steps / next-pair arithmetic
separated in that record. Next-pair recommendation Celduin
continuation R06C11+R06C12 (3+internal, 2,342) vs east
R04C12+R05C12 (3+internal, 2,417) vs invented-north finish
R01C12 single (2 contacts if preview locks, 1,342); Scott rules,
nothing started.

## Update 2026-12-24 — Invented-north east pair locked/compiled (Scott lock ruling)

Scott ruled: cores accepted; mallorn west then east simple
grove each R01C10 36.0 km2 / R01C11 36.0 km2 exact
EverWell-defined not canon, exclusion elsewhere; character
each enriched (R01C10 settlements 8 pop 640 cultivation
1.10% grazing 6.00/44.00; R01C11 9 pop 900 cultivation
1.40% grazing 6.50/46.00); sturdy settlements, dense
glades and thickets riverside, walls/berms/fortified
manors/patrols/militia/Rangers; terrain correction first,
seeded mosaic breakup percentages exact, compile .eworld
v1 refuse-overwrite 33+manifest; heroes edited golden
grove + dense glades/thickets verified by eye, contact
sheet + Tile Status chart 72 locked in Scott style,
previous parked; neighbours untouched verified. Nothing
distributed. Flora 26/26, fauna 17/17, land 100/100%,
core max 1474.8/1248.9 m, dense glade dominant
1.71/1.64% thicket 0.51/0.51%. Correction T1-T3 protected
west x<1820 + south y>=180 byte-identical, sea mask
unchanged, changed 9,279,982 cells max |delta| 32.3 m,
fill 22.78->22.59%, crossings 96->97, MereOutletWest reach
TRUE held d1.12->1.17 exact FALSE, catchments PARTIAL
known-open. Mosaic seed 20261224, 8,734 swaps, percentages
exact. Packages ME-R01C10-v1.eworld 46.7 MB +
ME-R01C11-v1.eworld 47.0 MB, refuse-overwrite exit 2,
independent verification 131 PASS, neighbours 70 locked +
Ered v1/v2/v3 untouched. Contact sheet 74 frames (72
locked + 2 partial), chart
tile-status-2026-12-24-72-locked.png, index map synced,
previous parked. Status: locked/compiled 72, partial 7,
ecology-preview 0, pending 16, sea 13 (108; CSV/JSON/map
synced). Record:
`tiles/cluster-R01C10-R01C11/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Next pair proposal (Scott rules): Celduin continuation
ME-R06C11+ME-R06C12, 3 external locked + internal,
priority-km 1077+1265=2,342, recommended centre-out
multi-contact; alternatives east ME-R04C12+ME-R05C12
3+internal 2,417, invented-north finish ME-R01C12 single
2 contacts 1,342. Nothing started.

## Update 2026-12-24 — Invented-north finish single R01C12 ECOLOGY-PREVIEW

Scott chose invented-north finish single (finish row 1) over
Celduin continuation — preview only, no lock/compile/mosaic,
nothing distributed. Board before verified locked 72, partial 7,
preview 0, pending 16, sea 13. R01C12 invented-north/Forodwaith
fringe east edge beyond canon detail declared, analogue+declared
never recovered, Iron Hills foothills south context, no canon
persons/river. Selection 2 external locked (W R01C11, S R02C12),
priority-km 1,342. HEAD 12/12 E046-E049 x N47-N49, 6 copied
sha256 matched + 6 downloaded size-exact, nodata core 47.40%
donor-dominant 34.19% merged proactively. Core land 100%, max
1,296.3 m, seams west/south post-feather 0/0 locked wins (pre
west 182.6/321.5, south 193.2/496.3 m plain), fill 25.44%,
crossings 50, catchments PARTIAL, confluence reach TRUE exact
FALSE d2.44 km, traces exit west/south locked aprons, no burning.
Sparse built: flora 24 fauna 17 settlements 6 pop 270 cult 0.80%
grazing 4.50% within 42.00%, rotational population-weighted
split 25/60/15. Enriched sturdy/dense-glade quantified not built:
9 pop ~950 cult 1.50% graz 6.50/46.00, dense riverside glades
1.70%/thickets 0.55%, walls/berms/fortified manors/patrols/
militia/Rangers, market/inn/waystations/tea house, Dwarven+
Dalemen+Free Folk blend. Mallorn A zero previewed/hero no golden
trees; B grove 36.0 km2 plain/willow/pine-aspen/spiral/cymatic/
blend/start14.4 options, EverWell-defined not canon. Hero
enriched traveller+pony verified by eye; contact sheet 75 frames,
Tile Status chart 72 locked + 1 preview dated new file, previous
parked. Neighbour manifest proof 75 clean. Process deviation
declared in record (unadapted prior ecology script regenerated
R01C10/R01C11 per-tile preview files; cluster stats restored
byte-identical from parked; packages untouched). No
.eworld/mosaic artefacts. Counts: locked/compiled 72, partial 7,
ecology-preview 1, pending 15, sea 13 (108; CSV/JSON/map synced,
previous map parked). Nothing distributed.
Record: `tiles/cluster-R01C12-single/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Lock questions / planned lock steps / next-pair arithmetic
separated in that record. Next-pair recommendation Celduin
continuation R06C11+R06C12 centre-out (3+internal if preview
locks, 2,342) vs east R04C12+R05C12 (3+internal, 2,417);
Scott rules, nothing started.

## Update 2026-12-24 — Invented-north finish single R01C12 LOCKED (row 1 complete)

Scott's lock ruling executed: core accepted; mallorn **YOUNG grove**
start-of-grove saplings exact **14.4 km²** (40% of previewed mature
36.0, west-edge precedent) nurse wrap exact **20.16 km²** centre
(2310,130), EverWell-defined not canon, exclusion elsewhere;
**enriched** sturdy diverse settlements 9 pop 950, cultivation
1.50%, grazing 6.50/46.00 split 25/60/15, dense riverside glades
2.44%/thickets 0.74% (denser than quantified 1.70/0.55 declared),
walls/berms/fortified manors/patrols/militia/Rangers, market/inn/
waystations/tea house, Dwarven+Dalemen+Free Folk blend, flora 27
fauna 17. Terrain correction T1–T3 first (protected west x<2220 +
south y>=180 byte-identical, fill 25.44→25.06%, crossings 50→51,
confluence reach TRUE held exact FALSE d2.44→2.38 km, seams post
0/0, catchments PARTIAL known-open), seeded mosaic breakup 4,615
swaps percentages exact grove/nurse fixed, compile
ME-R01C12-v1.eworld 33 artifacts + manifest 47.5 MB
refuse-overwrite exit 2, independent verification 112 PASS,
neighbours 72 locked + Ered v1/v2/v3 untouched. Hero edited young
golden grove in nurse ring + sturdy diverse settlements verified
by eye, preview parked; contact sheet 75 frames (73 locked +
2 partial), Tile Status chart 73 locked dated new file previous
parked, index map synced previous parked. **Row 1 complete.
Status: locked/compiled 73, partial 7, ecology-preview 0,
pending 15, sea 13 (108; CSV/JSON/map synced).** Record:
`tiles/cluster-R01C12-single/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Next pair proposal only (Scott rules, nothing started): Celduin
continuation ME-R06C11+ME-R06C12, 3 external locked + internal,
priority-km 1077+1265=2,342, recommended centre-out multi-contact;
alternative east ME-R04C12+ME-R05C12, 3 + internal, 2,417.
Nothing distributed.

## Update 2026-12-24 — Celduin continuation pair R06C11+R06C12 ECOLOGY-PREVIEW

Scott chose Celduin continuation — preview only, no
lock/compile/mosaic, nothing distributed. Board before verified
locked 73, partial 7, preview 0, pending 15, sea 13, row 1
complete. R06C11 lower Celduin/Dagorlad east/Dorwinion west
fringe (land 100% core); R06C12 Dorwinion + NW Sea of Rhun
inland-sea shore eastern core (land 74.69% core, EverWell-defined
shoreline) + Celduin mouth/delta; index shorthand deviating
declared, analogue+declared never recovered, no canon persons,
ruins/gates presence-only. Selection 3 external locked
(N R05C11, W R06C10, S R07C11) + internal, priority-km
1077+1265=2,342. HEAD 2/18 E044-E049 x N38-N40, 16 absent
Caspian, 1 copied sha256 matched + 1 downloaded size-verified,
nodata cores 95.55%/92.58% donor-dominant 60.35%/89.61% merged
proactively. Core max 1661.9/1241.5 m feather artefacts declared,
seams north/west/south post-feather 0/0 (pre north 48.3/1220.7,
west 583.5/1190.4, south 716.7/825.2 m plain), fill 17.94%,
crossings 85, catchments PARTIAL, confluence reach TRUE x3
exact FALSE x3, Celduin trace to Rhun sea TRUE, no stream burning.
Sparse built: R06C11 flora22 fauna18 settlements8 pop900
cult3.01% grazing8.50% within50.00%; R06C12 flora22 fauna19
settlements9 pop1045 cult3.60% delivered=5.18% land
grazing7.33% within43.51% drift declared, rotational
population-weighted split 35/50/15. Enriched prosperous
sturdy/diverse/colourful walls/berms/manors/patrols/militia/
Rangers/dense glades + coastal sheltered bays/fish ponds/
markets/tea houses/coast track quantified not built (heroes
show it): 13 pop~2400 cult5.20% graz10.50/54.00 /
14 pop~2900 cult6.00% graz9.00/46.00. Mallorn A zero
previewed/heroes no golden trees; B grove each in order
R06C11 72.0 km2 / R06C12 72.0 km2 plain/willow/pine-aspen/
spiral/cymatic/blend/start-of-grove 28.8 options,
EverWell-defined not canon. Heroes enriched traveller+pony
verified by eye (parallel returns crossed, corrected by viewed
content declared); contact sheet 77 frames, Tile Status chart
73 locked + 2 preview dated new file, previous parked.
Neighbour manifest proof 76 clean (73 locked + Ered v1/v2/v3).
No .eworld/mosaic artefacts. Counts: locked/compiled 73,
partial 7, ecology-preview 2, pending 13, sea 13 (108;
CSV/JSON/map synced, previous map parked). Nothing distributed.
Record: `tiles/cluster-R06C11-R06C12/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Lock questions / planned lock steps / next-pair arithmetic
separated in that record. Next-pair recommendation east
R04C12+R05C12 centre-out (4+internal if preview locks, 2,417)
vs south-east R07C12+R08C12 (3+internal, 2,746); Scott rules,
nothing started.

## Update 2026-12-24 — Celduin continuation pair R06C11+R06C12 LOCKED/COMPILED

Scott lock ruling executed: cores accepted; mallorn west then
east SMALL simple grove each 36.0 km2 exact (small precedent,
less than 72.0 option) EverWell-defined not canon exclusion
elsewhere; character each enriched prosperous sturdy diverse
colourful walls/berms/fortified manors/large patrols/militia/
Rangers/dense glades, water towns/mines/logging/boatbuilding/
cobbled road, east prosperous coastal trade sheltered bays/
fish ponds/markets/tea houses a day's walk apart/coast track.
R06C11 flora22 fauna18 settlements13 pop2400 cult5.20%
graz10.50/54.00 land100% core max1661.9m; R06C12 flora22
fauna19 settlements14 pop2900 cult6.00% graz9.00/46.00
land74.69% core EverWell-defined Rhun shoreline Celduin mouth,
core max1235.9m; analogue+declared never recovered, nodata
95.55/92.58% donor60.35/89.61%. Correction T1-T3 first,
pre-state parked hash-verified 8/8, protected north/west/south
byte-identical sea mask unchanged, reach TRUE x3 held exact
FALSE x3, Celduin trace to Rhun sea TRUE, fill17.94->17.52%
crossings85 catchments PARTIAL, seams post 0/0; mosaic seed
20261224 7501 swaps percentages/groves exact; packages
ME-R06C11-v1.eworld 33+manifest 47.7MB, ME-R06C12-v1.eworld
33+manifest 46.8MB, refuse-overwrite exit2, verify133 PASS,
neighbours73+Ered untouched. Heroes edited small simple golden
grove each + diverse colourful walled settlements/manors/
patrols east coastal trade, previews parked, verified by eye;
contact sheet77 locked, Tile Status chart75 locked dated new
file previous parked, index map synced previous parked.
**Status: locked/compiled 75, partial 7, ecology-preview 0,
pending 13, sea 13 (108; CSV/JSON/map synced).** Record:
`tiles/cluster-R06C11-R06C12/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Next pair proposal only (Scott rules, nothing started): east
ME-R04C12+ME-R05C12, 4 external locked + internal,
priority-km 1200+1217=2,417, recommended centre-out
multi-contact; alternative south-east ME-R07C12+ME-R08C12,
3 + internal, 1342+1404=2,746. Nothing distributed.

## Update 2026-12-25 — East pair R04C12+R05C12 ECOLOGY-PREVIEW (Scott chose Christmas morning)

Preview + heroes only: NO lock, NO compile, NO mosaic
breakup, nothing distributed. Board before verified on disk
exactly as expected: locked/compiled 75, partial 7, preview
0, pending 13, sea 13 (108), no discrepancy. Selection
recomputed: 4 external locked (R04C12 N R03C12 Iron Hills
south, W R04C11 Celduin; R05C12 W R05C11, S R06C12
Dorwinion/Rhûn shore) + internal seam, priority-km
1200+1217=2,417. R04C12 Iron Hills south foothills east /
Wilderland east plain / Rhûn fringe NW-shore approach (land
99.71% core, max 1001.5 m); R05C12 Wilderland plain south /
Sea of Rhûn west shore sheltered bay / Dorwinion north
fringe (land 77.27% core, max 900.4 m, EverWell-defined
shoreline bending east northward to meet sea-free locked
north strip, joining locked south shore x~2345); index
shorthand deviating declared, analogue+declared never
recovered, no canon persons, ruins presence-only. HEAD
12/20 E046-E049 x N40-N44, 8 absent Caspian, 9 copied
sha256 matched + 3 downloaded size-verified, nodata cores
75.94%/88.66% donor-dominant 64.05%/65.69% merged
proactively. Seams north/west/south post-feather 0/0 (pre
north 230.0/393.2, west 52.3/159.1, south 116.8/211.5 m
plain), fill 20.20%, crossings 60, catchments PARTIAL,
confluence reach TRUE x2 exact FALSE x2, no stream burning.
Sparse built: R04C12 flora22 fauna18 settlements8 pop915
cult3.44% grazing9.00% within50.00%; R05C12 flora22 fauna19
settlements9 pop1210 cult3.60% delivered=4.86% land
grazing8.64% within44.00% drift declared, rotational
population-weighted split 35/50/15. Enriched prosperous
sturdy/diverse/colourful walls/berms/manors/patrols/
militia/Rangers/dense glades + coastal sheltered bays/fish
ponds/markets/tea houses/coast track quantified not built
(heroes show it): 13 pop~2400 cult5.40% graz10.50/54.00 /
14 pop~2900 cult6.00% graz9.50/48.00. Mallorn A zero
previewed/heroes no golden trees; B grove each in order
R04C12 72.0 km2 / R05C12 72.0 km2 plain/simple/willow/
pine-aspen/spiral/cymatic/blend/young/small36.0/start28.8
options, EverWell-defined not canon. Heroes enriched
traveller+pony verified by eye; contact sheet 79 frames,
Tile Status chart 75 locked + 2 preview dated new file,
previous parked. Neighbour manifest proof 78 clean (75
locked + Ered v1/v2/v3). No .eworld/mosaic artefacts.
Counts: locked/compiled 75, partial 7, ecology-preview 2,
pending 11, sea 13 (108; CSV/JSON/map synced, previous map
parked). Nothing distributed.
Record: `tiles/cluster-R04C12-R05C12/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Lock questions / planned lock steps / next-pair arithmetic
separated in that record. Next-pair recommendation
south-east R07C12+R08C12 centre-out multi-contact (3+internal
if preview locks, 2,746) vs south-row start R09C05+R09C06
(2 partial + internal, 661); Scott rules, nothing started.

## Update 2026-12-25 — East pair R04C12+R05C12 LOCKED (Scott ruling)

Scott lock ruling executed exactly: cores + EverWell-defined
shoreline bend east northward accepted; mallorn north then south
COZY grove each (cozy = small sheltered intimate grove, small
precedent 36.0 km² exact each delivered = core, interpretation
declared as no cozy definition on disk), EverWell-defined not
canon, hard exclusion elsewhere; character each enriched;
settlements diverse colourful wall AND roof styles declared per
settlement, fortified + petty manors, foot + mounted patrols
daily/weekly declared routes, coastal trade south (sheltered
bay, fish ponds, markets, tea houses a day's walk apart,
prosperous coast track, water towns), burgeoning trade north
and east (growing markets, caravan/ford traffic, graded tracks
to Iron Hills/Dale north and Rhûn east, warehouses/inns).
Board before verified on disk: locked 75, partial 7,
ecology-preview 2, pending 11, sea 13, no discrepancy.
R04C12 land 99.71% core, core max 991.9 m post-correction;
R05C12 land 77.27% core, core max 896.5 m; analogue+declared
never recovered, nodata 75.94%/88.66% donor 64.05%/65.69%.
Correction T1–T3 first: pre-state parked hash-verified 8/8,
protected north/west/south byte-identical, sea mask unchanged,
no stream burning, changed 16,343,721 cells max |Δ| 36.0 m
declared, fill 20.20%→19.68%, crossings 60 held, confluence
reach TRUE x2 held (d3.33/d0.31) exact FALSE x2, all five
traces to sea TRUE, abort/restore not triggered, seams post
0/0, catchments PARTIAL. Enriched built: R04C12 flora 22 fauna
18 settlements 13 pop 2,400 cult 5.40% graz 10.50/54.00;
R05C12 flora 22 fauna 19 settlements 14 pop 2,900 cult 6.00%
graz 9.50/48.00, rotational population-weighted split 35/50/15.
Mosaic seed 20261225, 8,463 swaps, percentages/groves exact.
Compile ME-R04C12-v1.eworld (33+manifest, 48.0 MB) +
ME-R05C12-v1.eworld (33+manifest, 47.1 MB) refuse-overwrite
tested exit 2, independent verification 140 PASS, neighbours
75 locked + Ered v1/v2/v3 untouched (78 entries). Heroes
edited cozy golden grove each, colourful walls/roofs, manors,
patrols, trade; verified by eye, previews parked (foot patrols
not distinct in frame, declared); contact sheet 79 frames
(77 locked + 2 partial), Tile Status chart 77 locked dated new
file, previous parked, index map synced previous parked.
**Counts: locked/compiled 77, partial 7, ecology-preview 0,
pending 11, sea 13 (108; CSV/JSON/map synced).** Record:
`tiles/cluster-R04C12-R05C12/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Next pair proposal only, recomputed locked-77 centre-out
multi-contact (Scott rules, nothing started): south-east
ME-R07C12+ME-R08C12, 3 external locked + internal,
priority-km 1342+1404=2,746, recommended completing east
column; south row ME-R09C07+ME-R09C08, 2 external locked +
internal, 500+671=1,171; south-row start ME-R09C05+ME-R09C06,
2 partial + internal, 661. Nothing distributed.

## Update 2026-12-25 — south-east pair ecology preview (NOT LOCKED)

ME-R07C12 + ME-R08C12 previewed, completing east column rows 4–8 at
preview (R09C12 remains south). Board before verified on disk:
locked 77, partial 7, ecology-preview 0, pending 11, sea 13, no
discrepancy. 3 external locked contacts + internal seam,
priority-km 1342+1404=2,746. R07C12 Lithlad east ash/steppe /
Rhûn southern shore NE corner / Khand north fringe, land 89.68%
core, max 1248.2 m; R08C12 Nurnen east shore closing rx115
EverWell-defined (maximal rx165 land 41.76% quantified, not
previewed) / Khand west fringe, land 63.34% core, max 1232.5 m;
index Rhûn/Khand deviating declared, analogue+declared never
recovered, nodata 21.62%/0.00%, donor 13.38%/0.00%. Seams
post-feather 0/0, pre-blend medians 465.1/253.2 m plain, feather
sea-floor plunge (min −243.7 m) + bar artefacts residual, fill
13.76%, crossings 52, confluence reach TRUE x2 exact FALSE
d0.18/d0.13, catchments PARTIAL. Sparse built: R07C12 flora 22
fauna 21 settlements 8 pop 935 cult 3.00% graz 8.50/48.00;
R08C12 flora 22 fauna 21 settlements 9 pop 1,160 cult 3.52%
graz 8.13/45.24. Enriched quantified not built: 13/2,400/5.00%/
10.00/52 and 14/2,700/5.60%/9.00/46, prosperous sturdy/diverse/
colourful walls/manors/patrols, Rhûn + Nurnen shore coastal
trade, burgeoning Khand trade. Mallorn A zero/zero previewed
heroes no golden trees; B 72.0 km² each (144.0 expansive option
south, 36.0 small/cozy, 28.8 start), forms declared,
EverWell-defined not canon. Heroes enriched verified by eye;
contact sheet 81 frames (77 locked + 2 preview + 2 partial),
previous parked; Tile Status chart 77 locked + 2 preview dated
new file, previous parked; index map synced, previous parked.
Neighbours manifest proof 80 entries clean. **Counts:
locked/compiled 77, partial 7, ecology-preview 2, pending 9,
sea 13 (108; CSV/JSON/map synced).** Record:
`tiles/cluster-R07C12-R08C12/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
Next pair proposal only, recomputed preview-board centre-out
(Scott rules, nothing started): south row ME-R09C07+ME-R09C08,
2 external locked + internal, 500+671=1,171, recommended;
ME-R09C05+ME-R09C06, 2 partial + internal, 300+361=661;
ME-R09C11+ME-R09C12, 1 locked + 1 preview + internal,
1237+1432=2,669. Nothing distributed.

## Update 2026-12-25 — south-east pair R07C12+R08C12 LOCKED (Scott ruling)

Scott lock ruling executed exactly: cores + Nurnen closing shore
rx115 EverWell-defined accepted (maximal rx165 land 41.76%
quantified, not built); mallorn north then south small grove, cozy
sheltered form each (small/cozy precedent 36.0 km² exact each
delivered = core, sheltered vale, compact ringed by ordinary
copses), EverWell-defined not canon, hard exclusion elsewhere;
character each enriched; settlements colourful wall AND roof
styles declared per settlement, fortified + petty manors, foot +
mounted patrols daily/weekly declared routes, coastal trade
(sheltered bays, harbours, fishing, fish ponds, markets, tea
houses a day's walk apart, prosperous shore tracks, watch towers
on shores/tracks declared per settlement where coastal),
burgeoning Khand trade south/east. Board before verified on disk:
locked 77, partial 7, ecology-preview 2, pending 9, sea 13, no
discrepancy. R07C12 land 89.68% core, core max 1248.1 m
post-correction; R08C12 land 63.34% core, core max 1232.2 m;
analogue+declared never recovered, nodata 21.62%/0.00% donor
13.38%/0.00%. Correction T1–T3 first: pre-state parked
hash-verified 8/8, protected north/west byte-identical, sea mask
held exact, feather plunge eased (cells below −60 m 116,958 → 0,
min −243.7 → −50.1 m unprotected), no stream burning, changed
16,630,627 cells max |Δ| 195.9 m sea-floor raise declared (land
30.0 m), fill 13.76%→13.49%, crossings 52 held, confluence reach
TRUE x2 held (d0.18/d0.13) exact FALSE x2, all five traces to sea
TRUE, abort/restore not triggered, seams post 0/0, catchments
PARTIAL. Enriched built: R07C12 flora 22 fauna 21 settlements 13
pop 2,400 cult 5.00% graz 10.00/52.00; R08C12 flora 22 fauna 21
settlements 14 pop 2,700 cult 5.60% graz 9.00/46.00, rotational
population-weighted split 35/50/15. Mosaic seed 20261225, 7,662
swaps, percentages/groves exact. Compile ME-R07C12-v1.eworld
(33+manifest, 48.6 MB) + ME-R08C12-v1.eworld (33 + manifest,
47.5 MB) refuse-overwrite tested exit 2, independent verification
140 PASS, neighbours 77 locked + Ered v1/v2/v3 untouched (80
manifest entries). Heroes edited small cozy sheltered golden
grove each, colourful walls/roofs, manors, harbours/fishing,
watch towers; verified by eye, previews parked (patrols not
distinct in frame, declared); contact sheet 81 frames (79 locked
+ 2 partial), Tile Status chart 79 locked dated new file,
previous parked, index map synced previous parked.
**Counts: locked/compiled 79, partial 7, ecology-preview 0,
pending 9, sea 13 (108; CSV/JSON/map synced).** Record:
`tiles/cluster-R07C12-R08C12/03-ecology/ECOLOGY-LOCK-RECORD.md`.
Next pair proposal only, recomputed locked-79 centre-out
multi-contact (Scott rules, nothing started): south row
ME-R09C07+ME-R09C08, 2 external locked + internal,
priority-km 500+671=1,171, recommended; south-row start
ME-R09C05+ME-R09C06, 2 partial + internal, 300+361=661;
south-east corner ME-R09C11+ME-R09C12, 2 external locked +
internal, 1237+1432=2,669, completing SE corner. Nothing
distributed.

## Update 2026-12-25 — south row pair R09C07+R09C08 ecology-preview (Scott chose south row, NOT LOCKED)

Scott chose south row pair built full cycle through ecology
preview + heroes, no lock/compile/mosaic. Board before verified
locked 79, partial 7, preview 0, pending 9, sea 13; 2 external
locked north (R08C07/R08C08) + internal seam, priority-km 1,171.
Identification: index shorthand Harad edge deviating declared —
R09C07 Bay of Belfalas south shore/Umbar haven (established,
EverWell-defined siting)/northern Harad coast land 44.95% core
max 724.9 m; R09C08 Harondor south coast/Harad coast land
80.96% max 837.0 m; southern shore EverWell-defined beside
no-shore continuity ~0% land quantified. Analogue Copernicus
E035–E040×N33–N35 HEAD 18/18, nodata cores 12.36%/0.00%,
donor-dominant 8.03%/0.00%, never recovered. Seams north
post-feather 0/0 (pre 76.0/147.0 m plain, feather step p95
64.4 m declared), fill 8.06%, crossings 41, UmbarTrib reach
FALSE d7.44 / HaradTrib reach TRUE exact FALSE d0.34,
catchments PARTIAL. Sparse flora 22/22, fauna 20/20,
settlements 8 pop 945 / 9 pop 1,140, cultivation 2.62%/3.40%
delivered, grazing 6.50%/7.50% within extensive
34.00%/42.76%; enriched quantified 13 pop ~2,400 cult 4.20%
graz 8.50/38.00 and 14 pop ~2,700 cult 5.00% graz
9.50/46.00 prosperous coastal colourful walls/roofs,
fortified+petty manors, foot+mounted patrols, harbours/
fishing/watch towers, tea houses a day's walk apart. Mallorn
A zero previewed heroes no golden trees; B grove 72.0 /
small-cozy 36.0 / start 28.8 km² forms per tile in order
R09C07 then R09C08 EverWell-defined not canon. Heroes enriched
verified by eye, contact sheet 83, Tile Status chart 79 locked
+ 2 preview dated new previous parked, index map synced
previous parked. Neighbours manifest proof 82 clean. Records:
`tiles/cluster-R09C07-R09C08/IDENTIFICATION.md`,
`tiles/cluster-R09C07-R09C08/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R09C07-R09C08/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered, next pair proposal there).
**Status counts: locked/compiled 79, partial 7,
ecology-preview 2, pending 7, sea 13** (108 total). Nothing
distributed.

## Update 2026-12-25 — south row pair R09C07+R09C08 LOCKED/COMPILED (Scott lock ruling)

Scott's lock ruling executed in tile order R09C07 then R09C08:
cores, southern shore bend and Umbar siting accepted; mallorn
west then east small grove, wind-driven form each (new form,
EverWell-defined not canon: prevailing NW wind off Bay of
Belfalas, teardrop NW–SE w(t)=4.2·(1−0.72·clip((t+7)/14,0,1)),
625 cells = 36.0 km² exact delivered = core each, ringed by
ordinary copses, exclusion elsewhere, zoom maps verified);
enriched each (13 pop 2,400 cult 4.20% graz 8.50/38.00; 14 pop
2,700 cult 5.00% graz 9.50/46.00, flora 22/22 fauna 20/20);
colourful walls/roofs, fortified+petty manors, foot+mounted
patrols, coastal trade, harbours, fishing, watch towers, tea
houses, ancient towers + fortified ruins presence-only
unpeopled declared per settlement. Terrain correction first
T1–T3 (pre-state parked hash-verified 8/8, protected north
y<1620 byte-identical, sea mask held, no burning; feather p95
64.4→48.1 m, fill 8.06→7.91%, crossings 41→40, HaradTrib reach
TRUE held, UmbarTrib FALSE known-open, all seven traces to sea
TRUE); seeded mosaic breakup 5,895 swaps percentages/groves
exact; packages ME-R09C07-v1.eworld + ME-R09C08-v1.eworld
(33 artifacts + manifest each, refuse-overwrite tested),
independent verification 141 PASS, neighbours 79 locked + Ered
v1/v2/v3 untouched. Heroes edited wind-driven golden grove +
ancient tower/fortified ruin + harbour/watch tower each,
previews parked, verified by eye; contact sheet 83 frames
(81 locked + 2 partial), chart 81 locked, index map synced,
previous parked. Record:
`tiles/cluster-R09C07-R09C08/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts now (recomputed CSV/JSON): locked/compiled 81,
partial 7, pending 7, sea 13** (108 total; ecology-preview 0).
Next pair proposal only: ME-R09C05+ME-R09C06 (3 external +
internal, priority-km 661) recommended; ME-R09C09+ME-R09C10
(3 + internal, 1,898); SE corner ME-R09C11+ME-R09C12
(2 + internal, 2,669). Nothing started, nothing distributed.

## Update 2026-12-25 — south row west pair R09C05+R09C06 ecology-preview (Scott chose pair, NOT LOCKED)

Board before verified on disk: locked/compiled 81, partial 7,
ecology-preview 0, pending 7, sea 13 (108) — no discrepancy.
3 external contacts (N partial R08C05/R08C06 + E locked R09C07)
+ internal seam, priority-km 300+361=661. Bay of Belfalas sea
north / northern Harad coast strand south curving south-west
from locked Umbar shore; EverWell-defined shore bend core land
17.59%/32.39% beside straighter continuity 3.8%/18.7% (mostly
sea) and northward promontory 52.9%/68.7% quantified, analogue +
declared modification never recovered, nodata 91.66%/93.87%
donor-dominant 87.47%/75.10% declared. Seams post-feather 0/0
north+east (pre-blend 51.6/102.2 m + 58.8/123.9 m plain), fill
4.35%, crossings 41, CentralTrib confluence FALSE d9.62 km /
EastTrib exact TRUE reach FALSE d0.10 km, catchments PARTIAL.
Sparse flora 22/22, fauna 20/20, settlements 6 pop 770 /
8 pop 1,025, cultivation 1.60%/2.31% delivered (6.72%/6.60% of
land), grazing 4.50%/6.13% within extensive 20.00%/26.54%;
enriched quantified 10 pop ~1,650 cult 2.80% graz 6.00/24 and
12 pop ~2,100 cult 3.60% graz 7.00/30 prosperous coastal
colourful walls/roofs, fortified+petty manors, foot+mounted
patrols, harbours/fishing/watch towers, ancient towers/
fortified ruins presence-only unpeopled, tea houses a day's
walk apart. Mallorn A zero previewed heroes no golden trees;
B grove 36.0/72.0/28.8/14.4 km² forms per tile in order
R09C05 then R09C06 EverWell-defined not canon. Heroes enriched
verified by eye, contact sheet 85, Tile Status chart 81 locked
+ 2 preview dated new previous parked, index map synced
previous parked. Neighbours manifest proof 84 clean. Records:
`tiles/cluster-R09C05-R09C06/IDENTIFICATION.md`,
`tiles/cluster-R09C05-R09C06/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R09C05-R09C06/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered, next pair proposal there).
**Status counts: locked/compiled 81, partial 7,
ecology-preview 2, pending 5, sea 13** (108 total). Nothing
distributed.

## Update 2026-12-25 — south row west pair R09C05+R09C06 LOCKED/COMPILED (Scott lock ruling)

Scott's lock ruling executed in tile order R09C05 then R09C06:
cores/shore as previewed (EverWell-defined bend, not promontory —
straighter continuity 3.8/18.7% and promontory 52.9/68.7% core
land quantified not built); mallorn west then east LARGE but YOUNG
groves, FRACTAL-BASED form each (large = expansive 72.0 km² exact
each delivered = core, 1,250 cells; recursive binary branching
skeleton 6 levels/63 segments, trunk 6.5 km heading NW −38°,
children ±34°, length ratio 0.71, young golden saplings in
branching arms, nurse-wrap oak/juniper ring, EverWell-defined not
canon, hard exclusion elsewhere, zoom maps verified); enriched
each (10 pop 1,650 cult 2.80% graz 6.00/23.46% — west extensive
deviation plain, quantified 24.00% exceeds delivered land ceiling
23.81%, candidate exhausted; 12 pop 2,100 cult 3.60% graz
7.00/30.00%, flora 22/22 fauna 20/20); colourful walls/roofs,
fortified+petty manors, foot+mounted patrols, harbours, ancient
towers, fortified ruins/watch towers/fishing/tea houses/coastal
trade as preview enriched, ruins presence-only unpeopled.
Terrain correction first T1–T3 (pre-state parked hash-verified
9/9, protected north y<1600 + east x≥1180 byte-identical, sea
mask held, no burning; feather y1626 p95 5.6→0.3 m, x1154
3.9→3.2 m, east edge p95 38.5 m residual, fill 4.35→4.17%,
crossings 41→39, EastTrib exact TRUE held d0.07 reach FALSE,
CentralTrib FALSE d9.58 known-open, all six traces to sea TRUE,
abort/restore not triggered, seams post 0/0, core max
423.0/483.7 m, core land 17.59/32.39% held); seeded mosaic
breakup 3,045 swaps percentages/groves exact; packages
ME-R09C05-v1.eworld (33+manifest, 45.0 MB) + ME-R09C06-v1.eworld
(33+manifest, 45.4 MB) refuse-overwrite tested exit 2,
independent verification 143 PASS, neighbours 81 locked + Ered
v1/v2/v3 untouched. Heroes edited large young fractal golden
grove + ancient tower/fortified ruin + harbour/watch tower each,
previews parked, verified by eye; contact sheet 85 frames
(83 locked + 2 partial), chart 83 locked, index map synced,
previous parked. Record:
`tiles/cluster-R09C05-R09C06/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts now (recomputed CSV/JSON): locked/compiled 83,
partial 7, pending 5, sea 13** (108 total; ecology-preview 0).
Next pair proposal only: ME-R09C09+ME-R09C10 (3 external locked +
internal, priority-km 854+1044=1,898) recommended; SE corner
ME-R09C11+ME-R09C12 (2 + internal, 2,669); west single ME-R09C04
(2 external, 361). Nothing started, nothing distributed.

## Update 2026-12-25 — South row east pair ECOLOGY-PREVIEW (NOT LOCKED)

ME-R09C09+ME-R09C10 preview, Scott chose pair; board before
verified locked/compiled 83, partial 7, ecology-preview 0,
pending 5, sea 13 — no discrepancy; 3 external locked contacts
(N R08C09, N R08C10, W R09C08) + internal seam, priority-km
854+1044=1,898. Canon Harondor south dry plain/northern Harad
inland + south Mordor foothills/arid steppe/Khand margin
governs; index shorthand arid coast deviating declared (no
core coast, land 98.31%/100%, bay-inlet counterfactual
quantified). Analogue+declared never recovered, nodata 0%,
donor-dominant 0%. Sparse 8 pop1,005 cult3.00 graz7.00/46.00 /
9 pop1,150 cult2.89 graz7.26/43.39 (drift declared); enriched
quantified 13 pop~2,400 cult4.80 graz9.00/52 / 12 pop~2,100
cult4.20 graz8.50/48 prosperous inland. Mallorn A zero/zero
heroes no golden trees, B options per tile in order. Seams
post-feather 0/0, pre-blend plain, fill 29.85%, HarondorTrib
FALSE d47.11, KhandTrib reach TRUE exact FALSE d0.38,
catchments PARTIAL, residuals known-open. Heroes enriched
verified by eye, contact sheet 87 (83 locked + 2 preview +
2 partial), chart 83 locked + 2 preview, index map synced,
previous parked; neighbours 86 clean. NO lock/compile/mosaic
breakup, nothing distributed. Record:
`tiles/cluster-R09C09-R09C10/03-ecology/ECOLOGY-PREVIEW-RECORD.md`.
**Status counts now: locked/compiled 83, partial 7,
ecology-preview 2, pending 3, sea 13** (108). Next pair
proposal only: SE corner ME-R09C11+ME-R09C12 (3 external on
preview board + internal, 2,669) recommended; west single
ME-R09C04 (2 external, 361). Nothing started.

## Update 2026-12-25 — South row east pair LOCKED/COMPILED (Scott ruling)

Scott lock ruling executed exactly, in tile order R09C09 then
R09C10: "cores inland; mallorn west then east small grove and
natural climate driven form; character each; settlements
colourful walls roofs manors patrols ancient towers. Larger
settlements and land usage. Planned lock steps: terrain
correction first, seeded mosaic breakup, compile." Board
before verified locked/compiled 83, partial 7,
ecology-preview 2, pending 3, sea 13 — no discrepancy.
Mallorn small natural climate-driven grove each 36.0 km² exact
(625 cells delivered=core, suitability moisture/elevation/
slope/shelter formula in lock record, golden ribbon following
moisture contours, EverWell-defined not canon, exclusion
elsewhere). Enriched LARGER than quantified enriched:
R09C09 15 settlements pop 3,000 cult 6.00% graz 10.50/56.00%;
R09C10 14 pop 2,700 cult 5.40% graz 10.00/52.00%; flora
22/22 fauna 19/19; colourful walls/roofs, fortified+petty
manors, foot+mounted patrols, Harad/Khand road trade
markets/caravanserai/tea houses a day's walk apart, ancient
towers/fortified ruins/watch towers presence-only unpeopled.
Terrain correction first T1–T3 (pre-state parked hash-verified
9/9, protected north y<1620 + west x<1620 byte-identical, sea
mask held, no burning; feather y1620 p95 9.4→6.2 m, x1620
18.2→16.3 m, fill 29.85→29.61%, crossings 72→70, KhandTrib
reach TRUE held exact FALSE d0.38, HarondorTrib FALSE d47.11
known-open, abort/restore not triggered, seams post 0/0, core
max 1,111.4/1,168.8 m, core land 98.31/100% preview);
seeded mosaic breakup 8,663 swaps percentages/groves exact;
packages ME-R09C09-v1.eworld + ME-R09C10-v1.eworld
(33+manifest each, 46.7 MB each) refuse-overwrite tested
exit 2, independent verification 145 PASS, neighbours 83
locked + Ered v1/v2/v3 untouched. Heroes edited small climate
golden grove + colourful settlements/manors/patrols/ancient
towers each, previews parked, verified by eye; contact sheet
87 frames (85 locked + 2 partial), chart 85 locked, index map
synced, previous parked. Record:
`tiles/cluster-R09C09-R09C10/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts now (recomputed CSV/JSON): locked/compiled 85,
partial 7, pending 3, sea 13** (108 total; ecology-preview 0).
Next pair proposal only: SE corner ME-R09C11+ME-R09C12
(3 external locked — N R08C11/R08C12 + W R09C10 — + internal,
priority-km 1237+1432=2,669) recommended; west single
ME-R09C04 (2 external — N partial R08C04 + E locked R09C05 —
361). Nothing started, nothing distributed.

## Update 2026-12-25 — west single R09C04 ecology-preview (Scott chose tile, NOT LOCKED)

Board before verified on disk: locked/compiled 85, partial 7,
ecology-preview 0, pending 3, sea 13 (108) — no discrepancy.
2 external contacts (N partial R08C04 + E locked R09C05),
priority-km 361. Belegaer/Bay of Belfalas mouth sea north+west /
northern Harad coast strand south curving south-west from locked
R09C05/R09C06 fractal-grove shore; EverWell-defined shore bend
core land 12.02% beside straighter continuity 3.4% (mostly sea)
and northward promontory 44.0% quantified, analogue + declared
modification never recovered, HEAD 0/12 nodata 100%
donor-dominant 77.98% core declared. Seams post-feather 0/0
north+east (pre-blend 44.9/87.3 m + 53.9/146.5 m plain), fill
2.51%, crossings 22, StrandTrib confluence FALSE d20.63 km,
catchments PARTIAL. Sparse flora 22, fauna 20, settlements 5
pop 700, cultivation 1.00% delivered (5.60% of land), grazing
2.80% within extensive 10.00%; enriched quantified 8 pop ~1,250
cult 1.90% graz 4.00/11.50 prosperous coastal colourful
walls/roofs, fortified+petty manors, foot+mounted patrols,
harbours/fishing/watch towers, ancient towers/fortified ruins
presence-only unpeopled, tea houses a day's walk apart. Mallorn
A zero previewed hero no golden trees; B grove 36.0/72.0/28.8/
14.4 km² forms declared EverWell-defined not canon. Hero
enriched verified by eye, contact sheet 88, Tile Status chart
85 locked + 1 preview dated new previous parked, index map
synced previous parked. Neighbours manifest proof 88 clean.
Records: `tiles/cluster-R09C04-single/IDENTIFICATION.md`,
`tiles/cluster-R09C04-single/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R09C04-single/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered, next pair proposal there).
**Status counts: locked/compiled 85, partial 7,
ecology-preview 1, pending 2, sea 13** (108 total). Nothing
distributed. Next pair proposal only: SE corner
ME-R09C11+ME-R09C12 (3 external locked + internal,
priority-km 2,669) recommended. Nothing started.

## Update 2026-12-25 — west single R09C04 promontory LOCK (Scott ruling)

Scott lock ruling executed exactly: shore northward PROMONTORY
option (44.0% core land quantified preview, EverWell-defined
declared, not previewed 12.02% shore; tapered geometry joining
locked R09C05, measured core land 43.97% 60 m / 44.0% 240 m,
max 802.3 m), mallorn hidden sheltered groves plural (3 groves
625 cells = 36.0 km² total, EverWell-defined not canon, hard
exclusion elsewhere), enriched larger (flora 22, fauna 20,
settlements 11, pop 2,575, cultivation 4.20% delivered /
10.44% land, grazing 6.50/20.00%), colourful walls/roofs,
fortified+petty manors, foot+mounted patrols, harbour, watch
towers, small fishing+trade fleets, trade caravanserai, tea
houses/fish ponds/markets, ancient towers/fortified ruins
presence-only unpeopled. Board before verified locked 85,
partial 7, ecology-preview 1, pending 2, sea 13 — no
discrepancy. Terrain correction T1–T3 first (protected north
partial + east locked byte-identical, StrandTrib reach TRUE
held exact FALSE d1.79, fill 5.59→5.57%, crossings 18, abort/
restore not triggered), seeded mosaic breakup 4,312 swaps
percentages/grove exact, package ME-R09C04-v1.eworld
(33+manifest, 45.6 MB) refuse-overwrite exit 2, verification
121 PASS, neighbours 85 locked + Ered untouched. Hero edited
promontory/harbour fleets/caravanserai/hidden grove, preview
parked, verified by eye; contact sheet 88 frames (86 locked +
2 partial), Tile Status chart 86 locked dated new previous
parked, index map synced. Analogue+declared, never recovered;
nodata 100%, donor-dominant 77.98% core declared. Record:
`tiles/cluster-R09C04-single/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts: locked/compiled 86, partial 7,
ecology-preview 0, pending 2, sea 13** (108 total). Nothing
distributed. Next pair proposal only: SE corner
ME-R09C11+ME-R09C12 (3 external locked + internal,
priority-km 2,669) recommended. Nothing started.

## Update 2026-12-25 — south-east corner pair R09C11+R09C12 ecology-preview (Scott chose, NOT LOCKED)

Board before verified on disk: locked/compiled 86, partial 7,
ecology-preview 0, pending 2, sea 13 (108) — no discrepancy.
3 external locked contacts (N R08C11/R08C12 + W R09C10) +
internal seam, priority-km 2,669. Last pending land tiles.
Sea of Nurnen closing southern shore ellipse rx108 ry102
EverWell-defined (land 73.19%/61.39%) beside maximal
straight-south continuity (55.5%/40.0%) and tighter ry70
closing (77.8%/68.7%) quantified, neither built; Nurn south
fields/Khand proper, index Rhûn/Khand deviating declared,
analogue + declared modification never recovered, HEAD 18/18
nodata 0% donor-dominant 0%. Seams post-feather 0/0 north+west
(pre 60.7/323.6 m + 76.0/251.4 m plain), fill 12.26%,
crossings 65, confluences reach TRUE exact FALSE d0.14/d0.38,
WestWadi spill to sea, catchments PARTIAL. Sparse flora 22/22,
fauna 23/23, settlements 9/9 pop 1,120/1,300, cultivation
3.40%/3.00% delivered, grazing 7.50/44.00% + 7.00/40.00%;
enriched quantified 14/14 pop ~2,600/~2,500 cult 5.20/5.00%
graz 9.50/50% + 9.00/46% prosperous colourful walls/roofs,
fortified+petty manors, foot+mounted patrols,
harbours/fishing/watch towers, ancient towers/fortified ruins
presence-only unpeopled, tea houses a day's walk apart.
Mallorn A zero/zero previewed heroes no golden trees; B grove
72.0/36.0/28.8/14.4 km² per tile in order, forms declared
EverWell-defined not canon. Heroes enriched verified by eye,
contact sheet 90 (86 locked + 2 preview + 2 partial), Tile
Status chart 86 locked + 2 preview dated new previous parked,
index map synced previous parked. Neighbours manifest proof
89 clean. Records: `tiles/cluster-R09C11-R09C12/IDENTIFICATION.md`,
`tiles/cluster-R09C11-R09C12/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R09C11-R09C12/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered, next-step proposal there).
**Status counts: locked/compiled 86, partial 7,
ecology-preview 2, pending 0, sea 13** (108 total). Nothing
distributed. Next: Scott lock ruling; after lock only the
7 partials remain (full-core completion vs declaring coverage
complete — Scott's ruling, nothing started).

## Update 2026-12-25 — south-east corner pair R09C11+R09C12 LOCKED/COMPILED (Scott ruling)

Scott lock ruling executed exactly: "cores and closing shore;
mallorn west then east natural groves, young grove and sapling
form; character each; settlements colourful walls, overhanging
roofs fortified manors and barracks for patrols, hidden harbours
ancient towers. Stairways hidden in cliffs. terrain correction
first, seeded mosaic breakup, compile." Board before verified
locked/compiled 86, partial 7, ecology-preview 2, pending 0,
sea 13 — no discrepancy. Mallorn natural young sapling grove
each 14.4 km² exact (250 cells delivered=core, climate
suitability formula in lock record, nurse wrap, EverWell-defined
not canon, exclusion elsewhere). Enriched as quantified:
14/14 settlements pop 2,600/2,500, cultivation 5.20/5.00%,
grazing 9.50/50.00 + 9.00/46.00%, flora 22/22 fauna 23/23;
colourful walls, OVERHANGING roofs, fortified manors + barracks
for foot+mounted patrols, hidden harbours, ancient towers,
stairways hidden in cliffs per settlement/track, sheltered
bays/fish ponds/markets/tea houses a day's walk apart,
caravanserai/boatbuilding, graded tracks, fortified ruins
presence-only unpeopled. Terrain correction T1–T3 first
(pre-state parked hash-verified 8/8, protected north y<1620 +
west x<2020 byte-identical, sea mask exact, no burning; fill
12.26→12.08%, crossings 65→64, reach TRUE held exact FALSE
d0.18/d0.82 worsened declared, feather gradient worsened
declared, east max 1,219.6 m, land 73.19/61.39%, abort/restore
not triggered); seeded mosaic breakup 7,386 swaps
percentages/groves exact; packages ME-R09C11-v1.eworld +
ME-R09C12-v1.eworld (33+manifest each, 46.9/47.6 MB)
refuse-overwrite tested exit 2, independent verification
147 PASS, neighbours 86 locked + Ered v1/v2/v3 untouched.
Heroes edited young sapling grove + hidden harbour + ancient
tower each, previews parked, verified by eye (cliff stairway
indistinct declared); contact sheet 90 frames (88 locked +
2 partial), chart 88 locked, index map synced, previous
parked. Record:
`tiles/cluster-R09C11-R09C12/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts now (recomputed CSV/JSON): locked/compiled 88,
partial 7, pending 0, sea 13** (108 total; ecology-preview 0).
Next step proposal only: 7 Ered/Anduin partials — (a) full-core
completion, (b) declare complete at 88+7+13, (c) interactive/
atlas consolidation first; recommendation (a) for certification.
Nothing started, nothing distributed.

## Update 2026-12-25 — first partial pair R07C06+R08C06 ecology-preview (Scott chose completing partials, NOT LOCKED)

Board before verified on disk: locked/compiled 88, partial 7,
ecology-preview 0, pending 0, sea 13 (108) — no discrepancy.
7 partials: R04C06 Anduin isolated single (4 locked neighbours) +
Ered block R07-R08 x C04-C06. East column R07C06+R08C06 chosen
centre-out/multi-contact: 4 external locked (N R06C06, E R07C07,
E R08C07, S R09C06) + internal, priority-km 224+224=448, tie with
west column broken by centroid x1100 vs x700. Eastern White
Mountains crest/Dwimorberg presence-only/upper Blackroot-Ringlo-Ciril
+ Blackroot Vale/Erech, Lamedon Calembel/Ethring, Edhellond delta,
Belfalas sea south (R08C06 core land 27.6%, no land invented);
analogue + declared modification never recovered, Ered partial
ground nodata 0% donor-dominant 0%. Seams post-feather 0/0 N/E/S
(pre-blend 8.5/312.3 + 187.5/1,039.5 east failure plain +
47.9/67.6 m), fill 5.19%, crossings 82, Ciril/Ringlo confluences
reach TRUE exact FALSE d0.12/d0.33, catchments PARTIAL west,
**basin C11 residual carried known-open, Ered v4 fold-in separate
ruling not authorized, Ered v1/v2/v3 untouched (manifest proof
91 clean)**. Sparse flora 21/21, fauna 23/23, settlements 8 pop 835 /
10 pop 3,000, cultivation 1.20%/3.40% delivered, grazing
5.50/48.00% + 4.50/16.79%; enriched quantified 12 pop ~1,900
cult 2.00% graz 7.50/55 and 15 pop ~4,200 cult 5.00% graz 6.50/22
prosperous vale/Edhellond-Lamedon, harbour/fish ponds/markets,
colourful walls/roofs, manors/patrols/watch towers, tea houses a
day's walk apart, ruins presence-only. Mallorn A zero/zero
previewed heroes no golden trees; B per tile in order R07C06 then
R08C06 incl. Edhellond grove 34.6 km2 Ered form, forms declared.
Heroes enriched verified by eye, contact sheet 92, Tile Status
chart 88 locked + 2 preview dated new previous parked, index map
synced previous parked. Records:
`tiles/cluster-R07C06-R08C06/IDENTIFICATION.md`,
`tiles/cluster-R07C06-R08C06/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R07C06-R08C06/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered, next-pair proposal there).
**Status counts: locked/compiled 88, partial 5,
ecology-preview 2, pending 0, sea 13** (108 total). Nothing
distributed. Next: Scott lock ruling; after lock R07C05+R08C05
recommended.

## Update 2026-12-25 — east partial column R07C06+R08C06 LOCKED/COMPILED (Scott ruling)

Scott lock ruling executed exactly (tile order R07C06 then R08C06):
cores/sitings accepted (R08C06 mostly-sea core land 27.6%, no land
invented; Edhellond/Erech/Calembel/Ethring); mallorn north ZERO
hard exclusion, south Edhellond grove precedent Ered-form 34.6 km²
(601 cells = 34.6176 km² delivered=core, within 5 km Edhellond
harbour, max mouth-point distance 8.84 km declared, exclusion
elsewhere); character each ENRICHED (12 pop 1,900 cult 2.00%
graz 7.50/55 + 15 pop 4,200 cult 5.00% graz 6.50/22, flora 21/21
fauna 23/23); manors, foot+mounted patrols, harbour, watch towers
plus inns north / fish ponds/markets, colourful walls/roofs, tea
houses a day's walk apart south per settlement/track; residuals
known-open (basin C11 −34.6%, Ered v4 fold-in separate ruling not
authorized, Ered v1/v2/v3 untouched). Board before verified
88 locked / 5 partial / 2 preview / 0 pending / 13 sea — no
discrepancy. Terrain correction T1–T3 first (protected N/E/S
overlaps byte-identical, sea mask exact, no burning; fill
5.19→5.18%, crossings 82→81, reach TRUE held exact FALSE
d0.14/d0.37 worsened declared, feather y1220 p95 212→182 m,
x1180 p95 374 held); seeded mosaic breakup 5,502 swaps
percentages/grove exact; packages ME-R07C06-v1.eworld (33+manifest,
50.3 MB) + ME-R08C06-v1.eworld (33+manifest, 45.9 MB)
refuse-overwrite tested exit 2, independent verification 150
checks PASS, neighbours 88 locked + Ered v1/v2/v3 untouched.
Heroes edited north no golden / south golden grove, previews
parked, verified by eye; contact sheet 92 (90 locked + 2 partial),
chart 90 locked, index map synced, previous parked. Record:
`tiles/cluster-R07C06-R08C06/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts now (recomputed CSV/JSON): locked/compiled 90,
partial 5, ecology-preview 0, pending 0, sea 13** (108 total).
Next pair proposal only: R07C05+R08C05 centre column (4 external
locked + internal, priority-km 200), then R07C04+R08C04 (4 +
internal, 448), R04C06 Anduin single last (4 locked neighbours,
priority-km 0, embedding ruling needed). Nothing started, nothing
distributed.

## Update 2026-12-25 — centre partial column R07C05+R08C05 ecology-preview (Scott chose, NOT LOCKED)

Board before verified on disk: locked/compiled 90, partial 5,
ecology-preview 0, pending 0, sea 13 (108) — no discrepancy.
Centre column chosen: 4 external locked (N R06C05, S R09C05,
E R07C06, E R08C06) + internal, priority-km 200. White Mountains
crest/Lefnui headwaters west edge + Snowbourn/Mering north context,
Pinnath Gelin foothills, Anfalas strand/Lefnui mouth NW, Belfalas
sea south (R08C05 core land 23.37%, no land invented); analogue +
declared modification never recovered, Ered partial ground nodata
0% donor-dominant 0%. Seams post-feather 0/0 N/E/S (pre-blend
6.2/182.3 north p95 failure plain + 1.7/52.8 east + 47.0/58.3
south m), fill 7.40%, crossings 69, Lefnui mouth trace sea TRUE,
Snowbourn/Mering east exits, catchments PARTIAL west, **basin C11
residual −34.6% carried known-open, Ered v4 fold-in separate
ruling not authorized, Ered v1/v2/v3 untouched (manifest proof
93 clean)**. Sparse flora 21/21, fauna 23/23, settlements 8 pop 715 /
10 pop 1,775, cultivation 1.00%/3.20% delivered, grazing
5.00/46.00% + 4.20/12.35%; enriched quantified 12 pop ~1,700
cult 1.80% graz 7.00/55 and 15 pop ~3,800 cult 4.60% graz 6.00/21
hardy vale / prosperous Anfalas strand, sheltered bays/fish
ponds/markets, colourful walls/roofs, manors/patrols/watch towers,
tea houses a day's walk apart, ruins presence-only. Mallorn A
zero/zero previewed heroes no golden trees (Edhellond grove east
tile R08C06, not here); B per tile in order R07C05 then R08C05,
forms declared. Heroes enriched verified by eye, contact sheet 94,
Tile Status chart 90 locked + 2 preview dated new previous parked,
index map synced previous parked. Records:
`tiles/cluster-R07C05-R08C05/IDENTIFICATION.md`,
`tiles/cluster-R07C05-R08C05/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R07C05-R08C05/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered, next-pair proposal there).
**Status counts: locked/compiled 90, partial 3,
ecology-preview 2, pending 0, sea 13** (108 total). Nothing
distributed. Next: Scott lock ruling; after lock R07C04+R08C04
west column recommended, then R04C06 Anduin single last.

## Update 2026-12-25 — centre partial column R07C05+R08C05 LOCKED/COMPILED (Scott ruling)

Scott lock ruling executed exactly (tile order R07C05 then R08C05):
cores accepted as previewed (R08C05 mostly-sea core land 23.37%,
no land invented); mallorn 2 groves, solemn form each — sheltered
ordered grove 36.0 km² exact per tile (625 cells delivered=core,
EverWell-defined, exclusion elsewhere; Edhellond grove east tile
R08C06 not here); character each ENRICHED (12 pop 1,700 cult
1.80% graz 7.00/55 + 15 pop 3,800 cult 4.60% graz 6.00/21, flora
21/21 fauna 23/23); settlements built for natural cooling, wide
roofs, thick walls, prosperous manors, patrols with tithe barns,
chapels, mills, forges etc, watch towers, tea houses per
settlement/track; residuals known-open (basin C11 −34.6%, Ered v4
fold-in separate ruling not authorized, Ered v1/v2/v3 untouched).
Board before verified 90 locked / 3 partial / 2 preview / 0
pending / 13 sea — no discrepancy. Terrain correction T1–T3 first
(protected N/E/S overlaps byte-identical, sea mask exact, no
burning; fill 7.40% held, crossings 69 held, Lefnui sea TRUE held,
feather x980 p95 worsened declared); seeded mosaic breakup 5,869
swaps percentages/groves exact (groves fixed, ordered avenues
preserved); packages ME-R07C05-v1.eworld (33+manifest, 50.5 MB) +
ME-R08C05-v1.eworld (33+manifest, 46.5 MB) refuse-overwrite tested
exit 2, independent verification 152 checks PASS, neighbours 90
locked + Ered v1/v2/v3 untouched. Heroes edited solemn golden
grove each + natural cooling wide roofs thick walls, previews
parked, verified by eye; contact sheet rebuilt 95 filled frames
(92 locked + 3 partial placeholders; prior "94" was a miscount,
declared), previous parked; chart 92 locked, index map synced,
previous parked. Record:
`tiles/cluster-R07C05-R08C05/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts now (recomputed CSV/JSON): locked/compiled 92,
partial 3, ecology-preview 0, pending 0, sea 13** (108 total).
Next pair proposal only: R07C04+R08C04 west column (6 external
locked + internal, priority-km 448), then R04C06 Anduin single
last (4 locked neighbours, priority-km 0, embedding ruling
needed). Nothing started, nothing distributed.

## Update 2026-12-25 — west partial column R07C04+R08C04 ecology-preview (Scott chose, NOT LOCKED)

Board before verified on disk: locked/compiled 92, partial 3,
ecology-preview 0, pending 0, sea 13 (108) — no discrepancy.
West column chosen: 6 external locked (N R06C04, W R07C03/R08C03,
E R07C05/R08C05, S R09C04) + internal, priority-km 448. Western White
Mountains foothills/upper Lefnui west tributaries/Drúwaith lagoon head,
Andrast east shore/strand west of Lefnui mouth (Anfalas proper east,
declared), Belfalas sea south (R08C04 core land 31.53%, continuity
shore, promontory/retreat alternatives quantified not built);
analogue + declared modification never recovered, gap country
Copernicus E028–E030 HEAD 9/15 nodata 42.28% donor-dominant 12.26%.
Seams post-feather 0/0 N/W/E/S (pre-blend 559.4/974.9 + 227.5/376.7 +
768.2/1,352.2 + 257.1/691.5 m plain), fill 5.28%, crossings 54,
confluences StrandTrib reach TRUE exact FALSE, WestTrib reach FALSE
declared, catchments PARTIAL, **basin C11 residual −34.6% carried
known-open, Ered v4 fold-in separate ruling not authorized, Ered
v1/v2/v3 untouched (manifest proof 95 clean)**. Sparse flora 21/21,
fauna 23/23, settlements 8 pop 1,150 / 8 pop 1,190, cultivation
1.40%/2.80% delivered, grazing 6.00/52.00% + 4.50/14.00%; enriched
quantified 12 pop ~1,800 cult 2.20% graz 8.00/60 and 15 pop ~3,400
cult 4.20% graz 6.00/20 hardy Drúwaith/foothill + prosperous strand,
sheltered bays/fish ponds/markets, colourful walls/roofs,
manors/patrols/watch towers, tea houses a day's walk apart, ruins
presence-only. Mallorn A zero/zero previewed heroes no golden trees;
B per tile in order R07C04 then R08C04, forms declared. Heroes
enriched verified by eye, contact sheet 95 (92 locked + 2 preview +
1 partial), Tile Status chart 92 locked + 2 preview dated new
previous parked, index map synced previous parked. Records:
`tiles/cluster-R07C04-R08C04/IDENTIFICATION.md`,
`tiles/cluster-R07C04-R08C04/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R07C04-R08C04/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered, next-step proposal there).
**Status counts: locked/compiled 92, partial 1,
ecology-preview 2, pending 0, sea 13** (108 total). Nothing
distributed. Next: Scott lock ruling; after lock Anduin single
R04C06 last (4 locked neighbours, priority-km 0, recovered sub-tile
embedding ruling needed).

## Update 2026-12-25 — west partial column R07C04+R08C04 LOCKED/COMPILED (Scott lock ruling)

Board before verified on disk: locked/compiled 92, partial 1,
ecology-preview 2, pending 0, sea 13 (108) — no discrepancy.
Scott ruling verbatim: cores and shore as previewed; mallorn north
then south extensive groves and elaborate form; character each
enriched; settlements prosperous, extensive network of villas and
manors supporting trade and patrols, tea houses, ruins. Planned:
terrain correction first, seeded mosaic breakup percentages exact,
compile. Executed: extensive = expansive 72.0 km² exact each
(delivered = core), elaborate blend spiral+cymatic+willow-wrap
(1,250 mallorn + 1,750 wrap cells each, exclusion elsewhere,
EverWell-defined); enriched R07C04 settlements 12 pop 1,800
cultivation 2.20% grazing 8.00/60.00, R08C04 settlements 15 pop
3,400 cultivation 4.20% grazing 6.00/20.00, flora 22/22 fauna 23/23;
south continuity shore held, core land 31.53% mostly-sea, no land
invented. Terrain correction T1–T3 first (protected N/W/E/S overlaps
byte-identical, sea mask exact, no burning; fill 5.28→5.21%,
crossings 54 held, sea traces TRUE held, WestTribJoin FALSE
declared, feather medians worsened declared); seeded mosaic breakup
4,800 swaps percentages/groves exact (grove+wrap fixed); packages
ME-R07C04-v1.eworld (33+manifest, 48.5 MB) + ME-R08C04-v1.eworld
(33+manifest, 45.8 MB) refuse-overwrite tested exit 2, independent
verification 155 checks PASS, neighbours 92 locked + Ered v1/v2/v3
untouched. Heroes edited extensive elaborate golden grove each +
villas/manors, previews parked, verified by eye; contact sheet
rebuilt 95 frames (94 locked + 1 partial), previous parked; chart
94 locked, index map synced, previous parked. Record:
`tiles/cluster-R07C04-R08C04/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts now (recomputed CSV/JSON): locked/compiled 94,
partial 1, ecology-preview 0, pending 0, sea 13** (108 total).
Next proposal only: Anduin single R04C06 last (4 locked neighbours,
priority-km 0, recovered sub-tile embedding ruling needed).
Nothing started, nothing distributed.

## Update 2026-12-25 — Anduin final tile R04C06 ecology-preview (Scott chose, NOT LOCKED)

Board before verified on disk: locked/compiled 94, partial 1,
ecology-preview 0, pending 0, sea 13 (108) — no discrepancy.
Anduin single: 4 locked neighbours (N R03C06, S R05C06, W R04C05,
E R04C07), priority-km 0, last land core. Misty spine N/S,
recovered Anduin Vale heart 61.44 km centre (1103,703), 9.44% of
core, embedded option A previewed/recommended vs option B
reference-only full analogue built/quantified — embedding ruling
is lock question 1 (adopted embedding draft 2026-12-17 noted).
Mixed honesty per artifact: recovered heart (60 m block-mean
derivative of 15 m master, placement EverWell-defined,
tentative-north preserved) + analogue surround never recovered;
surround window E032–E035 × N42–N44 HEAD 6/12, nodata ~100%
Black Sea, donor-dominant 35.11% core declared. Seams
post-feather 0/0 N/S/W/E (pre-blend plain), fill 17.69%,
ValeNorthOutflow west TRUE, GladdenHead east TRUE,
ValeSouth/SouthFoothill west-spill FALSE + confluence reach
FALSE residuals known-open, catchments PARTIAL. Sparse flora
20 / fauna 25 (locked Anduin 14/13 in heart), settlements 8
pop 1,175, cultivation 1.80% delivered (= % land), grazing
5.50/48.00% rotational population-weighted; enriched quantified
13 pop ~2,100, cult 3.20%, graz 7.50/54.00% prosperous vale.
Mallorn A zero previewed hero no golden trees; B grove outside
heart footprint only, core-Vale never-scatter tension plain.
Hero enriched verified by eye, contact sheet 95 (94 locked +
1 preview), Tile Status chart 94 locked + 1 preview dated new
previous parked, index map synced previous parked. Neighbours
manifest proof 99 clean (94 locked + Ered v1/v2/v3 + Anduin
v1/v2). Records: `tiles/cluster-R04C06-single/IDENTIFICATION.md`,
`tiles/cluster-R04C06-single/01-terrain/TERRAIN-RECORD.md`,
`tiles/cluster-R04C06-single/03-ecology/ECOLOGY-PREVIEW-RECORD.md`
(lock questions numbered, planned steps line, next-step proposal).
**Status counts: locked/compiled 94, partial 0,
ecology-preview 1, pending 0, sea 13** (108 total). Nothing
distributed. Next: Scott lock ruling; after lock coverage
complete 95 locked + 13 sea, then atlas/interactive
consolidation proposal only.

## Update 2026-12-25 — Anduin final tile R04C06 LOCKED/COMPILED (Scott ruling) — COVERAGE COMPLETE

Board before verified on disk: locked/compiled 94, partial 0,
ecology-preview 1, pending 0, sea 13 (108) — no discrepancy.
Scott ruling executed exactly: "embed recovered heart as
previewed" (not reference-only), "core and homestead siting"
accepted, "mallorn one in the Vale grove outside heart" —
36.0 km² exact small/cozy declared default (size unspecified,
previewed options 72/36/36/28.8/14.4), heart overlap 0 verified,
exclusion elsewhere incl heart; character "burgeoning trade,
mining and Milling, culturally enriched" enriched 13 pop 2,100
cult 3.20% graz 7.50/54.00% flora 20 fauna 25 (locked Anduin
14/13 heart); "settlements as sited" (8 frozen + 5 declared
mill/mine/market/manor/waystation, provisional apron excluded);
"Extensive track ways along ridges, fields, valleys" 6 graded
segments. Terrain correction FIRST T1 de-mottle protected
heart/overlaps byte-identical fill 17.69→17.63% ValeNorth west
TRUE GladdenHead east TRUE held, T2 slot falsified not carried
south/confluence FALSE known-open catchments PARTIAL; seeded
mosaic 4,859 swaps percentages/grove exact grove+heart fixed;
package ME-R04C06-v1.eworld 33+manifest 48.9 MB refuse-overwrite
exit 2, independent verification 138 checks PASS, neighbours
99 clean (94 locked + Ered v1/v2/v3 + Anduin v1/v2) untouched.
Hero edited one golden grove outside heart trade/mining/milling
trackways preview parked verified by eye; contact sheet 95
locked frames previous parked; chart 95 locked index map synced
previous parked. Record:
`tiles/cluster-R04C06-single/03-ecology/ECOLOGY-LOCK-RECORD.md`.
**Status counts now (recomputed CSV/JSON): locked/compiled 95,
partial 0, ecology-preview 0, pending 0, sea 13 (108 total) —
COVERAGE COMPLETE.** Nothing distributed. Next proposal only:
consolidation (hero atlas new edition at 95, interactive
.eworld rebuild 95 cores, public-release packet refresh),
Scott rules.
