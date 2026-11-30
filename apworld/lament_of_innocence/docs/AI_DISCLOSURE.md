# AI Disclosure

This project was built with a lot of help from AI. This page explains which tools were used, what
the AI did, and how the result gets built and tested.

## Tools

| Tool | What it's for |
|------|---------------|
| [Claude Code](https://claude.com/claude-code) (Claude Opus 5.5) | Wrote and edited most of the code: the C patches, the apworld, the client and the build scripts. |
| [Ghidra](https://ghidra-sre.org/) + a Ghidra MCP server | Reverse engineering the game's executable (`SLUS_207.33`). The MCP server lets Claude decompile and disassemble functions, follow cross-references, read memory, and rename and comment functions in the Ghidra project. |
| [PCSX2](https://pcsx2.net/) + PINE | Running the game, testing patches, and reading/writing game memory from Python scripts while it runs. |
| [ps2dev](https://github.com/ps2dev/ps2dev) toolchain (Docker image `ps2dev/ps2dev`) | The MIPS R5900 GCC cross-compiler that builds the patches. |
| Python 3.11+ | The build scripts, the pnach generator, the apworld packager, the client and the tests. |

## How the AI was used

Work was split between two Claude Code subagents, each with its own instructions
(`.claude/agents/`) and a shared project plan:

- **ap-world** builds the Archipelago world: items, locations, regions, logic rules, options and
  tests. Its source material was the existing standalone ISO randomizer
  (`CvLoIRandomizerV5.c`) — the location list, the requirement table and the item pool — plus
  existing Archipelago worlds as references. Its instructions also list the known bugs in the
  standalone randomizer, so they weren't copied over.
- **ap-client** builds the client (`client.py`, `pine.py`, `game_interface.py`) and the game-side
  patches it needs. It's the one with Ghidra access: it finds the game functions to hook,
  decompiles them to understand what they do, and records what it finds as names and comments in
  the Ghidra project.

Game addresses found in Ghidra are kept in `game_symbols.ld` (functions) and `src/game.h`
(structures and variables), so the patches link against named symbols instead of raw numbers.

Commits written with Claude carry a `Co-Authored-By: Claude` line.

## How the game patch works

The game isn't modified on disc. Everything is a PCSX2 patch (`.pnach`) applied while the game runs:

1. **C code in a code cave.** The patches in `src/` are compiled into free EE RAM
   (0x96000–0xFFFFF), which the game never uses. Each patch gets its own base address
   (`config.toml`).
2. **Hooks.** A hook replaces one `jal` (call) instruction in the game with a call to the patch's
   function, which usually does its work and then calls the original function. `config.toml` lists
   every hook site with the instruction that was there, so the build can check it against the
   real executable.
3. **Pokes.** A few single words in the game's code are overwritten directly (for example, a
   `nop` to skip one call).
4. **Talking to the client.** The patch and the client share small blocks of memory: an event
   mailbox at 0xFC000 (locations checked), a receive ring at 0xFE000 (items from other players),
   and tables the client writes (torches, shop). The client reads and writes them over PINE.

## Build process

`build.ps1` (Windows) or `python3 tools/build.py` runs everything:

1. `tools/build.py` reads `config.toml` and writes the list of patches to build.
2. `build.sh` compiles each patch with `mips64r5900el-ps2-elf-gcc` (in the `ps2dev/ps2dev` Docker
   container, or with the toolchain on PATH), linked by `game.ld` at the patch's base address.
   It produces `build/<name>.bin` (raw bytes) plus a symbol map and disassembly for debugging.
3. `tools/bin2pnach.py` turns each `.bin` into pnach lines — one 32-bit write per word — and adds
   the hooks and pokes. All patches go into one group, so players turn on a single
   **Archipelago** patch in PCSX2. The output is `28270F7D.pnach` (named after the game's CRC).
4. `-Install` / `--install` copies the pnach into PCSX2's `patches` folder.

The apworld is packaged separately: `tools/build_apworld.py` zips `apworld/lament_of_innocence`
(without its tests) into `build/lament_of_innocence.apworld`.

## Testing

- **apworld tests** (`apworld/lament_of_innocence/test/`) run inside an Archipelago source
  checkout and check logic, progressive items, the shop, skills, torches and traps.
- **Client tests** (`tools/test_ap_client.py`, `tools/test_map_tracker.py`) test the client
  without the game running.
- **In-game testing** in PCSX2: scripts in `tools/` (`send_item.py`, `pickup_client.py`,
  `loc_scan.py`, `shop_test.py`) send items, read events and scan rooms over PINE, and everything
  is also played by hand.
