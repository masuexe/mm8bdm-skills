# Zandronum ACS gotchas

Engine-correct ACS for ACC / Zandronum. Prefer these over C / GZDoom / ZScript habits.

ACS has **one** 32-bit cell type. `int`, `bool`, `str`, and `fixed` are the same storage. A decimal literal (`256.1`, `0.1`) is **16.16 fixed** (`value * 65536`). There is **no** automatic promotion when you mix an integer cell with a fixed literal.

ACC lowercases keywords and identifiers before lookup, so `Script`/`script` and `MyVar`/`myvar` are the same. Named scripts and class-name strings are still matched case-insensitively by the engine (`FName`). Quoted string **contents** stay case-sensitive (`"Foo" != "foo"`; use `StrICmp` when needed). Full table: [case-sensitivity.md](case-sensitivity.md).

## `int + 0.1` does **not** become `N.1`

`HudMessage` / BARLIB `AdjustedImageDisplay` take **fixed** HUD coords (`320.1` = pixel 320, alignment bits in the fraction). Writing `slotX[i] + 0.1` looks like “convert int 256 to 256.1”. ACC does **not** promote the left operand.

What actually happens:

| Expression | Bits (approx) | `Log(f:…)` | `Log(i:…)` |
|------------|---------------|------------|------------|
| `256.1` (literal) | `256 << 16 \| 0.1*65536` | `256.1` | `16783769` |
| `256 + 0.1` | integer `256` **plus** the bits of `0.1` (`6554`) | **`0.10`** | `6809` |
| `(256 * 1.0) + 0.1` | same as the literal | `256.1` | `16783769` |

`6809 / 65536 ≈ 0.104` — the icon is drawn on the **left** of a 320-wide HUD, often stacked on other left-edge widgets (`Damage Done`, ammo, stats). Two slots (`256+0.1` and `272+0.1`) land ~0.10 apart in HUD units and **overlap**.

```acs
// WRONG — int cell + fixed literal; HudMessage X ≈ 0.10
int slotX[4] = {256, 272, 288, 305};
xhud = slotX[i] + 0.1;

// CORRECT — force the int into 16.16 first
xhud = (slotX[i] * 1.0) + 0.1;

// ALSO CORRECT — write a fixed literal when the value is constant
AdjustedImageDisplay("ICON", "ICON", id, id2, 256.1, 106.1, 256.1, 106.1);
```

Same trap for `-`, `*`, `/` whenever one operand is an integer HUD/map unit and the other is a `.` literal. Prefer `* 1.0` (or a `.0` literal on the integer side) **before** adding the alignment fraction.

Symptom check: `Log(s:"x=", f:x, s:" raw=", i:x)`. If `f` is `0.10` and `raw` is a few thousand, you mixed types. If `f` is `256.1` and `raw` is ~`16783769`, the cell is already fixed.

## Do not paste SBARINFO `fullscreenoffsets` into `HudMessage`

SBARINFO `statusbar …, fullscreenoffsets`: **negative X is from the right** of the screen (`-64` = 64px in from the right).

`SetHudSize(320, 200, …)` + `HudMessage` / BARLIB: **X=0 is the left**. Copying `-64` into ACS draws **off the left** (or wraps into garbage). Convert:

`hudX = 320 + sbarinfoX` → `-64` becomes `256`.

Then apply the previous rule: pass **`256.1`**, not `256` or `256 + 0.1` without `* 1.0`.

Vertical SBARINFO `+center` stats stay on the **ammo-bar cluster**. Do not “fix” overlap by stretching those Y values (e.g. `128/144/160` instead of `155/163/171`) — that was a wrong response to icons that were actually sitting at X≈0 because of the int+fixed bug.

## `#import` does not export `#define` for local array sizes

`#import "lib.acs"` brings in **functions / scripts**, not preprocessor macros. A `#define CAP 4` in the imported library is **not** visible in the importer. Array sizes in the importer must `#define` the same constant locally (or use a literal). Duplicate the `#define` in both files when both need it.

## Console `puke` takes a script NUMBER; named scripts need `pukename`

`puke <script> [arg1..4]` parses `argv[1]` with `atoi` (engine: `c_cmds.cpp`,
`CCMD(puke)`), and script 0 is reserved. So `puke rz_debug_TeamInfoSlots 8 12`
silently does **nothing** — no error, no log — which looks like a broken script
rather than a wrong command. Use `pukename "<script>" ["always"] [arg1..4]` for
a named script. The same mistake appears in harnesses that type into a dedicated
server's stdin; the engine never complains, so the assertion downstream just
sees an empty log.

## Long ACS loops hit the ~2M-instruction runaway budget

A single script run may execute only about 2,000,000 instructions in one tic.
The engine prints `Runaway script "<name>" terminated` and stops the script
mid-loop (no result value is produced). Per-row lookups that scan the UHDT
definition tables (`FindTeamPresentation`, `UH_PlayerDisplayName`,
`UH_PlayerPortrait`, …) are expensive enough that ~24 rows of a 143-row dump
already trip the limit in a CLIENTSIDE debug script. Yield periodically:

```acs
for (i = 0; i < count; i++) {
  if (i > 0 && i % 8 == 0) {
    Delay(1);
  }
  // ... per-row work
}
```

`Delay` must be inside a `script`, not a function — the engine reports
"using 'delay' inside a function which is not supported".

## ACS globals are per-library; a shared `#include` makes a second copy

Two libraries that both `#include` the same source file each get their **own**
copy of every array/variable in it. `#import` shares functions, not globals
either. So a diagnostic script compiled into `rz_debug` (which includes the
Unholy helper library) reads a `uhsrvkind[]` that the `unholy` library never
writes: it always reports `kind=0`, and the test assertion built on it can
never pass even though the real state is fine. Read shared state from a script
in the library that **owns** it, or export a function from that library instead
of reaching into its globals. The same trap applies to any "debug" or "tool"
library that re-includes a gameplay library.

## Dedicated server: deliver `CLIENTSIDE` scripts with `NamedExecuteClientScript`

Calling `ACS_NamedExecuteAlways("my_client_script", ...)` from a server-side
script does **not** deliver the execution to remote clients on a dedicated
server — it runs locally in offline play and silently never arrives online.

To invoke a `CLIENTSIDE` script for remote players from the server, iterate
connected players (`PlayerInGame(p)` or `PlayerIsSpectator(p)`) and call
`NamedExecuteClientScript("my_client_script", p, arg0, arg1, arg2, arg3)`
(`p_acs.cpp`, `ACSF_NamedExecuteClientScript`).

## Do not send ACS `str` indices as integer args across the network

`NamedExecuteClientScript` transmits raw 32-bit integers only. ACS string pools
are **per-process and garbage-collected**, so a string index produced on the
server resolves to unrelated text (or garbage) on a client.

- Pass strings across the network with `NamedSendNetworkString` (`p_acs.cpp`,
  `ACSF_NamedSendNetworkString`), which sends the string contents rather than
  an index.
- For fixed tables (classes, states, modes), transmit stable integer IDs/enums
  and let each client resolve its own localized text locally. Do not use
  addon-load-order registration indices as network IDs if client/server load
  sets can differ.

## Library map-variable limit (128) and 16-bit local frame limit (65,535)

- **128 map variables per `#library`**: ACC enforces `MAX_MAP_VARIABLES = 128`
  (`acc/common.h`). Splitting huge libraries or packing parallel fields into
  existing arrays is required once a library nears 128 map-scope slots.
- **65,535-cell local frame per script**: Zandronum stores each script's local
  variable count (`SVCT` / `VarCount` in `p_acs.cpp`) in a 16-bit `WORD`. ACC
  can compile a script whose combined local scalars and local arrays exceed
  65,535 cells without error, but the VM truncates the frame size and fails at
  runtime with `"out of bounds access to local variables"`. Keep large buffers
  in map arrays or keep total local array elements well below 65,535.
