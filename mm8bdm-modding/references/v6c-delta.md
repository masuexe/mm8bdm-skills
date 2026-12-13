# MM8BDM v6c Delta & Mod API Overlay

Source-derived reference for **MM8BDM v6c** (`mm8bdm-v6c.pk3`) covering breaking changes and newly added Mod APIs that are **not yet reflected** in the vendored v6b-era official Notion Wiki snapshots under this skill's `references/` folders.

> **Precedence**: When authoring or migrating a mod for **MM8BDM v6c**, this file overrides conflicting signatures or conventions in the vendored wiki snapshots. Always verify exact details against the target workspace's `mm8bdm-v6c` source tree when available. Once upstream wiki pages are updated and synced via `scripts/sync-wiki.mjs`, covered sections here can be retired.

---

## 1. Runtime load order & built-in UI libraries

v6c integrates UIX features directly into the base game (`LOADACS`):

- **Built-in UI libraries**: `UICOMMON`, `UIMENU`, `UIWEPBAR`, `UIMGFEED`, `UITEAMIT`, `UIWHLBAS`, `UIINVWHL`, `UIASTBAR`.
- **Do NOT load v6b fixes or standalone UIX on v6c**:
  - Do not load `8bdm-v6b-miscfixes-*.pk3` on top of `mm8bdm-v6c.pk3`.
  - Do not load standalone v6b `8bdm-uix-v3bh.pk3` on v6c (its DECORATE root targets v6b actors and fails to load).

### ACS imports and base objects

Check both the source tree and the final PK3. A source filename can differ from the object lump used at runtime.

| v6c source under `acs_source/` | Object supplied by the base | How it loads |
|---|---|---|
| `_imports/8BDT.acs` | `acs/CORE8BDT.o` | The import declares `#library "CORE8BDT"`. Stock consumers such as `WEPACS` import it. The base `LOADACS.txt` omits it. |
| `corescripts/systems/ui/UICOMMON.acs` | `acs/UICOMMON.o` | The base lists `UICOMMON` in `LOADACS.txt`. ACC records the first eight characters of the stock `#library "UICOMMON.acs"` declaration in imports. |

Keep compile interfaces on ACC's search path. Exclude them from automatic compilation and check the archive for accidental replacements of either object. Only ship a replacement when intentionally overriding the base implementation. For new libraries, use the same short name in `#library` and the object basename.

- Check ACC's include search order separately from PK3 load order. Stock `UITEAMIT.acs` imports `8BDT.acs` before `UICOMMON.acs` so that `MAX_WEAPONS_GLOBAL_LIMIT` is available for array dimensions. ACC skips nested imports while parsing a library interface.
- If ACC reports a constant-expression error at `APROP_RejumpDelay` in stock `8BDT.acs`, check the `zdefs.acs` included by `zcommon.acs`. Some header sets lack that property. Prefer headers matching the target engine. For an older header set, verify the property in the target engine's `p_acs.h` and `p_acs.cpp` before supplying a compatibility constant. The checked Zandronum tree uses `150`. Define it once before the import only when the headers omit it.

---

## 2. Breaking changes vs v6b wiki snapshots

### `ASSTLIB.acs` rewritten (old helpers moved to `LEGACY` / `HUDLIB`)

The v6b wiki documents `AssistDisplayBar_On`, `AssistDisplayBar_HUDMode`, `BasicImageDisplay`, `DrawBasicBarAndNumber`, `Get_And_Inc_AssistBarCount`, `Get_AssistDisplayBar_X/Y`, and `Get_And_Inc_AssistDisplayID`.

In **v6c**, `_includes/mod api/ASSTLIB.acs` replaces those with a slot-ID assist-bar API (backed by `UIASTBAR`):

```acs
int id = GetAssistBarID();
SetAssistBarGraphic(id, "ICON");
SetAssistBarGraphicOffset(id, x, y);
SetAssistBarGraphicScale(id, scale);
SetAssistBarBarAmount(id, currentAmt, maxAmt);
SetAssistBarBarNumber(id, number);
SetAssistBarBarColor(id, cyan, blue);          // or SetAssistBarBarColorGlow(id, cyan, blue, black)
SetAssistBarBarGraphics(id, vertBar, horiBar);
SetAssistBarCallbackScript(id, scriptName);
int secs = ASSTLIB_TicsToSeconds(tics);
```

For general HUD image/string/number drawing previously done via `BasicImageDisplay`, use `_includes/mod api/HUDLIB.acs`.

### `DTADD.acs` protocol, changed signatures, and new registration helpers

- **Versioned registration**. v6c `DTADD.acs` calls `SetDTADDVersion(1)` and writes `_8bdm_*` CVars before invoking `core_Define*_S`. The stock `core_DefineAssistItem_S` handler also accepts legacy version 0 and sets its Party Ball weight to zero. When overriding `DTADDR` or `CORE8BDT`, check the registration headers, handlers and table layout together.
- **`DefineAssistItem` now takes 7 arguments** (was 6 in v6b; added `itemPartyBallWeight`):
  ```acs
  DefineAssistItem(itemTag, itemActor, itemIcon, itemAmount, itemGroup, itemMap, itemPartyBallWeight)
  ```
  Pass `0` to skip Party Ball registration for this call. A positive weight registers the item if the server permits it. A separate `DefinePartyBallItem` call can still register it.
  New item groups include `DTADD_GRP_BUFF` (3), `DTADD_GRP_GIFT` (4), `DTADD_GRP_ATTACK` (5), `DTADD_GRP_ESCAPE` (6), `DTADD_GRP_HEAL` (7), `DTADD_GRP_RELOAD` (8), `DTADD_GRP_FULLRESTORE` (9), `DTADD_GRP_PASSIVE` (10), `DTADD_GRP_INNATE` (11).
- **New `DTADD.acs` registration functions**:
  - `InitializeDataForClients(callee)`
  - `DefineNoAmmoWeapon(...)`, `DefineClassWeapon(...)`, `DefineNoAmmoClassWeapon(...)`, `DefineDoubleAmmoClassWeapon(...)`
  - `DefineClassItem(tag, actor, icon, amount, group)`, `DefineInnateClassItem(tag, actor, icon)`
  - `DefinePartyBallItem(actor, weight)`
  - `DefineModMenu(menuName)`
  - `DefineHookFunction(type, name, priority)` / `DefineCustomHookFunction(type, name, priority)` (replaces legacy `AddSpawnFunc` / `AddArtifactPickupFunc` / `DefineAssistDisplay`, which are now marked `Legacy! Do not use!` in `DTADD.acs`).
- **New `DTADD_CAPROP_*` constants (64–73)**: `AirJumpZ`, `WallJumpZ`, `Hitstopfactor`, `FlingFactor`, `DashFactor`, `HealFactor`, `ReloadFactor`, `AmmoCarryFactor`, `StaticDamageFactor`, `WallJumpThrust`.
- **New `DTADD_HF_*` hook families (0–48)**: weapon/item/projectile spawn (`HF_PROJ`, `HF_PROJCLIENT`), jump lifecycle (`HF_JUMP_NONSPECIFIC/PRESSED/HELD/RELEASED/IDLE`), damage (`HF_ACTOR_DAMAGED*`), heal (`HF_HEAL_*`), ammo (`HF_AMMO_*`), movement (`HF_HITSTOP*`, `HF_FLING*`, `HF_DASH*`), UI tick (`HF_UI_TICK_PLAYER`, `HF_UI_TICK_ALWAYS`), domination (`HF_DOMINATION_*`), and weapon swap (`HF_WEP_SELECTED`, `HF_WEP_DESELECTED`).
- **Team color palette expanded to 4 columns**: `DTADD_COLOR_LIGHTER` (1), `DTADD_COLOR_SECONDARY` (2), `DTADD_COLOR_PRIMARY` (3), `DTADD_COLOR_DARK` (4).

### `BARLIB.acs` additions & 3×1000 custom bar slots

v6c expands custom bar slots from 256 to **1000 per family** (shared, vertical, horizontal) and adds:

- `DrawVerticalCustomBar(slot, amount, capacity)` and `DrawHorizontalCustomBar(slot, amount, capacity)` use separate families. `RemoveCustomBar(slot)` only clears the shared `CustSbarSlotFlag`. The orientation-specific flags have their own cleanup in `BARCLEAR.acs`. Use slot indices 0–999.
- `SetAmmoNumberOffset(offset)`
- Built-in arsenal bar hooks: `SetArsenalBarColor[Glow]`, `SetDarkenedArsenalBar`, `SetArsenalBarGraphics`, and the `SetArsenalBar2*` counterparts.

### `BaseMM8BDMWep` `DeselectSwap` offset shift (`+1` → `+2`)

In v6c `actors/inventory/baseweapon.txt`, `DeselectSwap` inserts a hook frame before the health check:

```cpp
DeselectSwap:
    "----" "#" 0 ACS_NamedExecuteWithResult("core_callwepdeselecthooks")   // +0
    "----" "#" 0 A_JumpIfHealthLower(1, "DeselectDeath")                   // +1
    "----" "######################" 0 A_Lower                              // +2
    "----" "#" 1 A_Lower
    Goto DeselectSwap+2
DeselectDeath:
    "----" "#" 0 A_GunFlash("NoFlash", GFF_NOEXTCHANGE)
    "----" "#" 1 A_SetTics(1 - !CallACS("core_isNetworkGame"))
    goto DeselectSwap+2
```

**Trap**: Any v6b weapon overriding `DeselectDeath` with `goto DeselectSwap+1` will loop back into `A_JumpIfHealthLower(1, "DeselectDeath")` when dead, causing an offline 0-tic infinite loop and native stack-overflow crash. Update `DeselectDeath` overrides to **`goto DeselectSwap+2`**.

### `ClassBase2` extension slot chain (`Slot50` → `Slot100`)

In v6c `actors/player/classbase/root/classbase2_custompain.txt`, `ClassBase2` inherits **`ClassBaseSlot100`** (expanded from `ClassBaseSlot50` in v6b). Mods overriding `classbase2_custompain.txt` must terminate at `ClassBaseSlot100` so slots 51–100 are not disconnected.

### Movement & jump systems (`COREJUMP`, `FOOTCHEC`, `core_dash*` / `core_fling*`)

- **Jump hooks**: `JUMPCANC.acs` dispatches `DTADD_HF_JUMP_*` hooks (`COREJUMP.acs` registers stock wall jump, adaptor, jet, boost, and air jump callbacks). Register custom jump abilities via `DefineHookFunction` rather than shadowing `JUMPCANC`.
- **Footing / ceiling / wall checks (`FOOTCHEC.acs`)**:
  - `core_CheckFooting(int offs)` and `core_CheckFooting_ThruPlayer(int offs)` now accept a signed offset parameter.
  - Added `core_CheckCeiling`, `core_CheckCeiling_ThruPlayer`, `core_CheckFooting_custom`, `core_CheckCeiling_custom`, `core_checkwall(ang)`, `core_checkwall_custom(ang, proj1, proj2)`.
- **Dash / Fling AProp movement wrappers (`ACTRUTIL.acs`)**:
  Weapons whose recoil/dash/fling impulses should respect v6c's `CAPROP_DashFactor` / `CAPROP_FlingFactor` and movement hooks call ACS wrappers selectively instead of bare DECORATE actions:
  - `core_dashrecoil(val, flags)` / `core_flingrecoil(val, flags)` (instead of `A_Recoil`)
  - `core_dashchangevelocity(vx, vy, vz, flags)` / `core_flingchangevelocity(...)` (instead of `A_ChangeVelocity`)
  - `core_dashthrustthingz(tid, force, flags, setadd)` / `core_flingthrustthingz(...)` (instead of `ThrustThingZ`)
  - `core_dashthrustthing(angle, force, flags, tid)` / `core_flingthrustthing(...)` (instead of `ThrustThing`)
  - `core_dashVal`, `core_flingVal`, `core_hitStopVal` for querying scaled values.

### High-rate projectiles & `+USESPAWNEVENTSCRIPT` traffic amplification in v6c

In v6c `actors/basicactors.txt`, `BasicProjectile` and `BasicExplosion` inherit `ProjSpawnFuncActor`. `BasicFastProjectile` inherits `ProjSpawnFuncActorFast`. Both parents set `+USESPAWNEVENTSCRIPT`. Check the `DTADD_HF_PROJ` registrations in `COREHOOK.acs` before removing hooks that handle node lists, static damage factors or counter-attacker checks.

- **Pure visual trails / beams / FX**: Inherit `BasicGraphicEffect` (`+CLIENTSIDEONLY +NOINTERACTION`), and override `Spawn:` directly (skipping `MM8BDMProjSpawnFuncClient`) when the FX does not need client-side projectile hooks. Never inherit `BasicProjectile` for pure visual trails.
- **High-rate invisible damage helpers** that do not need projectile spawn hooks: strip `-USESPAWNEVENTSCRIPT` (matching `BasicACSDamager`), while keeping them networked (no `+SERVERSIDEONLY`) if their custom `Obituary` is needed online. See **zandronum-modding** `references/decorate-gotchas.md`.

---

## 3. New v6c `_includes/mod api/` headers (Quick Index)

Check the local `mm8bdm-v6c/acs_source/_includes/mod api/` headers for exact parameter lists and constants before implementing:

| Header | Role | Key entry points |
|--------|------|------------------|
| `HUDLIB.acs` | General HudMessage drawing (vertical/horizontal HUD aware) | `UniqueHudMessageID`, `GetHUDMode`, `DrawImage[Ex]`, `DrawString[Ex]`, `DrawNumber[Ex]`, `DrawFixed[Ex]` |
| `HOOKUTIL.acs` | Read/write event results and pointers inside v6c hooks | `DamageHook_*`, `HealCheckHook_*`, `HealHook_*`, `HealSuccessHook_*`, `AmmoChooseHook_*`, `AmmoCheckHook_*`, `AmmoHook_*`, `AmmoSuccessHook_*`, `DashHook_*`, `FlingHook_*`, `HitStopHook_*` |
| `WHEELLIB.acs` | Native v6c weapon/item wheel framework | `OpenWheel`, `CloseWheel`, `ResetWheel`, `AddWheelSlot`, `AddWheelItem`, `SetWheelDefaultItem`, `GetWheel*` |
| `UIXLIB.acs` | Low-level scaled UI drawing helpers (native UIX layer) | `drawLayeredBar*`, `drawBar`, `displayImage*`, `displayString*`, `displayInteger*`, `getFontPalette` |
| `NODEUTIL.acs` | Actor node-list registration and iteration (`NODELIST`) | `Add[Actor]ToNodeList`, `Remove[Actor]FromNodeList`, `MapOverNodeList[0..4]`, `ExecuteOnNodeList[0..4]`, `NodeExistsInNodeList` |
| `CMPSLIB.acs` | Compass HUD markers (`UICMPASS`) | `GetCompassMarkerID`, `SetCompassMarkerGraphic/Offset/PosByXYZ/PosByTID/Message/Color/Scale/Alpha/DistanceScaled` |
| `HDMSGPOS.acs` | Aspect-ratio / ultrawide-aware HudMessage positioning | `CalculateHudMessageOnPosition`, `GetHudMessageOnPositionXPos/YPos/XSize/YSize` |
