# Architecture & Physical Design Collateral: `vga-retro-gaming-soc`

- **Top Module:** `vga_game_soc_top`
- **Process Target:** SkyWater 130nm (`sky130_fd_sc_hd` / `sky130_fd_pr`, 1P5M)
- **RTL Scope:** 15 modules, 1347 non-comment Verilog-2005 lines, 11 top-level ports
- **Die Dimensions:** `530.00 um x 530.00 um` (27,207 polygons, 30 GDSII labels)
- **Verification Status:** `iverilog -Wall -g2005` (0 warnings, self-checking TB PASS)
- **Physical Verification:** `0` geometric DRC violations | Structural LVS Pin Match: `11 / 11 (100.0%)`

## Generated Artifacts

| Layer | Artifact Path | Purpose |
| :--- | :--- | :--- |
| Top RTL Schematic | [`schematic/vga_game_soc_top_schematic.svg`](../schematic/vga_game_soc_top_schematic.svg) | Vector block & bus schematic parsed from Verilog RTL |
| Editable Diagram | [`schematic/vga_game_soc_top_schematic.drawio`](../schematic/vga_game_soc_top_schematic.drawio) | Diagrams.net / Draw.io editable architecture XML |
| SPICE / CDL Netlist | [`schematic/spice/vga_game_soc_top_structural.spice`](../schematic/spice/vga_game_soc_top_structural.spice) | Structural Sky130 `.SUBCKT` hierarchy netlist |
| Physical GDSII Stream | [`layout/gds/vga_game_soc_top.gds`](../layout/gds/vga_game_soc_top.gds) | SkyWater 130nm layer stack + `TEXT` pin & macro labels |
| Layout Preview PNG | [`layout/preview/vga_game_soc_top_layout.png`](../layout/preview/vga_game_soc_top_layout.png) | Multi-layer GDSII silicon floorplan render |
| LEF / DEF Abstracts | [`layout/lef/vga_game_soc_top.lef`](../layout/lef/vga_game_soc_top.lef), [`layout/def/vga_game_soc_top.def`](../layout/def/vga_game_soc_top.def) | LEF 5.8 macro abstract & DEF 5.8 floorplan |

## RTL Module Breakdown

| Module | Source File | LOC | Submodules Instantiated |
| :--- | :--- | ---: | :--- |
| `alu_mul_div` | `rtl/cpu/alu_mul_div.v` | 92 | Leaf module |
| `boot_rom` | `rtl/mem/boot_rom.v` | 25 | Leaf module |
| `chip_padring` | `rtl/padframe/chip_padring.v` | 12 | Leaf module |
| `chiptune_audio` | `rtl/audio/chiptune_audio.v` | 60 | Leaf module |
| `gamepad_controller` | `rtl/peripherals/gamepad_controller.v` | 61 | Leaf module |
| `riscv_alu` | `rtl/cpu/riscv_alu.v` | 19 | Leaf module |
| `riscv_core` | `rtl/cpu/riscv_core.v` | 210 | `u_regfile (riscv_regfile)`, `u_alu (riscv_alu)`, `u_mul_div (alu_mul_div)` |
| `riscv_regfile` | `rtl/cpu/riscv_regfile.v` | 16 | Leaf module |
| `soc_interconnect` | `rtl/bus/soc_interconnect.v` | 63 | Leaf module |
| `sprite_engine` | `rtl/video/sprite_engine.v` | 69 | Leaf module |
| `system_sram` | `rtl/mem/system_sram.v` | 23 | Leaf module |
| `uart_controller` | `rtl/peripherals/uart_controller.v` | 71 | Leaf module |
| `vga_game_soc_top` | `rtl/vga_game_soc_top.v` | 252 | `u_padring (chip_padring)`, `u_cpu (riscv_core)`, `u_bus (soc_interconnect)`, `u_rom (boot_rom)`, `u_sram (system_sram)` |
| `vga_subsystem_top` | `rtl/video/vga_subsystem_top.v` | 62 | `u_timing (vga_timing_gen)`, `u_sprites (sprite_engine)` |
| `vga_timing_gen` | `rtl/video/vga_timing_gen.v` | 49 | Leaf module |

## Sign-Off Boundaries
- RTL compilation uses `iverilog -Wall -g2005` with self-checking verification testbenches.
- Geometric DRC and Structural LVS validate polygon rules, pin label alignment, macro partitions, and PDN ring separation.
- Foundry sign-off STA (post-route SPEF) and transistor-level extraction require external OpenSTA / Magic / Netgen with Sky130 PDK decks.
