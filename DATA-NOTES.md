# Data notes

Notes on the data this example uses or is gathering, and what was done to it. For the workflows across Lake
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

## People crossing the Uganda–DR Congo border, from IOM's flow monitoring (2026-12-05)

**Source.** International Organization for Migration (IOM), January 2019, Displacement Tracking Matrix (DTM). *DTM
Uganda- Flow monitoring (22 Dec 2018 - 05 Jan 2019)*. IOM, Uganda.
[dtm.iom.int/datasets/uganda-flow-monitoring-22-dec-2018-05-jan-2019](https://dtm.iom.int/datasets/uganda-flow-monitoring-22-dec-2018-05-jan-2019),
the file `FMR Data Uganda 22 Dec 2018 - 5 Jan 2019 pb.xlsx`, read 2026-12-05.

**Not carried here.** IOM's [terms](https://dtm.iom.int/terms-and-conditions) allow viewing, downloading and printing
for non-commercial use, and no redistribution or derivative works without IOM's prior written permission. Download the
file from IOM's page; `provenance.json` gives its size and digest to check it against.

**What it holds.** One sheet, `fmr data`: 3,278 rows, each a group of travellers counted together at a flow monitoring
point, with where they came from and were going (country, then administrative levels 1 to 3), why, how, for how
long, their nationality, and how many by sex and age; 13,532 people in all, over the 15 days. Six points: Busunga and
Butogo (Bundibugyo), Mpondwe (Kasese), Kisoro Bus Station, and two landings on Lake Albert, Nsonga (Kikuube) and
Canara (Kanara, Ntoroko).

**Counted from it** (people a day, from the DR Congo into Uganda / out of Uganda into the DR Congo): Busunga 184 / 65;
Mpondwe 114 / 94; Butogo 86 / 89; Nsonga 75 / 72; Kisoro Bus Station 39 / 14; Canara 35 / 20. Everyone counted at
Nsonga and Canara travelled by boat.

- **Nsonga, from the DR Congo:** from Djugu (the Bahema chiefdoms), Bunia and Irumu; 1,009 of 1,125 going to Kyangwali
  refugee settlement, 109 to Kampala; most to visit family, then forced by conflict.
- **Canara, from the DR Congo:** from Irumu, Bunia and Djugu; 384 to Ntoroko, 97 to Kampala, 27 to Kabarole; most
  going home, then for work; 5 for health care.
- **Health care, all six points, from the DR Congo:** 387 people, most for specialised or advanced care, at Busunga,
  Butogo and Mpondwe, going to Bundibugyo, Kasese and Kampala.

**What it does not hold.** The points' locations: they are named, not placed. The Congolese side of a lake crossing:
only the point where the traveller was counted. Any other fortnight: two weeks over Christmas and the New Year, in
the 2018 to 2020 outbreak in North Kivu and Ituri, at six of the border's points; IOM published the same counts for
other periods, not read here.

**Nothing changed.** The file is read as IOM publishes it. The counts are sums of `THE TOTAL OF PERSONS` by `5 FMP Name`,
`11.1 Country` and `12.1 Country`, divided by the 15 days; the columns as IOM spells them.

## The reports a figure rests on, for authored notes (2026-12-06)

Each figure below comes from a report, not from a dataset. Each report is to be written up as an authored note, in a
person's own words, saying whose words and whose argument they are. None has been written here. Each entry gives the
citation, how the report was read, and the facts the example takes from it.

**Kyobe Bosa H, et al.** Cross-border transmission of Ebola virus disease caused by Bundibugyo virus into Uganda.
*The Lancet Infectious Diseases* 26: e275–e276 (2026). Correspondence.
[doi:10.1016/S1473-3099(26)00288-4](https://doi.org/10.1016/S1473-3099(26)00288-4). Closed access; read from the
practitioner's copy.
- Case one travelled from Nebbi to Arua by road, from Arua to Entebbe by chartered flight, and from Entebbe to Kibuli
  Hospital by road.
- Case two crossed by boat to Ntoroko, then travelled by bus to Nakasero Hospital.
- It does not name where case two left the DR Congo. The example's Port de Kasenyi is a supposition.
- Used by: *How far did the two people who started Uganda's outbreak travel…*, every leg.

**The Independent (Uganda).** Resumption of the Wanseko–Panyimur ferry boosts business.
<https://www.independent.co.ug/resumption-of-wanseko-panyimur-ferry-boosts-business/>. Date not recorded. Read from a
search result only.
- The crossing is 12 nautical miles, which is 22 km.
- Used by: the Wanseko pin's `reported` column, beside the mapped line's 13.4 km.

**allAfrica.** Nasasira launches Lake Albert ferry (2000). <https://allafrica.com/stories/200001180074.html>. Read from a
search result only.
- A round trip takes 1.5 to 2 hours.
- Used by: the Wanseko pin's `reported` column.

**allAfrica.** Kikuube intensifies surveillance, shuts border points with DRC (May 2026).
<https://allafrica.com/stories/202605260464.html>. Read from a search result only.
- It names Nsonga, Sebigoro, Buhuka and Kyehoro, and counts more than 24 illegal landing sites in Kikuube.
- It spells *Sebigoro*; the pin, from OpenStreetMap, is *Sebagoro*.
- Used by: the four Kikuube landings in *From Tchomia, Kasenyi and Mahagi Port, which Kikuube landing…*

**ACAPS.** DRC: Ebola outbreak (22 May 2026).
<https://www.acaps.org/fileadmin/Data_Product/Main_media/20260522_ACAPS_DRC_-_Ebola_outbreak.pdf>. Read from a search
result only; the file was not downloaded.
- People cross through Kasenyi, Mahagi Port and Tchomia outside screening.
- Used by: the three Congolese landings in the same workflow.

**Bunia to Kasenyi, 55 to 60 km via Bogoro.** Experiment 243 gives this as what "the reports" say. Its source is listed
there only as Wikipedia's *Bunia* article (<https://en.wikipedia.org/wiki/Bunia>), for Kasenyi's jetty and the road via
Bogoro. Which source gives the 55 to 60 km is not recorded. Confirm it before a note cites the figure.
- Used by: the comparison with 85.6 km along the roads, in *How far is it from Bunia's general hospital to Ntoroko…*
