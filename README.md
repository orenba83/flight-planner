# Flight Planner

Flight-path and radio-link planning tool. Draw a flight path and an area of
interest (AOI) on a map, place transmitters, and see predicted signal level /
SNR as a heat map that accounts for terrain masking.

## What it does

- Interactive map (Folium / OpenStreetMap) with flight-path and AOI drawing
- Terrain elevation from SRTM data, with line-of-sight (LOS) masking checks
  along the path (effective-earth-radius factor k = 4/3 in the desktop app)
- Free-space path loss (FSPL) and antenna-gain interpolation over frequency
- SNR / signal-level heat-map overlays (red = weakest, green = at or above
  the required level)
- Transmitter placement analysis

## Three front ends

| Front end | Entry point | Notes |
|---|---|---|
| Desktop (PyQt6) | `main.py` | Full app; map in an embedded web view. Packaged with PyInstaller via `main.spec`. Writes run logs to `logs/`. |
| Web (Streamlit) | `web_app.py` | Browser version of the planner. |
| Static web | `docs/index.html` | Plain HTML/JS version (GitHub Pages), with modules for link analysis and optimal-leg calculation. |

## Running the Streamlit version

```bash
pip install -r requirements.txt
streamlit run web_app.py
```

`requirements.txt` covers the Streamlit version: Streamlit, Folium,
streamlit-folium, NumPy, Pillow and SRTM.py. Terrain data is fetched by
SRTM.py on first use, so the first run needs network access.

## Running the desktop version

```bash
python main.py
```

> TODO: the desktop dependencies (PyQt6 including QtWebEngine, Matplotlib,
> Branca, Folium, NumPy, Pillow, SRTM.py) are not in `requirements.txt` yet.
> Add a `requirements-desktop.txt` so a fresh machine can install them in
> one step.

## Repository layout

- `main.py` — desktop application (PyQt6)
- `web_app.py` — Streamlit application
- `docs/` — static HTML/JS version
- `main.spec` — PyInstaller packaging for the desktop app
- `1.csv` — data file (TODO: document what this contains and where it
  comes from)

## Status

Personal / work-in-progress project. No license specified yet.
