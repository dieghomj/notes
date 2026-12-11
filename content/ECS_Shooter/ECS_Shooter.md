---
tags:
  - ToDo
  - ECS
  - 3D
  - DirectX
  - Shooter
  - Project
status: in-development
updated: 2026-12-11
related:
  - "[[td_project - Viewer, Camera & Asset Manifest Editor]]"
  - "[[Entity Component System]]"
  - "[[Sparse Set - Component Storage]]"
  - "[[ECS Design]]"
  - "[[ECS_Shooter - Player & Shooting Slice]]"
  - "[[ECS_Shooter - Collision Slice]]"
  - "[[ECS Render Pipeline - Performance]]"
---
# ECS_Shooter

> [!info] At a glance (2026-12-11)
> The game now lives in **`td_project`** (repo `dieghomj/td_project`, latest work on branch `add/td_mechanics` @ `11e1e5e`). It is a **CoD-Zombies-style FPS with building**: defend generators, earn points from kills, spend them on wall-buy weapons and towers. Not classic tower defense.
> **Open design problem:** the player can stand in one spot and shoot. Next work = mechanics that make them move (see *Plan* below).

---
# 📍 Current state — td_project (2026-12-11)

**Branches:** `master` ← map editor, survival level, weapons, effects, bone hitboxes · `add/td_mechanics` ← towers, generators, flow-field pathing, tower types (not merged) · `add/enemy-variance` ← zombie variants (tint/scale), off `master`.

| Area | What works | Main files |
|---|---|---|
| ECS core | `CWorld` / sparse sets / queries (see foundation below) | `Source/ECS/*` |
| Player | WASD, sprint, jump, regen health, points (start 500) | `CGame::UpdatePlayer`, `GameStruct::Player` |
| Weapons | 7 guns (Pistol, SMG, Shotgun, Burst, Sniper w/ pierce, Minigun spin-up, Grenade Launcher), ADS, recoil, reload, tracers / muzzle / impact FX | `WeaponSystem`, `GameStruct::WeaponTable` |
| Economy | +10 hit, +60 kill, +100 headshot kill; wall-buys (half price = ammo); timed ammo drops | `CGame::UpdatePickups` |
| Zombies | skinned + animated, bone-tracked head/body hitboxes, walkers/runners, variants (other branch) | `ZombieSystem` |
| Rounds | CoD-style: count `6+4(r-1)`, HP +100/round to r9 then ×1.1, runner %, break between rounds | `GameStruct::Round`, `CGame::UpdateRounds` |
| Objectives | generators (2500 HP); all destroyed → GAME OVER; alarm + HUD health bars | `CGame::AddObjective`, `ApplyStructureDamage` |
| Towers | build mode **B**, limit 8; **Gun** (fast) / **Missile** (splash, 1500) / **Laser** (pierce, 1200); TurretSet model | `TowerSystem`, `CGame::UpdateBuildMode` |
| Zombie AI | flow field per target (`NavGrid`); chase the closest player/generator/tower by **path distance**; stuck >0.8 s → hit blocker or sidestep | `NavGrid`, `ZombieSystem::ChooseTarget` |
| Levels | courtyard + maps from the map editor (`@player-start`, `@enemy-spawn` gates, generators, wall-buys) | `CGame::BuildLevelFromMap`, map editor |
| Tools | ImGui "Game Debug" (level picker, tuning), nav/collider debug draw, model viewer, asset manifest editor (F9) | `CGame` debug UI, `CViewer` |

**Why standing still works today:** zombies come to wherever you are; towers need no upkeep; generators can't be repaired; ammo comes to you. Nothing on the map gets worse while you stay put.

---
# 🧭 Plan: give the player reasons to move (ideas 1, 4, 6, 7)

> [!todo] Branch `add/movement-mechanics` off `add/td_mechanics`. Order: **1 → 6 → 4 → 7** (7 reuses 1's hold-E interaction). ~400–500 lines, mostly `CGame.cpp` + `GameStruct.h`. All numbers tunable in the Game Debug window.

**Shared groundwork**
- [ ] `PlayerInput.isInteractHeld` = `GetKey('E')` in `InputSystem` (today only `GetKeyDown`).
- [ ] One interaction picker per frame, priority **overload > wall-buy > repair**, so E never does two things.

**1 · Repair by hand** (generators + towers)
- [ ] `RepairDef { rate = 150 HP/s, pointsPer100HP = 50, reach = 2.5 m }` in `GameStruct.h`.
- [ ] `CGame::UpdateRepair(dt)`: nearest damaged, not-destroyed `Structure` within reach (edge distance) → prompt `[HOLD E] REPAIR GENERATOR 1840/2500`; while held, heal and charge points; stop at 0 points or full HP.
- [ ] Feedback: green pulse in `UpdateStructures`; existing HUD bar shows progress. Generators never heal by themselves.

**6 · Generators power towers**
- [ ] `ObjectiveDef.powerRadius = 18 m`; helper `IsPowered(pos)` = any alive generator within radius (maps with no generators → always powered).
- [ ] `CheckBuildSpot` → `"NO POWER"`; `UpdateTowers` skips unpowered towers (`Tower.powered`, recomputed each frame — ≤8 towers).
- [ ] Visual: unpowered towers go dark; in build mode draw the power ring around each generator.

**4 · Rotating gate surges**
- [ ] `StartNextRound` picks 1 hot gate (2 from round 6), never the same as last round; no-op on 1-gate maps.
- [ ] `SpawnZombie`: 70 % of spawns from hot gates.
- [ ] Warn during the break: light pillar on hot gates + toast `HORDE FROM THE NORTH` (direction from level center).

**7 · Overload events**
- [ ] `OverloadDef { firstRound = 3, interval 45–70 s, window = 20 s, hold = 2.5 s, failDamage = 40 % max HP, reward = 300 }`.
- [ ] `CGame::UpdateOverload(dt)`: only during active rounds, one at a time; pick the alive generator farthest from the player.
- [ ] Hold E for `hold` seconds at that generator → reward; time runs out → `ApplyStructureDamage` + explosion.
- [ ] Warning: generator flashes blue/white, HUD countdown `GENERATOR OVERLOAD 14s` + on-screen marker (reuse `DrawStructureHUD` projection).

**Check:** build in VS; playtest courtyard + one editor map: repair costs points, unpowered towers stop, hot gates match the warning, overload succeeds and fails as expected. Watch for: E conflicts near wall-buys, and maps where generators sit close together (power radius / overload too easy).

> [!note] Ideas not picked yet: tower ammo/resupply, saboteur zombie (targets structures only), timed power-up drops.

---
# 🕰️ Earlier notes (June 2026, ECS_Shooter phase)

> [!info] At a glance (historical)
> A DirectX 11 FPS wave-shooter, mid **OOP → ECS** rewrite. Working now: render pipeline (`RenderSystem`), camera-relative player movement (`MovementSystem` + `InputSystem`), **shooting** (`WeaponSystem` w/ minigun spin-up), enemy spawn + velocity-facing, and bullet↔enemy collision (`CollisionSystem`). Next: enemy despawn / wave scaling + perf pass (see [[ECS Render Pipeline - Performance]]); then enemies damaging the base.
> ⚠️ Not leak-free: 2 known leaks open + 1 new (see *Known memory leaks* below). Architecture theory: [[Entity Component System]] · storage: [[Sparse Set - Component Storage]] · debugging log: [[ECS Render Pipeline - Bugs & Fixes]] · perf: [[ECS Render Pipeline - Performance]].

---
# Current Idea for gameplay/style/vibe:

==Make it fps give the player a minigun( **Mauga** type just mindless shooting ) and have to shoot inmense waves of enemies with different types of enemies ( if time allows it add upgrades to player stats). main objective is to protect a base.==

## Player

#### Movement
- WASD
- Camera
- Sprint
- Jump
#### Combat
- Melee
- Shoot
#### Gun
- Reload
- Shoot

---
# 🏗️ ECS Foundation  (the rewrite)

> [!success] Landed in `refactor!: large-scale refactoring to introduce ECS` (2026-06-15)

### Core building blocks
- [x] `EntityId = uint32_t`  → `Global.h` ✅ 2026-06-15
- [x] `IComponentPool` interface (type-erased base) → `IComponentPool.h` ✅ 2026-06-15
- [x] `SparseSet<T> : IComponentPool` — Add / Remove (self-remove case) / Has (3-check) / Get / iterate / Clear → `SparseSet.h` ✅ 2026-06-15
- [x] `CComponentStore` — `type_index → unique_ptr<IComponentPool>`, `GetOrCreate<T>`, smallest-pool `QueryIds`/`Query` → `CComponentStore.h` ✅ 2026-06-15
- [x] `CEntityManager` — `Create/Delete/IsAlive`, id recycling via free-list (`m_ListFree`) → `CEntityManager.h/.cpp` ✅ 2026-06-15
- [x] `CWorld` façade — entity + component API in one place → `CWorld.h` ✅ 2026-06-15
- [x] Delete legacy OOP god-objects (`CGameObject`, `CStaticMeshObject`, `CProjectileShot`, `CUIObject`, `CSpriteObject`, `CTextRect`, `CSkinMeshObject`, `CAnimCharacter`, `CPlayerController`) ✅ 2026-06-15

### 🎨 Render pipeline (landed `feat(ecs): wire RenderSystem...` — commit `e7075ab`)
- [x] `Component.h` — `MeshComponent { IMesh*; bool visible }`, `Transform` (moved here), `Spin` ✅ 2026-06-15
- [x] `RenderSystem::Render` — `Query<Transform, MeshComponent>` → per-entity world matrix → `IMesh::Render` → `CRenderSystem.h/.cpp` ✅ 2026-06-15
- [x] `CScene` wiring — split `UpdateSceneInfo`/`Draw`; base `Draw` runs `RenderSystem`; camera view/proj synced into `SCENE_DATA` ✅ 2026-06-15
- [x] `CTestScene` — 25-cube shared-mesh grid + `Spin` system (proves scaling, shared mesh, custom system, component filtering) ✅ 2026-06-15
- [x] Fixed all 4 carried-over storage bugs + 4 pipeline bugs → see [[ECS Render Pipeline - Bugs & Fixes]] ✅ 2026-06-15

### ⚙️ Gameplay systems + capsule (landed `feat(ecs): capsule mesh...` — commit `2c33eea`)
- [x] `CStaticMesh::GenerateCapsuleMesh` — procedural capsule (player/enemy placeholder) ✅ 2026-06-19
- [x] `MovementSystem` — `Query<Transform, Velocity>` → `Position += velocity·dt` ✅ 2026-06-19
- [x] `InputSystem` — raw `CInput` → `PlayerInput` intent component (`+ CInput::GetAxis`) ✅ 2026-06-19
- [x] Components: `Velocity`, `Lifetime`, `Weapon`, `PlayerInput` ✅ 2026-06-19
- [x] **Scene lifecycle fix** — build once in `AddScene`; `ChangeScene` only `Start`s (no more duplicate world/entities) ✅ 2026-06-19
- [x] Renamed `CRenderSystem` → `RenderSystem`; rename CScene render call ✅ 2026-06-19
- [x] Fixed 5 more bugs (C2461, `CWorld` by-value `construct_at`, query-by-value no-op, degenerate capsule, scene double-build) → [[ECS Render Pipeline - Bugs & Fixes]] ✅ 2026-06-19

### 🩸 Known memory leaks (2026-06-19 audit; status re-verified vs. code 2026-06-28) — full write-ups in [[ECS Render Pipeline - Bugs & Fixes]]
> [!bug] Leak audit of the entity/scene release paths. **2 of 4 original items fixed; 2 still open; 1 new one introduced in `ff461aa`.**
> - [x] **⭐ `MeshComponent` raw `AnimationController*` leaked on every `DestroyEntity`** — ✅ fixed: `unique_ptr` member (`Component.h:11`) **+** `SparseSet::Remove` does `std::move` (`SparseSet.h:47`).
> - [x] (crash, not leak) `RemoveAll`→`Remove` had no `Has` guard — ✅ fixed: `if (!Has(id)) return;` (`SparseSet.h:32`).
> - [ ] ❌ **STILL LEAKS — `new CSkinMesh()` in `CDemoScene::Create()` (`:46`)** — `LoadData` (`:59`) overwrites `m_pSkinDemoMesh` with manager-owned `loadSkin(...)`; `Release` (`:106`) only frees `m_pWorld`. Fix: drop line 46 (nothing reads it before `LoadData`; first use `:165`).
> - [ ] ❌ **STILL LEAKS — `CStaticMesh::Init` re-call orphans GPU buffers** — the `Release()` at `CStaticMesh.cpp:42` is in the *destructor*; `Init(...)` (`:53`) goes straight to `BuildFromMeshData` with no release. Fix: `Release();` at top of `Init`, or double-init guard.
> - [ ] 🆕 **NEW LEAK (introduced `ff461aa`) — `m_pTextRenderer = new CTextRenderer()` (`CDemoScene::Create :47`)** never deleted; `Release` (`:106`) doesn't touch it. Fix: `SAFE_DELETE` in `Release`, or make it a value / `unique_ptr` member.

### Next ECS steps
- [ ] **PlayerControlSystem** — turn `PlayerInput` + camera basis into camera-relative `Velocity` (flatten forward to XZ, normalize); pick one mover (ECS-driven, camera follows player) to avoid double-movement
- [x] **WeaponSystem (shoot + bullets)** — extracted from `CDemoScene`; ramping fire-rate (minigun spin-up), `ProjectileTag` bullets w/ `Velocity`+`Lifetime` (deferred destroy) → commit `e3fe9dd`, see [[ECS_Shooter - Player & Shooting Slice]] ✅ 2026-06-28
- [ ] **CollisionSystem** — bullet ↔ enemy sphere broadphase → damage + deferred destroy; later a POD `ColliderComponent` (split `CCollider`) → see [[ECS_Shooter - Collision Slice]]
- [ ] **Generations** on `EntityId` (index + version) so recycled ids can't alias dead entities — see [[Entity Component System]] §6. Critical once bullets/enemies churn.
- [ ] Fix `Transform::Rotate` quaternion bug (component-wise `*=`, not `QuaternionMultiply`) — see [[ECS Render Pipeline - Bugs & Fixes]]
- [ ] Migrate `CDemoScene`'s ground / robot / cube meshes to entities (currently only ECS entities render)
- [ ] Decide component set for Player / Bullet / Enemy / Base

### Architecture map
```
CWorld  ── façade
 ├─ CEntityManager   (ids, alive flags, free-list recycling)
 └─ CComponentStore  (type_index → IComponentPool)
        └─ SparseSet<Transform> · SparseSet<Velocity> · SparseSet<Health> ...
Systems → CWorld.Query<...>(fn)
```

---
# 🎮 Gameplay milestones
- [x] choose camera type for the game ✅ 2026-06-09
- [x] integrate basic ECS *(foundation — see ECS Foundation above)* ✅ 2026-06-15
- [x] setup camera ✅ 2026-06-22
- [x] put player in the scene ✅ 2026-06-22
- [x] make player move ✅ 2026-06-22
- [x] make player shoot ✅ 2026-06-22
- [x] appear random enemies ✅ 2026-06-22
- [x] make enemies interact with bullets *(bone-tracked hitboxes in td_project)* ✅ 2026-12-11
- [ ] make a lot of enemies appear *(perf: enemy-leak despawn, per-frame cbuffer hoist, instancing — see [[ECS Render Pipeline - Performance]])*
- [x] make enemies damage main objective *(generators + towers)* ✅ 2026-12-11
- [ ] create start menu
- [x] create game over screen *(GAME OVER / YOU DIED)* ✅ 2026-12-11
- [ ] give the player reasons to move *(see Plan above)*
- [ ] polish
- [ ] publish

---
**Active plan:** [[ECS_Shooter - Collision Slice]] — next milestone (bullets damage enemies). Prior slice: [[ECS_Shooter - Player & Shooting Slice]].

**See also:** [[Entity Component System]] · [[Sparse Set - Component Storage]] · [[ECS Render Pipeline - Bugs & Fixes]] · [[ECS Render Pipeline - Performance]] · [[ECS Design]]
