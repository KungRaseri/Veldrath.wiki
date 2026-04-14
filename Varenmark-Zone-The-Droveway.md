# Varenmark — The Droveway

> *A road wide enough for cattle and commerce, and everything that follows both.*

The Droveway is the old livestock road that runs north out of Crestfall toward the Greymoor border. It is the widest track in Varenmark — built for drovers moving herds between markets — and in its prime it was one of the busiest corridors in the region. That prime has passed. The trade has thinned, the waypost markers have weathered, and the fields that once flanked the road have sunk into soft ground where they shouldn't.

The zone is wide and horizontal in character: long sightlines, open terrain, and a road that invites movement more than exploration. What draws players off the road is the weathered waypost at the northern end — and the flooded fields hidden to the west that nobody mentions.

---

## Zone Data

| Property | Value |
|---|---|
| **Id** | `the-droveway` |
| **Region** | [[Varenmark\|Region-Varenmark]] |
| **Type** | Wilderness |
| **Level Range** | 1 – 2 |
| **Map File** | `the-droveway.tmx` |
| **Map Size** | 96 × 40 tiles |
| **Has Inn** | — |
| **Has Merchant** | — |

---

## Sub-Locations

| Name | Slug | Hidden | Description |
|---|---|---|---|
| The Drove Road | `drove-road` | — | The main road itself, running the length of the zone. Wide, worn, and exposed. |
| The Weathered Waypost | `weathered-waypost` | — | An old carved stone marker at the northern end of the road. Names other towns that no longer exist. Serves as a fast-travel anchor once discovered. |
| The Sunken Fields | `sunken-fields` | ✅ | Fields west of the road that have gradually dropped below grade. The reason is unclear. Best avoided after rain — or perhaps at all. |

---

## Connections

| Direction | Destination |
|---|---|
| Zone exit *(north edge)* | [[Region-Varenmark]] |

> The Droveway is the northernmost zone in Varenmark. The region exit toward Greymoor is accessed from the region map after leaving this zone.

---

## Layout Notes

- The map is intentionally wider than it is tall (96 × 40) to represent the elongated road corridor.
- The Drove Road runs north–south through the centre column. Ground tile variation (`579`/`7` mix) creates a sense of textured open land.
- The field track spur branches westward off the road near the midpoint, leading to the Sunken Fields in the southwest quadrant.
- The Weathered Waypost sits in the upper-right portion of the map, east of the road — reward for players who explore off the main track.

---

## Design Notes

- The Droveway is the zone that teaches players about sightlines and open-world exposure — enemies can be seen (and avoided) at range here, unlike the wood.
- The long map shape makes it the most travel-heavy zone in Varenmark. Encounter pacing should reflect that; moderate density on the road, sparse off it.
- The Sunken Fields should have a distinct visual identity (waterlogged, different tile mix) to signal it as something unusual even before players enter it.
