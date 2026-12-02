# Alaska bulk-fuel multimodal network

[![CI](https://github.com/jccheesman/alaska-fuel-spatial-network/actions/workflows/ci.yml/badge.svg)](https://github.com/jccheesman/alaska-fuel-spatial-network/actions/workflows/ci.yml)

*Julia Cheesman, Diego Arias-Arana, Shouyong Peng, Erin Trochim*
*University of Alaska Fairbanks*

Companion code and data for the Data-in-Brief spatial-network paper: how much it
costs, per gallon and per month, to move bulk fuel along every edge of Alaska's
multimodal transport network (road + barge + air + seasonal ice road).

The repository is one pipeline across four steps, which are found in the numbered
folders under `workflows/`, with a facility-inventory QC gate (`00_`) feeding the
network build. Each is described below:

| Step | Workflow | What it does | Key output |
|---|---|---|---|
| (0) | `workflows/00_inventory_qc/` | QC on raw Alaska Energy Authority (AEA) bulk-fuel inventory data into the published clean facility table that step (b) reads. — Applies owner-approved corrections, normalizes community keys, run detectors + boundary check, builds the review queue for user review, publish | `outputs/00_inventory_qc/<release>/facilities_clean.csv` |
| (a) | `workflows/01_friction_build/` | Build monthly environmental friction surfaces for Alaska (terrain, land cover, permafrost, sea/river ice) on the canonical 150 m EPSG:3338 grid | `outputs/01_friction_build/friction_stack/` (14 TIFs) |
| (b) | `workflows/02_network_build/` | Build the connected multimodal network from the facility inventory (act 0's published clean table) + connectivity layers with the region-agnostic `mmnet` engine (`profile.yaml` holds every region-specific choice) | `final_network/network_joined_{nodes, edges}.zip` |
| (c) | `workflows/03_multimodal_join/` | Sample friction along every edge, join $-rates, assemble the weighted graph | `edge_month_weights`, `edge_costs` in DuckDB |
| (d) | `workflows/04_duckdb_export/` | Validate and document the deliverable | `outputs/fuel_network.duckdb` (4 tables) |

Reusable library code lives in `source_scripts/` (installable: the `mmnet` network engine
and the `friction_surface` builders/config/costs). The friction surface encodes
*environmental* traversability only (baseline 1.0); every dollar lives in
`source_scripts/friction_surface/friction_costs.py` — that separation is enforced
throughout.

Most of the datasets used are open-source and linked in this repository. Our final network, as well as some intermediate data products, can be found on Zenodo linked below.
Paper Link: TBD
Zenodo Link: TBD

## Barge access: the nearshore procedure, its QA, and the shared geospatial checks

A hub whose facilities are barge-served must be reachable by barge in summer — and
until 2026-11 nothing checked that (a village whose road reaches its airport passed
the connectivity gate with no barge route at all). The branch of work documented in
`docs/CHANGELOG.md` ("Unreleased") adds the pieces; `CLAUDE.md` carries a pipeline-table
row for each:

- **One waterway geometry.** The network build and the barge corridor masks both read
  the owner-curated `waterways_network_ak_albers.shp` (ArcGIS-edited so every route
  avoids land pixels; see the `01_prep_waterway.py` docstring for the measured basis).
- **The marine/river water-class label** (`workflows/01_friction_build/04_build_water_class.py`
  → `water_class_150m.tif`: 0 not water / 1 marine / 2 river-inland; rules in
  `friction_config.WATER_CLASS_*`). Barge lines may run only through marine pixels; the
  barge cost split reads the per-edge classes (`edge_water_class` in DuckDB).
- **Hand-drawn barge lines** live in `inputs/mannual_connections/` with per-line evidence
  in `PROVENANCE.csv`; every line must pass the pre-build check
  (`workflows/02_network_build/qa/00_check_manual_barge.py`: valid July barge pixels AND
  marine-only, with the pipeline's own sampler).
- **Access + passability reports** (`qa/06_barge_hub_access.py`, topology;
  `workflows/03_multimodal_join/06_qa_barge_passability.py`, month-gated): a NEW
  unreachable barge hub fails the stage; known cases live in
  `inputs/network_qc/accepted_barge_exceptions.csv` until fixed.
- **Skills** (`.claude/skills/`): `connect-nearshore-barge-hubs` (the end-to-end
  procedure: scope rule, evidence standard, drafting rules, rebuild + verify) and
  `check-route-against-surface` (test any route against any surface and diagnose WHY
  samples fail).

The shared primitives live in `source_scripts/fuel_network/geo_checks.py` (unit-tested
in `tests/test_geo_checks.py`):

| Function | Does |
|---|---|
| `sample_along(geoms, owners, raster)` | Pipeline-identical samples (`fuel_network.weights` segmentize-at-75 m midpoints — never approximate positions) |
| `per_feature_nodata(...)` | Length-weighted mean + NoData fraction per feature, exactly as `edge_month_weights` computes them |
| `classify_nodata_cause(xy)` | Why is a sample NoData: `off_grid`, `land_cover:<class>`, `sea_ice`, `river_ice_domain` |
| `nearest_class_distance(raster, x, y, value)` | Windowed distance to the nearest pixel of a class (e.g. hub → nearest marine pixel) |
| `grid_matches(raster, anchor)` | CRS + transform + shape identity against the grid anchor |
| `endpoint_distances(points, targets)` | Endpoint → nearest node distances (the weld / snap check) |

The runnable general check is
`diagnostics/01_friction_build/check_route_against_surface.py` (any line layer vs any
surface, `--causes`, `--require-class marine`).

## Quickstart

```bash
git clone <this-repo> && cd <this-repo>
uv venv && uv sync && uv pip install -e .

python tools/extract_inputs.py                          # unzip the committed inputs/*.zip bundles
python workflows/00_inventory_qc/validate_inventory.py  # step (0): check the facility inventory (read-only; what CI runs)
bash run_all.sh                                         # steps (a)-(d), as far as the data on disk allows
```
`run_all.sh` drives steps **(a)–(d)**; step **(0)** has its own entry point
because it is a review loop rather than a build (its outputs are committed, and
a run that differs from them is a finding, not a product). On a fresh clone the
three commands above succeed from committed data alone: step (0) in full, the
ingest half of step (c) (extract the frozen network, load its 84,110 nodes /
93,061 edges into DuckDB) and all of step (d). The weighting and costing stages
of (c) additionally need the friction stack from (a), and steps (a) and (b) need
inputs that must be downloaded and regenerated. Each stage's `run_all.sh` gates
on what is missing and names the section of `DATA.md` that explains how to get it.

**`DATA.md` is the one description of every dataset:** where it comes from,
whether it is in the repository, in the companion Zenodo deposit, or must be
downloaded and regenerated, and which script turns it into the next product.
It opens with three ways to use the repository: use the finished products
(nothing to download), rebuild from the deposit's intermediates
(`python tools/fetch_archive.py --group …`, no ArcGIS or Earth Engine needed),
or rebuild everything from the raw sources. The finished friction stack is
also mirrored as Google Earth Engine assets (links in `DATA.md` §1.4).

To run the test suite and linter, install the dev extra
(`uv sync --extra dev`, then `uv run pytest tests/` and `uv run ruff check`),
which is what CI does.

The run scripts find the project interpreter themselves (active `$VIRTUAL_ENV`,
then `.venv/bin/python`, then `python3` with a warning), so no activation step
is needed. They also distinguish two kinds of non-zero exit: **3** means a
documented input is absent and the stage was *skipped*; anything else is a real
failure, and the top-level `run_all.sh` exits non-zero when one occurs. Shared
helpers live in `workflows/_lib.sh`.

Per-stage runs:

```bash
bash workflows/00_inventory_qc/run_all.sh      # step (0) with outputs written (refreshes the published clean table)
bash workflows/01_friction_build/run_all.sh    # needs inputs/friction_rasters — DATA.md §3.1
bash workflows/02_network_build/run_all.sh     # needs data/raw — DATA.md §4.1
bash workflows/03_multimodal_join/run_all.sh   # stages 01-02 run from committed data; 03-04 need the friction stack
bash workflows/04_duckdb_export/run_all.sh
```

Stage (b) does **not** re-export the frozen handoff by default — that would
replace the network-of-record and invalidate every `edge_id`-keyed table. Opt in
deliberately, after reading `final_network/README.md`:

```bash
EXPORT_FINAL_NETWORK=1 bash workflows/02_network_build/run_all.sh
```

The R noding oracle in act (b) additionally needs `Rscript` +
sf/sfnetworks/tidygraph/dplyr on PATH. Everything is CPU-only.

### Windows & macOS

The install is identical on every OS (`uv venv && uv sync && uv pip install
-e .` — all geospatial dependencies ship wheels). The bash drivers above are
the Linux/macOS path; on Windows run their cross-platform twin instead:

```bash
python run_all.py                 # same stages, gates, and exit codes as run_all.sh
python run_all.py --only 03       # one stage (name or numeric prefix)
```

(or use WSL/Git Bash and the bash drivers, if you prefer). CI asserts both
drivers report the same skipped/failed summary. The R oracle is required on
every OS for stage (b): install R, then
`install.packages(c("sf", "sfnetworks", "tidygraph", "dplyr"))`.

## The handoff that holds it together

`final_network/` is the network-of-record: the joined multimodal
network (84,094 nodes / 93,046 edges / 328 fuel hubs / 4 components / 99.99%
giant) exported by act (b) and ingested by act (c). Its shapefile **row order
defines `edge_id`** for every DuckDB table, so the committed zips are
checksummed (`inputs/MANIFEST.md`) and preserved byte-identical.

**Provenance:** re-exported 2026-10-15 — the first export carrying the
phase-5 hub builder, the corrected 2025 facility inventory (workflow 00's
`facilities_clean.csv`), the 25 km connect-to-giant / barge-transfer reach and
the 2 km snap-to-edge hub fallback, plus the hub handoff
(`final_network/hub_members.csv`, `hub_snaps.csv`). The road source is still
the 2026-09 AK DOT&PF download alone, and the user-authored manual-connections
layer is still included. It supersedes the 2026-09-15 AK-DOT-only export and
every earlier one (all preserved in git history; the version list is in
[`docs/CHANGELOG.md`](docs/CHANGELOG.md)). A re-export is a *new*
network-of-record and invalidates every edge_id-keyed table, so the zips,
checksums, the `EXPECTED` tripwire and the downstream tables must be
regenerated together. Full provenance: `final_network/README.md`.

> **The costed tables lag the network.** `edge_month_weights` / `edge_costs`
> were not regenerated with the 2026-10-15 export (they need the friction
> stack). Rerun workflow 03 in full on a machine that has it before using the
> costed graph.

## Where things are

| Path | What |
|---|---|
| `source_scripts/mmnet/` | The region-agnostic network engine (R-noding oracle included) — the single canonical copy |
| `source_scripts/friction_surface/` | Friction builders + `friction_config.py` + `friction_costs.py` (all USD $) |
| `source_scripts/inventory_qc/` | Workflow 00's facility-inventory QC chain, one module per stage (the numbered scripts are thin wrappers) |
| `source_scripts/fuel_network/` | Workflow 03's load / friction-weighting / costing, and the weighted-graph API analysis code imports |
| `figure_scripts/` | Generators of every committed figure and table (output lands in `outputs/figures/`, `outputs/tables/`); needs `uv sync --extra figures` |
| `diagnostics/` | Build-time checks and investigation plots by stage, one row each (question, finding, runnable?) in its README |
| `tools/input_prep/` | Scripts that re-derive a committed input (`build_flight_map.py` → `inputs/air/flight_paths_combined.csv`) |
| `source_scripts/repo_paths.py` | Every repository location, defined once; scripts import it instead of computing paths |
| `workflows/00..04_*/` | The inventory-QC gate + the four steps: thin numbered drivers, per-stage READMEs, run orders |
| `inputs/` | The committed input bundles and the inventory-QC config tables; every dataset's source, status and conversion is in `DATA.md` |
| `final_network/` | The frozen act-(b)→(c) handoff (zips + hub handoff CSVs); regenerable with the source scripts, but a re-export is a new network-of-record |
| `outputs/` | Gitignored regenerables + committed figures, tables and the published clean facility table + the DuckDB deliverable (`outputs/README.md`) |
| `docs/` | `GLOSSARY.md` (every acronym, Alaskan term and pipeline word, for readers new to Alaska), `DATA_DICTIONARY.md` (what every field means, with units), `DATA_CONTRACTS.md` (every inter-stage contract), `ARCHITECTURE.md` (engine design), `CHANGELOG.md` (network-of-record versions), `INVENTORY_QC_PLAN.md` + `data_audit/` (the facility-inventory QC plan and its 2026-10 investigation) |
| `tests/` | pytest suite (run by CI) |
| `.claude/skills/` | Nine procedural playbooks (friction, costs, network profile/build; inventory ingest/record-corrections/validate) |

## Preprocessing the friction inputs

The friction stack expects grid-aligned rasters (land cover, slope, permafrost,
12× sea ice, 12× river ice) snapped to the canonical grid of the land-cover
raster. They are downloaded and regenerated, not committed, and every file
keeps the name its producer gave it (the names are defined once in
`source_scripts/friction_surface/friction_paths.py`). `DATA.md` §1.4 lists
the five source datasets and §3.1 walks through the Earth Engine export, the
padding and alignment steps, and the ArcGIS Pro river-ice pipeline, step by
step. The `align-to-ak-stack` skill snaps any new raster onto the reference grid.

## Related docs

- `docs/GLOSSARY.md` — the agencies, datasets, Alaskan geography and pipeline
  vocabulary, explained for a reader new to Alaska
- `DATA.md` — every dataset: source, where it lives, what kind it is, and the
  script that turns it into the next product, from the original downloads to
  the DuckDB deliverable
- `docs/DATA_CONTRACTS.md` — the 150 m grid spec, the 14-file friction-stack
  contract, the R WORKDIR contract, the handoff schema, the edge_id rule, the
  DuckDB schema — every inter-stage contract on one page
- `docs/ARCHITECTURE.md` — the mmnet engine: profile-as-data, stage chain, R↔Python seam
- `docs/INVENTORY_QC_PLAN.md` — the facility-inventory QC plan + numbered owner decisions; the
  `ingest-`/`record-`/`validate-facility-inventory` skills run the chain, and `docs/data_audit/`
  archives the 2026-10 investigation that produced the decisions
- `docs/TEST_LOG.md` — the verified end-to-end friction → weighting → costing run
- `CLAUDE.md` — the lab notebook: one row per numbered script, with findings
- `docs/DATA_DICTIONARY.md` — field meanings and units for the handoff, the DuckDB tables and
  the clean facility table
- `docs/CHANGELOG.md` — every network-of-record version, with counts and what changed
- Cost-rate derivations and verification: the `supplementary/` folder was removed on 2026-08-14
  and survives in git history at commit `b35b730`; the live rates and their source notes are in
  `source_scripts/friction_surface/friction_costs.py`, audited by the `derive-fuel-costs` skill
