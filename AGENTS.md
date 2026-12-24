# AGENTS.md — Pioneer DDJ-FLX4 Modular Core v2.3

> Open-source 2-deck USB-MIDI DJ controller (`KiCad 9.0` 98×98 mm PCB + `FreeCAD 1.0` 3D chassis + `ATmega32U4` firmware + `Mixxx 2.4+` mapping).
> **Execution mode:** **Cloud-ready** for firmware, audits, scripts, and docs via GitHub (`olivjp/Dj-controller`). KiCad/FreeCAD rendering and hardware flashing stay local on the workbench.

## 1. Non-Negotiable Hardware Invariants (v2.3)

- **`C3 = DNP`:** Never instruct populating `C3` post-mux (avoids 3.6–6.2 LSB charge sharing).
- **`#define HAS_RV16 0`:** Skip only the analog read of `U1` channel 15; keep `SW16` and the cyclic Gray mux sequence intact.
- **4×4 matrix in open-drain:** Keep inactive rows as `INPUT` (Hi-Z) to prevent short circuits > 40 mA on reversed diodes.
- **Gate P0 (A1):** Do not upload `hardware/gerbers/ddj_flx4_core_v2_jlcpcb.zip` to JLCPCB before confirming physical continuity on the blue `CD74HC4067` breakout module.
- **No heavy binaries/executables in Git:** Ignore `*.exe`, `*.elf`, `*.hex`, KiCad backups, and keep large videos/datasets in the Google Drive Data Lake (`.drive_cache/`).

## 2. Verification Contract (`verify`)

Before closing any edit touching Python generators, specs, or firmware:

- **Python syntax check (offline, works in cloud/CI without KiCad/FreeCAD):**
  ```bash
  python -m py_compile cad/build_cad.py cad/render_cad_views.py hardware/build_pcb.py hardware/build_schematic.py
  ```
- **Note on `docs/revisao/audit_v23_spec.py`:** historical pre-v2.3 audit script (references legacy group key `pads_deckA`); do not use as a CI gate until updated for the v2.3 carrier layout.
- **When editing `firmware/prototipo_protoboard/`:** keep `UNO_MODO_TESTE` behavior clear and never commit compiled `.exe` binaries.
- **Done criteria:** `py_compile` exits `0`, and `git status` shows no secrets or compiled binaries.
