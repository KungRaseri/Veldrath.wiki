# Varenmark — The Drowning Pits

> *They were dug for a reason. Nobody who goes deep enough to find it comes back to explain it.*

The Drowning Pits are a series of excavation shafts southeast of Crestfall, sunk into the soft ground of the Varenmark lowlands. Their original purpose — mining, burial, ritual — is not recorded in any document that survives at the surface. What is known is that somewhere in the digging, they hit water, and the lower workings flooded. Work stopped. The shafts sat open long enough to be found and used by people who assumed them abandoned. Whatever was already down there stayed down there.

The Pits are the most linear zone in Varenmark — a clear top, a clear middle, and a deep end that the structure of the shafts points toward without ambiguity. The dungeon logic here is straightforward: you are going somewhere. Down. The Flooded Workings introduce terrain that the surface zones don't prepare for: water movement, different enemy presence, the acoustic properties of partially submerged chambers. Past them, the Deepest Chamber is the furthest navigable point. It has not been formally mapped.

Co-levelled with the Halrow (4–6) to give players a choice at the arc's end: ruins above ground versus shafts below. Both paths lead to equivalent readiness for Greymoor.

---

## Zone Data

| Property | Value |
|---|---|
| **Id** | `drowning-pits` |
| **Region** | [[Varenmark\|Region-Varenmark]] |
| **Type** | Dungeon |
| **Level Range** | 4 – 6 |
| **Map Graph** | `zone:drowning-pits` |
| **Entry Node** | `zone:drowning-pits:entry` |
| **Has Inn** | — |
| **Has Merchant** | — |

---

## Sub-Locations

| Name | Slug | Hidden | Description |
|---|---|---|---|
| The Pit Descent | `pit-descent` | — | The first shaft and the main route downward. The walls are worked stone — dressed, cut with intention, not rough-quarried. Someone who knew what they were doing excavated this. Dry at the top; increasingly cold and damp as the descent continues. |
| The Flooded Workings | `flooded-workings` | — | The mid-level chamber where the digging met groundwater. Partially navigable. The water level here is stable in a way that does not follow the seasonal variation of the mire above. The things that live in the water are not the same as the things that occupy the upper shafts. |
| The Deepest Chamber | `deepest-chamber` | ✅ | The lowest accessible point, reached by continuing past the Flooded Workings along the main shaft. The terminus of active excavation — the point at which the digging stopped, whether by choice or by what the digging encountered. The ground here feels different in a way that is difficult to describe precisely. |

---

## Connections

| Direction | Destination |
|---|---|
| Zone exit *(surface, north edge)* | [[Region-Varenmark]] |

---

## Layout Notes

- The map is the smallest of the Varenmark zone maps (48 × 40) — the compressed dimensions reinforce the claustrophobic dungeon feel.
- The spawn point is near the top of the map; the Pit Descent runs vertically down from there into the centre.
- The flooding tunnel branches southwest from the Descent's midpoint toward the Flooded Workings.
- The Deepest Chamber lies at the furthest navigable point — past the Flooded Workings and along a continuation of the main shaft.
- Ground tile mix (`7`/`64` pattern) represents worked stone cut from undressed rock. Little natural variation — this is built space.

---

<details>
<summary>Deep Lore — Spoilers</summary>

### The Deep Access Point

The Calethic name was *Dornkeld* — *the deep hollow* — from *dorn* (deep, descend) and *keld* (hollow, pit, cavity below ground). The Common name describes the experience of the place. The Calethic name describes its structure. Neither name says anything about why it was built.

The Drowning Pits were not an accident of mining or burial practice. The Caleth excavated these shafts with a specific target: a location in the deep substrate of Varenmark where the being's influence had already expressed itself into the physical geology — not a surface residue like the Ashlen Wood fragment, but something deeper, older, structural. A place where the boundary between ordinary material and the being's presence had already thinned without any Calethic intervention.

The mire work in Grevenmire was preparatory — altering the substrate chemistry to make excavation through the lower ground layers viable. The Halrow was the management facility for the operation. The transit tunnels beneath the Droveway connected the logistical chain. Everything in Varenmark was oriented toward reaching this point.

They reached it. Or close enough that the distinction stopped mattering.

The reason the shafts flooded is not geological. The deep access point draws groundwater — as it draws the roots in the Halrow's cellars, and the water in the mire, and the excavated material that kept shifting in ways the Caleth's structural models didn't predict. The water level in the Flooded Workings does not follow seasonal variation because it is not controlled by seasonal conditions; it is controlled by what is below it.

The project stopped because what came back up through the excavation could not be managed. The Caleth sealed what they could in the Halrow Vault and left without formally closing the shafts. The Deepest Chamber is where the digging ended — at an access point that remains open, and where the being's presence in the substrate has not diminished. Players who reach it and have assembled the Varenmark arc understand what they are standing above.

The Pits were never abandoned in any meaningful sense. The Caleth simply stopped working here. The work was not completed and was not undone.

See also: [[Varenmark-Zone-The-Halrow]] — the management facility that directed this excavation.

</details>
