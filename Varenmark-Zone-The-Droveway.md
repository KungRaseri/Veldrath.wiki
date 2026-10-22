# Varenmark — The Droveway

> *A road wide enough for cattle and commerce, and everything that follows both.*

The Droveway is the old livestock road that runs north out of Crestfall toward the Greymoor border. It is the widest track in Varenmark — built for drovers moving herds between markets — and in its prime it was one of the busiest corridors in the region. That prime has passed. The trade has thinned, the waypost markers have weathered, and the fields that once flanked the road have been sinking into soft ground for longer than anyone finds noteworthy.

The zone is wide and open in character — long sightlines, exposed terrain, enemies visible at range in a way the Wood never allows. This teaches a different kind of caution than the forest: not concealment, but positioning. The road invites movement; what lies off it is slower ground and less predictable.

The Weathered Waypost at the northern end names towns that travellers who have been to those distances say the roads point toward well enough. The destinations at the end of them are another matter. The carving style is unlike anything in current use in Varenmark.

---

## Zone Data

| Property | Value |
|---|---|
| **Id** | `the-droveway` |
| **Region** | [[Varenmark\|Region-Varenmark]] |
| **Type** | Wilderness |
| **Level Range** | 1 – 2 |
| **Map Graph** | `zone:the-droveway` |
| **Entry Node** | `zone:the-droveway:entry` |
| **Has Inn** | — |
| **Has Merchant** | — |

---

## Sub-Locations

| Name | Slug | Hidden | Description |
|---|---|---|---|
| The Drove Road | `drove-road` | — | The main road itself, running the full length of the zone. Wide, worn, exposed. Built for cattle and the commerce that follows them, wide enough that nothing on either side can approach without being seen first. |
| The Old Waystation | `old-waystation` | — | A roofless stone shelter at the road's midpoint, built when drove traffic was heavy enough to require a rest stop. The roof is long gone; the walls hold. Currently occupied by whoever the road brings — not always people with straightforward explanations for why they are here. |
| The Weathered Waypost | `weathered-waypost` | — | An old carved stone marker at the northern end of the road. Names seven settlements on its faces. Several of those names correspond to nowhere currently inhabited. The carving style does not match anything in current use in Varenmark. Serves as a fast-travel anchor once discovered. |
| The Sunken Fields | `sunken-fields` | ✅ | Fields west of the road that have been dropping below grade consistently, over decades, at a rate that has if anything been increasing. The ground here is soft in places where it has no geological reason to be. The cause is not recorded anywhere. |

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

<details>
<summary>Deep Lore — Spoilers</summary>

### The Transit Corridor

The Droveway predates its use as a livestock road. The Caleth built this corridor as the primary transit route between their work sites in Varenmark — personnel, materials, and equipment moving between the Crestfall node, the Ashlen Wood binding site, the Grevenmire operational facility, and the Pits excavation. The road was wide because it needed to carry significant traffic. It was built to last because the project was expected to last.

Beneath the road and the fields flanking it runs the underground connection network — a system of reinforced excavation tunnels linking the subsurface elements of the Varenmark project. These tunnels connected the Halrow's cellar operations to the Drowning Pits' excavation shafts and ran beneath the transit corridor for access efficiency.

The tunnels are collapsing. They have been collapsing since the Collapse ended the maintenance that kept them stable, and the rate has been slow enough that the surface expression — the Sunken Fields — has been gradual rather than catastrophic. The fields west of the road are sinking because the ground beneath them is hollow, and the hollow is caving in. The road itself has held better because the Caleth built the road surface over reinforced substrate. It will not hold indefinitely.

The Waypost's carved names include Calethic administrative site designations corresponding to locations in the Varenmark project network, not human settlements. The road itself is listed as *Korrveld* — *the enduring passage*. The site designations carved alongside it reference *Aetheld*, *Greveld*, *Kaeldor*, and *Dornkeld* — names that, to anyone without the language, appear to be the names of distant settlements. Players who have gathered enough context from the Halrow's records can cross-reference these names and identify what the network connected.

</details>
