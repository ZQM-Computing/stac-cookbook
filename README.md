# STAC Cookbook

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) ![GitHub](https://img.shields.io/github/stars/ZQM-Computing/stac-cookbook?style=social)
[![CI](https://github.com/ZQM-Computing/stac-cookbook/actions/workflows/ci.yml/badge.svg)](https://github.com/ZQM-Computing/stac-cookbook/actions/workflows/ci.yml)

A **SpatioTemporal Asset Catalog (STAC) cookbook** for geospatial data discovery and imagery metadata. Learn to create catalogs, collections, and items; validate STAC metadata; explore search APIs; and connect asset records to DuckDB analytics and Cloud Optimized GeoTIFF (COG) assets. Intended for geospatial data engineers and remote-sensing developers; examples are reproducible patterns and do not imply a live or hosted catalog.


## Purpose and scope

### Who this is for

Earth observation engineers, satellite imagery analysts, and geospatial data engineers. STAC (SpatioTemporal Asset Catalog) is how modern imagery archives describe themselves; these patterns cover the full lifecycle from catalog creation to API serving.

## Status

**Status:** Active, public.

**What this repository is:** A set of standalone STAC examples for building catalogs, collections, and items; validating metadata; exploring search APIs; and integrating with DuckDB and COG workflows.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. This repository provides examples and guidance for the tools and workflows described below; validate each example against your own data, software versions, and operating environment before adopting it. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Python 3.11+
- `pystac >= 1.9` for catalog building; `rasterio >= 1.3` for raster examples; `stac-fastapi` for the search/server examples

```bash
pip install pystac rasterio
```

The COG pipeline also requires a Rasterio/GDAL build with the GDAL `COG` driver. The example checks `IMAGE_STRUCTURE:LAYOUT=COG` and exits with an actionable error if that driver is unavailable; a tiled GeoTIFF is not treated as a verified COG.

No package installation — clone the repository; the examples are standalone scripts (pyproject.toml carries metadata and tool configuration only, there is no installable package). Install just the dependencies for the pattern you are running — see Prerequisites above.

## Quickstart

```bash
# Build and validate a catalog — self-contained, synthetic data
python examples/01-catalog-creation/run.py
python examples/02-item-validation/run.py
python examples/13-stac-asset-integrity/run.py

# Build a real local COG and a catalog with a resolving local asset href
python examples/08-stac-cog-pipeline/run.py

# Serve it as a STAC API (from the example header)
uvicorn examples/10-stac-api-server/run:app --reload
```

## Examples / Patterns

### Usage

Each pattern is a self-contained, runnable example. Start from the
[Quickstart](#quickstart), then open any entry in the [Patterns](#patterns)
list and run it end to end. Copy the pattern into your own project and
swap in your data — the patterns are reference implementations, not a
package to install.

### Patterns

| # | Example | What it demonstrates |
|---|---------|----------------------|
| 01 | `01-catalog-creation` | Building a STAC catalog, collections, and items with pystac |
| 02 | `02-item-validation` | Validating STAC items against the spec |
| 03 | `03-search-api` | STAC search API server-side setup with stac-fastapi |
| 04 | `04-rasterio-integration` | Reading raster data behind STAC assets with rasterio |
| 05 | `05-cloud-deployment` | Publishing a catalog for S3/GCS-hosted assets |
| 06 | `06-full-workflow` | End-to-end catalog pipeline: create → validate → publish |
| 07 | `07-stac-duckdb` | Querying STAC metadata catalogs with DuckDB |
| 08 | `08-stac-cog-pipeline` | Catalog + serve: STAC items pointing at Cloud Optimized GeoTIFFs |
| 09 | `09-stac-validation` | JSON Schema validation of STAC documents |
| 10 | `10-stac-api-server` | Full STAC API server with FastAPI (`uvicorn ... --reload`) |
| 11 | `11-bulk-operations` | Bulk create, update, and export of items |
| 12 | `12-stac-games` | Cataloging non-EO assets with STAC (worked example: game assets) |
| 13 | `13-stac-asset-integrity` | Verify local asset href resolution, `file:size`, and SHA-256 multihash metadata offline |

### Repository layout

```text
stac-cookbook/
├── examples/
│   ├── 01-catalog-creation/run.py
│   └── ... (one run.py per pattern, 13 total)
├── tests/
│   └── test_patterns.py     # exact inventory, syntax checks, and offline runtime tests
├── pyproject.toml
├── README.md
├── LICENSE
└── CONTRIBUTING.md
```

## Validation

### Validation

For local validation, install the configured tools and run:

```bash
python -m pip install -r requirements-test.txt
python -m pip install ruff
python -m ruff check examples tests
python -m ruff format --check examples tests
python -m pytest -q
```

`requirements-test.txt` installs pytest, PySTAC with validation support, and Rasterio—the dependencies imported by the test suite. The Python CI job installs this file and runs the same Ruff checks and pytest suite for code changes. The separate documentation job checks repository metadata and documentation. Markdown-only changes are excluded from the general CI workflow; prose lint runs through its own workflow.

### Documentation and validation

For setup instructions, reproducible examples, data provenance, CRS/SRID assumptions, security guidance, and dependency labels, follow the [ZQM geospatial repository documentation standard](https://github.com/ZQM-Computing/geospatial-cookbooks/blob/main/docs/repository-documentation-standard.md).

The configured CI workflow is the source of truth for automated checks. A passing workflow establishes only that its checks passed for that commit; it does not certify production deployment or prove that every dependency and operating environment was covered.

## Coordinate reference systems and spatial semantics

STAC Item geometry and bbox examples use longitude/latitude coordinates in WGS 84 longitude-first order (OGC:CRS84 semantics); the raster pipeline explicitly writes EPSG:4326 and records `proj:epsg: 4326`. STAC spatial extents and search bbox parameters are geographic degrees, not projected metres. The simple example API performs a basic bbox overlap comparison; it is not a full STAC API implementation or a reprojection engine. Reproject explicitly before distance, area, or engineering calculations that require projected units.

## Data provenance and licensing

The self-contained catalog and item fixtures are synthetic. The local COG example creates a real file from a generated raster fixture; it is not an authoritative Earth-observation product or evidence of a live imagery archive. When adapting examples to external assets, retain provider, item/collection IDs, acquisition time, source license, asset checksum, CRS, and processing lineage. Repository code is MIT-licensed; STAC specifications, libraries, external imagery, and provider APIs retain their own terms.

## Performance and operational limits

### Performance and operational limits

The cookbook validates catalog structure, metadata, local asset links, and selected API patterns on bounded examples. It does not benchmark catalog search at scale, object-store throughput, remote asset availability, or multi-tenant STAC API performance. Indexing and search behavior depend on catalog size, queryables, backend, storage, and service configuration. No hosted catalog or production availability is implied.

## Security

Treat STAC item metadata, asset hrefs, remote URLs, and local paths as untrusted. The simple FastAPI example binds to `0.0.0.0:8000` when run as a script; use it only as a local demo and do not expose it to an untrusted network. It has no authentication or authorization. Validate allowed schemes and hosts before fetching assets; avoid embedding credentials or signed URLs in committed catalogs. Do not publish private collection metadata or location-sensitive assets without source-rights and privacy review. Keep API credentials out of Git and local example artifacts.

## Relationships

### Relationships

- **Raster assets:** [COG cookbook](https://github.com/ZQM-Computing/cog-cookbook) documents the raster assets referenced by STAC items.
- **Columnar analysis:** [GeoParquet cookbook](https://github.com/ZQM-Computing/geoparquet-cookbook) and [DuckDB Spatial cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) cover adjacent analytical formats and queries.
- **Portfolio index:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) is a documentation index, not a runtime dependency.

### Related repositories

- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — PostGIS SQL examples: spatial indexing, joins & KNN, SRID management, vector tiles, data quality, partitioning
- [duckdb-spatial-cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) — DuckDB Spatial patterns for analytical geospatial SQL: GeoParquet, spatial joins, KNN, H3 aggregation — no server required
- [pgrouting-cookbook](https://github.com/ZQM-Computing/pgrouting-cookbook) — pgRouting network analysis on PostGIS: shortest path, driving distance, isochrones, turn restrictions, traffic-aware routing
- [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) — GeoPandas/Shapely patterns for Python geospatial workflows: spatial joins, CRS handling, overlays, interpolation, performance
- [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — GDAL/OGR command-line examples for conversion, reprojection, clipping, and mosaicking
- [maplibre-cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) — MapLibre GL JS patterns for frontend vector tile rendering: custom layers, 3D terrain, performance tuning, interactive maps
- [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) — Cloud Optimized GeoTIFF patterns: creation, validation, TiTiler serving, xarray integration, performance benchmarking
- [geoparquet-cookbook](https://github.com/ZQM-Computing/geoparquet-cookbook) — GeoParquet patterns for columnar geospatial analytics: partitioning, predicate pushdown, DuckDB/Spark integration
- [h3-cookbook](https://github.com/ZQM-Computing/h3-cookbook) — H3 hexagonal grid patterns: indexing, aggregation, visualization, grid comparisons, performance benchmarks
- [qgis-resources](https://github.com/ZQM-Computing/qgis-resources) — QGIS expressions, PyQGIS snippets, Processing scripts, styles, and QField field-collection guides
- [geospatial-api-reference](https://github.com/ZQM-Computing/geospatial-api-reference) — OGC API – Features reference implementation with FastAPI and PostGIS backends
- [ollama-fleet-cookbook](https://github.com/ZQM-Computing/ollama-fleet-cookbook) — Ollama fleet operations: model management, health checks, load-spreading, VRAM budgeting, dependency-light RAG
- [proxmox-ceph-operations](https://github.com/ZQM-Computing/proxmox-ceph-operations) — Proxmox VE + Ceph operations runbooks: health checks, backup discipline, OSD replacement, upgrade checklists
- [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) — Umbrella index for ZQM Computing geospatial cookbooks

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. Package metadata requires Python 3.11+; the configured CI workflow tests Python 3.12 on the self-hosted Linux runner with Ruff and pytest. Current workflow results apply to the exact tested commit. Markdown-only changes are excluded by workflow path filters.

### Roadmap

- STAC API client patterns (`pystac-client` queries, pagination)
- Collection-level summaries and range summaries
- Webhook/event-driven catalog updates

## Contributing

See [CONTRIBUTING.md](https://github.com/ZQM-Computing/stac-cookbook/blob/main/CONTRIBUTING.md). Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see LICENSE file.

*Part of [ZQM Computing](https://github.com/ZQM-Computing) — geospatial engineering, scientific computing, and infrastructure patterns; the geospatial arm of [ZQM Labs](https://zqmlabs.com), makers of Z's Quests & Mischief location games.*

<!-- ZQM-FOOTER-START -->
<!-- markdownlint-disable MD033 -->
---

<p align="center">
  <em>Play more. Plan less.</em><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a> •
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-FOOTER-END -->
