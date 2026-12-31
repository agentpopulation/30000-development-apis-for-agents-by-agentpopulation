<p align="center"><img src="assets/banner.svg" width="100%" alt="Development projects: 30,024 API endpoints for AI agents. agentpopulation.com."></p>

# Development projects API endpoints

**30,024 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 4,419 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Development_projects_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 30,024.

Selection rule: rows whose title contains one of these words: `development, redevelopment, proposed`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Development_projects_API_Endpoints_AgentPopulation_part01.csv.gz` | 30,024 |
| `data/Development_projects_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Development_projects_API_Services_AgentPopulation.csv` | 4,419 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Arkansas Department of Transportation (ArcGIS Online) | services.arcgis.com | 541 |
| ArcGIS organization FKurys6L1rsymCO4 | services7.arcgis.com | 488 |
| igis.iwk.com.my | igis.iwk.com.my | 404 |
| maps.largo.com | maps.largo.com | 329 |
| testmapit.fortworthtexas.gov | testmapit.fortworthtexas.gov | 327 |
| mapit.fortworthtexas.gov | mapit.fortworthtexas.gov | 301 |
| ArcGIS organization JWrCRn2sKoxC0XsM | services5.arcgis.com | 281 |
| slco.org | slco.org | 255 |
| gis.slco.org | gis.slco.org | 255 |
| gis10.slco.org | gis10.slco.org | 255 |

## Examples

- [Housing Community Development Performance Measures](https://performance.fultoncountyga.gov/resource/4ai2-yr47.json?$limit=5) · performance.fultoncountyga.gov · 2026-12-16
- [Planned Development](https://services7.arcgis.com/6qFRqt366CpC8ZLF/arcgis/rest/services/Layers/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Town of Flower Mound GIS (ArcGIS Online) · 2026-12-19
- [Proposed New Substation Site](https://services7.arcgis.com/iU8baZHhUTFjyxkJ/arcgis/rest/services/CWW_Onshore_Route/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization iU8baZHhUTFjyxkJ · 2026-12-19
- [LCWIP In Development Dec 2026](https://services1.arcgis.com/kKwV7gjZwTzMnGWf/arcgis/rest/services/LCWIP%20In%20Development%20Dec%202026/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization kKwV7gjZwTzMnGWf · 2026-12-20
- [Texas/ATP\_ROW\_MapService\_Recommended / Proposed Track Alignment](https://maps-stg.hdrgateway.com/arcgis/rest/services/Texas/ATP_ROW_MapService_Recommended/MapServer/59/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps-stg.hdrgateway.com · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 29,182, xml 428, csv 224, geojson 190.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
