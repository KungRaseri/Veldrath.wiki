# Welcome to RealmEngine

RealmEngine is a **.NET 10 RPG backend engine** built around clean architecture principles — CQRS with MediatR, vertical slice feature organization, and a rich JSON-driven data pipeline.

It’s designed to be **UI-agnostic** — any .NET application consumes it via a simple `mediator.Send(command)` API. The official clients in this repository are both [Avalonia](https://avaloniaui.net/)-based: **RealmUnbound** (the multiplayer game) and **RealmForge** (the JSON data editor).

---

## What's in this Repository

| Component | Description |
|-----------|-------------|
| **RealmEngine.Core** | All game logic — combat, crafting, quests, progression |
| **RealmEngine.Data** | JSON data loading, LiteDB persistence, 211 data files |
| **RealmEngine.Shared** | Shared models, abstractions, and utilities |
| **RealmUnbound.Server** | ASP.NET Core game server with SignalR real-time hub |
| **RealmUnbound.Client** | Avalonia cross-platform desktop client |
| **RealmForge** | Avalonia tool for editing JSON game data |

---

## Where to Go Next

| I want to… | Go here |
|------------|---------|
| Set up the project and run the tests | [[Getting Started]] |
| Contribute code or fix a bug | [[Contributing]] |
| Understand why certain decisions were made | [[FAQ]] |
| See what's built and what's planned | [[Roadmap Summary]] |
| Read detailed system documentation | [GitHub Pages docs](https://kungraseri.github.io/RealmEngine/) |

---

## Quick Links

- 📖 [Full Documentation](https://kungraseri.github.io/RealmEngine/) — MkDocs site with all systems, standards, and API specs
- 🗺️ [Game Design Document](https://github.com/KungRaseri/RealmEngine/blob/main/docs/GDD-Main.md) — Complete game specification
- 📋 [Implementation Status](https://github.com/KungRaseri/RealmEngine/blob/main/docs/IMPLEMENTATION_STATUS.md) — What's done (95%, 19/20 systems)
- 🐛 [Issues](https://github.com/KungRaseri/RealmEngine/issues) — Bug reports and feature requests

