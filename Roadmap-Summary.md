# Roadmap Summary

A plain-English overview of what's built, what's in progress, and what's coming next. For full detail see the [Roadmap](https://kungraseri.github.io/RealmEngine/ROADMAP/) and [Implementation Status](https://kungraseri.github.io/RealmEngine/IMPLEMENTATION_STATUS/) docs.

---

## Current State (March 2026)

**19 of 20 backend game systems complete (95%)**

The engine is feature-rich and fully testable, with 2,595+ engine tests passing at 100%. The remaining work is the modding system (design complete, implementation not started) and ongoing RealmUnbound multiplayer development.

---

## What's Complete

### Engine Libraries (RealmEngine.Core / .Data / .Shared)

| System | Status |
|--------|--------|
| Character creation & classes | ✅ Complete |
| D20 combat (dodge, crit, block, status effects) | ✅ Complete |
| Inventory management | ✅ Complete |
| Procedural item generation (budget + rarity) | ✅ Complete |
| Tiered crafting with material budget | ✅ Complete |
| Spell system with mana management | ✅ Complete |
| Quest system with objectives & rewards | ✅ Complete |
| Skill system (8 skills) | ✅ Complete |
| Exploration and location generation | ✅ Complete |
| Shop / economy with dynamic pricing | ✅ Complete |
| Status effects (poison, stun, burning, etc.) | ✅ Complete |
| Save / load (EF Core, save-scoped inventory) | ✅ Complete |
| Harvesting system | ✅ Complete |
| Progression and leveling | ✅ Complete |
| NPC generation | ✅ Complete |
| Content catalog (PostgreSQL via EF Core, migrations) | ✅ Complete |
| MediatR CQRS pipeline with validation & logging | ✅ Complete |
| Exception handling and structured logging | ✅ Complete |
| Death and respawn system | ✅ Complete |

### RealmForge (Database Content Editor)
- Avalonia desktop app for managing game entities in the PostgreSQL content catalog
- Entity editing, live validation, and catalog management
- Fully functional, tests passing

### RealmUnbound (Multiplayer)
- ASP.NET Core server with SignalR hub — running and accepting connections
- Avalonia client — connects, authenticates (JWT), character creation works
- Real-time events wired between server and client

---

## In Progress

### RealmUnbound Gameplay Loop
The client/server plumbing is done. Next up is wiring the engine's game systems into the server hub so players can actually fight, loot, and progress through sessions.

Key pieces remaining:
- Combat session management across multiple players
- Inventory and item sync between client and server
- Zone/location system integration on the server
- Quest progress tracking per connected player

---

## Planned

### Modding Support
**Design is complete, implementation not started.**

A three-phase plan:
1. **Content modules** — Mods that add new items, enemies, and quests by extending the content catalog without touching code
2. **Override support** — Mods can replace existing content with conflict detection
3. **C# scripting** — Advanced mods with Roslyn-compiled scripts in a security sandbox

Estimated 3–4 weeks once started.

### External Consumer Integration (e.g. Godot, Unity)
Because the engine exposes everything via MediatR commands and queries, integrating it with Godot (via GDNative), Unity, or any other .NET-capable host requires no changes to the engine itself. A dedicated Godot or Unity project is out of scope for this repository, but the architecture fully supports it.

---

## Not Planned (Out of Scope)

- Rendering / graphics — handled by Godot or Avalonia UI layer
- Audio playback in the engine libraries
- Mobile / web clients

---

> For granular task-level detail, see the [full Roadmap doc](https://kungraseri.github.io/RealmEngine/ROADMAP/).
