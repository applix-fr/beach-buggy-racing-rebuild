# GAME_SPEC.md — Beach Buggy Racing (native)

Reverse-engineered from `lib/arm64-v8a/libmain.so` via REA/Ghidra. Strings below are evidence (address in binary). Unknowns listed explicitly.

## Architecture
- Engine: Vector Unit custom ("Vu*" entities, "VuHUD*", "VuPowerUp*"). Physics: Bullet (`bt*` classes). Rendering/UI via HUD entities.
- Evidence: collision strings reference Bullet (`btCollisionWorld`, `btDefaultCollisionConfiguration`, `performDiscreteCollisionDetection`); powerups are first-class entities.

## Gameplay concepts found

### Score
- HUD entities: `VuHUDScorePopupEntity`, `VuHUDScoreThermometerEntity` (rodata ~0x217e56/0x21806).
- Game modes with scores: `DerbyScore`, `FollowScore`, `GalleryScore`, `BestDemolitionDerbyScore`, `BestFollowLeaderScore`, `BestShootingGalleryScore`.
- Score display props: `Score`, `Score Clip`, `Score Font`, `Score Rect`, `Score Horizontal/Vertical Alignment`, `Score ShrinkToFit`, `Score Wordbreak`, `Score Enabled`, `Show Score`.
- Missing-score fallback: `Common_MissingScore`.
- Submission: `submitScore`.
- Unknown: exact scoring formula (points per action) not recovered.

### Laps / race state
- Strings: `CURRENT_LAP`, `Lap Time`, `Best Lap Time`, `LapCount`, `IsFirstLap`, `IsLastLap`, `Lap Numerator`, `Lap Denominator`, `LapChanged`.
- Filter: `VuOncePerLapFilterEntity` (`9VuMethod1I24VuOncePerLapFilterEntity8VuRetValRK8VuParamsE`).
- Unknown: lap count default, checkpoint-to-lap logic.

### Checkpoints
- Strings: `CheckPoint`, `CheckPoint Max/Min Extents`.
- Unknown: checkpoint trigger volume math, ordering, respawn.

### Power-ups
- Entities: `VuPowerUpEntity`, `VuPowerUpManager`, `VuPowerUpGameEntity`, `VuPowerUpListEntity`, `VuPowerUpImageEntity`, `VuFakePowerUpEntity`, `VuFakePowerUpRigidBody`, `VuHUDPowerUpSlotEntity`, `VuPurchasePowerUpEntity`.
- AI behaviors: `VuAiBehaviorUsePowerUp`, `...Seek`, `...Throw`, `...Global`, `...Shield`, `...Dropped`, `...LongShot`, `...Toughness`.
- Named power-ups: `PowerUpGlobal`, `PowerUpLongShot`, `PowerUpSeek`, `PowerUpShield`, `PowerUpThrow`, `PowerUpToughness`.
- DB/ownership: `PowerUpDB`, `PowerUpWeights`, `PowerUpCharges`, `PowerUpSlotCount`, `OwnedPowerUps`, `PowerUpsOwned`, `BoughtPowerUp`, `NumPowerUpsBought`, `SelectedPowerUp`.
- Events: `PowerUpDropped`, `OnCastPowerUpState`, `UsePowerUp`.
- Unknown: effect magnitudes, durations, targeting rules.

### Physics
- Bullet collision world; `CollisionManager`, `dispatchAllCollisionPairs`, `performDiscreteCollisionDetection`.
- Collision shapes: sphere, box, cylinder, compound, convex-concave, triangle mesh; ray tests and convex casts.
- Params: `CarCollisionRadius`, `Collision Radius/Height/Offset/Size/Type/Group`, `SelfCollisionTime`, `CollisionRagdollThreshold`, `PhysicsDamping`, `PhysicsDuration`.
- Audio: `event:/Collision/Impact/`, `event:/Collision/Scrape/`.
- Unknown: vehicle dynamics (engine, steering, suspension) not in strings.

### Player
- `VuPlayerResultEntity`, player counts (2/3/4, min/max), `Single Player`, `SinglePlayerEvent`, `Required Player Count`.
- Unknown: input mapping, controller abstraction.

### Camera
- Entities: `VuTestCameraEntity`, `VuFrontEndCameraEntity`, `VuCinematicIntroCameraEntity`, `VuActiveCameraTriggerEntity`, `VuCameraTiltSettingsEntity`.
- Params: `Camera Offset/Target/Shake`, `Camera Far/Near Plane`, `CameraTilt`, `CameraFarDist`, `CameraNearDist`, `AccelerometerCameraDamping`, `GamePadCameraTilt`.
- Unknown: follow logic, FOV, shake intensity.

### AI
- Power-up AI behaviors listed above.
- Unknown: racing line, steering, difficulty scaling.

## Known unknowns
- Exact numeric constants (mass, forces, score points) require decompiling candidate functions; not done in this pass.
- Rendering pipeline details; audio (FMOD) integration.
- Network/leaderboards (`submitScore`).

## Evidence index
- All strings extracted from `lib/arm64-v8a/libmain.so` rodata via `rea search ... --kind strings`. Full list: `STRINGS.md`.
- Function-level pseudocode not yet retrieved: Ghidra xrefs from string addresses returned empty in this environment, so candidate functions cannot be auto-traced. Next: open the binary in Ghidra GUI and trace references manually, or run decompile-all and grep pseudocode for these strings.