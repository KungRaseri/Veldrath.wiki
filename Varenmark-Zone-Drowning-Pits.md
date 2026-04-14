# Varenmark — The Drowning Pits

> *They were dug for a reason. Nobody who goes deep enough to find it comes back to explain it.*

The Drowning Pits are a series of excavation shafts southeast of Crestfall, sunk into the soft ground of the Varenmark lowlands. Their original purpose — mining, burial, ritual — is not recorded in any document that survives. What is known is that somewhere in the process of digging, they hit water, and the lower workings flooded. Work stopped. Whatever was already down there stayed down there. That was a long time ago.

The Pits are the only true dungeon in Varenmark — tight, vertical, and unambiguous about the fact that you are going somewhere you were not meant to go. The deepest chamber has not been mapped.

---

## Zone Data

| Property | Value |
|---|---|
| **Id** | `drowning-pits` |
| **Region** | [[Varenmark\|Region-Varenmark]] |
| **Type** | Dungeon |
| **Level Range** | 4 – 6 |
| **Map File** | `drowning-pits.tmx` |
| **Map Size** | 48 × 40 tiles |
| **Has Inn** | — |
| **Has Merchant** | — |

---

## Sub-Locations

| Name | Slug | Hidden | Description |
|---|---|---|---|
| The Pit Descent | `pit-descent` | — | The first shaft and the main route downward. The walls are worked stone, dry at the top, increasingly damp below. |
| The Flooded Workings | `flooded-workings` | — | The mid-level chamber where digging met groundwater. Partially navigable; parts are submerged. The flooding tunnel branches west from here. |
| The Deepest Chamber | `deepest-chamber` | ✅ | The lowest accessible point of the Pits. Reached only by continuing past the Flooded Workings. Whatever was being dug toward is here. |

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

## Design Notes

- The Drowning Pits are the most linear zone in Varenmark by design. Unlike the wood or mire, there is a clear top, middle, and bottom — the dungeon teaches dungeon logic.
- The Flooded Workings should introduce a traversal challenge (water tiles, different movement rules or enemy types) that the surface zones do not have.
- The Deepest Chamber is the hardest content in all of Varenmark. Reward should match; this is the region's final challenge before Greymoor.
- Co-levelled with The Halrow (4–6) to give players a choice: ruins (Halrow) vs. depths (Pits). Both paths should lead to equivalent readiness for Greymoor.
