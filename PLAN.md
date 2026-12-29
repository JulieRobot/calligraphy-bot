# Calligraphy Bot: plan (draft, 2026-12-26)

## Ground rules

- **Money over owner time.** Budget: under $10k over the first 3–6 months. The owner has a few hours a week at most, in between other things, and acts as director: decisions, approvals, occasional writing sessions.
- **Learning wins, with the business as a forcing function.** Story and content matter too.
- **Public from day one.** The bot drafts the build log and social posts; the owner steers and approves.
- **Hand progression:** brush pen (short, to tune arm motion) → broad-edge italic and blackletter (adds ink, dipping, paper) → copperplate (adds pressure). Copperplate is the goal.

## Decisions so far (2026-12-26)

- **Hands-on work:** the owner does it, in small blocks. So the setup must be low-maintenance, and the bot should run experiments without supervision.
- **Training data:** start from the owner's own writing as a rough baseline. The bot also studies calligraphy manuals (public-domain copybooks and any courses the owner buys) to define what good looks like. After that it improves mostly through **self-practice**: write, photograph, grade against the target letterforms, adjust, repeat. Hiring local calligraphers is a later content idea, once there's traction.
- **Location:** a persistent spot in the garage or a closed-off part of the house.
- **Arm:** AgileX PiPER (standard, arm only, plus flange and desktop mount), **ordered from AIFIT Lab 2026-12-28**. Chosen for its ±0.1 mm repeatability (Lite 6: ±0.5 mm), open low-level control and price. Parts list in [PARTS.md](PARTS.md).

## How the bot works with little owner time

- A small **Linux computer stays next to the arm**, and the bot can log into it remotely. It runs practice sessions, records video and grades results without anyone present.
- **Practice sheets, not single cards:** each sheet holds dozens of attempts, so one paper swap gives many learning trials.
- The owner's regular chores: refill ink, swap paper and nibs, approve posts. The target is about 15 minutes, a few times a week.

## Key design choice: split position from force

The arm handles where the nib is and how it's angled. A small custom pen tool on the end of the arm handles how hard the nib presses: a compliant, spring- or voice-coil-loaded holder with a load cell, closing its own fast force loop at the gram level. Several university calligraphy robots use this pattern. It means we don't need an expensive arm with fine force control, and the pen tool is the most interesting thing we build.

## Budget sketch

| Item | Estimate | Notes |
|---|---|---|
| 6-axis arm | $2,000–4,400 | UFactory Lite 6 (about $3.6k arm, $4.4k kit) or AgileX PiPER (about $2–3.5k). Prices vary by seller. |
| Force-controlled pen tool | $300–800 parts | Load cell, small linear actuator or voice coil, microcontroller, 3D-printed holder for standard oblique and straight holders. |
| Capture rig | $500–1,000 | 2 global-shutter cameras, lighting, a force plate under the paper (measures nib force without modifying the pen), markers on the holder. |
| Robot computer | $500–800 | Linux mini PC next to the arm, remotely accessible. Plus a USB-to-CAN adapter if PiPER. |
| Training compute | $0–1,500 | Rent cloud GPUs at first; buy a local GPU box only if training becomes routine. |
| Supplies | $300 | Nibs, holders, inks, papers, brush pens, cardstock. |
| Contingency | about 15% | |
| **Total** | **about $4.5k–8.5k** | |

## Phases and rough timeline

| When | Phase | Done when |
|---|---|---|
| Weeks 1–3 | **0. Groundwork.** Make the repo public. Set up the build-log and approval pipeline. Choose and order the arm and parts. Pick a dedicated, kid-safe space. | Hardware ordered; first public post |
| Weeks 3–6 | **1. Brush pen, scripted.** Arm unboxed and calibrated to the table. Generate stroke paths from single-line fonts. Fixed camera photographs every result. | The arm writes a legible name in brush pen |
| Weeks 5–10 | **2. Broad-edge, dip pen.** Pen tool v1, dipping routine, ink load and re-dip timing, paper tests. Italic and blackletter. Capture rig records human writing. | A broad-edge place card you'd put on your own table |
| Weeks 8–16 | **3. Copperplate.** Force loop on the pen tool, oblique holder, pressure-shaded strokes. Camera grading closes the loop. Learn stroke timing and pressure from captured human demonstrations. | Copperplate a calligrapher wouldn't immediately flag as a machine |
| Months 4–6 | **4. Soft launch.** Etsy listings: place cards, short quotes. Each order ships with its writing video. Evenings of Eloquence is the first customer. | First paid orders |
| Later | **5. Grow.** Twitch "bot learns calligraphy" stream, wedding invitations, a second station for more output, event pitches. | |
| Later | **6. Spin-offs.** iPhone coaching app built on the capture and grading vision work, plus a course and light-box rig. | |

## What the bot (AI) does vs. what needs hands

- **Bot:** all software (motion planning, stroke generation, the pen tool's firmware, vision grading, training), plans and parts lists, the build log, social drafts, and later Etsy listings and customer messages for approval.
- **Hands (owner or hired help):** unboxing and mounting, building the pen tool, refilling ink, loading paper, swapping nibs, running capture sessions. This is the main limit on progress.
