# Region: Varenmark

> *A pastoral lowland caught between settled roads and encroaching wilds — the first land travellers know, and the last many leave.*

Varenmark is the starter region of Veldrath: a low-lying stretch of farmland, forest edge, and ancient track that surrounds the market town of Crestfall. It is gentle by the standards of what lies beyond, but not without danger. Bandits work the drove roads, the western woods are older than memory, and the blighted mire to the east swallows the careless whole.

The region serves as the tutorial gradient for new characters, funnelling players from the safety of Crestfall outward through escalating wilderness and ultimately into the crumbling holdings of The Halrow and the subterranean horrors of the Drowning Pits.

---

## Region Data

| Property | Value |
|---|---|
| **Id** | `varenmark` |
| **Biome** | Pastoral / Lowland |
| **Level Range** | 0 – 6 |
| **Starter Region** | ✅ |
| **Region Map** | `varenmark.tmx` (30 × 22 tiles) |
| **Connects To** | [[Greymoor\|Region-Greymoor]] *(east border)* |

---

## Zones

| Zone | Name | Type | Level Range | Map Size | Page |
|---|---|---|---|---|---|
| `crestfall` | Crestfall | Town | 0 – 2 | 64 × 48 | [[Varenmark-Zone-Crestfall]] |
| `ashlen-wood` | The Ashlen Wood | Wilderness | 1 – 2 | 80 × 60 | [[Varenmark-Zone-Ashlen-Wood]] |
| `the-droveway` | The Droveway | Wilderness | 1 – 2 | 96 × 40 | [[Varenmark-Zone-The-Droveway]] |
| `grevenmire` | Grevenmire | Wilderness | 3 – 3 | 80 × 56 | [[Varenmark-Zone-Grevenmire]] |
| `the-halrow` | The Halrow | Wilderness | 4 – 6 | 64 × 48 | [[Varenmark-Zone-The-Halrow]] |
| `drowning-pits` | The Drowning Pits | Dungeon | 4 – 6 | 48 × 40 | [[Varenmark-Zone-Drowning-Pits]] |

---

## Region Layout

Varenmark is arranged around a central road axis:

- **The Droveway** lies north of Crestfall, following the old drove road up toward the Greymoor border.
- **The Ashlen Wood** spreads to the west — the forest closest to town, used for foraging and lumber.
- **Grevenmire** occupies the eastern lowlands, where the ground grows wet and the paths unreliable.
- **The Halrow** sits northeast, a crumbling estate complex above the mire.
- **The Drowning Pits** lie southeast — flooded excavation shafts whose original purpose has been forgotten.

The region exit to **Greymoor** runs east along the mire road, requiring that players have cleared enough of Varenmark to face highland dangers.

---

## Design Notes

- Varenmark acts as the onboarding region. Crestfall should be reachable and safe; the outer zones introduce combat, exploration, and dungeon mechanics progressively.
- The Halrow and Drowning Pits are deliberately co-levelled (4–6) to give players a choice of content type at the tier-two difficulty step.
- Hidden sub-locations in each zone reward thorough exploration over direct progression.
