# CANON — Career Tiers

Private job-search tracker for Oat: a tier board of target companies, a Radar → Prepared → Applied → Interview → Closed funnel, a 9-box map, pay vs market, and a 3D Bangkok office map.

Static site, no build step. `index.html` is the whole app.

- **Inside Claude** (the claude.ai artifact) it uses Claude's database, AI (resume / cover letter writing, job search via Firecrawl) and downloads.
- **On the web** (Vercel) it runs in standalone mode: data is stored in the browser (localStorage), AI features are off. Use *Experience Bank → ส่งออก / นำเข้า JSON* to move data between the two.

`seed.json` holds only public company and job data. No contact details, salary or Experience Bank text is committed.

Map data: © OpenStreetMap contributors (ODbL), OpenMapTiles, OpenFreeMap — Bangkok tiles are packed in `map/t/`. Transit lines and station footprints come from the PHATTRA website dataset (OSM / thailand-public-train-data, MIT). Office coordinates: company websites and Google Places.
