# Tel Aviv: schools vs new housing

I looked at what will happen to Tel Aviv's primary schools once people move into all the new housing. About 49,000 new flats are already in building permits, mostly TAMA 38 renewal. Added up by school registration zone, anchored to each school's real 2026/27 enrolment (Ministry of Education, preliminary) and modelled year by year to 2035, the base scenario takes zoned state primary schools near or over capacity (over 540 pupils) from 5 of 53 today to 17, while the three already over 648 keep growing. The real problem isn't distance, it's seats in the classroom.

Updated 21 Dec 2026: v5 replaces children-in-zone with calibrated pupil counts (see “Reality check” on the page).

**Live page:** open `index.html` through GitHub Pages. English, Russian and Hebrew (`#en`, `#ru`, `#he`).

What is inside:
- `index.html` — the case: hypothesis, map with a 2015–2035 year slider and scenario sliders, then/now/forecast, bottlenecks, evidence, design moves, planning checklist, method and sources.
- `data.json` — statistical areas (2022 population, pipeline by stage, past construction by year), school registration zones, schools, and `act`: pupils per school 2026/27 from the Ministry of Education.
- `lib/` — MapLibre GL JS 4.7.1 (BSD-3-Clause), served locally.
- `earth-engine/` — companion Google Earth Engine app.

Data: Tel Aviv-Yafo municipality open GIS (IView2), Ministry of Education (הכל אודות מוסד, 2026/27), Central Bureau of Statistics, Ministry of Aliyah and Integration, Planning Administration guide, JRC GHSL. Base maps: © OpenStreetMap contributors © CARTO; imagery © Esri.

Model assumptions are listed on the page under “Method and limits”. School capacity is not published, so 648 pupils (24 classes × 27) is used as a planning benchmark.

© 2026 Alexander Verbitskiy · https://verbxx.com/
