# Data notes

Notes on the data this example uses or is gathering, and what was done to it. For the workflows to come across Lake
Albert, see Fieldwork's experiment 243, *Routes over water, from local knowledge*.

## Lake Albert's ports, from the African Transport Systems Database (2026-12-05)

**Source.** Colombo, Pant, Young et al. The African Transport Systems Database: a geospatial database of multi-modal
connected networks. *Scientific Data* 13, 166 (2026). [doi:10.1038/s41597-025-06483-7](https://doi.org/10.1038/s41597-025-06483-7).
Data: [Zenodo, record 17861120](https://zenodo.org/records/17861120), CC BY 4.0, read 2026-12-05. Files read:
`africa_iww_network.gpkg` (inland waterways) and `africa_multimodal.gpkg` (links between modes).

**What it holds of Lake Albert.** Two ports, both on the DR Congo shore: Port de Kasenyi (`iwwn_66`) and Mahagi port
(`iwwn_67`), each joined by one modelled link to a line through the lake and by one modelled link to the nearest road,
348 m and 918 m. No port on the Ugandan shore, and no link between landings across the lake. The line through the lake
continues down the Albert Nile and up the Victoria Nile past Murchison Falls, so the network joins water that no boat
passes: a link says water connects, not that it is travelled.

**Corrected here.** Both ports are published with `country` *Republic of Congo* and `iso3` *COG*. They are on the DR
Congo shore, and the database's own links from them to the road network say COD. In
[`data/lake-albert-ports.geojson`](data/lake-albert-ports.geojson) they carry `country` *Democratic Republic of the
Congo* and `iso3` *COD*; the published values are kept beside them as `country_as_published` and `iso3_as_published`,
and `correction` says why. Nothing else is changed: names, ids, positions and the other columns are as published.

**Not yet reported** to the database's authors: the practitioner checks it first.
