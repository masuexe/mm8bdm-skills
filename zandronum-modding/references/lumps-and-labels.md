# Special lumps, state labels, and ACC

## Engine compatibility

Target Zandronum's DECORATE parser and ACC toolchain. Check features against the target build. Its ZDoom and GZDoom ancestry alone cannot establish support.

## Special lump naming

Zandronum identifies special lumps by an **8-character uppercase name derived from the file basename after stripping the last extension**. Extensions are **not** part of the lump identity.

Engine PK3 load path (`FResourceLump::LumpNameSetup`):

1. Take the path segment after the last `/`
2. Strip everything from the **last** `.` onward (no `.` → keep the whole name)
3. Uppercase and truncate to 8 characters → that is the lump `Name` used by `FindLump`

| On disk | Lump `Name` |
|---------|-------------|
| `DECORATE` | `DECORATE` |
| `DECORATE.txt` | `DECORATE` |
| `DECORATE.whatever` | `DECORATE` |
| `LOADACS.txt` | `LOADACS` |
| `loadacs` | `LOADACS` |

Implications:

- Never require an exact full filename when matching special lumps. Strip the last extension, compare case-insensitively (first 8 chars).
- Real mods commonly use `*.txt` (`LOADACS.txt`, `DECORATE.txt`, `MAPINFO.txt`). Bare-name-only matching is wrong.
- Root-directory lumps enter the global namespace. Files under unmapped dirs (e.g. `actors/`) are **not** found via `FindLump("DECORATE")`; they are usually pulled in via `#include` with a full path.
- Editor language associations (`.dec`, `.acs`) do **not** change how the engine names lumps.

## Loading compiled libraries

1. Put the compiled object in the PK3's `acs/` namespace. Choose a unique basename of up to eight characters for each new library. Use the same name in `#library` so imports resolve. Check the entire load order for clashes, including older long names that share the first eight characters.
2. List startup modules by bare object lump name in a root `LOADACS` or `LOADACS.txt`. A call to a named script alone cannot load its module.
3. For an imported dependency, ACC's `PC_AddImport` in `pcode.c` copies up to eight characters of the imported source's `#library` name into the caller's `LOAD` chunk. Zandronum loads that object when it loads the caller. A dependency reachable this way can stay out of `LOADACS`. The engine reuses a previously loaded lump.

For example, an addon with `acs/SKREAD.o` importing `acs/SKCOUNT.o` can list just `SKREAD` in `LOADACS`. Both objects must be available. When the base game provides a library, keep local interface stubs out of the PK3 to avoid shadowing it.

See `FBehavior::StaticLoadDefaultModules`, `StaticLoadModule` and `LOAD` processing in `p_acs.cpp`, plus `FWadCollection::CheckNumForName` in `w_wad.cpp`. Use bare names in import identities and load lists. A long name containing `/` or `.` can fail lookup before truncation.

## ACC and ACS extensions

ACC does **not** require `.acs` if the caller already passes a name with an extension (`MS_SuggestFileExt` only appends `.acs` when there is no `.`). `#include` paths are similarly free-form. Prefer matching sources by library / `#library` name and path.

On Linux, ACC derives its program include directory from `argv[0]` via `realpath` (`acc.c` and `TK_AddProgramIncludePath` in `token.c`). A bare `acc` found through `PATH` can miss headers installed beside the executable. In Bash, use `"$(command -v acc)" source.acs output.o` for that layout. If the headers live elsewhere, add `-i /path/to/headers`. Keep project include directories in the order needed for overrides.

See [ACS types and imports](acs-gotchas.md) for fixed-point arithmetic, `#libdefine` and map-variable ownership.

## DECORATE state labels (engine string rules)

Source of truth: Zandronum `thingdef_states.cpp` (`ParseStateString`), `p_states.cpp`, `sc_man_scanner.re` (DECORATE **CMode**), `thingdef_parse.cpp` (state args `'L'`/`'l'`).

### How a label path is built

`ParseStateString`:

1. `MustGetString()` → one **segment**
2. Optional `::` + another string → `ClassOrSuper::Segment` (class-scoped goto)
3. Zero or more `.` + string → append segments (`Flash.AnimA`)

`MakeStateNameList` / `FindStateByString` split on `.` only (also remaps legacy names like `XDeath` → `Death.Extreme`).

### Unquoted segments (label lines and `goto`)

DECORATE uses `FScanner` with **CMode**. Among printable ASCII, an unquoted label **segment** may only contain:

| Allowed | Notes |
|---------|--------|
| `A–Z` `a–z` | Letters (case-insensitive at lookup; see [case-sensitivity.md](case-sensitivity.md)) |
| `0–9` | Digits; a segment **may start with a digit** |
| `_` | Underscore |
| `'` | Apostrophe |

**Not** allowed: space, `"`, and punctuation in the CMode stop set (including `-`, `$`, `#`, etc.).

Also do **not** use state control keywords as label names (`Loop`, `Wait`, `Stop`, `Fail`, `Goto` — case-insensitive). That yields `Sprite names must be exactly 4 characters` (see [decorate-gotchas.md](decorate-gotchas.md)).

Separators (not part of a segment):

| Token | Role |
|-------|------|
| `.` | Child / dotted path (`Flash.AnimA`) |
| `::` | Class scope (`Super::See`) |
| `:` | Ends a label definition (`Flash:`) |
| `+` number | Goto offset (`goto See+1`) |

### Quoted state arguments

Action params typed as state use `MustGetToken(TK_StringConst)` — the name **must** be in `"..."`. Inside quotes, characters illegal in unquoted segments are allowed (rare). Empty string / `"None"` / `"*"` have special meanings for some call sites.

### Dotted labels and aliases

Write `Flash.AnimA:` to define that child. Consecutive labels `Flash:` and `AnimA:` create two separate names for the same next state. The parser calls `FStateDefinitions::AddStateLabel` independently for each at the current state index.

Unquoted segment regex (printable ASCII):

```text
[A-Za-z0-9_']+(?:\.[A-Za-z0-9_']+)*
```

Do **not** require a leading letter. Do **not** treat `-` / `$` as part of unquoted labels.
