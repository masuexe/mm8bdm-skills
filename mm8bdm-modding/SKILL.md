---
name: mm8bdm-modding
description: >-
  Mega Man 8-Bit Deathmatch (MM8BDM v6b/v6c) modding on Zandronum: official wiki tutorials,
  v6c Mod API delta overlay, core_* ACS scripts, ClassBase / BaseMM8BDMWep actors,
  DTADD / BARLIB / ASSTLIB / HUDLIB / HOOKUTIL / WHEELLIB APIs, and PK3 include conventions.
  Use when writing MM8BDM or CBM DECORATE/ACS, CallACS, ACS_NamedExecute, DefineWeapon,
  ClassBase, Assist displays, or when the user mentions MM8BDM, 8BDM, v6c, core_,
  CustWepClassBase, BARLIB, or WHEELLIB.
---

# MM8BDM Modding

Author MM8BDM-compatible DECORATE and ACS. Prefer existing `core_*` scripts and official base actors over inventing GZDoom/ZScript APIs.

Read the relevant [bundled references](references/) for the target version. The wiki exporter is only needed when refreshing the snapshots.

## Authority order

1. Zandronum engine / ACC — can this language construct exist?
2. The base package in the active launch profile and any later overrides. Both v6b and v6c define `PLN_TID 1000`. For an unlabeled stock tree, check `LOADACS.txt` and `DTADD.acs`. v6c loads `UIWEPBAR` and declares seven parameters for `DefineAssistItem`. v6b declares six.
3. Hand-maintained overlay & guides: [references/v6c-delta.md](references/v6c-delta.md) (overrides conflicting v6b wiki snapshots when targeting **v6c**), [references/rage-rune-psprite.md](references/rage-rune-psprite.md), and [references/weapon-release-checklist.md](references/weapon-release-checklist.md)
4. This skill's vendored wiki snapshots in `references/` (currently a **v6b-era baseline** — cross-check `v6c-delta.md` and workspace v6c sources before relying on old `ASSTLIB`, `DTADD`, `BARLIB`, `ClassBase2`, or `DeselectSwap` details)
5. Never treat GZDoom or ZScript wiki as MM8BDM authority

## External research routing

Use external search only when the workspace sources, engine/ACC source, and
bundled references do not settle the question. Search narrowly (prefer a
`site:` query and one relevant source first); do not search every site for
every edit. Treat posts, snippets, and public repositories as leads to verify
against the target Zandronum version, current MM8BDM files, and load order.

| Question | Search first | Use with care |
|----------|--------------|--------------|
| MM8BDM-specific APIs, addon conventions, or project history | [MM8BDM forum](https://mm8bdm.net/forum) | Older threads may target a different MM8BDM release; current files win |
| Zandronum DECORATE/ACS compatibility, multiplayer behavior, or engine-specific workarounds | [Zandronum forum](https://zandronum.com/forum) | Confirm claims against Zandronum/ACC source |
| Generic ACS/DECORATE syntax or examples | [ZDoom Wiki](https://zdoom.org/w/index.php?title=Category:Sample_ACS_functions), then [ZDoom forum](https://forum.zdoom.org/) | Filter out GZDoom/ZScript-only features and re-check Zandronum support |
| Cross-project implementation patterns | GitHub public repositories | Check engine/version, commit age, license, and PK3 load order before reusing code |

## Include layout (mod ACS)

Typical addon ACS trees mirror the base game:

| Path under `acs_source/` | Role |
|--------------------------|------|
| `_includes/common/` | `8BDMDEFS.acs`, `8BDMLIB.acs`, `8BDMEFCT.acs`, … |
| `_includes/mod api/` | Core: `ASSTLIB.acs`, `BARLIB.acs`, `DTADD.acs`, `PICKRPLC.acs`; **v6c additions**: `HUDLIB.acs`, `HOOKUTIL.acs`, `WHEELLIB.acs`, `UIXLIB.acs`, `NODEUTIL.acs`, `CMPSLIB.acs`, `HDMSGPOS.acs` (see [references/v6c-delta.md](references/v6c-delta.md)) |

DECORATE calls named scripts via `ACS_NamedExecute*` / `CallACS("core_…")`. A call by name needs an already loaded library.

- List independently loaded modules in the root `LOADACS` or `LOADACS.txt` using their object lump names. Give new modules unique names of up to eight characters.
- An imported dependency loads through its caller's compiled `LOAD` chunk. Supply its object under `acs/` unless a loaded package already provides it. For example, the v6c header `_imports/8BDT.acs` names `CORE8BDT`, supplied by the base as `acs/CORE8BDT.o`.
- Use the [v6c import notes](references/v6c-delta.md#acs-imports-and-base-objects) for compile interfaces and header compatibility. See **zandronum-modding** for `#libdefine`, map-variable costs and nested imports.

TID constants: prefer `8BDMDEFS.acs` in the loaded base (`PLN_TID` etc.), not third-party TID tables.

Empty `Inventory` subclasses are boolean flags on players — a common MM8BDM pattern.

## Runtime load order

Engine testing policy follows **zandronum-modding**.

**If a launch is already allowed**, preserve this load order:

0. `megagame.wad` as the IWAD
1. Exactly one base-game package whose filename follows the `mm8bdm-vXY` form, such as `mm8bdm-v6a.pk3`, `mm8bdm-v6b.pk3`, or `mm8bdm-v6c.pk3`
2. Base-version patches (only when matching the base version):
   - If the base game is `mm8bdm-v6b.pk3`, load the current v6b miscfixes patch (`8bdm-v6b-miscfixes-v6*.pk3`, e.g. `v6h`) immediately after it
   - If the base game is `mm8bdm-v6c.pk3`, **do NOT** load `8bdm-v6b-miscfixes-*.pk3` or standalone v6b `8bdm-uix-*.pk3` (UIX features are built into v6c and v6b UIX fails to load)
3. Addons and the mod under test

Treat the v6b fixes as mandatory for v6b testing. Prefer the project's tracked smoke profile over a full addon stack. Keep machine-specific absolute paths in the project instructions rather than this skill.

## Task → read these first

Paths are relative to this skill root.

| Task | Read |
|------|------|
| Any v6c mod / v6b → v6c migration | [references/v6c-delta.md](references/v6c-delta.md) **first**, then the matching wiki page below |
| New weapon | [references/interacting-with-systems-c99b6cab/creating-weapons-bf312efa.md](references/interacting-with-systems-c99b6cab/creating-weapons-bf312efa.md), [references/decorate-actor-reference-2fdd3e69/basemm8bdmwep-8cc600ca.md](references/decorate-actor-reference-2fdd3e69/basemm8bdmwep-8cc600ca.md); v6c: check `DeselectSwap+2` and `core_dash*`/`core_fling*` in [references/v6c-delta.md](references/v6c-delta.md); then [defineweapon-6a4db7e0.md](references/interacting-with-systems-c99b6cab/defineweapon-6a4db7e0.md) if registering, and [weapon-release-checklist.md](references/weapon-release-checklist.md) before release |
| Review / test a weapon | Static pass: [references/weapon-release-checklist.md](references/weapon-release-checklist.md), [references/rage-rune-psprite.md](references/rage-rune-psprite.md), [references/v6c-delta.md](references/v6c-delta.md) (for v6c), and **zandronum-modding** `references/decorate-gotchas.md`. |
| Custom / CBM weapon | [references/additional-guides-7149f7a8/custom-weapons-with-cbm-d7343e16.md](references/additional-guides-7149f7a8/custom-weapons-with-cbm-d7343e16.md), [basemm8bdmcustwep-d23769c5.md](references/decorate-actor-reference-2fdd3e69/basemm8bdmcustwep-d23769c5.md) |
| New player class | [references/interacting-with-systems-c99b6cab/creating-classes-5863e4dc.md](references/interacting-with-systems-c99b6cab/creating-classes-5863e4dc.md), [classbase-c7f9de44.md](references/decorate-actor-reference-2fdd3e69/classbase-c7f9de44.md) (v6c: `ClassBaseSlot100` in [v6c-delta.md](references/v6c-delta.md)); CBM: [custom-classes-with-cbm-2196ad22.md](references/additional-guides-7149f7a8/custom-classes-with-cbm-2196ad22.md) |
| Call existing ACS | [references/acs-script-reference-cf6aec3f/README.md](references/acs-script-reference-cf6aec3f/README.md) then the matching `core*.md` page (signature, params, caveats); for v6c hooks/movement wrappers also check [references/v6c-delta.md](references/v6c-delta.md) |
| HUD / ammo bars / wheels | [references/v6c-delta.md](references/v6c-delta.md) (v6c `BARLIB` / `HUDLIB` / `WHEELLIB` / `UIXLIB`), plus BARLIB pages under [references/interacting-with-systems-c99b6cab/](references/interacting-with-systems-c99b6cab/). Coords are ACS **fixed**; `int + 0.1` does not promote — see **zandronum-modding** `references/acs-gotchas.md` |
| Assist display / hooks | **v6c**: [references/v6c-delta.md](references/v6c-delta.md) (`ASSTLIB` rewritten + `HOOKUTIL` / `DTADD_HF_*`); **v6b**: ASSTLIB & Hook Functions pages under [references/interacting-with-systems-c99b6cab/](references/interacting-with-systems-c99b6cab/) |
| Projectiles / FX bases | [references/decorate-actor-reference-2fdd3e69/README.md](references/decorate-actor-reference-2fdd3e69/README.md); for v6c `+USESPAWNEVENTSCRIPT` / visual FX net traffic see [references/v6c-delta.md](references/v6c-delta.md) |
| First DECORATE / ACS tutorial | [decorate-the-world-57ad7756.md](references/starting-guides-77c9d72f/decorate-the-world-57ad7756.md), [hello-acs-447542af.md](references/starting-guides-77c9d72f/hello-acs-447542af.md). The tutorial uses a standalone library. For imported dependencies see [Include layout](#include-layout-mod-acs). |
| Mapping specials | [references/mapping-reference-3fe89cb4/README.md](references/mapping-reference-3fe89cb4/README.md) |
| Rage / double fire speed timing | [references/rage-rune-psprite.md](references/rage-rune-psprite.md) |

## Hand-maintained references

| Topic | File |
|-------|------|
| MM8BDM v6c delta & new Mod APIs (overrides v6b wiki) | [references/v6c-delta.md](references/v6c-delta.md) |
| Weapon review and regression testing | [references/weapon-release-checklist.md](references/weapon-release-checklist.md) |
| Rage rune psprite timing | [references/rage-rune-psprite.md](references/rage-rune-psprite.md) |

## Reference index (vendored wiki)

| Section | Directory |
|---------|-----------|
| Starting Guides | [references/starting-guides-77c9d72f/](references/starting-guides-77c9d72f/) |
| Interacting with Systems | [references/interacting-with-systems-c99b6cab/](references/interacting-with-systems-c99b6cab/) |
| ACS Script Reference | [references/acs-script-reference-cf6aec3f/](references/acs-script-reference-cf6aec3f/) |
| Decorate Actor Reference | [references/decorate-actor-reference-2fdd3e69/](references/decorate-actor-reference-2fdd3e69/) |
| Mapping Reference | [references/mapping-reference-3fe89cb4/](references/mapping-reference-3fe89cb4/) |
| Additional Guides | [references/additional-guides-7149f7a8/](references/additional-guides-7149f7a8/) |

Player-facing wiki pages (install, online play, FAQ, maps list) are **not** bundled.

## Engine language traps

For empty `{}`, `CheckInventory` in DECORATE, 0-tic loops, Spawn dummy frames, lump 8-char names, no-ZScript rules, `A_Jump*` online desync, `CustomInventory` / `CLIENTSIDEONLY` net rules, **ACS int vs fixed / HudMessage vs SBARINFO coords**, and **case sensitivity** (names mostly insensitive; ACS string contents sensitive), use the **zandronum-modding** skill (`references/acs-gotchas.md`, `references/case-sensitivity.md`).

## Maintainers: refresh wiki snapshot

```bash
node scripts/sync-wiki.mjs [path-to-english-wiki-output]
```

Fingerprint (no fixed folder names): directory containing `acs-script-reference-cf6aec3f/README.md` with the English phrase `This page serves as a list of all the useful scripts`, plus `decorate-actor-reference-2fdd3e69/classbase-c7f9de44.md`. Optional: `MM8BDM_WIKI`. See [scripts/sync-wiki.mjs](scripts/sync-wiki.mjs).
