# XNEXT & XNEXTOS
*A LEGO-style, fully customizable “Next” platform—retro **and** futuristic at once*

> **XNEXT** is a modular universal **Next-class motherboard** and **XNEXTOS** is its unified OS (based on NextZXOS).  
> One board, many “personas”: **ZX**, **CPC/CoCo**, **MSX**, **Apple II**, **Macintosh (68k)**, **Commodore (VIC-20/C64/C128)**, **Amiga**, **Atari 8/16-bit**, and **early x86**.

## Who it’s for
- **ZX Spectrum Next** fans and the wider retro community (CPC/CoCo, MSX, Apple/Mac, Commodore/Amiga, Atari, x86).  
- People who **used these machines in the 80s/90s** (devs, musicians, artists, educators) and want modern reliability without losing authenticity.  
- **Younger makers** who want to learn **BASIC/C/ASM, OS internals, graphics, audio, and game loops** on simple, understandable hardware.

---

## Vision
- **One board, many personalities.** Keep cycle-faithful timing with tasteful “Next” extensions—without fragmenting tools, apps, or docs.  
- **LEGO-style hardware.** Swap **FPGAs**, choose a **GPU** card, pick a **Music** card, plug an optional **Raspberry** system module, and even switch **keyboards**.  
- **Unified OS & SDK.** The same drivers, APIs and packaging across personas.

---

## XNEXT Motherboard — Totally Customizable Hardware
**Form factor & manufacturing**
- **PCB:** 300 × 150 mm, **4-layer FR-4**, through-hole I/O for robustness, 4× M3 standoffs  
- **Brains:** management **MCU** (STM32H7 / RP2040) + one or two **FPGAs** (ECP5-85K / Artix-7 class)  
- **Power rails:** 12 V IN → 5 V / 3.3 V / 1.8 V / 1.2 V; audio **low-noise island**; ESD protection & fusing on externals  
- **Layout:** L2 = solid **GND**, L3 = **power islands**, controlled-impedance pairs (HDMI/USB/Ethernet), matched-length routing

### Modular slots (mezzanines)
| Slot | Role | Typical use | Target power budget |
|---|---|---|---|
| **FPGA-A** | Primary FPGA | Core host, video pipelines | ~5–8 W |
| **FPGA-B** | Secondary FPGA | Coprocessor, accelerators, alt cores | ~3–5 W |
| **GPU** | Video card | ULA/VIC/VDP/VGA/“Next-HD” | ~3 W |
| **Music** | Audio card | AY/SID/OPL/OPLL/Paula or I²S DAC + HP amp | ~1.5 W |
| **Raspberry** | System module | Desktop Mode (browser/email/office) | ~3–7 W |

> **Safety:** modules are **not** hot-swappable. Power off before changing cards.

---

## Full I/O Map

### Back panel (rear, aligned for easy chassis cutting)
- **VGA (DB-15HD)** — retro RGB, 15 kHz-friendly  
- **HDMI** — 720p/1080p (DVI-compatible)  
- **Ethernet RJ-45** — 10/100/1000  
- **Audio 3.5 mm jacks ×2** — line-out + headphone  
- **S/PDIF (optical, TOSLINK)**  
- **MIDI DIN-5** — **IN/OUT** for synths, trackers & live gear

### Left side (fast, user-facing)
- **4× USB 3.0 Type-A** (double-stack, powered)  
- **2× DB-9 (joysticks)** — classic pads/adapters

### Right side (storage & legacy)
- **2× SD-Card** — **SD1 = OS/cores**, **SD2 = apps/games/media**  
- **2× PS/2** — keyboard + mouse  
- **DB-9 (serial)** — debug / legacy peripherals

### Internal / expansion headers
- **GPIO 40-pin** (general-purpose)  
- **I²C / SPI / UART** headers for add-ons and carts  
- **JTAG** for FPGA/MCU programming & debug  
- **Mezzanine IDs:** each slot includes an **I²C EEPROM** for auto-detect & driver selection in XNEXTOS

---

## Keyboards & Layouts
Use matrix adapters, PS/2 or USB: **ZX Spectrum Next**, **CPC**, **MSX**, **C64**, **Atari**, **Apple II**, **Mac 68k**, **Amiga**, **PC**.  
XNEXTOS maps scancodes/legends per persona; save **hardware profiles** and switch instantly.

---

## XNEXTOS (based on NextZXOS)
- **Compatibility Mode:** boots each persona with **correct timings, video, sound, and keyboard maps** (BASIC/OS behaves as expected).  
- **Extended Mode:** filesystem, **package manager**, network stack, and clean **APIs** (graphics, audio, input, storage, net).  
- **Desktop Mode (optional):** with the **Raspberry** module you get a **modern browser**, **email**, and a **light office suite**—then jump back to retro instantly.

**Developer stack:** BASIC (+Next extensions), **C**, **ASM**; unified SDK; drivers auto-selected from mezzanine EEPROMs.

---

## Supported Personas (examples)
**ZXNext**, **CPCNext**, **CommodoreNext** (VIC-20/C64/C128), **MSXNext** (1/2/2+/“3”), **AtariXL/XENext**, **AppleNext** (Apple II), **MacintoshNext** (68k), **AmigaNext**, **x86Next** (8086→Pentium-class).  
> **ROM/IP:** original ROMs are not bundled; user-supplied where required. We prefer open cores or licensed IP.

---

## Example “LEGO” Builds
- **ZX-Purist:** ULA-style video + AY; VGA 15 kHz; SD2 full of classics.  
- **Commodore-Chiptune:** Music = **dual SID**; VIC-like video; tracker workflow.  
- **MSX-Art:** VDP-style GPU (V9938/9958-like) + **OPLL/OPL** FM; HDMI capture.  
- **Dev Workstation:** CPC core in FPGA-A + Next-HD GPU; **Raspberry** slot on for browser/email/office; Git & toolchains on SD2.

---

## Electrical & Power (prototype targets)
- **Impedances:** HDMI TMDS ~100 Ω diff; USB HS ~90 Ω diff; Ethernet ~100 Ω diff  
- **Budgets:** FPGA-A 5–8 W; FPGA-B 3–5 W; GPU 3 W; Music 1.5 W; USB/Ethernet ≤ 10 W; system headroom ~15 W  
- **SI/EMI:** matched-length pairs, return paths over solid GND, audio island with single-point join, TVS ESD on all externals

---

## Roadmap (short)
- **EVT (prototype):** bring-up HDMI/VGA, SD boot, audio (incl. **MIDI**), USB/Ethernet; ZXNext & CPCNext first.  
- **DVT (beta):** finalize mezzanine pinouts, measure latency/SI, stabilize SDK; add Commodore/MSX/Atari/Apple/Mac/Amiga/x86 personas.  
- **PVT (release):** production tuning, docs/translations, curated app gallery.

**Factory deliverables:** mechanical DXF/PDF, 4-layer stack-up, pick-and-place, BOM w/ alternates, test scripts, recovery images.

---

## Contributing
- FPGA cores, C drivers, apps (BASIC/C/ASM), docs, translations, chassis/3D, **new mezzanine cards** (GPU/Music/MIDI/Storage).  
- Open an **Issue** / **Discussion**, or send a **Pull Request**.  
- **Licensing (proposal):** software under **MIT** or **Apache-2.0**; hardware under **CERN-OHL-P/W**.

---

## Legal
- Trademarks belong to their owners.  
- ROMs/IP not distributed here; user must provide where required.  
- Goal: **preservation**, **learning**, **homebrew**, and **community tooling**.

---

## Public To-Do
- [ ] **Connector map & back-panel** (final dimensions)  
- [ ] **Final mezzanine pinouts** (GPU / Music / CPU) + **power budgets**  
- [ ] XNEXTOS images (SD1) and sample packs (SD2)  
- [ ] Unified SDK (BASIC/C/ASM) + cross-persona samples  
- [ ] Assembly guide (slots / keyboards / profiles)

**One board. Many schools. Real hardware.**
