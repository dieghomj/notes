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

> [!info] At a glance (2026-12-11, evening)
> The game now lives in **`td_project`** (repo `dieghomj/td_project`). It is a **CoD-Zombies-style FPS with building**: defend generators, earn points from kills, spend them on wall-buy weapons and towers. Not classic tower defense.
> **Latest work:** branch `add/movement-mechanics` @ `be47b96` (built on `add/td_mechanics` + merged `add/enemy-variance`). It adds reasons to move around the map: hand repair, a build phase, saboteur zombies, rotating gate surges, generator overloads and generator-powered towers. All four picked ideas (1, 4, 6, 7) are done. Builds clean (Debug + Release); **needs playtesting**.

---
# 📍 Current state — td_project (2026-12-11)

**Branches:** `master` ← map editor, survival level, weapons, effects, bone hitboxes · `add/td_mechanics` ← towers, generators, flow-field pathing, tower types · `add/enemy-variance` ← zombie variants (tint/scale) · **`add/movement-mechanics`** ← all of the above + the movement mechanics below (not merged to `master`).

| Area | What works | Main files |
|---|---|---|
| ECS core | `CWorld` / sparse sets / queries (see foundation below) | `Source/ECS/*` |
| Player | WASD, sprint, jump, regen health, points (start 500) | `CGame::UpdatePlayer`, `GameStruct::Player` |
| Weapons | 7 guns (Pistol, SMG, Shotgun, Burst, Sniper w/ pierce, Minigun spin-up, Grenade Launcher), ADS, recoil, reload, tracers / muzzle / impact FX | `WeaponSystem`, `GameStruct::WeaponTable` |
| Economy | +10 hit, +60 kill, +100 headshot kill; wall-buys (half price = ammo); timed ammo drops; repair costs points; overload reward | `CGame::UpdatePickups` |
| Zombies | skinned + animated, bone-tracked head/body hitboxes; variants **Walker, Runt, Toxic, Brute, Juggernaut, Saboteur** (tint/scale/speed/HP per kind) | `ZombieSystem`, `GameStruct::ZOMBIE_VARIANTS` |
| Rounds | CoD-style: count `6+4(r-1)`, HP +100/round to r9 then ×1.1; **30 s build phase** between rounds (**G** starts early) | `GameStruct::Round`, `CGame::UpdateRounds` |
| Objectives | generators (2500 HP); all destroyed → GAME OVER; alarm + HUD health bars; **repairable**; **overload events** | `CGame::AddObjective`, `ApplyStructureDamage` |
| Towers | build mode **B**, limit 8; **Gun** (fast) / **Missile** (splash, 1500) / **Laser** (pierce, 1200); TurretSet model; **repairable**; **need generator power (18 m)** | `TowerSystem`, `CGame::UpdateBuildMode` |
| Zombie AI | flow field per target (`NavGrid`); chase the closest player/generator/tower by **path distance**; stuck >0.8 s → hit blocker or sidestep; saboteurs only target generators | `NavGrid`, `ZombieSystem::ChooseTarget` |
| Spawning | gates from the level; **rotating hot gate** gets most spawns | `CGame::SpawnZombie`, `PickNextHotGates` |
| Levels | courtyard + maps from the map editor (`@player-start`, `@enemy-spawn` gates, generators, wall-buys) | `CGame::BuildLevelFromMap`, map editor |
| Tools | ImGui "Game Debug" (level picker, tuning for every mechanic below, spawn buttons), nav/collider debug draw, model viewer, asset manifest editor (F9) | `CGame` debug UI, `CViewer` |

**Controls:** WASD / Shift / Space · LMB fire, RMB aim, R reload, 1–9 / wheel weapons · **E** interact (press = buy, **hold = repair / stabilize**) · **B** build mode · **G** start round early · Tab debug.

---
# 🧭 Reasons to move — what's done (2026-12-11)

> [!success] All on `add/movement-mechanics`. Each item builds in Debug + Release and was checked with `--scene game --shot N` screenshots (forced spawns/events where needed). **None of it has been playtested by hand yet.**

| Commit | Mechanic | What the player does / sees |
|---|---|---|
| `8d1abcc` | **1 · Repair by hand** | Hold **E** near a damaged generator or tower: 150 HP/s for 50 pts per 100 HP. Green pulse while repairing. Generators never heal by themselves. |
| `445d3fc` | **Build phase** | Break between rounds is **30 s** (first one 3 s). HUD `BUILD PHASE 0:24` + `[G] START ROUND  REPAIRS 50% OFF`. **G** skips it. Repairs are half price during it. |
| `ca3bd60` | Merge `add/enemy-variance` | Zombie variants. Conflict in `ZombieSystem.cpp` resolved by using each variant's `animRate` (walkers 0.55) instead of the old walk-slowdown hack. |
| `8bed160` + `3cc462c` | **Saboteur zombie** | Yellow, small, fast (3.0–3.4 m/s), fragile (0.45× HP), 1.5× damage, +150 pts. **Ignores player and towers, goes for generators.** Enters from the farthest non-hot gate. Toast `SABOTEUR INCOMING`. Glows orange along its body; a faint layer shows **through walls**. Small arrow at the screen edge when off screen. From round 3, 8 % per spawn, max 2 alive. |
| `ca1d1dc` | **4 · Rotating gate surges** | From round 2 one gate is **hot** (two from round 6 with 3+ gates) and gets **70 %** of spawns; never the same gate twice in a row. Picked when the build phase starts and shown with a **red light pillar + ground ring** (faint through walls) and HUD `NEXT SURGE: SOUTH GATE`; dimmer pillar + `SURGE: …` during the round. |
| `2aded7f` | **7 · Generator overload** | From round 3, every 45–70 s of round time, the generator farthest from the player overloads. **20 s** to reach it and **hold E 2.5 s** → +300 pts; otherwise it explodes for **40 % max HP**. Cyan flashing, cyan pillar + ring (faint through walls), HUD countdown + hold bar, cyan edge arrow when off screen. |
| `be47b96` | **6 · Generators power towers** | A tower only works within **18 m** of a standing generator. Build mode shows a yellow ring around each generator and refuses spots outside with `NO POWER - BUILD NEAR A GENERATOR`. When a generator dies, its towers stop firing, go dark, get a blinking red light, and a `TOWER LOST POWER` toast shows. Maps with no generators: always powered. Radius slider in Game Debug. |

**Interaction priority for E:** overload > wall-buy > repair (only one prompt per frame).

**Design rules we settled on:** no floating text in the world — use glows, pillars and rings (with a faint through-wall layer) plus short HUD lines; edge-of-screen arrows only for things off screen.

### Still to do
- [ ] **Playtest** all of the above: 18 m power radius vs map size, hold-E stabilize success (never tested — scripted runs can't press keys), 20 s overload window vs map size, 40 % fail damage, 70 % surge share, in-round pillar brightness, saboteur through-wall glow strength, repair cost (full generator ≈ 1250 pts, more than a tower).
- [ ] Try on an editor map with **3+ gates and 2+ generators** — the courtyard has one generator, so "farthest generator" and "non-hot gate for saboteurs" are barely exercised there.
- [ ] Merge `add/movement-mechanics` → `master` once it plays well.
- [ ] Ideas not picked yet: tower ammo/resupply, timed power-up drops (Max Ammo / Double Points / Nuke).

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
- [x] give the player reasons to move *(repair, build phase, saboteur, gate surges, overloads, power to towers — see above)* ✅ 2026-12-11
- [ ] polish
- [ ] publish

---
**Active plan:** [[ECS_Shooter - Collision Slice]] — next milestone (bullets damage enemies). Prior slice: [[ECS_Shooter - Player & Shooting Slice]].

**See also:** [[Entity Component System]] · [[Sparse Set - Component Storage]] · [[ECS Render Pipeline - Bugs & Fixes]] · [[ECS Render Pipeline - Performance]] · [[ECS Design]]
