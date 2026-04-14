# Varenmark — Grevenmire

> *The mire does not attack. It simply waits, and accommodates whatever finds its way in.*

Grevenmire is the eastern wetland of Varenmark — a broad, sprawling bog that sits between Crestfall and the Greymoor highlands. The ground is soft, the paths shift seasonally, and the fog that settles over the crossing each morning rarely fully lifts. Locals treat it as a necessary inconvenience on the road east; travellers who linger tend to find more than they bargained for.

The zone is defined by a single crossing road that cuts east–west through the mire's middle, and a ruined estate that sits above the waterline to the north — the last remnant of a family that built too close to ground that could not hold their ambitions. Somewhere in the southern bog, rumoured but not charted, is a hollow full of old bones.

---

## Zone Data

| Property | Value |
|---|---|
| **Id** | `grevenmire` |
| **Region** | [[Varenmark\|Region-Varenmark]] |
| **Type** | Wilderness |
| **Level Range** | 3 – 3 |
| **Map File** | `grevenmire.tmx` |
| **Map Size** | 80 × 56 tiles |
| **Has Inn** | — |
| **Has Merchant** | — |

---

## Sub-Locations

| Name | Slug | Hidden | Description |
|---|---|---|---|
| The Mire Crossing | `mire-crossing` | — | The raised causeway road that runs east–west through the centre of the bog. The only reliable route through Grevenmire. Barely. |
| The Sunken Estate | `sunken-estate` | — | A partially collapsed manor northeast of the crossing. One wing still stands. Its occupants do not greet visitors warmly. |
| The Bone Hollow | `bone-hollow` | ✅ | A depression in the southern mire, hidden below the waterline from any approach. What collected there, and why, is unclear. |

---

## Connections

| Direction | Destination |
|---|---|
| Zone exit *(west edge)* | [[Region-Varenmark]] |

---

## Layout Notes

- The map is wide and medium-height (80 × 56) to convey expansive, difficult-to-navigate wetland.
- The Mire Crossing runs east–west through the horizontal centre (roughly row 27), with the spawn point on the far western end.
- An estate track branches northeast off the crossing toward The Sunken Estate in the upper-right quadrant.
- The Bone Hollow is in the southern bog — reachable only by leaving the causeway and navigating open wetland tiles.
- Ground tile variation (`64`/`7` mix on flat terrain) should reflect a patchwork of dry ground and standing water.

---

## Design Notes

- Grevenmire represents the first significant difficulty step up from the L1–2 zones. Combat here should feel more deliberate.
- Off-road movement through the mire should carry a navigational cost (slower, more enemies, harder to predict exits).
- The Sunken Estate should be the most visually distinct landmark in the zone — visible from the road but clearly dangerous.
- Grevenmire's single level tier (3–3) makes it a short-stay zone; it should feel thorough rather than sprawling despite the large map.
