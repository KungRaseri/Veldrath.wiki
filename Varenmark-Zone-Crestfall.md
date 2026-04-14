# Varenmark — Crestfall

> *The first fire you sleep beside. The last town many adventurers know well.*

Crestfall is the beating heart of Varenmark — a working market town built on a low ridge above the surrounding farmland. It is neither grand nor fortified, but it is alive: merchants argue over stall space in the Aurelian Market, travellers dry their boots at the Hearthbound Inn, and the Low Quarter hums with the kind of commerce that doesn't make it onto ledgers. For most characters, Crestfall is where everything starts.

The town proper is compact, divided by a north road that feeds into The Droveway and two east–west streets that bracket the central square. Exits from town lead directly onto the region map, connecting to the wilder zones of Varenmark.

---

## Zone Data

| Property | Value |
|---|---|
| **Id** | `crestfall` |
| **Region** | [[Varenmark\|Region-Varenmark]] |
| **Type** | Town |
| **Level Range** | 0 – 2 |
| **Map File** | `crestfall.tmx` |
| **Map Size** | 64 × 48 tiles |
| **Has Inn** | ✅ *(The Hearthbound Inn)* |
| **Has Merchant** | ✅ *(The Aurelian Market)* |
| **Starter Zone** | ✅ |

---

## Sub-Locations

| Name | Slug | Hidden | Description |
|---|---|---|---|
| The Crestfall Square | `crestfall-square` | — | Central plaza at the crossroads of Crestfall's two main streets. Notice boards, townsfolk, and civic life. |
| The Aurelian Market | `aurelian-market` | — | A covered trading hall east of the square. General goods, equipment, and the occasional rare find. |
| The Hearthbound Inn | `hearthbound-inn` | — | The inn west of the square. Rest, rumour, and the cheapest ale in the region. |
| The Low Quarter | `low-quarter` | — | The southern district, below the ridge. Less polished, more interesting. |

---

## Connections

| Direction | Destination |
|---|---|
| Zone exit *(north edge)* | [[Region-Varenmark]] |

> The Droveway lies immediately north of Crestfall on the region map, but the exit leads back to the region — not directly between zones.

---

## Layout Notes

- The north road runs straight from the exit tile into the square before branching east–west.
- The west street and east street bracket the square horizontally, giving the town a T-junction shape.
- The Low Quarter is accessible only from the southern end — no direct road from the square.

---

## Design Notes

- Crestfall is the reference point for the entire starter experience. NPC density and interactable placement should be higher here than anywhere else in Varenmark.
- The Hearthbound Inn is the canonical rest point. Rest cost should match the default (`RestAtInnCommand` default: 10 gold).
- The Aurelian Market should stock tier-1 general equipment and consumables from the start.
