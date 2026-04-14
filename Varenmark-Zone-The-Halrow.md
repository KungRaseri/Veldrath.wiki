# Varenmark — The Halrow

> *Whatever the Halrow was built for, it no longer serves that purpose. The stone remains. The purpose does not.*

The Halrow is an old estate complex northeast of Grevenmire — or what remains of one. The main approach still holds, and the threshold arch that once marked the entrance to formal grounds still stands, but everything past it has been slowly consumed: by root, by rot, by whatever decided to move in after the family that owned it moved out. The cellars run deeper than the original builders left in the plans, and the vault at the far end of them has been collapsed long enough that no one alive remembers sealing it.

The Halrow is the penultimate challenge of Varenmark — harder than the mire, structured like a dungeon in places, but still technically open sky overhead for most of it.

---

## Zone Data

| Property | Value |
|---|---|
| **Id** | `the-halrow` |
| **Region** | [[Varenmark\|Region-Varenmark]] |
| **Type** | Wilderness |
| **Level Range** | 4 – 6 |
| **Map File** | `the-halrow.tmx` |
| **Map Size** | 64 × 48 tiles |
| **Has Inn** | — |
| **Has Merchant** | — |

---

## Sub-Locations

| Name | Slug | Hidden | Description |
|---|---|---|---|
| The Halrow Threshold | `halrow-threshold` | — | The original estate gatehouse and entrance arch, still standing. The main approach road terminates here. |
| The Rootbound Cellars | `rootbound-cellars` | — | Underground storage chambers beneath the old west wing, now extensively infiltrated by root systems from above. Navigable, but tight. |
| The Collapsed Vault | `collapsed-vault` | ✅ | A sealed vault at the end of the cellar passage that partially gave way. Accessible only from inside the cellars. What was stored there — or what got in — is unknown. |

---

## Connections

| Direction | Destination |
|---|---|
| Zone exit *(south edge)* | [[Region-Varenmark]] |

---

## Layout Notes

- The spawn point is at the southern end of the estate approach road, near the bottom of the map.
- The approach road runs north to the Halrow Threshold near the centre of the map.
- A cellar passage branches west from the Threshold toward the Rootbound Cellars.
- The Collapsed Vault sits on the eastern side of the old wing, at the same depth as the cellars but east of the Threshold — only reachable by descending through the cellar level.
- Ground tile variation (`7`/`64` checkerboard) represents the cracked flagstone of old estate grounds.

---

## Design Notes

- The Halrow should feel architecturally distinct from the organic wilderness of the wood and mire — structured, decayed, geometric ruins.
- The transition from outdoor estate grounds to underground cellars is the first mixed-environment zone in Varenmark; overhead layer tiles should reinforce the shift indoors.
- The Collapsed Vault is the hardest content in this zone. It should be optional but rewarding — a clear step above the rest of the Halrow.
- Co-levelled with the Drowning Pits (4–6) to give players a choice at the tier-two difficulty step: ruins above ground vs. shafts below.
