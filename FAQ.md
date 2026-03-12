# FAQ

Common questions about RealmEngine's design, technology choices, and project scope.

---

## Project Scope

### Is this a complete game?

Not yet — it's a fully functional game *engine backend*. Almost all game systems are implemented (19/20, 95% complete), but the frontend/UI layer is separate. The engine exposes everything via MediatR commands and queries that a UI layer calls into.

### What's the intended UI layer?

Currently [Godot](https://godotengine.org/) for the single-player RPG experience. There's also **RealmUnbound** — a native [Avalonia](https://avaloniaui.net/) desktop client connected to an ASP.NET Core server via SignalR — being built for a multiplayer variant.

### Can I use this as a base for my own game?

Yes. The architecture is deliberately generic — you'd swap out the JSON data files and tune the systems for your game. The engine is MIT licensed.

---

## Technology Choices

### Why .NET / C# instead of a game engine like Unity or Unreal?

RealmEngine is a *logic layer*, not a rendering engine. The goal is clean, testable, portable game rules that can be consumed by *any* frontend. .NET gives us excellent tooling, nullability guarantees, a rich testing ecosystem, and easy Godot GDNative integration.

### Why MediatR / CQRS?

Three reasons:
1. **Clean separation** — Commands change state, Queries read state. No service classes that do both.
2. **Pipeline behaviors** — Validation, logging, and error handling attach to every operation automatically without touching handler code.
3. **Godot integration** — Godot calls `mediator.Send(command)` and gets back a DTO. No need to expose internal services.

### Why Avalonia instead of WPF for the client and RealmForge?

Cross-platform. Avalonia runs on Windows, macOS, and Linux. WPF is Windows-only. Since the server runs on Linux (Docker), having a matching Linux-compatible client matters.

### Why LiteDB for persistence?

It's a zero-configuration embedded NoSQL database — no server, no migrations, single file. Perfect for save games and local caching. If the project ever needs a shared database (e.g., for multiplayer leaderboards), PostgreSQL is already wired up in the Server.

### Why JSON data files instead of a database for game content?

Game data (items, enemies, abilities, spells) changes frequently during development and benefits from version control, diffs, and human readability. A JSON file checked into git is far easier to review and iterate on than rows in a database. The [JSON v5.1 standards](https://kungraseri.github.io/RealmEngine/standards/json/README.md) keep files consistent and the reference system (`@domain/path:item`) handles cross-file linking.

---

## Development

### Why are tests split across six projects instead of one?

Each test project mirrors its source project. This means:
- CI can run engine tests without pulling in client/server dependencies
- Test isolation — a failing client test doesn't block an engine release
- Coverage is reported per component (engine, client, server, forge)

### Why is `InternalsVisibleTo` used in the client project?

A few ViewModel methods (like `DoRegisterAsync`) are internal to prevent Godot/external callers from bypassing the `CanExecute` guard on `ReactiveCommand`. Tests need to call them directly to cover defensive guard branches. `InternalsVisibleTo` gives the test project access without making the API public.

### What's the `wiki/` folder in the repo root?

It's a [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) pointing to the GitHub Wiki repository. This lets wiki pages be edited either directly on GitHub or via a normal code editor with version history.

---

## Current Limitations

### Is the Godot integration complete?

The engine APIs are complete and designed for Godot consumption, but a production Godot project isn't included in this repository. Wiring it up requires creating a Godot project, adding the engine DLLs as a plugin, and calling `mediator.Send()` from GDScript via GDNative.

### Is RealmUnbound (multiplayer) production-ready?

Not yet — it's in active development. The server and client build and run, character creation works end-to-end, and the SignalR hub connects. Full gameplay loop support is in progress.

---

## Still have questions?

Open a [GitHub Discussion](https://github.com/KungRaseri/RealmEngine/discussions) or file an [issue](https://github.com/KungRaseri/RealmEngine/issues).
