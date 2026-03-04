# fVDI Codebase Walkthrough

fVDI is a Virtual Device Interface (VDI) replacement and extension for Atari
computers running TOS or MiNT. It intercepts VDI calls from applications,
implements drawing primitives, manages fonts, and delegates hardware-specific
operations to pluggable device drivers. The codebase is written in a mix of C
and Motorola 68000 assembly, targeting the `m68k-atari-mint` toolchain.

---

## Repository Layout

```
fvdi/
├── README.md              # Build instructions
└── fvdi/                  # All source code lives here
    ├── Makefile           # Top-level build orchestration
    ├── CONFIGVARS         # Shared compiler/linker flags
    ├── DEPENDENCIES       # Generated dependency rules
    ├── docs/              # User-facing documentation and sample config
    ├── engine/            # The VDI engine (core binary: fvdi_gnu.prg)
    ├── drivers/           # Hardware device drivers (.sys files)
    │   ├── common/        # Shared driver utility code
    │   ├── include/       # Driver-specific headers and macros
    │   ├── 16_bit/        # 16-bit chunky-colour driver
    │   ├── bitplane/      # Classic Atari bitplane driver
    │   ├── aranym/        # ARAnyM emulator NatFeat driver
    │   ├── saga/          # SAGA graphics chip driver
    │   ├── uaegfx/        # UAE emulator graphics driver
    │   ├── firebee/       # FireBee hardware driver
    │   └── radeon/        # ATI Radeon driver
    ├── modules/           # Optional loadable modules
    │   ├── ft2/           # FreeType2 scalable-font module
    │   └── include/       # Shared C standard-library shims
    ├── include/           # Shared headers (structs, macros, OS bindings)
    └── utility/           # Build-time tools
        ├── conv2gas/      # DevPac-to-GAS assembler converter
        ├── structer/      # C-struct-to-assembly-offsets generator
        ├── acc/           # Optional desk accessory
        └── profiler/      # Profiling helper
```

---

## Build System

The build is driven by `make` from the `fvdi/` subdirectory:

```sh
make CPU=<target>
make CPU=<target> DESTDIR=<path> install
```

`CPU` selects the m68k variant (`000`, `020`, `v4e` for ColdFire, etc.).

**`fvdi/Makefile`** (top level) iterates `SUBDIRS` in order:

1. `utility/conv2gas` — builds the DevPac→GAS assembler converter
2. `utility/structer` — builds `structer`, which reads `include/fvdi.h` and
   emits `include/types.inc`, the assembly-language view of all C structs
3. `modules/ft2` — optionally builds `libft2.a` (requires a FreeType source
   tree symlinked at `modules/ft2/freetype`)
4. `engine` — builds the main binary `fvdi_gnu.prg`
5. `drivers` — builds each driver `.sys` file

Shared compiler flags live in **`fvdi/CONFIGVARS`**.

**`engine/Makefile`** lists every `.s` (assembly) and `.c` (C) source that
goes into the engine binary, handles the DevPac→GAS conversion step, links
with `libft2.a` when FreeType is available, and installs the final binary as
`$(DESTDIR)/auto/fvdi.prg`.

---

## Central Headers

### `include/fvdi.h` — Core Data Structures

Every engine source file and every device driver includes this header. It
defines the fundamental types that wire the whole system together:

| Type | Assembly alias | Purpose |
|---|---|---|
| `Virtual` (`struct vwk_`) | `vwk` | Per-handle drawing state (font, colour, line/fill/text attributes, clip rect) |
| `Workstation` (`struct wk_`) | `wk` | Physical-device state: screen geometry, palette, mouse, VDI function dispatch table |
| `Driver` | `driver` | A loaded device driver (extends `Module` with `opnwk`/`clswk`) |
| `Module` | — | Loadable code unit with `initialize`, `setup`, `shutdown` hooks |
| `Fontheader` | `font` | Bitmap or scalable font descriptor, metrics, and data pointer |
| `Fontextra` | — | Extended font data: glyph cache, FT2 face, file name |
| `MFDB` | `mfdb` | Memory Form Definition Block — describes a raster bitmap |
| `Mouse` | `mouse` | Mouse position, shape, and button state |
| `Device` | `dev` | Screen device info returned by `vq_scrninfo()` |
| `DrvLine` | `drvline` | Parameters passed to the driver's `line()` function |
| `DrvPalette` | `drvpalette` | Parameters passed to the driver's `set_palette()` |
| `COLOR_TAB` / `GCBITMAP` | — | Extended colour table and generic bitmap (NVDI compatibility) |

`Workstation` contains the dispatch table used at runtime:

```c
struct r_ {
    void CDECL (*set_palette)(...);
    long CDECL (*get_colour)(...);
    void CDECL (*set_pixel)(...);
    long CDECL (*get_pixel)(...);
    long CDECL (*line)(...);
    void CDECL (*expand)(...);
    void CDECL (*fill)(...);
    void CDECL (*fillpoly)(...);
    long CDECL (*blit)(...);
    void CDECL (*text)(...);
    void CDECL (*mouse)(...);
} r;
```

Each driver populates these pointers during `initialize()`. The engine calls
through them for every drawing operation.

`Workstation` also holds `Function function[256]` — one entry per VDI opcode
— and additional tables for VDI opcode 5 subfunctions and opcode 11
subfunctions.

### `include/relocate.h` — Driver/Engine Interface

Defines the ABI between the engine and device drivers:

- **`Access`** — passed by pointer to every driver `init()` call; provides
  engine utility functions (`malloc`, `free`, `puts`, `get_cookie`,
  `set_cookie`, `fixup_font`, `unpack_font`, `insert_font`, …)
- **`Locator`** — the well-known structure at the start of each driver `.sys`
  file; contains a magic string, interface version, and an `init` function
  pointer by which the engine bootstraps the driver
- **`Funcs` / `Vars`** — sub-structures of `Access`

### `include/globals.h` — Global Variable Declarations

Collects `extern` declarations for all engine-wide globals: the handle table,
workstation pointers, option flags (`booted`, `debug`, `nvdifix`, …), VDI
call arrays (`control[]`, `int_in[]`, etc.), and the `Access` pointer.

### `include/function.h`

Declares engine-internal functions used across `.c` and `.s` files.

### `include/os.h`, `include/stdio/`, `include/stdlib/`, `include/string/`

Thin TOS/MiNT system-call wrappers and minimal C standard-library shims used
by both the engine and drivers.

---

## Engine

All source files in `engine/` compile into the single `fvdi_gnu.prg` binary
that is installed in the Atari `AUTO` folder and runs as a TSR.

### Entry Point — `engine/fvdi.s`

This is the first code to run. The Atari TOS loader calls the program at
`init` / `_init`:

1. Reads the base-page to determine program size (TEXT + DATA + BSS + stack).
2. Calls `Mshrink` (TOS trap #1 function `$4a`) to release excess memory.
3. Calls `_startup` (C function in `startup.c`).
4. If startup succeeds, calls `Ptermres` (`$31`) to stay resident; otherwise
   calls `Pterm0` to exit.

The same file also contains:

- **`vdi_dispatch`** — the Trap #2 handler. It saves CPU state, switches to
  the internal VDI stack, looks up the VDI handle in `_handle[]`, finds the
  handler for the requested function in the workstation's function table, and
  calls it. After the handler returns it restores state.
- **`eddi_dispatch`** — handler for the extended VDI EdDI cookie.
- **`trap14`** — XBIOS Trap #14 handler (used for `xbiosfix`).
- **`lineA`** — LineA opcode handler.
- Default VDI function table (`default_functions`), default opcode 5 and 11
  handler arrays.

### `engine/startup.c` — Top-Level Initialization

`startup()` is called from `fvdi.s` after the program shrinks itself. It runs
once, in order:

1. **`init_utility()`** — initialises the utility layer.
2. Allocates `Super_data` (supervisor-accessible logging buffer) and
   `Readable_data` (world-readable cookie block).
3. **`initialize_vdi()`** (`setup.c`) — allocates the default `Workstation`
   and `Virtual`, fills them with sensible defaults, populates the function
   dispatch table from `default_functions`.
4. **`load_prefs()`** (`loader.c`) — reads `fvdi.sys`, loads fonts and
   drivers, and populates `driver_list`.
5. Fills in the `fVDI` cookie (`version`, `remove`, `setup` callbacks),
   `FSMC`/`NVDI`/`DCSD` cookies if requested.
6. Allocates the VDI call log if `debug` is set.
7. **`initialize_pool()`** — sets up the internal fixed-block memory pool.
8. Removes any previous fVDI XBRA in the Trap #2 chain.
9. Installs trap handlers: `vdi_dispatch` on Trap #2, `trap14` on Trap #14,
   `lineA` on LineA opcode.
10. Optionally patches NVDI (`nvdi_patch()`).
11. Iterates `driver_list` and calls each driver's `module.initialize()`.
12. If not `booted`, calls **`copy_workstations()`** (`setup.c`) to mirror
    any pre-existing VDI workstations into fVDI's handle table.
13. Self-modifying code: patches `vdi_dispatch` to accept normal VDI calls,
    flushes the instruction cache.
14. Writes `EdDI`, `FSMC`, `NVDI`, `DCSD`, and `fVDI` cookies to the TOS
    cookie jar.

`remove_fvdi()` (the `remove` callback in the cookie) reverses the process:
removes XBRA entries, unhooks bconout if active, and frees all allocated memory.

### `engine/loader.c` — Configuration and Driver Loading

Reads the `fvdi.sys` configuration file and performs all font/driver loading.
Key responsibilities:

- Parses a simple keyword-based config file. Lines that begin with digits are
  driver specifications; lines starting with `s` or `f` specify system or
  user fonts.
- For each driver line, loads the `.sys` file from disk, relocates it in
  memory (Atari executables use a relocation table), finds the `Locator`
  struct at a known offset, and calls `locator->init(access, driver, vwk, opts)`.
- For each font line, loads the `.fnt` file, calls `fixup_font()` to convert
  byte order if necessary, and `insert_font()` to add it to the font chain.
- Handles `PATH=`, `width`, `height`, `booted`, `debug`, `arcsplit`,
  `arcmin`, `arcmax`, `singlebend`, `nvdifix`, `lineafix`, `xbiosfix`,
  `bconout`, `blocks`, `blocksize`, `logsize`, interactive flow-control
  keywords (`echo`, `setkey`, `waitkey`, `exitkey`, `casekey`, `swapkey`),
  and `#` comments.

### `engine/setup.c` — Workstation Initialization

- **`initialize_vdi()`** — allocates and zero-populates the default
  `Workstation` and `Virtual`. Sets function pointer defaults (`default_line`,
  `default_expand`, `default_fill`, `default_blit`, `default_text`). Returns
  the default virtual workstation used as a template.
- **`copy_workstations()`** — called when fVDI loads on top of an existing
  VDI session. Opens/closes virtual workstations to discover which handles are
  already in use, then calls `copy_setup()` for each to mirror their state
  into fVDI.
- **`copy_setup()`** — for a given VDI handle, creates an fVDI `Virtual`,
  queries the old VDI for all attribute states (line/fill/text/marker
  attributes, clip rectangle, mouse position), and replays them via fVDI.

### `engine/utility.c` — Utility API

Defines the `real_access` structure (of type `Access`) that is passed to every
driver during initialization. The `Funcs` sub-structure is populated with
pointers to engine functions:

- Memory: `fmalloc`, `free`, `allocate_block`, `free_block`
- Strings: `copy`, `cat`, `length`, `equal`, `numeric`, `atol`, `ltoa`
- Config parsing: `next_line`, `skip_space`, `get_token`
- Error reporting: `error`, `kputs`
- System: `get_cookie`, `set_cookie`, `cache_flush`, `misc`
- Font operations: `fixup_font`, `unpack_font`, `insert_font`, `get_size`
- Event: `event`

This is the only stable API surface drivers should use. Drivers must not call
engine functions by address directly.

### Drawing Primitives

The engine provides software implementations of all VDI drawing operations.
These live in dedicated files and are called either directly (for fully
software-rendered operations) or as fallbacks when a driver's accelerated
version returns `d0 = 0`.

| File | Content |
|---|---|
| `engine/line.c` | Thin and wide line drawing (Bresenham + wide-line via perpendicular offsets), including end caps |
| `engine/bezier.c` | Recursive Bezier curve flattening |
| `engine/conic.c` | Arc, circle, and ellipse rendering |
| `engine/polygon.c` | Polygon filling (scan-line) |
| `engine/patterns.c` | Fill pattern tables |
| `engine/math.c` | Fixed-point math helpers |
| `engine/default.c` | Default (software fallback) implementations for `line`, `fill`, `expand`, `blit`, `text` |
| `engine/textlib.c` | Higher-level text layout and rendering logic |
| `engine/colour.c` | Palette management (`initialize_palette`, `get_clut`, VDI colour <-> hardware colour translation) |
| `engine/fonts.c` | Font loading helpers: `unpack_font` (unpacks 6- or 8-pixel bitmap fonts into a flat array), `fixup_font`, `insert_font` |
| `engine/workstn.c` | VDI workstation opcodes (`v_opnwk`, `v_clswk`, `v_opnvwk`, `v_clsvwk`, `vq_extnd`, `linea_setup`) |
| `engine/escape.c` | VDI escape functions |

Assembly files in `engine/` implement performance-critical inner loops:

| File | Content |
|---|---|
| `engine/blit.s` | BitBLT (raster copy with logical operation) |
| `engine/draw.s` | Pixel-level drawing helpers |
| `engine/expand.s` | Monochrome bitmap expansion to screen depth |
| `engine/fill_sq.s` | Rectangle fill, fast path |
| `engine/line_sq.s` | Thin line, fast path |
| `engine/mark_sq.s` | Marker drawing |
| `engine/mouse.s` | Hardware mouse cursor save/restore and drawing |
| `engine/text.s` / `text_sq.s` | Text blitting, fast path |
| `engine/textrndr.s` | Text rendering inner loop |
| `engine/colours.s` | Colour conversion helpers |
| `engine/support.s` | Miscellaneous low-level helpers |
| `engine/sys_call.s` | TOS trap wrappers (`fvdi()`, `vdi()`, `call_v_opnwk`, etc.) |
| `engine/traptabl.s` | Trap/exception handler stubs |
| `engine/unimpl.s` | Stub for unimplemented VDI functions |
| `engine/simple.s` | Simple utility routines exported to C |
| `engine/vdi_misc.s` | Miscellaneous VDI call helpers |

---

## Device Drivers

Each driver is a separate `.sys` binary (an Atari PRG with a `Locator` struct
at offset 0). The engine loads, relocates, and calls the driver's `init`
function. The driver then fills in a `Driver` struct and registers itself by
returning success.

### `drivers/common/` — Shared Driver Infrastructure

All drivers include this code:

- **`init.c`** — generic driver initialization. Defines the `Locator`
  structure that the engine searches for, parses common options (`accelerate`,
  `shadow`), sets up `fallback_*` function pointers for un-accelerated paths.
  Also defines the `Access *access` global that drivers use to call engine
  utilities.
- **`colours.c`** — colour-depth-independent palette conversion helpers.
- **`clip.s`** / **`c_common.s`** / **`common.s`** — clipping logic and
  dispatcher stubs. When a driver function returns `d0 = 0` (hardware did not
  handle the call), these stubs invoke the corresponding `fallback_*` pointer.
- **`modeline.c`** — video mode calculation helpers.
- **`printf.c`** — `kprintf`/`kputs` wrappers for driver debug output.

### `drivers/bitplane/` — Classic Atari Bitplane Driver

Targets the built-in Atari ST/TT/Falcon graphics in interleaved-bitplane
format. This is the simplest driver and the default in `fvdi.sys`.

Key files: `init.c` (driver init, `opnwk`, detect colour depth), `line.c`,
`fill.c`, `blit.c`, `mouse.c`, `colours.c`, `palette.c`, `spec.c` (device
specifics), `1_expand.inc` (included by the engine's `expand.s` for bitplane
expansion).

### `drivers/16_bit/` — 16-bit Chunky-Colour Driver

For hardware that presents a linear 16-bit-per-pixel frame buffer:

- `16_bit.c` — driver init, resolution detection
- `16b_line.c`, `16b_fill.c`, `16b_exp.c`, `16b_blit.c` — rendering routines
- `16b_pal.c` — 16-bit palette mapping
- `16b_mouse.c`, `16b_scr.c`, `16b_spec.c` — mouse, screen, device specifics

### `drivers/aranym/` — ARAnyM NatFeat Driver

Communicates with the ARAnyM (Atari Running on Any Machine) emulator via
Native Features (`nfapi`). Instead of implementing rendering itself it passes
drawing calls to the host OS. Files: `dispatch.c` (NatFeat call wrapper),
`init.c`, `spec.c`, `palette.c`, `irq.s`.

### `drivers/saga/` — SAGA Graphics Chip Driver

For the SAGA FPGA graphics card found in some Amiga/Atari hardware. Includes
PLL-based modeline setup (`saga_pll.c`), hardware sprite support
(`setsprite.c`), and VESA modeline support (`modeline_vesa.c`).

### `drivers/uaegfx/` — UAE Emulator Graphics Driver

Uses the UAE graphics interface for the UAE Amiga emulator running Atari
software.

### `drivers/firebee/` — FireBee Driver

For the FireBee ColdFire-based Atari-compatible computer. Built with
`CPU=v4e`.

### `drivers/radeon/` — ATI Radeon Driver

Hardware-accelerated driver for ATI Radeon PCI graphics cards.

---

## Modules

### `modules/ft2/` — FreeType2 Integration

When a FreeType2 source tree is symlinked at `modules/ft2/freetype`, the build
compiles `libft2.a` and links it into the engine.

- **`ft2.c`** — implements the external font interface declared in
  `loader.c` via function pointers: `ft2_init`, `ft2_term`,
  `ft2_load_font`, `ft2_text_width`, `ft2_char_width`, `ft2_set_effects`,
  `ft2_vst_point`, `ft2_text_render_default`, `ft2_char_bitmap`,
  `ft2_char_advance`.
- **`atari2b.c`** / **`atari2u.c`** — Atari character set to Unicode
  conversion tables.
- **`bics2u.c`** — BICS to Unicode mapping.
- **`ft2_ftsystem.c`** — FreeType memory and I/O callbacks; includes
  `ft_keep_open` / `ft_keep_closed` to control file handle caching.
- **`ft2_ftdebug.c`** — FreeType debug output redirected to the fVDI log.

The engine conditionally uses FreeType via the `external_*` function pointer
table declared in `loader.c`. When FT2 is present these are set to the `ft2_*`
implementations; when absent they are left null and only bitmap fonts work.

### `modules/include/` — Standard Library Shims

Minimal headers (`stdio.h`, `stdlib.h`, `string.h`, `ctype.h`, `setjmp.h`,
`memcopy.h`, `libkern.h`) that provide just enough of the C standard library
for the engine and drivers to compile without a full libc.

---

## Utility Tools

### `utility/structer/`

Reads C header files (specifically `include/fvdi.h`) through the C
preprocessor and generates assembly-language offset constants for every struct
field. The Makefile rule in `engine/Makefile` invokes this to produce
`include/types.inc`, which is then `%include`d by all assembly files so they
can access struct fields by name rather than by hard-coded byte offsets.

### `utility/conv2gas/`

Converts assembly source written for DevPac (the commercial Atari assembler)
to GAS (GNU Assembler) syntax. The engine `Makefile` uses the `RULES` file
from this directory to automatically convert `.s` sources to `.gnu.s` or
`.cf.s` (ColdFire) variants before assembling.

---

## Configuration — `docs/fvdi.sys`

`fvdi.sys` is a plain-text file loaded by `loader.c` at startup. A minimal
example:

```
PATH = C:\GEMSYS
booted
width 280
height 210
01r bitplane.sys
s MONACO08.FNT
```

Key directives:

| Directive | Effect |
|---|---|
| `PATH = ...` | Directory for drivers and fonts |
| `booted` | fVDI runs from `AUTO` folder (stays resident) |
| `width` / `height` | Physical screen dimensions in mm (affects pixel aspect ratio) |
| `01r driver.sys` | Load driver (id=01, resident) |
| `s FONT.FNT` | Load system font |
| `f FONT.FNT` | Load user font |
| `debug` | Enable debug logging (stackable) |
| `debugout N` | Redirect debug output to BIOS device N |
| `nvdifix` | Patch NVDI to stop it re-hooking Trap #2 |
| `lineafix` | Sync extra LineA variables |
| `xbiosfix` | Make XBIOS report correct screen address |
| `singlebend` | Only one Trap #2 hook (more TSR-compatible) |
| `arcsplit` / `arcmin` / `arcmax` | Arc rendering quality tuning |
| `blocks` / `blocksize` | Internal memory pool configuration |
| `echo` / `waitkey` / `exitkey` / `casekey` | Interactive mode selection at boot |

---

## Call Flow: A VDI Drawing Call

To make the whole system concrete, here is what happens when an application
calls `v_pline()` (draw a polyline, VDI opcode 6):

1. Application executes `trap #2` with a VDI parameter block on the stack.
2. **`vdi_dispatch`** (`fvdi.s`) fires. It reads the handle from
   `control[6]`, indexes `_handle[]` to get the `Virtual *`, then looks up
   function 6 in `vwk->real_address->function[6]` to find the handler.
3. The handler in the function table jumps to the engine's line-drawing code.
4. The engine reads line attributes from the `Virtual` (colour, width, type,
   end-caps), clips to `vwk->clip`, and calls `wk->r.line(vwk, &pars)`.
5. If the driver registered an accelerated `line` function it runs; if it
   returns `d0 = 0` (not handled), the `common.s` dispatcher calls
   `fallback_line`, which is the engine's software implementation in
   `line.c`.
6. The software implementation calls `wk->r.set_pixel` or the fill/blit
   routines for wide lines, ultimately writing pixels to the frame buffer.
7. `vdi_dispatch` restores registers and returns to the application.

---

## Cookies

fVDI integrates with the Atari cookie jar (a global linked list in low memory):

| Cookie | Content |
|---|---|
| `fVDI` | Points to `fVDI_cookie`: version, `remove()`, `setup()`, log pointer |
| `EdDI` | Points to `eddi_dispatch`: enhanced VDI extensions |
| `FSMC` | Font manager cookie (`_FNT` or `_SPD`) |
| `NVDI` | Emulated NVDI cookie (if `nvdi_cookie` option set) |
| `DCSD` | Calamus driver cookie (if `calamus_cookie` option set) |

Applications can call `remove()` via the `fVDI` cookie to uninstall fVDI
cleanly (only when not `booted`), or call `setup()` to query driver IDs,
toggle debug, or pass option strings to drivers at runtime.
