# Veldrath — World & Zones

Veldrath takes place in the world of **Veldrath**, defined by a strict hierarchy:

```
World → Region → Zone
```

Every zone belongs to a region, and every region belongs to a world. This hierarchy drives level-gating, fast-travel restrictions, and lore organisation.

---

## The World: Veldrath

| Property | Value |
|----------|-------|
| **Id** | `veldrath` |
| **Name** | Veldrath |
| **Description** | A world scarred by ancient war, slowly reclaimed by nature and the bold. |
| **Era** | The Age of Embers |

---

## Regions

Regions group zones by biome and difficulty. Connections between regions define where players can travel once they meet the level requirements.

| Id | Name | Type | Level Range | Starter | Connects To |
|----|------|------|-------------|---------|-------------|
| `thornveil` | Thornveil | Forest | 0–6 | ✅ | greymoor |
| `greymoor` | Greymoor | Highland | 5–14 | — | thornveil, saltcliff, cinderplain |
| `saltcliff` | Saltcliff | Coastal | 10–20 | — | greymoor |
| `cinderplain` | Cinderplain | Volcanic | 18–30 | — | greymoor |

Region adjacency is bidirectional: if Thornveil connects to Greymoor, Greymoor also connects back.

---

## Zones by Region

### Thornveil (Forest · L0–6 · Starter)

| Id | Name | Type | Level | HasInn | HasMerchant | Starter |
|----|------|------|-------|--------|-------------|---------|
| `fenwick-crossing` | Fenwick's Crossing | Town | 0 | ✅ | ✅ | ✅ |
| `greenveil-paths` | Greenveil Paths | Wilderness | 1 | — | — | — |
| `thornveil-hollow` | Thornveil Hollow | Wilderness | 3 | — | — | — |
| `verdant-barrow` | Verdant Barrow | Dungeon | 4 | — | — | — |

### Greymoor (Highland · L5–14)

| Id | Name | Type | Level | HasInn | HasMerchant |
|----|------|------|-------|--------|-------------|
| `aldenmere` | Aldenmere | Town | 5 | ✅ | ✅ |
| `pale-moor` | Pale Moor | Wilderness | 7 | — | — |
| `soddenfen` | Soddenfen | Wilderness | 9 | — | — |
| `barrow-deeps` | Barrow Deeps | Dungeon | 11 | — | — |

### Saltcliff (Coastal · L10–20)

| Id | Name | Type | Level | HasInn | HasMerchant |
|----|------|------|-------|--------|-------------|
| `tolvaren` | Tolvaren | Town | 10 | ✅ | ✅ |
| `tidewrack-flats` | Tidewrack Flats | Wilderness | 12 | — | — |
| `saltcliff-heights` | Saltcliff Heights | Wilderness | 14 | — | — |
| `sunken-name` | The Sunken Name | Dungeon | 16 | — | — |

### Cinderplain (Volcanic · L18–30)

| Id | Name | Type | Level | HasInn | HasMerchant |
|----|------|------|-------|--------|-------------|
| `skarhold` | Skarhold | Town | 18 | ✅ | ✅ |
| `ashfields` | Ashfields | Wilderness | 20 | — | — |
| `smoldering-reach` | Smoldering Reach | Wilderness | 23 | — | — |
| `kaldrek-maw` | Kaldrek Maw | Dungeon | 26 | — | — |

---

## Zone Connections (Travel Graph)

Zone exits are modelled as a directed adjacency graph stored in `ZoneConnection` rows. Bidirectional travel requires two rows per pair. The connections below describe the intended travel map:

**Thornveil**
- fenwick-crossing ↔ greenveil-paths
- greenveil-paths ↔ thornveil-hollow
- thornveil-hollow ↔ verdant-barrow
- fenwick-crossing ↔ thornveil-hollow *(shortcut)*
- thornveil-hollow → aldenmere *(cross-region border)*

**Greymoor**
- aldenmere ↔ pale-moor
- pale-moor ↔ soddenfen
- soddenfen ↔ barrow-deeps
- aldenmere → tolvaren *(cross-region border)*
- aldenmere → skarhold *(cross-region border)*

**Saltcliff**
- tolvaren ↔ tidewrack-flats
- tidewrack-flats ↔ saltcliff-heights
- saltcliff-heights ↔ sunken-name

**Cinderplain**
- skarhold ↔ ashfields
- ashfields ↔ smoldering-reach
- smoldering-reach ↔ kaldrek-maw

---

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/worlds` | List all worlds |
| `GET /api/worlds/{id}` | Get world by slug |
| `GET /api/regions` | List all regions, ordered by MinLevel |
| `GET /api/regions/{id}` | Get region by slug |
| `GET /api/regions/{id}/connections` | Get regions adjacent to this region |
| `GET /api/zones` | List all zones with online player counts |
| `GET /api/zones/{id}` | Get zone details with online player count |
| `GET /api/zones/by-region/{regionId}` | List zones in a specific region |

All world/region/zone endpoints are **publicly accessible** (no authentication required).

---

## Data Contracts

```csharp
record WorldDto(string Id, string Name, string Description, string Era);

record RegionDto(
    string Id, string Name, string Description,
    string Type,           // "Forest" | "Highland" | "Coastal" | "Volcanic"
    int MinLevel, int MaxLevel,
    bool IsStarter,
    string WorldId);

record ZoneDto(
    string Id, string Name, string Description,
    string Type,           // "Town" | "Wilderness" | "Dungeon"
    int MinLevel, int MaxPlayers,
    bool IsStarter, int OnlinePlayers,
    string? RegionId,
    bool HasInn, bool HasMerchant);
```

---

## Implementation Notes

- **Default spawn**: New characters spawn at `fenwick-crossing` (Fenwick's Crossing, Thornveil).
- **Dungeon slugs** (valid for `EnterDungeon` hub command): `verdant-barrow`, `barrow-deeps`, `sunken-name`, `kaldrek-maw`.
- **RegionType** stored as a string in the database (e.g., `"Forest"`).
- **RegionConnections and ZoneConnections** use `DeleteBehavior.Restrict` on both FK sides — delete connection rows before deleting zone/region rows in tests.
- The full seed is applied via EF Core `HasData` in `ApplicationDbContext`. Migration: `AddWorldRegionZoneConnections`.
