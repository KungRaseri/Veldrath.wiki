# Varenmark — Grevenmire

> *The mire does not attack. It simply waits, and accommodates whatever finds its way in.*

Grevenmire is the eastern wetland of Varenmark — a broad bog where the paths shift with the seasons, the fog settles in each morning and rarely fully lifts, and the ground off the crossing road is soft in the way that serious bogs are soft: not obviously unsafe until reassessment is no longer available. Locals treat it as a necessary hazard on the road east. Travellers who linger tend to find more than they arrived looking for.

Off-road movement carries a real cost here: slower, more demanding, with encounters that are harder to predict and exits that are harder to find. The crossing road is the only reliable route through, and it earns that name barely. Grevenmire represents the first significant difficulty step up from the early zones — more deliberate combat, real navigational pressure, no shortcuts.

Northeast of the crossing, an estate rises above the waterline — partially collapsed, one wing still standing, the ground around it sunk lower than the structure it supports. The family that built it does not appear in any genealogical record that survives in Crestfall. Whatever they were doing here, they left before anyone thought to ask.

---

## Zone Data

| Property | Value |
|---|---|
| **Id** | `grevenmire` |
| **Region** | [[Varenmark\|Region-Varenmark]] |
| **Type** | Wilderness |
| **Level Range** | 3 – 3 |
| **Map Graph** | `zone:grevenmire` |
| **Entry Node** | `zone:grevenmire:entry` |
| **Has Inn** | — |
| **Has Merchant** | — |

---

## Sub-Locations

| Name | Slug | Hidden | Description |
|---|---|---|---|
| The Mire Marker | `mire-marker` | — | A carved stone at the western entry to the bog, where the road from Crestfall meets the beginning of soft ground. Old enough that the carving has been mostly weathered away. What remains suggests it was erected to orient travellers, but the orientation system it uses does not correspond to any current waymarking convention in Varenmark. |
| The Mire Crossing | `mire-crossing` | — | The raised causeway road that cuts east–west through the bog's centre. The only way through Grevenmire that doesn't require finding your own path through open wetland. The gravel surface holds, mostly, and the edges are not places worth testing. |
| The Sunken Estate | `sunken-estate` | — | A partially collapsed manor northeast of the crossing, one wing still standing above the waterline. No family name in any Crestfall record is associated with the structure. No account of who built it, occupied it, or when it was left. Whatever is in the remaining wing now does not greet visitors warmly. |
| The Bone Hollow | `bone-hollow` | ✅ | A depression in the southern mire, below the waterline from any approach. Not visible from the crossing or the estate track. Found only by travellers who go south into open bog and look at the right moment. What accumulated there is bone, and it has been accumulating for a long time. |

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

<details>
<summary>Deep Lore — Spoilers</summary>

### The Managed Wetland

Grevenmire is not a natural bog. The wetland conditions here were deliberately created by the Caleth — a controlled hydrological alteration of the Varenmark lowlands designed to produce specific substrate properties needed for the excavation work at the Pits. The mire's chemistry, its particular depth of soft ground, and its resistance to drainage are all products of Calethic hydrological engineering. The altered conditions have persisted for centuries because the changes were made to the land itself rather than to any structure that required maintenance.

The Sunken Estate was the operational facility for the mire management project. It was not built as a residence; the residential appearance was functional cover for a Calethic research and operations facility. The family name that appears in no Varenmark record does not appear because there was no family — the personnel who occupied it were Calethic operatives who left when the project ended. The structure has been settling into unstable ground ever since.

The Calethic name for this site was *Greveld* — *testing-ground*. Players who have learned enough Calethic vocabulary to work backwards from the place name will arrive at this meaning: the *Greven* in *Grevenmire* is a corruption of *greveld*, the Calethic term for a site designated for formal examination and trial. Locals named it for the bog. The Caleth named it for what they were doing there.

The Bone Hollow contains the physical remains of what the mire trials required. The Calethic name for the hollow itself was *Korn-Keld* — *bone-hollow* — an exact translation. The Caleth gave it the same name as the Common. The specific nature of the trials — what was being tested, what subjects were used, what the Caleth were attempting to determine about the substrate before proceeding to excavation — is not legible from the bones alone. What is legible is the quantity: the Bone Hollow represents a sustained programme of work over an extended period, not a single incident.

Players who have reconstructed enough of the Varenmark arc can identify the Sunken Estate's Calethic construction style and cross-reference what they find there with the management approach visible in the Halrow's cellar operation.

</details>
