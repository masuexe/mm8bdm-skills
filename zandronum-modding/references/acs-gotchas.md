# Zandronum ACS gotchas

Engine-correct ACS for ACC / Zandronum. Prefer these over C / GZDoom / ZScript habits.

Zandronum ACC uses 32-bit cells for `int`, `bool` and `str`. Store **16.16 fixed-point** values in `int` cells. A decimal literal like `0.1` encodes a scaled integer. ACC does not promote the other operand to fixed point.

ACC lowercases keywords and identifiers before lookup, so `Script`/`script` and `MyVar`/`myvar` are the same. Named scripts and class-name strings are still matched case-insensitively by the engine (`FName`). Quoted string **contents** stay case-sensitive (`"Foo" != "foo"`; use `StrICmp` when needed). Full table: [case-sensitivity.md](case-sensitivity.md).

## `int + 0.1` does **not** become `N.1`

`HudMessage` and MM8BDM v6c's `DrawImage` in `HUDLIB.acs` take **fixed** HUD coordinates. With a virtual HUD size, the integer part selects the pixel and the fraction controls alignment.

What actually happens:

| Expression | Bits (approx) | `Log(f:…)` | `Log(i:…)` |
|------------|---------------|------------|------------|
| `256.1` (literal) | `256 << 16 \| 0.1*65536` | `256.1` | `16783769` |
| `256 + 0.1` | integer `256` plus the truncated literal `6553` | **`0.10`** | `6809` |
| `(256 * 1.0) + 0.1` | same as the literal | `256.1` | `16783769` |

`6809 / 65536 ≈ 0.104` puts the icon at the left edge of a 320-wide HUD. The positions `256 + 0.1` and `272 + 0.1` differ by only `16 / 65536` HUD units, so the icons overlap.

```acs
// WRONG — int cell + fixed literal; HudMessage X ≈ 0.10
int slotX[4] = {256, 272, 288, 305};
xhud = slotX[i] + 0.1;

// CORRECT — force the int into 16.16 first
xhud = (slotX[i] * 1.0) + 0.1;

// ALSO CORRECT — write a fixed literal when the value is constant
// MM8BDM v6c, with HUDLIB.acs included
DrawImage("ICON", "ICON", id, id2, 256.1, 106.1, 256.1, 106.1);
```

Scale integer coordinates by `1.0` before adding or subtracting a fixed offset. For multiplication or division of two fixed-point values, use `FixedMul` or `FixedDiv`.

Symptom check: `Log(s:"x=", f:x, s:" raw=", i:x)`. If `f` is `0.10` and `raw` is a few thousand, you mixed types. If `f` is `256.1` and `raw` is ~`16783769`, the cell is already fixed.

## Do not paste SBARINFO `fullscreenoffsets` into `HudMessage`

SBARINFO `statusbar …, fullscreenoffsets`: **negative X is from the right** of the screen (`-64` = 64px in from the right).

`SetHudSize(320, 200, …)` + `HudMessage` / BARLIB: **X=0 is the left**. Copying `-64` into ACS draws **off the left** (or wraps into garbage). Convert:

`hudX = 320 + sbarinfoX` → `-64` becomes `256`.

Then apply the previous rule: pass **`256.1`**, not `256` or `256 + 0.1` without `* 1.0`.

Vertical SBARINFO `+center` stats stay on the **ammo-bar cluster**. Do not “fix” overlap by stretching those Y values (e.g. `128/144/160` instead of `155/163/171`) — that was a wrong response to icons that were actually sitting at X≈0 because of the int+fixed bug.

## Imports, constants and shared map state

| Source construct | Effect in the caller |
|---|---|
| `#include "part.acs"` | ACC compiles the fragment into the current module. Ordinary map variables and arrays in the fragment have separate storage in each module that includes it. |
| `#import "counts.acs"` | ACC reads the library interface. A direct reference to an exported map scalar or array uses the owner's storage and costs one caller map slot per distinct symbol. Repeated reads and array elements reuse that slot. |
| `#define CAP 4` in the imported file | The constant expires when ACC finishes parsing that import. |
| `#libdefine CAP 4` in the imported file | A direct importer can use `CAP`, including in array dimensions. Use a distinct public name to avoid collisions. |

While reading an import, ACC skips nested `#include` and `#import` directives. Import the dependencies whose symbols the caller uses directly. If an exported declaration depends on a shared header, include that header before importing the library. Keep public constants in the direct interface or in a shared header included by each compilation unit.

For example, compile this owner as `acs/SKCOUNT.o`.

```acs
// counts.acs
#library "SKCOUNT"
#libdefine SK_CAP 4
int skValue;
int skRows[SK_CAP];
function int ReadSlot(int n) {
    return skRows[n] + skValue;
}
```

This caller uses no map slots. Replacing the function call with `skRows[SK_CAP - 1] + skValue` uses two.

```acs
// reader.acs
#library "SKREAD"
#import "counts.acs"
function int ReadLast(void) {
    return ReadSlot(SK_CAP - 1);
}
```

Use functions when the owner should control writes or the caller is close to 128 slots. Compare ACC's map-variable counts. The relevant compiler code is in `parse.c` (`OuterDefine`, `OuterInclude`, `OuterImport`) and `symbol.c` (`SY_FindGlobal`). Zandronum's `p_acs.cpp` links `MIMP` scalars and `AIMP` arrays by name and checks array size. This sharing is local to one VM. The server and each client still have separate state. See [loading compiled libraries](lumps-and-labels.md#loading-compiled-libraries).

## Console `puke` takes a script NUMBER; named scripts need `pukename`

`puke <script> [arg1..4]` parses `argv[1]` with `atoi` (engine: `c_cmds.cpp`,
`CCMD(puke)`), and script 0 is reserved. So `puke rz_debug_TeamInfoSlots 8 12`
silently does **nothing** — no error, no log — which looks like a broken script
rather than a wrong command. Use `pukename "<script>" ["always"] [arg1..4]` for
a named script. The same mistake appears in harnesses that type into a dedicated
server's stdin; the engine never complains, so the assertion downstream just
sees an empty log.

## Long ACS loops hit the ~2M-instruction runaway budget

In `p_acs.cpp`, `DLevelScript::RunScript` terminates an ordinary script after
2,000,000 instructions in one uninterrupted run. Nested scans and repeated
random draws can exhaust the budget even for small tables. Keep synchronous
`ACS_NamedExecuteWithResult` handlers bounded. For live diagnostics, check
invariants without consuming gameplay RNG. Run large sampling tests offline.

For an asynchronous dump that can span tics, yield periodically.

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

## Dedicated servers and CLIENTSIDE delivery

Connect a real client before waiting for an `OPEN` probe. An empty dedicated
server skips `P_Ticker` in `g_game.cpp`. A bot alone leaves
`SERVER_CalcNumConnectedClients()` at zero. Wait for a fresh client snapshot
after changing maps. When sending console commands through stdin, wait for
each acknowledgement before sending the next line.

Choose the delivery path for a loaded `CLIENTSIDE` receiver according to its audience.

- **One viewer or a filtered group.** Call `NamedExecuteClientScript("receiver", p, a, b, c, d)` once per authorized client. This carries up to four integers. Preserve per-viewer filters, including the project's spectator rules.
- **All connected clients.** On the checked Zandronum 3.3-alpha build, `ACS_NamedExecuteAlways("receiver", 0, a, b, c)` broadcasts up to three integers. The named call in `p_acs.cpp` dispatches to `LS_ACS_ExecuteAlways` in `p_lnspec.cpp`. Verify this path on the target build. Re-send current state to late joiners as needed.

Verify the intended recipient and a second client. Separate deliveries can arrive in a different order. Use sequence numbers for updates that must agree.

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
