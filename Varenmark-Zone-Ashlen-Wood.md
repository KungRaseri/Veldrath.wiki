# Varenmark — The Ashlen Wood

> *Old wood. Older silence. The trees here were here before the roads, and they will be here after.*

The Ashlen Wood is the western forest of Varenmark — close enough to Crestfall to feel familiar, deep enough to feel forgotten. A single road threads through it, well-worn enough to be safe by daylight, but the trees crowd in on either side and the clearings between trunks hide things that move at night. It is the first wilderness zone most characters enter, and the first place the game stops holding their hand.

The wood is defined by its road, the old clearing halfway in, and a third location that does not appear on any signpost — a vast strangled oak said to mark the grave of something that did not die cleanly.

---

## Zone Data

| Property | Value |
|---|---|
| **Id** | `ashlen-wood` |
| **Region** | [[Varenmark\|Region-Varenmark]] |
| **Type** | Wilderness |
| **Level Range** | 1 – 2 |
| **Map File** | `ashlen-wood.tmx` |
| **Map Size** | 80 × 60 tiles |
| **Has Inn** | — |
| **Has Merchant** | — |

---

## Sub-Locations

| Name | Slug | Hidden | Description |
|---|---|---|---|
| The Wood Road | `wood-road` | — | The main north–south track through the wood. Patrolled by the occasional merchant caravan — and the things that prey on them. |
| The Old Clearing | `old-clearing` | — | A wide break in the canopy. Firepit remnants and scattered bedrolls suggest it is used as a waypoint, though not always by friendly parties. |
| The Strangled Oak | `strangled-oak` | ✅ | A colossal dead oak wrapped in ivy so thick the bark is invisible. Found off the eastern path by those who look. Not on any map. |

---

## Connections

| Direction | Destination |
|---|---|
| Zone exit *(east edge)* | [[Region-Varenmark]] |

---

## Layout Notes

- The Wood Road runs north–south through the map's central column, entering from the top and anchoring The Old Clearing at roughly the mid-southern portion.
- A spur branches west off the road near the mid-southern portion, leading to The Old Clearing. The Strangled Oak lies east of the road at roughly mid-height — reached by breaking east off the track, not through the clearing spur.
- Dense ground tile variation (tile `579` scatter) should reinforce the sense of uneven, overgrown terrain throughout.

---

## Design Notes

- This zone introduces wilderness traversal: enemies on the road, foraging off it, and a hidden reward for players who explore beyond the obvious path.
- The Strangled Oak is the first hidden sub-location most players find; its discovery reward should feel meaningful without being essential to progression.
- No rest point — players should feel the pressure of returning to Crestfall or managing resources here.
