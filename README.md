# Street networks: three sources, and routes across a border

A Fieldwork worked example in the eastern DRC and South Sudan. Two questions are asked of street networks:

- **Within a town:** which streets reach the general hospital on foot? Bunia and Goma, each from three sources:
  Geofabrik's OpenStreetMap extract, Overture Maps transportation, and Microsoft's road detections.
- **Between towns:** how far is one hospital from another by road, and how long would it take? From Bunia to Goma,
  within the DRC, and from Juba to Bunia, across the border between South Sudan and the DRC.

| File | What it is |
| --- | --- |
| `fieldwork-project.json.gz` | The Fieldwork project, four workflows. Each street network is carried inside it |
| `provenance.json` | Where every input came from, with sizes and digests |
| `NOTICE.txt` | The terms of the data the project carries |
| `DATA-NOTES.md` | Notes on the data, and what was corrected in it |
| `data/lake-albert-ports.geojson` | Lake Albert's two ports, for the workflows to come across the lake |

Open `fieldwork-project.json.gz` in Fieldwork with **Import**. Needs Fieldwork 0.215.0.

## The workflows

| Workflow | Study area | Street network | Then |
| --- | --- | --- | --- |
| *Which streets reach Bunia's hospital on foot, by source?* | Bunia | Walking, from each of the three sources | Network isochrone at 10, 20 and 30 minutes; a Map of the three side by side |
| *Which streets reach Goma's hospital on foot, by source?* | Goma | The same | The same |
| *How far is Goma's general hospital from Bunia's by road?* | Ituri and North Kivu | Driving, from the DRC's extract | Measure distance along the roads; a Map of the route; a Table of its distance and time |
| *How far is Bunia's general hospital from Juba's teaching hospital by road, across the border?* | Central Equatoria and Ituri | Driving, from South Sudan's and the DRC's extracts, joined at the border | The same |

## What it finds

**The three sources, street by street** (walking, the study area with a 250 m margin):

| | Streets | km of street | Junctions of 3 or more | Dead ends | Connected parts | Share in the largest |
| --- | --- | --- | --- | --- | --- | --- |
| Bunia, Geofabrik | 16,506 | 1,216 | 9,196 | 2,838 | 34 | 99.5% |
| Bunia, Overture | 17,121 | 1,240 | 9,280 | 2,824 | 30 | 99.1% |
| Bunia, Microsoft | 7,445 | 764 | 4,120 | 1,101 | 76 | 98.0% |
| Goma, Geofabrik | 9,430 | 780 | 5,518 | 1,051 | 17 | 98.5% |
| Goma, Overture | 9,940 | 806 | 5,778 | 1,095 | 15 | 99.6% |
| Goma, Microsoft | 8,253 | 747 | 4,785 | 797 | 46 | 99.0% |

Overture is built largely from OpenStreetMap, so it follows Geofabrik closely. Microsoft's roads are detected from
imagery, so they are the independent comparison: fewer streets in Bunia, in more pieces. In Goma, the general
hospital's nearest Microsoft junction is on a piece of two junctions, so its walk reaches almost nothing. The step names
the site and the piece rather than leaving a speck unexplained. Side by side shows where the sources differ. It does not
say which is right.

**The two routes** (driving, at 40 km an hour):

| | Along the roads | In all | Hours |
| --- | --- | --- | --- |
| Bunia to Goma | 520.0 km | 520.2 km | 13.0 |
| Juba to Bunia | 520.6 km | 520.8 km | 13.0 |

The distance is three legs: from the hospital onto the road network (D1), along it (D2), and off it to the other
hospital (D3). The route from Juba goes south through Yei, crosses the border near Morobo, and comes down through Aru to
Bunia. One speed is used for the whole route, so the hours are the distance at that speed, not a measured journey time.
Change the speed in Measure distance's **Configure…**.

**Across the border.** Geofabrik publishes one extract per country. Street network reads both and joins them where
their roads share OpenStreetMap nodes at the border. Read on their own, the two networks share the border's nodes but
no route crosses between them.

## What it cannot show

- **Bends.** A route is drawn from junction to junction. Where a road runs a long way between junctions, its bends are
  not drawn.
- **Speed by road.** Every road is driven at the same speed. The network carries no road class, surface or season.
- **Whether a road is open.** A mapped road may be closed, impassable in the rains, or unsafe. Insecurity in Ituri and
  North Kivu is not in any of these sources.
- **The border crossing.** The route crosses where the roads meet. Whether that crossing is open, and what it takes to
  cross it, is not in the data.

## Checked

Each workflow was run in Fieldwork 0.215.0 in Chromium, the project exported, and the export imported into a clean
browser and the cross-border route run again: 520.8 km, the same to the metre. Network measures follow OSMnx's
definitions.
