---
title: 'pylst: A Python package for Landsat land surface temperature retrieval, comparison and analysis'
tags:
  - Python
  - remote sensing
  - land surface temperature
  - Landsat
  - thermal infrared
  - Google Earth Engine
authors:
  - name: Azad Rasul
    orcid: 0000-0001-5141-0577
    corresponding: true
    affiliation: 1
affiliations:
  - name: Soran University, Soran, Kurdistan Region, Iraq
    index: 1
date: 13 December 2026
bibliography: paper.bib
---

# Summary

Land surface temperature (LST) is a key variable for studying urban heat
islands, drought, evapotranspiration and land-cover change [@Li2013; @Weng2009].
The Landsat archive offers thermal infrared observations at 30–120 m
resolution since the 1980s. Turning those observations into LST, however,
requires a chain of steps: converting digital numbers to brightness
temperature, estimating land surface emissivity, and applying a retrieval
algorithm. Analysing the result then often requires comparing dates,
summarising LST by administrative or land-cover units, and mapping change.

`pylst` is an open-source Python package (MIT licence) that covers this chain
in one array-based interface. It converts Landsat 5, 7, 8 and 9 thermal bands
to brightness temperature; estimates emissivity with several NDVI-based
methods [@Avdan2016; @Yu2014; @Rongali2018]; and retrieves LST with a
mono-window algorithm [@Avdan2016] and five split-window algorithms
[@Sobrino1993; @JimenezMunoz2014; @Kerr1992; @McMillin1975; @Price1984]. All
algorithms are exposed through a common registry (`lst_runner`,
`emissivity_runner`), so users can switch or compare methods by changing one
argument. Beyond retrieval, `pylst` exports Landsat Collection 2 scenes from
Google Earth Engine [@Gorelick2017], computes zonal statistics over vector
zones, performs change detection between two LST maps, and normalises LST for
multi-temporal comparison. It builds on NumPy [@Harris2020], rasterio,
pandas, GeoPandas and Matplotlib [@Hunter2007].

# Statement of need

Many LST studies, especially in data-poor regions, still compute LST by hand
in desktop GIS, one step and one scene at a time. Each step involves choosing
calibration constants, emissivity models and algorithm coefficients, and
small differences between implementations make results hard to compare or
reproduce. Moving from a single scene to multi-date analysis (comparing
seasons or years, summarising by district, mapping change) usually requires
additional ad hoc scripts.

`pylst` addresses these needs for researchers, graduate students and
practitioners in remote sensing, climatology, urban planning, agriculture and
forestry by providing:

- a scriptable, tested workflow from Landsat thermal bands to LST that can be
  rerun on new areas and dates;
- several emissivity and LST algorithms behind one interface, so the
  sensitivity of results to the choice of method can be checked directly;
- support for the full Landsat thermal record (Landsat 5, 7, 8 and 9), not
  only Landsat 8;
- analysis tools that LST studies routinely need after retrieval: zonal
  statistics, change detection and normalisation for multi-temporal
  comparison;
- optional data access through Google Earth Engine, so users do not need to
  download and manage large archives locally.

`pylst` grew out of the author's research on surface urban heat and cool
islands in Erbil, Iraq. Its `nrs` function implements the Normalized Ratio
Scale technique introduced by @Rasul2017 for comparing LST between dates with
different overall temperature levels, so that this published method is
available as a reusable, tested function rather than as one-off analysis code.
The repository includes a worked case study for Erbil using Landsat 9 data
exported from Google Earth Engine.

# State of the field

Several open tools retrieve LST from Landsat. @Ermida2020 published Google
Earth Engine JavaScript code for the Landsat series based on the Statistical
Mono-Window algorithm; it runs inside Earth Engine and returns LST images
rather than a reusable Python API. `pylandtemp` [@Mudele2021] is a Python
package that computes LST from Landsat 8 with mono-window and split-window
methods and several emissivity methods. PyLST [@Parvar2024] is a
graphical application, described in *Environmental Earth Sciences*, that
retrieves LST from Landsat 5, 7, 8 and 9 with several algorithms through a
user interface. PKULAST [@Zhu2022] is an extendable model for LST retrieval
across thermal sensors with single-channel, split-window and
temperature–emissivity separation algorithms.

`pylst` builds directly on `pylandtemp`: its brightness-temperature,
emissivity and split-window components were adapted from `pylandtemp`
(Apache-2.0) and are credited in the source code and the repository's
`NOTICE` file. `pylst` extends that foundation by (i) adding calibration for
Landsat 5 and 7 as well as 8 and 9, (ii) placing algorithms behind a registry
so methods can be added and compared through one call, and (iii) adding the
data-access and post-retrieval analysis steps listed above (Earth Engine
export, zonal statistics, change detection and normalisation). Unlike the
PyLST graphical application, `pylst` is a library intended for scripted,
reproducible workflows in Python and Jupyter. Note that despite the similar
name, `pylst` and PyLST [@Parvar2024] are independent projects.

# Software design

`pylst` is organised into small modules with array inputs and outputs:

- `pylst.temperature`: `BrightnessTemperatureLandsat` (sensor-specific
  calibration constants) and LST algorithms registered in `lst_runner`
  (`"mono-window"`, `"sobrino-1993"`, `"jiminez-munoz"`, `"kerr"`,
  `"mcmillin"`, `"price"`);
- `pylst.emissivity`: emissivity methods registered in `emissivity_runner`
  (`"avdan"`, `"xiaolei"`, `"gopinadh"`);
- `pylst.open`: raster opening (`remopener`) and Earth Engine export of
  Landsat Collection 2 scenes (`download_images`);
- `pylst.spatial_analysis`: zonal statistics (`calculate_zs`) and change
  detection (`analyze_images`);
- `pylst.normalization`: normalisation of LST for multi-temporal comparison
  (`nrs`, the Normalized Ratio Scale of @Rasul2017; min–max and z-score);
- `pylst.visualization`: raster display (`rastshow`).

Pixels with physically unrealistic LST are set to NaN with a warning rather
than silently propagated. A typical workflow is:

```python
import numpy as np
from pylst.temperature import BrightnessTemperatureLandsat, lst_runner
from pylst.emissivity import emissivity_runner

# band10_dn, band11_dn: Landsat 8/9 TIRS digital numbers; ndvi: NDVI array
bt10, bt11 = BrightnessTemperatureLandsat(sensor="landsat8")(band10_dn, band11_dn)
emm10, emm11 = emissivity_runner.run(method="gopinadh", ndvi=ndvi)

lst = lst_runner.run(
    method="sobrino-1993",
    brightness_temperature_10=bt10, brightness_temperature_11=bt11,
    emissivity_10=emm10, emissivity_11=emm11,
)
```

The test suite covers brightness temperature, emissivity, mono-window and
split-window LST, normalisation and plotting, and runs automatically on
GitHub Actions for Python 3.10–3.13.

# Acknowledgements

The author thanks Oladimeji Mudele, whose `pylandtemp` package provided the
basis for several `pylst` components. No specific funding was received for
this work.

# AI usage disclosure

Generative AI (Claude, Anthropic) was used to draft this manuscript, to check
references, and to help prepare repository documentation, licence attribution
files and continuous-integration configuration. It was not used to write the
package's scientific algorithms. The author reviewed and edited all content, made the core
design decisions, and takes full responsibility for the software and paper.

# References
