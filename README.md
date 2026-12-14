# Street networks: three sources, and routes across a border

A Fieldwork worked example in the eastern DRC and South Sudan. Two questions are asked of street networks:

- **Within a town:** which streets reach the general hospital on foot? Bunia and Goma, each from three sources:
  Geofabrik's OpenStreetMap extract, Overture Maps transportation, and Microsoft's road detections.
- **Between towns:** how far is one hospital from another by road, and how long would it take? From Bunia to Goma,
  within the DRC, and from Juba to Bunia, across the border between South Sudan and the DRC.
- **Across Lake Albert:** how far are the legs of a journey that crosses the lake? Bunia by road to Port de Kasenyi,
  then by boat to Ntoroko; and the two journeys that carried Ebola into Uganda in 2026, as a published letter describes
  them, each leg on real geography.
- **Over water:** how far is a crossing or a river journey when the water is the route? The Wanseko–Panyimur ferry as
  OpenStreetMap maps it, and the Albert Nile from Pakwach to Nimule.

| File | What it is |
| --- | --- |
| `fieldwork-project.json.gz` | The Fieldwork project, nine workflows. Each street network is carried inside it |
| `provenance.json` | Where every input came from, with sizes and digests |
| `NOTICE.txt` | The terms of the data the project carries |
| `DATA-NOTES.md` | Notes on the data, and what was corrected in it |
| `data/lake-albert-ports.geojson` | Lake Albert's two ports, Port de Kasenyi used in the lake workflows |

Open `fieldwork-project.json.gz` in Fieldwork with **Import**. Needs Fieldwork 0.217.0; the story map needs 0.228.0, and the letter's journeys' times 0.229.0.

## The workflows

| Workflow | Study area | Street network | Then |
| --- | --- | --- | --- |
| *Which streets reach Bunia's hospital on foot, by source?* | Bunia | Walking, from each of the three sources | Network isochrone at 10, 20 and 30 minutes; a Map of the three side by side |
| *Which streets reach Goma's hospital on foot, by source?* | Goma | The same | The same |
| *How far is Goma's general hospital from Bunia's by road?* | Ituri and North Kivu | Driving, from the DRC's extract | Measure distance along the roads; a Map of the route; a Table of its distance and time |
| *How far is Bunia's general hospital from Juba's teaching hospital by road, across the border?* | Central Equatoria and Ituri | Driving, from South Sudan's and the DRC's extracts, joined at the border | The same |
| *How far is it from Bunia's general hospital to Ntoroko, by road to Port de Kasenyi and across Lake Albert?* | Ituri | Driving, from the DRC's extract | Measure distance along the roads for the road leg and in a straight line for the boat, each point to the one it names; a Map of both |
| *How far did the two people who started Uganda's outbreak travel to reach care in Kampala, leg by leg?* | Uganda | Driving, from Uganda's extract | The same, for three road legs, the flight and the boat |
| *How far is the Wanseko–Panyimur ferry crossing, as mapped and as reported?* | Uganda | Built from a Line layer: the ferry's route as mapped | Measure distance along the ferry's line and in a straight line; a Map of the three |
| *How far is Nimule from Pakwach along the Albert Nile?* | Uganda | Built from a Line layer: the Nile's mapped reaches | The same, along the river |
| *From Tchomia, Kasenyi and Mahagi Port, which Kikuube landing is nearest across the lake, and how far?* | Uganda | None | Measure distance in a straight line from each Congolese landing to the nearest of four in Kikuube; a Map of both shores |

In the two lake workflows, **Append rows** stacks the road legs and the straight legs, and **Total within groups**
adds them up for each journey.

In the letter's workflow each case has its own pins and its own measures, and its map puts them in two groups, Case one
and Case two. On the interactive map, one box in the layer list shows or hides a case's whole path.

## The story map

The project writes towards a **story map** of the letter's two journeys: on the Notes tab, **Draft as → Story map**.
Seven sections, each a marked step of the letter's workflow with a note of its own: an overview, case one's three
legs, case two's two, and both journeys together. The map plays each section's legs, a car, a plane, a boat or a bus
moving along the leg's line. The legs are put in order by `point_pair` and each one's icon chosen by `point_leg`, the
columns the pins' `pair` and `leg` become on Measure distance's lines.

The story opens with a title, a subtitle and an introduction, and ends with a conclusion, how the distances were made,
and sources and credits.

After the seven sections, **Explore** is five more stops, each a note with a picture and a place on the map:

| Stop | Picture | The map shows |
| --- | --- | --- |
| What lies behind this map | The workflow on Fieldwork's canvas | Both journeys whole |
| Arua | Arua's airstrip, Sandra Aceng, 2020, CC BY-SA 4.0 | Arua |
| Entebbe | Entebbe's terminal, Petter Lundkvist, 2009, CC BY 3.0 | Entebbe |
| Lake Albert | Panyimur landing, Jim Joel, 2018, CC BY-SA 4.0 | The crossing from Ntoroko's shore |
| Uganda's roads | The roads' step in Fieldwork's Inspector | Kampala, where both journeys end |

The photos are from Wikimedia Commons and are carried inside the project. The notes retell the letter's facts in their
own words and quote nothing. They, the introduction, the conclusion and the other parts were drafted for the author's
review.

## What it finds

**The three sources, street by street** (walking, the study area with a 250 m margin):

| | Streets | km of street | Junctions of 3 or more | Dead ends | Connected parts | Share in the largest |
| --- | --- | --- | --- | --- | --- | --- |
| Bunia, Geofabrik | 17,634 | 1,315 | 9,827 | 3,059 | 36 | 99.4% |
| Bunia, Overture | 17,121 | 1,240 | 9,280 | 2,824 | 30 | 99.1% |
| Bunia, Microsoft | 7,445 | 764 | 4,120 | 1,101 | 76 | 98.0% |
| Goma, Geofabrik | 10,355 | 858 | 6,064 | 1,140 | 19 | 98.2% |
| Goma, Overture | 9,940 | 806 | 5,778 | 1,095 | 15 | 99.6% |
| Goma, Microsoft | 8,253 | 747 | 4,785 | 797 | 46 | 99.0% |

Overture is built largely from OpenStreetMap, so it is not an independent comparison. Microsoft's roads are detected from
imagery, so they are the independent comparison: fewer streets in Bunia, in more pieces. In Goma, the general
hospital's nearest Microsoft junction is on a piece of two junctions, so its walk reaches almost nothing. The step names
the site and the piece rather than leaving a speck unexplained. Side by side shows where the sources differ. It does not
say which is right.

**The two routes** (driving, at 40 km an hour):

| | Along the roads | In all | Hours |
| --- | --- | --- | --- |
| Bunia to Goma | 520.0 km | 520.2 km | 13.0 |
| Juba to Bunia | 516.3 km | 516.5 km | 12.9 |

The distance is three legs: from the hospital onto the road network (D1), along it (D2), and off it to the other
hospital (D3). The route from Juba goes south through Yei, crosses the border near Morobo, and comes down through Aru to
Bunia. One speed is used for the whole route, so the hours are the distance at that speed, not a measured journey time.
Change the speed in Measure distance's **Configure…**.

**Across the border.** Geofabrik publishes one extract per country. Street network reads both and joins them where
their roads share OpenStreetMap nodes at the border. Read on their own, the two networks share the border's nodes but
no route crosses between them.

**Across Lake Albert.** No street network crosses the lake, so each journey is split into legs at its ports and
landings. A road leg is measured along the roads, and a boat or a flight in a straight line. Each pin carries a `pair`
column, and Measure distance takes each point to the pin with the same `pair`, not to the nearest.

| Leg | Measured | km |
| --- | --- | --- |
| Bunia's general hospital to Port de Kasenyi | along the roads | 85.6 |
| Port de Kasenyi to Ntoroko Landing Site, by boat | straight | 38.3 |

The two journeys in Kyobe Bosa et al., *The Lancet Infectious Diseases* 26: e275–e276 (2026),
[doi:10.1016/S1473-3099(26)00288-4](https://doi.org/10.1016/S1473-3099(26)00288-4) (closed access), each leg as the letter names it:

| Leg | Measured | km | Minutes |
| --- | --- | --- | --- |
| Case one: Nebbi to Arua Airfield, by road | along the roads | 76.1 | 81.0, by car |
| Case one: Arua to Entebbe International Airport, chartered flight | straight | 374.1 | 80 (70 to 95), stated |
| Case one: Entebbe International Airport to Kibuli Muslim Hospital, by road | along the roads | 39.9 | 40.8, by car |
| Case two: Port de Kasenyi to Ntoroko Landing Site, by boat | straight | 38.3 | 180 (150 to 300), stated |
| Case two: Ntoroko to Nakasero Hospital, by bus | along the roads | 366.6 | 322.9, by car |

A road leg's minutes are a car's on the shortest road, at the speed posted on each road where OpenStreetMap has one and
otherwise the street engine's speed for its class, with 2 seconds at each traffic signal. They are not a bus's, and no
road is known to be open. The flight's and the boat's are stated on their steps, with where each comes from: Eagle
Air's scheduled Arua–Entebbe flight, 1 h 20 min gate to gate (FlightConnections, read 12 December 2026), and 70 to 95
minutes for a charter in another aircraft; Congolese wooden cargo boats "take 3 hours to cross lake Albert" (The
Cooperator, 2022), 2.5 to 5 hours on the water. Waiting at an airfield or a landing is in none of them.

The letter does not name where case two left the DR Congo. Port de Kasenyi, the documented crossing to Ntoroko, is a
supposition, and its pin says so.

**Each pin on imagery.** Every pin was checked on Esri World Imagery on 2026-12-06, and its `on_imagery` column says
what is there. The pins have not been moved. Four are not where their names say:

- **Kyehoro** is on open grassland. The nearest buildings are about 2.5 km to the northeast, and its coordinates are
  rounded.
- **Nsonga landing** is in the lake, about 180 m off the shore, with no boats seen.
- **Ntoroko Landing Site** is off the peninsula's tip. The canoes are on its west beach, about 290 m away.
- **Panyimur ferry terminal** is in the lake, off a marshy shore, with no jetty seen.

The Goma and Juba hospitals' pins have no `on_imagery` column. Each sits on a compound of buildings.

Each journey, its legs added up: case one 490.1 km, case two 404.9 km, Bunia to Ntoroko 123.9 km.

**Over water.** Street network builds a network from a Line layer: each bend of a line is a junction, and lines join
where they share a point. Measure distance then runs along the water.

| Crossing or reach | Along the line | Straight |
| --- | --- | --- |
| The Wanseko–Panyimur ferry, OpenStreetMap way 489540065 | 13.4 km | 13.1 km |
| Pakwach to Nimule, along the Albert Nile's 15 mapped ways named for the Nile | 200.6 km | 140.3 km |

The Independent gives the ferry crossing as 12 nautical miles, 22 km; the mapped line is 13.4 km. Which is the route
as sailed is not settled here. The reported figures are on the Wanseko pin, in its `reported` column.

**Landings no dataset holds.** The reports name crossings from Tchomia, Kasenyi and Mahagi Port to landings in
Kikuube: Nsonga, Sebagoro, Kyehoro and Buhuka. Each is a pin from OpenStreetMap, a boatyard where one is mapped.

| From | Nearest Kikuube landing | Straight |
| --- | --- | --- |
| Tchomia | Nsonga | 35.7 km |
| Kasenyi | Nsonga | 36.8 km |
| Mahagi Port | Kyehoro | 75.8 km |

Nearest is not where boats go: it is the shortest crossing among the four.

## What it cannot show

- **Bends.** A route is drawn from junction to junction. Where a road runs a long way between junctions, its bends are
  not drawn.
- **Speed by road.** Every road is driven at the same speed. The network carries no road class, surface or season.
- **Whether a road is open.** A mapped road may be closed, impassable in the rains, or unsafe. Insecurity in Ituri and
  North Kivu is not in any of these sources.
- **Time over water.** No crossing time is computed, and no speed is assumed for the boat or the flight. A reported
  time is kept on its pin as reported.
- **Whether water is navigable.** A river line joins water; it does not say a boat can pass.
- **A bus route.** Case two's bus is measured as the shortest road, not the route a bus takes.
- **The border crossing.** The route crosses where the roads meet. Whether that crossing is open, and what it takes to
  cross it, is not in the data.

## Checked

Each workflow was run in Fieldwork 0.217.0 in Chromium, the project exported, and the export imported into a clean
browser and the cross-border route and the letter's journeys run again: 516.5 km from Juba to Bunia, and each of the
letter's road legs, the same to the metre. Network measures follow OSMnx's
definitions.

The story map was opened in Fieldwork 0.225.0 in Chromium from the project imported into a clean browser: seven
sections, and each leg's icon ending at the pin the leg is measured to, with reduced motion as without
(`tests/a-story-map.browser.mjs` in Fieldwork). Its Explore stops and parts were added in Fieldwork 0.228.0 and the
project exported again; every workflow's steps were checked for overlap on the canvas, and the letter's and the
ferry's, which had steps partly on one another, were laid out with **Tidy**.
