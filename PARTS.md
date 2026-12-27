# Calligraphy Bot: starter parts list (draft, 2026-12-26)

Prices are approximate as of late 2026. Check them at purchase. "Order now" covers Phases 0–2. "Order later" waits until the earlier pieces work.

## Order now: robot station

| ✓ | Item | Approx. | Why / notes |
|---|---|---|---|
| ☐ | **AgileX PiPER arm**: Version **PiPER**, Accessory Kit **ONLY Arm** | $1,999 | [AIFIT Lab, this exact option](https://aifitlab.com/products/agilex-piper-robotic-arm?variant=45091056189576). The box includes the USB-to-CAN module, power adapter, power and communication cable, and base screws (PiPER manual §1.1). |
| ☐ | PiPER **Flange (ONLY Accessory)** | $25 | [Same page, Flange option](https://aifitlab.com/products/agilex-piper-robotic-arm?variant=45094892142728). The pen tool bolts onto it, and the store publishes its CAD file. |
| ☐ | PiPER **Desktop mount (ONLY Accessory)** | $35 | [Same page, Desktop mount option](https://aifitlab.com/products/agilex-piper-robotic-arm?variant=45094892175496). Bench mount until we make a custom plate. |
| ☐ | **Mini PC** for the robot (Intel N100-class or better, 16 GB RAM, 512 GB SSD) | $250–500 | Runs Ubuntu, drives the arm and cameras, and stays on so the bot can log in remotely |
| ☐ | **Heavy, rigid workbench**, steel or butcher block, about 120×60 cm | $200–400 | The arm must be bolted to something that doesn't flex or shake |
| ☐ | C-clamps or bolts to fix the desktop mount to the bench | $20–40 | The base uses a 70 mm square of M5 holes (manual §2.4.1). |
| ☐ | **Emergency-stop button** wired into the arm's power line | $20–40 | Mushroom-head e-stop switch. A must-have with kids around. |
| ☐ | 2× **global-shutter mono USB cameras** (Arducam OV9281, 1280×800) | $55–90 each | [AndyMark $55](https://andymark.com/am-5749). Sharp frames of a moving nib for grading and tracking the pen; no rolling-shutter blur. |
| ☐ | **Content camera**, 4K webcam (e.g. Logitech Brio class) | $150–200 | Nice-looking color video for posts, order videos and streams |
| ☐ | Camera mounts: overhead boom arm plus a side clamp arm | $60–100 | Fixed, repeatable views |
| ☐ | 2× LED light panels, daylight, adjustable | $60–100 | Steady lighting means steady grading. No window light on the paper. |
| ☐ | Smart plug for the arm power supply | $15 | The bot can power-cycle the arm remotely |
| ☐ | **3D printer** (Bambu Lab A1 or P1S class), *if you don't have one* | $300–700 | Pen-tool parts, inkwell holder, paper jig. Prints can be sent remotely, so the bot designs parts and you press go. |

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

## Calligraphy supplies (tell me what you already have)

Picked for the robot: consistent, durable and easy to get again. Where you prefer something, your choice wins.

| ✓ | Item | Stage | Why |
|---|---|---|---|
| ☐ | **Tombow Fudenosuke**, hard tip (a few) | 1. Brush pen | Firm, forgiving and consistent. Ideal for tuning arm motion. |
| ☐ | **Pilot Parallel Pens**, 3.8 mm and 6.0 mm | 2a. Broad-edge without dipping | Broad-edge strokes from a cartridge, so italic and blackletter can be learned before dipping enters the picture |
| ☐ | **Speedball C-series** broad-edge nibs (C-2, C-3, C-4) | 2b. Broad-edge, dip | Common and consistent |
| ☐ | **Nikko G** pointed nibs (a box of 10+) | 3. Copperplate | Sturdy and very consistent from nib to nib. A good first robot nib, since the robot will wear through many. |
| ☐ | Finer pointed nibs (Leonardt Principal or Hunt 101) | 3. Later copperplate | Finer hairlines once the force control is good |
| ☐ | **Straight holder** (plain, round) for the robot | 2–3 | The robot can angle a straight holder however it likes, so it doesn't need the oblique holder people use for wrist comfort. Easier to mount. |
| ☐ | Oblique holder for you | 3 | For your own copperplate |
| ☐ | **Sumi ink** (e.g. Moon Palace) | 2–3 | Popular, consistent pointed-pen ink |
| ☐ | Walnut ink (crystals or liquid) | 2–3 | Second option; good thin hairlines |
| ☐ | Weighted or wide-base inkwell (dinky dip jars + a holder) | 2–3 | A fixed position matters: the robot dips into the same spot every time |
| ☐ | **HP Premium 32 lb laser paper** (a ream) | All | Classic smooth, inexpensive calligraphy practice paper. Used for practice sheets. |
| ☐ | Rhodia dot or blank pad | All | Smooth paper for your own practice and capture |
| ☐ | Smooth heavyweight cardstock (for place cards) | 4 | We'll test a few brands before launch |
| ☐ | Paper towels, water jar, nib cleaner | All | |

## Rough totals

- Robot station, order now: about **$3,300–5,500** (about $2,600–4,800 without a 3D printer)
- Pen tool and capture, later: about **$300–600**
- Supplies: about **$150–300**, less whatever you already have
