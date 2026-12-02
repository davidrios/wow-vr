# wow VR — Project Plan

A 3.3.5a (Wrath of the Lich King) World of Warcraft client for **VR and desktop**, built in **Godot 4 (.NET / C#)**. It reads every game file from the player's own 3.3.5a client and plays on an AzerothCore server: log in, pick or make a character, and play in its body, with creatures, NPCs, quests, vendors, loot, melee, spells and other players as the server shows them. VR players on a server with `mod-wowvr` also see each other's tracked heads and hands.

Without a server it's a world viewer. "Explore offline" walks or flies the world, and spawn files exported from AzerothCore's database can fill it with creatures and objects.

---

## 1. Goals and non-goals

**Goals**
- Play on a 3.3.5a server as the original client does, in VR or on desktop, at a comfortable, stable frame rate.
- Every feature works in both VR and desktop mode. Desktop is the default launch and is tested first (`docs/decisions/0003-desktop-and-vr.md`).
- Draw the world faithfully: terrain, buildings, doodads, water, sky, light and zone sound, on all four continents.
- Bodies that feel right in VR: the character follows the headset and hands (`0014-vr-body.md`).
- VR players see each other's poses through a small extension of the server's protocol (`0016-vr-multiplayer.md`).
- Windows, Linux and macOS. Windows has a release build; the others build from source.

**Non-goals (for now)**
- Shipping a server. The game connects to one the players run (`0013-azerothcore-server.md`). The only server-side part is the optional `mod-wowvr`, for VR poses.
- The client's Lua interface and addons. The HUD is our own.
- Distributing any Blizzard assets.

---

## 2. Legal ground rules (non-negotiable)

1. **No Blizzard assets in the repo or releases.** Not models, textures, maps, DBCs, music, or converted derivatives. The app reads them from a client folder the player chooses.
2. **What the game makes from them stays on the player's machine**, like the texture brush's PNGs, and is never committed, uploaded or shared.
3. **Spawn data**: the repo ships the exporter (`tools/spawn-exporter`), never the AzerothCore tables it reads (`data/`) or the files it writes (`spawns/`).
4. Non-commercial. No Blizzard trademarks in the project's name or branding. Licensed MIT OR Apache-2.0, which covers our own code only.
5. Tests and checks that need game files skip when `WOWVR_CLIENT_PATH` is unset, so CI never needs them.

---

## 3. Client data

**The original 3.3.5a (build 12340) client** (`0001-client-target.md`).

- **Archives:** MPQ, with patch archives layered over the base archives, behind `IAssetSource` (`MpqAssetSource`).
- **Formats:** monolithic ADT with `MH2O` liquids (and `MCLQ` where older tiles still use it), M2 with external `.skin` files, WMO root and groups, BLP2, DBC. No DB2, split ADTs or FileDataIDs.
- **Server:** AzerothCore targets 3.3.5a, so its ids match the client's DBCs directly.
- **Availability:** Blizzard no longer distributes this client. Players supply their own copy, and the project never provides or links to one.

---

## 4. Architecture

```
┌──────────────────────── Godot app (C#) ─────────────────────────┐
│                                                                 │
│  Player: one is chosen at startup                               │
│    DesktopPlayer: mouse and keyboard, third or first person     │
│    XrPlayer: OpenXR, XR Tools movement, laser, wrist menu and   │
│      HUD                                                        │
│    PlayerAvatar: the character's body; VrBodyIk poses it        │
│                                                                 │
│  Screens and HUD (Ui/)                                          │
│    login, realms, characters (GlueScreens) · LoadingScreen      │
│    GameHud: frames, chat, action bar, bags, spellbook,          │
│    character window, tooltips · WorldMenu (game menu, settings) │
│                                                                 │
│  World (World/)                                                 │
│    TileManager: streams ADT tiles, recenters the origin         │
│    TileObjectsNode · GroundCoverManager · CreatureManager       │
│    SkyController · ZoneAmbience · PlayerWater                   │
│    ServerWorld: the server's units, objects, transports,        │
│      combat and spells · VrMultiplayer: others' VR poses        │
│                                                                 │
│  Converters (format → Godot)                                    │
│    TerrainBuilder · ModelLibrary · CreatureLibrary              │
│    TileObjectsBuilder · TextureConverter                        │
│                                                                 │
│  WowVR.Formats (C#, no Godot dependency, unit-tested)           │
│    IAssetSource · DBC records · safe wrappers over the FFI      │
│  wow-alchemy (Rust, C ABI)                                      │
│    MPQ · BLP · WDT · ADT · WMO · M2 · SKIN · DBC                │
│                                                                 │
│  WowVR.Net (C#, no Godot dependency, unit-tested)               │
│    auth (SRP6) · world session · object updates · movement      │
│    · chat · NPCs · items · loot · combat · spells · VR poses    │
│                                                                 │
│  HumanoidIK3D (C++ GDExtension, extensions/humanoid_ik)         │
│  Godot 4.7.2, our build with patches/godot                      │
└─────────────────────────────────────────────────────────────────┘
          │ TCP 3724 / 8085
          ▼
  AzerothCore authserver + worldserver, run by the players
  (optional: mod-wowvr, which relays VR poses)

Offline: tools/spawn-exporter (Python)
  AzerothCore tables (data/azerothcore/*.json) → spawns/
```

**Principles**
- **Parsing lives in [wow-alchemy](https://github.com/davidrios/wow-alchemy)**, a public Rust project developed alongside this one so others can use it (`0002-rust-parsers.md`). Format fixes go there.
- **`WowVR.Formats` and `WowVR.Net` have no Godot dependency**, so they stay fast to unit test.
- **Converters** are the only layer that touches both parsed data and Godot types.
- **Heavy work runs off the main thread** (parsing, mesh building). Only scene-tree changes happen on it.
- **Engine changes go in a patch queue** (`patches/godot`, `0012-patched-godot.md`) and never change Godot's API, so stock 4.7.2 still runs the game.
- **The IK extension knows nothing of WoW** (`0017-humanoid-ik-extension.md`); it's meant to become its own repository.

### Coordinate system

WoW world space: X = north, Y = west, Z = up (yards). Godot: Y up, −Z forward, right-handed.

```
godot = Vector3(-wowY, wowZ, -wowX)   // east = +X, up = +Y, north = −Z
```

- Map tiles are 533.333 yards square in a 64×64 grid. Each tile has 16×16 chunks (MCNK) of 33.333 yards.
- **1 Godot unit = 1 yard.** VR scale goes on the XR origin, not the world.
- All conversion goes through `WowCoords`, which has unit tests. Never inline it.
- The world spans ~34,000 yards, so `TileManager` recenters the world around the player as they travel, to avoid jitter far from the origin.

---

## 5. Repository layout

```
wow-vr/
├── CLAUDE.md · PLAN.md · README.md · LICENSE-MIT · LICENSE-APACHE
├── godot/                     # the Godot project
│   ├── project.godot · export_presets.cfg · openxr_action_map.tres
│   ├── addons/                # godot-xr-tools, humanoid_ik (the built extension)
│   ├── scenes/                # Main, DesktopPlayer, XRPlayer, WorldMenu, GluePanel, debug/
│   ├── scripts/
│   │   ├── Desktop/ · Xr/     # the two players
│   │   ├── World/             # streaming, creatures, server world, sky, sound
│   │   ├── Converters/        # format → Godot
│   │   ├── Ui/                # login screens, HUD, menus, loading screen
│   │   └── Debug/             # checks, tours, benchmarks, sample spawns
│   └── shaders/               # terrain, liquids, sky, M2, WMO, fog and light
├── src/
│   ├── WowVR.Formats/ · WowVR.Formats.Tests/
│   └── WowVR.Net/ · WowVR.Net.Tests/
├── extensions/humanoid_ik/    # the HumanoidIK3D GDExtension (C++)
├── patches/godot/             # the engine patch queue
├── third_party/               # submodules: godot, godot-cpp
├── scripts/                   # build Godot and the extension, export Windows
├── tools/
│   ├── spawn-exporter/        # Python: AzerothCore tables → spawn files
│   ├── ac-probe/              # CLI: log in to a server without Godot
│   └── inspect/               # CLI: list files, dump DBCs, export BLPs, check models
├── .github/workflows/         # windows.yml: the release build
└── docs/
    ├── playing.md             # for players; the release zip's README
    ├── formats.md             # notes on each file format and the server protocol
    ├── vr-multiplayer-protocol.md
    └── decisions/             # short ADRs, one per decision
```

---

## 6. Milestones

Each milestone ends with a short acceptance check, run on desktop first. VR checks can wait for a headset session, but mustn't be dropped. The scripted checks in `CLAUDE.md` (`--movement-check`, `--creature-check`, `--play-check` and the rest) guard what each milestone built.

### Passed

| | What | Passed |
|---|---|---|
| M0 | Project skeleton: Godot .NET with OpenXR and XR Tools, desktop and VR players, settings, test projects | 2026-11-01 |
| M1 | File access through wow-alchemy: MPQ, BLP, DBC, and `tools/inspect` | 2026-11-01 |
| M2 | Terrain: WDT and ADT, splatted layers, streaming around the player, recentering | 2026-11-01 |
| M3 | Movement and comfort: collision, walking, teleport, flying, true scale, the wrist menu (`0004`) | 2026-11-01 |
| M4 | Doodads and buildings: M2 and WMO, batching, collision, walking into the Lion's Pride Inn (`0005`) | 2026-11-01 |
| M5 | Water, sky, day and night, zone music and ambience (`0006`) | 2026-11-02 |
| M6 | Creatures and NPCs from spawn files, animated, wandering and on waypoints (`0007`) | 2026-11-03 |

Since then the world also gained particles and M2 effects (`0008`, `0009`), grass, swimming and an underwater view, ambient occlusion, specular, the client's clouds, skyboxes and stars, interior culling, a loading screen (`0010`), video settings and presets (`0011`), and the texture brush for trying upscaled textures (`0015`).

### M7 — Playing on an AzerothCore server (in progress)

Decided on 2026-11-03 to play on AzerothCore rather than our own server (`0013`), and on 2026-11-04 to make the game a playable client rather than only a viewer. Spawn files stay as the offline mode.

Done:
- Login, realm and character screens, with making and deleting characters, laid out like VRChat's menus, with a virtual keyboard in VR. A game menu: character selection, log out, exit, options and video.
- The server's creatures on their paths, its game objects (doors, chests and levers opening and closing), and its ships and zeppelins between continents.
- The player's movement sent as a client sends it, following the server's teleports, map changes, instances and paths.
- The player's own body: third person on desktop, standing in it in VR, posed by HumanoidIK3D (`0014`, `0017`).
- Other players drawn as characters, dressed from their items, with walk, run, jump, fall and swim clips.
- The HUD: unit frames, cast bars, chat with links, bags, the character window, spellbook, action bar, tooltips, buffs, floating combat text. NPCs: gossip, quests, vendors, loot, spirit healers and resurrection.
- Melee, spells with cast bars, missiles and visuals, ground-targeted spells, range checks.
- VR on the HUD: the wrist HUD, laser selection, hand calibration and smoothing.
- VR poses between players through `mod-wowvr` (`0016`, `docs/vr-multiplayer-protocol.md`).

Left:
- Mounts, and other players' mounts.
- The sky's time from the server's clock (the client reads it but the sky keeps its own).
- Pet bar, macros, item cooldowns, player stats.
- The character screen's backdrop from the client's per-race scenes.
- Voice, if wanted.

**Done when:** two people log in to the same server, meet in Goldshire, and see each other, the same patrolling guard and, in VR, each other's tracked bodies.

### M8 — Polish and distribution

Done: the Windows release (`.github/workflows/windows.yml`, on a signed `v*` tag), asking for the client folder on first run, graphics presets, and `docs/playing.md` for players.

Left:
- Linux and macOS release builds.
- Checking the client's version and locale on first run.
- A guide for server hosts, with `mod-wowvr`.
- Look into Quest standalone (Android export, C# support, a much tighter performance budget).

---

## 7. Performance budget (PC VR)

- Target 90 fps (11.1 ms/frame) on a mid-range GPU; 72 fps minimum.
- Draw calls: batch repeated doodads with MultiMesh; cull WMO interiors through their portals.
- Streaming must never block the main thread; budget main-thread upload work per frame.
- Measure before keeping a performance change: `--tour`, `--bench` and `--bench=still` report frame, render and GPU time by phase.

---

## 8. Risks

| Risk | Mitigation |
|---|---|
| Format parsing rabbit holes | `tools/inspect` and failing tests with real files; compare with WoWModelViewer (0.7.0.6), wow.export and Noggit; notes in `docs/formats.md` |
| Protocol mismatches with the server | Check packet layouts against AzerothCore's source; `tools/ac-probe` and the `--play-check` family against a real server |
| Comfort and body feel in VR | Playtest in the headset often; hand smoothing and calibration are settings |
| Engine patches drifting from upstream | Small, separate patches that each say when they can be dropped; no API changes |
| Legal objection from Blizzard | No assets distributed, non-commercial, no branding; accept that a takedown is still possible |

---

## 9. References

- wowdev wiki: file formats (ADT, WDT, WMO, M2, BLP, DBC)
- WoWModelViewer (tag `0.7.0.6` for 3.3.5a), then wow.export and Noggit: reference implementations
- AzerothCore (`azerothcore/azerothcore-wotlk`): the server's side of the protocol, and the world database
- Godot XR Tools: movement and the virtual keyboard
