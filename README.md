<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue" alt="Python versions">
  <a href="https://github.com/Azad77/pylst/actions/workflows/tests.yml"><img src="https://github.com/Azad77/pylst/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>
  <a href="https://pypi.org/project/pylst/"><img src="https://img.shields.io/pypi/v/pylst.svg?color=brightgreen" alt="PyPI version"></a>
  <a href="https://pypi.org/project/pylst/"><img src="https://img.shields.io/pypi/pyversions/pylst.svg" alt="Python versions"></a>
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License">
  <a href="https://doi.org/10.5281/zenodo.18636232"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.18636232.svg" alt="DOI"></a>
</p>

<h1 align="center">pylst</h1>

<p align="center">
  <strong>A Python package for processing and visualizing Landsat Land Surface Temperature (LST) data</strong>
  <br>
  <em>From raw Landsat thermal bands to ready-to-analyze LST maps — with minimal code.</em>
</p>

<p align="center">
  <a href="#installation">Installation</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#features">Features</a> •
  <a href="#documentation">Documentation</a> •
  <a href="#citation">Citation</a> •
  <a href="#license">License</a>
</p>

## Features

- Retrieve and preprocess Landsat thermal infrared (TIR) data via Google Earth Engine (using `earthengine-api` & `geemap`)
- Compute Land Surface Temperature (LST) using standard single-channel / split-window algorithms
- Atmospheric correction support (basic emissivity & water vapor adjustments)
- Flexible visualization: single-date maps, time-series animations, zonal statistics
- Export results as GeoTIFF, NetCDF or interactive maps (folium / ipyleaflet)
- Built on trusted libraries: rasterio, numpy, pandas, matplotlib, opencv-python, scikit-learn

## Installation

The easiest way is via **pip** (recommended in a virtual environment):

```bash
pip install pylst
```

Or install the latest development version from GitHub:

```bash
pip install git+https://github.com/Azad77/pylst.git
```

Google Earth Engine features need an authenticated Earth Engine account
(`earthengine authenticate`). Spatial-analysis tools need `geopandas`.

## Quick Start

```python
import numpy as np
from pylst.temperature import BrightnessTemperatureLandsat, MonoWindowLST, lst_runner
from pylst.emissivity import emissivity_runner

# Landsat 8/9 band 10 digital numbers and NDVI (replace with your own arrays)
band10_dn = np.full((5, 5), 28000, dtype=np.float32)
ndvi = np.random.uniform(0.1, 0.8, size=(5, 5)).astype(np.float32)

# 1. Brightness temperature
bt10, _ = BrightnessTemperatureLandsat(sensor="landsat8")(band10_dn)

# 2. Emissivity (e.g. Gopinadh NDVI-based method)
emm10, emm11 = emissivity_runner.run(method="gopinadh", ndvi=ndvi)

# 3. Land surface temperature (mono-window)
lst = MonoWindowLST().compute(brightness_temperature_10=bt10, emissivity_10=emm10)

# ...or any registered algorithm through one interface (split-window example)
# lst = lst_runner.run(method="sobrino-1993", brightness_temperature_10=bt10,
#                      brightness_temperature_11=bt11,
#                      emissivity_10=emm10, emissivity_11=emm11)
```

More examples are in the [`tutorial/`](tutorial) folder, including a full
Erbil case study using Google Earth Engine.

## Documentation

| Module | What it does |
|---|---|
| `pylst.temperature` | Brightness temperature (Landsat 5, 7, 8, 9); LST algorithms: mono-window and split-window (Sobrino 1993, Jiménez-Muñoz 2014, Kerr, McMillin, Price) via `lst_runner` |
| `pylst.emissivity` | Emissivity methods (Avdan, Gopinadh, Xiaolei) via `emissivity_runner` |
| `pylst.open` | Open rasters (`remopener`) and download Landsat scenes (`download_images`) |
| `pylst.utils` | NDVI, fractional vegetation cover, cavity effect, masks, rescaling |
| `pylst.visualization` | Raster display (`rastshow`) |
| `pylst.spatial_analysis` | Zonal statistics (`calculate_zs`) and change detection (`analyze_images`) |
| `pylst.normalization` | Normalization of LST results (`nrs`) |

## Citation

If you use pylst in your research, please cite it:

> Rasul, A. (2026). *pylst: A Python package for processing and visualizing
> Landsat land surface temperature* (Version 0.1.1) [Computer software].
> Zenodo. https://doi.org/10.5281/zenodo.18636232

```bibtex
@software{rasul_pylst,
  author    = {Rasul, Azad},
  title     = {pylst: A Python package for processing and visualizing Landsat land surface temperature},
  year      = {2026},
  version   = {0.1.1},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.18636232},
  url       = {https://github.com/Azad77/pylst}
}
```

The DOI above always points to the latest version. GitHub's
**"Cite this repository"** button (from `CITATION.cff`) gives APA and BibTeX
formats.

## Contributing

Bug reports, questions and pull requests are welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md) for how to report issues, run the tests and
add new algorithms.

## Acknowledgements

Several pylst components (brightness temperature, emissivity and split-window
LST) are adapted from [pylandtemp](https://github.com/pylandtemp/pylandtemp)
by Oladimeji Mudele, licensed under the Apache License 2.0. See
[NOTICE](NOTICE) and [LICENSES/](LICENSES).

**Note:** pylst is not related to *PyLST* (Parvar & Salmanmahiny, 2024,
*Environmental Earth Sciences*), a separate graphical application with a
similar name.

## License

pylst is released under the [MIT License](LICENSE). Portions adapted from
pylandtemp are under the Apache License 2.0 (see [NOTICE](NOTICE)).
