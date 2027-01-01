# Calligraphy Bot: starter parts list (draft, 2026-12-26)

Prices are approximate as of late 2026. Check them at purchase. "Order now" covers Phases 0–2. "Order later" waits until the earlier pieces work.

## Order now: robot station

| ✓ | Item | Approx. | Why / notes |
|---|---|---|---|
| ☐ | **AgileX PiPER arm**: Version **PiPER**, Accessory Kit **ONLY Arm** | $1,999 | [AIFIT Lab, this exact option](https://aifitlab.com/products/agilex-piper-robotic-arm?variant=45091056189576). The box includes the USB-to-CAN module, power adapter, power and communication cable, and base screws (PiPER manual §1.1). |
| ☐ | PiPER **Flange (ONLY Accessory)** | $25 | [Same page, Flange option](https://aifitlab.com/products/agilex-piper-robotic-arm?variant=45094892142728). The pen tool bolts onto it, and the store publishes its CAD file. |
| ☐ | PiPER **Desktop mount (ONLY Accessory)** | $35 | [Same page, Desktop mount option](https://aifitlab.com/products/agilex-piper-robotic-arm?variant=45094892175496). Bench mount until we make a custom plate. |
| ☐ | **Robot computer**: a spare PC from about 2017 or later, running Ubuntu 24.04 ($0). Otherwise a **Beelink EQ14** (N150, 16 GB, 512 GB, US adapter) or a refurbished Lenovo ThinkCentre Tiny (i5, 16 GB) | $0 / $359 pre-order / about $300–400 | [EQ14, US adapter option](https://www.bee-link.com/products/beelink-eq14-n150?variant=49975381623026). The job is light: drive the arm, record cameras, grade photos. A desktop with an NVIDIA GPU for local AI training is a Phase 3 decision. |
| ☐ | **Heavy, rigid workbench**, steel or butcher block, about 120×60 cm | $200–400 | The arm must be bolted to something that doesn't flex or shake |
| ☐ | C-clamps or bolts to fix the desktop mount to the bench | $20–40 | The base uses a 70 mm square of M5 holes (manual §2.4.1). |
| ☐ | **Emergency-stop button** wired into the arm's power line | $20–40 | Mushroom-head e-stop switch. A must-have with kids around. |
| ☐ | 2× **global-shutter mono USB cameras** (Arducam OV9281, 1280×800) | $55–90 each | [AndyMark $55](https://andymark.com/am-5749). Sharp frames of a moving nib for grading and tracking the pen; no rolling-shutter blur. |
| ☐ | **Content camera**: Logitech MX Brio or Brio 4K | $150–200 | Color video for posts, order videos and streams. Mounted inside the enclosure, above and to the front. |
| ☐ | Camera mounts: overhead boom arm plus a side clamp arm | $60–100 | Fixed, repeatable views |
| ☐ | 2× **flicker-free** LED light panels, high CRI (95+), daylight, dimmable | $60–120 | Must say flicker-free: cheap LEDs strobe on fast cameras. Angled from both sides to cut glare off wet ink. |
| ☐ | Smart plug for the arm power supply | $15 | The bot can power-cycle the arm remotely |
| ✔ | 3D printer: Elegoo Centauri Carbon (owned) | owned | Enclosed CoreXY. Pen tool, inkwell holder, paper jig. |

## Order later (Phase 2–3): the force-sensing pen tool

| ✓ | Item | Approx. | Notes |
|---|---|---|---|
| ☐ | Small load cells (100 g–1 kg range) | $20–40 | Measures nib force. Version 1: spring-loaded holder plus load cell, with the arm adjusting height to hold the force. |
| ☐ | Fast load-cell amplifier (ADS1220 or NAU7802 board) | $15–30 | Faster than the common HX711, for a tight force loop |
| ☐ | Microcontroller (Teensy 4.x or RP2040) | $15–30 | Runs the pen tool's force loop |
| ☐ | Springs, linear bearing or rail, fasteners | $40 | |
| ☐ | Version 2, if needed: voice-coil linear actuator | $150–400 | Fast, gram-level force control without moving the arm |
| ☐ | **Force plate** for recording you: acrylic sheet on 4 load cells + HX711 | $40–60 | Measures your nib pressure over time, with no changes to your pen |
| ☐ | AprilTag markers on a printed cuff for your pen holder | ~$0 | Cameras track your pen's position and angle |

## Calligraphy supplies: owned

The owner already has brush pens, nibs, inks, inkwells, holders and paper. **The robot uses a straight holder**, like the owner does; it can set its own nib angle, so it doesn't need an oblique. The owner's **tracing light pad** can serve as a backlight for grading practice sheets (see PLAN notes).

## Safety enclosure

| ✓ | Item | Approx. | Notes |
|---|---|---|---|
| ☐ | Aluminum-extrusion frame (2020 or 3030 profile), about **100 × 75 × 80 cm** inside (W × D × H) | $200–400 | Sold cut to length; corner brackets included in kits |
| ☐ | **Polycarbonate** panels, 4.5–6 mm, cut to size | $150–350 | Polycarbonate rather than acrylic: it dents instead of shattering |
| ☐ | Hinged or lift-up front door, with a **door-interlock switch** wired into the e-stop circuit | $30–60 | Opening the door cuts arm power |
| ☐ | Keyed lock or hasp on the door | $15 | |
| ☐ | Cable pass-through grommet with brush seal | $10 | |

## Rough totals

- Robot station still to buy (cameras, lights, mounts, e-stop, smart plug, bench): about **$450–900**
- Safety enclosure: about **$400–850**
- Pen tool and capture, later: about **$300–600**
- Supplies: $0 (owned)
