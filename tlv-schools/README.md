# Tel Aviv: schools vs new housing

An urban design data case. Almost every child in Tel Aviv lives within a short walk of a state primary school, but the permit pipeline (about 49,000 flats, mostly TAMA 38 renewal) lands in registration zones that are already full.

**Live page:** open `index.html` through GitHub Pages. English, Russian and Hebrew (`#en`, `#ru`, `#he`).

What is inside:
- `index.html` — the case: hypothesis, map with a 2015–2035 year slider and scenario sliders, then/now/forecast, bottlenecks, evidence, design moves, planning checklist, method and sources.
- `data.json` — statistical areas (2022 population, pipeline by stage, past construction by year), school registration zones, schools.
- `lib/` — MapLibre GL JS 4.7.1 (BSD-3-Clause), served locally.
- `earth-engine/` — companion Google Earth Engine app.

Data: Tel Aviv-Yafo municipality open GIS (IView2), Central Bureau of Statistics, Ministry of Aliyah and Integration, Planning Administration guide, JRC GHSL. Base maps: © OpenStreetMap contributors © CARTO; imagery © Esri.

Model assumptions are listed on the page under “Method and limits”. School capacity is not published, so 648 pupils (24 classes × 27) is used as a planning benchmark.

© 2026 Alexander Verbitskiy · https://verbxx.com/
