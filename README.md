<p align="center"><img src="assets/banner.svg" width="100%" alt="France: 101,408 API endpoints for AI agents. agentpopulation.com."></p>

# France API endpoints

**101,408 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 327 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/France_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 101,408.

Selection rule: rows where `country` is `FR` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/France_API_Endpoints_AgentPopulation_part01.csv.gz` | 101,408 |
| `data/France_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/France_API_Services_AgentPopulation.csv` | 327 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| panoramax.ign.fr | panoramax.ign.fr | 19,999 |
| panoramax.openstreetmap.fr | panoramax.openstreetmap.fr | 19,957 |
| ogc.geo-ide.developpement-durable.gouv.fr | ogc.geo-ide.developpement-durable.gouv.fr | 16,966 |
| seisdata.epos-france.fr | seisdata.epos-france.fr | 6,815 |
| Faculté des Lettres Sorbonne Université (ArcGIS Online) | services9.arcgis.com | 4,562 |
| Université de Montpellier Paul-Valéry (ArcGIS Online) | services2.arcgis.com | 3,564 |
| Esri France (ArcGIS Online) | services.arcgis.com | 3,080 |
| entrepot.recherche.data.gouv.fr | entrepot.recherche.data.gouv.fr | 2,987 |
| Département de l'Eure (ArcGIS Online) | services2.arcgis.com | 1,301 |
| Métropole d'Aix-Marseille-Provence (ArcGIS Online) | services3.arcgis.com | 924 |

## Examples

- [Communes du classement sonore des infrastructures de transport terrestre en Char](https://ogc.geo-ide.developpement-durable.gouv.fr/wxs?map=/opt/data/stack/mapfiles/1.4/org_37972/cc0b3080-d47a-44c6-a507-d895f461ec99.internet.map&SERVICE=WFS&REQUEST=GetCapabilities) · ogc.geo-ide.developpement-durable.gouv.fr · 2026-12-16
- [taux pauvreté Occitanie](https://services2.arcgis.com/967KncBtW7Zg8zV1/arcgis/rest/services/taux_pauvret%C3%A9_Occitanie/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Université de Montpellier Paul-Valéry (ArcGIS Online) · 2026-12-17
- [Ceilings](https://services.arcgis.com/d3voDfTFbHOCRwVR/arcgis/rest/services/BAT_ALGER/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri France (ArcGIS Online) · 2026-12-20
- [20221130-A-2](https://panoramax.ign.fr/api/collections/73a3b8b7-0ab1-4d5c-b432-2f29b2585c77/items?limit=5) · panoramax.ign.fr · 2026-12-25
- [2016-03-20T12:32:17.000Z](https://panoramax.openstreetmap.fr/api/collections/9f146942-19b9-413a-9855-cb7a46259694/items?limit=5) · panoramax.openstreetmap.fr · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 66,312, xml 21,797, csv 7,750, geojson 5,510, gbfs 23, gtfs 16.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
