# Installation and runtime prerequisites

## Core Python dependencies

The README identifies Python 3.11+, PySTAC 1.9+, and Rasterio 1.3+ for catalog/raster examples. The STAC API server pattern additionally requires stac-fastapi and Uvicorn. The COG pipeline requires a Rasterio/GDAL build with the GDAL `COG` driver.

Create an isolated environment and install the core packages:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install "pystac>=1.9" "rasterio>=1.3"
```

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install "pystac>=1.9" "rasterio>=1.3"
```

For the STAC API example, install the release-compatible stac-fastapi.pgstac package and Uvicorn only after pinning a tested compatible version pair. Do not treat the project metadata file as a lockfile.

## Verify COG driver and run local fixtures

```bash
python -c "import rasterio; print(rasterio.__version__, rasterio.__gdal_version__); print(rasterio.Env().drivers().get('COG'))"
python examples/01-catalog-creation/run.py
python examples/02-item-validation/run.py
python examples/13-stac-asset-integrity/run.py
```

The driver check should report the COG driver for the selected runtime; a tiled GeoTIFF alone is not proof of COG layout. The API server pattern requires a separately configured local service and is not implied by installing PySTAC/Rasterio.

**Status: core dependency and driver requirements documented; exact server dependency pins and cross-platform runtime remain to be verified.**
