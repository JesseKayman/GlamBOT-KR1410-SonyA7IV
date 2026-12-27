# GlamBOT KR1410 — Collaborative High-Speed Cinebot

**A slow-motion cinema robot arm you build around a 7-axis Kassow KR1410 cobot and a Sony A7 IV — complete with CNC-machined EOAT, 5G FEA validation, rubber anti-scratch damping, and a one-click Kiosk Orchestrator.**

Hollywood red-carpet slow-motion shots are famously captured on the MRMC Bolt Cinebot — a $150,000+ industrial rig that requires dedicated motion-control operators. This project adapts the same look-at camera sweep concept to a collaborative 7-axis **Kassow KR1410** (`10 kg` payload, `1400 mm` reach) carrying a **Sony A7 IV** (`100/120 fps`), with a custom CNC-machined End-of-Arm Tooling (EOAT) stack, Clean HDMI live preview, USB-C synchronized recording, and instant client clip review.

<img width="1200" alt="Kassow KR1410 with EOAT V2, rubber damping pads, and Sony A7 camera" src="docs/images/hero_kr1410_glambot.png" />

> [!NOTE]
> **Before you start:**
> - **Difficulty:** Intermediate to Advanced (mechanical CNC/CAD, robot kinematics, camera SDK integration).
> - **Build time:** ~3–5 days (CNC machining + assembly + software setup).
> - **Skills:** 3-axis CNC machining (or outsourcing STEP files), basic metric assembly, Ethernet/USB-C networking, Python.
> - **Safety:** A 10 kg cobot moving at high speed carries real kinetic energy even in collaborative mode. Always mount the KR1410 to a rigid bolted pedestal, keep a physical **E-Stop** in reach, and define a clear safety perimeter before running any high-speed sweep near subjects.

---

## Contents

1. [Why this exists](#why-this-exists)
2. [How it works](#how-it-works)
3. [Repo layout](#repo-layout)
4. [Bill of materials](#bill-of-materials)
5. [Mechanical & FEA design](#mechanical--fea-design)
6. [Electrical & signal architecture](#electrical--signal-architecture)
7. [Build guide](#build-guide)
8. [Software architecture & orchestrator](#software-architecture--orchestrator)
9. [Using it](#using-it)
10. [Troubleshooting](#troubleshooting)
11. [CAD & render gallery](#cad--render-gallery)
12. [Limits and ideas for v2](#limits-and-ideas-for-v2)
13. [License](#license)

---

## Why this exists

Industrial cinebots like the Bolt are incredible, but they are heavy, fenced-off industrial robots that cannot be brought into a university lab, studio, or live event booth without massive rigging. Collaborative 7-axis cobots like the **Kassow KR1410** solve the workspace and redundancy problem — the extra 7th axis lets the arm sweep smoothly around a subject while keeping the camera's Tool Center Point (TCP) locked onto the subject's face without hitting joint singularities.

The catch? You can't just bolt a mirrorless camera directly to an ISO-50 robot flange. You need:
- A rigid, vibration-free CNC EOAT that clears the exact Sony A7 IV body (`131.3 × 96.4 × 79.8 mm`) and protects it from scratches with elastomer damping pads.
- Unobstructed side access and strain relief for **HDMI Type-A** and **USB-C** cables so connectors don't rip out under 5G emergency braking.
- A unified **Orchestrator app** on the laptop so guests see Live View, trigger a synchronized sweep, watch the rendered slow-motion clip 10 seconds later, and pick their favorite take via QR code.

---

## How it works

```mermaid
flowchart LR
    A[Subject poses in Live View] --> B[Operator clicks START]
    B --> C[3-2-1 Countdown]
    C --> D[USB-C Trigger: Sony A7 IV Rec 120fps]
    D -->|"+200 ms sync"| E[KR1410 Look-At Trajectory Sweep]
    E -->|MOTION_DONE| F[Stop Rec + Auto-Transfer via USB-C]
    F --> G[FFmpeg Speed Ramp + Music + Logo]
    G --> H[Client Reviews Take on Kiosk]
    H -->|Approve| I[Scan QR to Download]
    H -->|Retake| A
```

- **Look-At TCP Kinematics:** The 7-axis trajectory keeps the camera's optical axis (`+Z`) continuously aimed at a fixed 3D subject target point while sweeping along a smooth S-curve arc.
- **Zero-lag Live View:** Clean HDMI output from the Sony A7 IV feeds a USB Capture Card so guests can frame their pose in real time on a kiosk monitor.
- **Millisecond Sync:** The Orchestrator triggers Sony recording via **Sony Camera Remote SDK (CrSDK)** `200 ms` before commanding the KR1410 to launch, so every take aligns to the exact same timeline for automated speed-ramping.
- **10-Second Turnaround:** Once the robot returns home, the clip transfers over USB-C 10Gbps, `FFmpeg` applies a fast → 0.25× slow-motion → fast speed ramp with music/watermark, and the client chooses their favorite take or hits **Retake**.

---

## Repo layout

```text
GlamBOT-KR1410-SonyA7IV/
├── cad/
│   ├── cnc_step/
│   │   ├── KR1410_ISO50_Adapter_Plate.STEP        # ISO 9409-1-50-4-M6 flange adapter (Al 6061-T6)
│   │   ├── SonyA7IV_Offset_L_Bracket_V2.STEP      # Wide 156 mm V2 bracket + HDMI/USB-C window + rubber pocket
│   │   └── SonyA7IV_Rubber_Damping_Pads.STEP      # Base (123x61x3) & Rear (112x32x3) anti-scratch pads
│   └── drawings_pdf/
│       ├── SonyA7IV_Offset_L_Bracket_V2_2D_ISO.PDF
│       └── SonyA7IV_Rubber_Damping_Pads_2D_ISO.PDF
├── docs/
│   └── images/                                    # 3D CAD renders, 2D annotation guides, FEA 5G contours
├── software/                                      # GlamBOT Studio Orchestrator (Python + CrSDK + FFmpeg)
├── simulation/                                    # MATLAB / ROS 2 7-DoF Look-At trajectory scripts
├── LICENSE
└── README.md
```

---

## Bill of materials

### Mechanical & EOAT

| Qty | Part | Material / Spec | Notes |
|---:|---|---|---|
| 1 | **Kassow KR1410** 7-axis Cobot | `10 kg` payload, `1400 mm` reach | ISO 9409-1-50-4-M6 tool flange (`Tool IO house 50`) |
| 1 | **KR1410 ISO-50 Adapter Plate** | Aluminum `6061-T6`, CNC | `Ø84 × 15 mm`, `162.9 g`, `Ø31.5×3 mm` spigot |
| 1 | **Sony A7 IV Offset L-Bracket V2** | Aluminum `6061-T6`, CNC | `156 × 121 × 92 mm`, `1,050.1 g`, `136 mm` inner span, `R5` internal fillets, `R6` HDMI/USB-C window |
| 1 | **Rubber Damping Pads (2 pcs)** | EPDM / Silicone `Shore A 60–70` | Base `123×61×3 mm` (seats `1 mm` in pocket, `2 mm` proud) + Rear `112×32×3 mm` w/ 3M VHB |
| 1 | **Arca-Swiss Quick Release Clamp** | Aluminum + `1/4"-20` anti-twist pin | Mounts onto the `6.6 × 30 mm` CoG adjustment slot |
| 4 | **M6 × 20 mm SHCS** + 1× **Ø6 Dowel Pin** | Class 12.9 / Stainless 304 | Bolts Adapter Plate to KR1410 ISO-50 flange (PCD 50) |
| 4 | **M6 × 16 mm SHCS** | Class 12.9 / Stainless 304 | Bolts L-Bracket V2 to Adapter Plate (PCD 70, counterbored) |

### Electronics, Cables & Lighting

| Qty | Part | Notes |
|---:|---|---|
| 1 | **Sony A7 IV (`ILCE-7M4`)** + Lens | Tested with FE 28-70mm / 24-70mm GM; shoots 100/120 fps |
| 1 | **90° Right-Angle HDMI Type-A Cable (High-Flex)** | 3–5 m ultra-thin braided cable; passes cleanly through `+X` rib window |
| 1 | **USB Capture Card (4K60 / 1080p120)** | Elgato Cam Link 4K or Magewell USB Capture for low-latency Clean HDMI |
| 1 | **90° Right-Angle USB-C 10Gbps Cable (High-Flex)** | 3–5 m; carries Sony CrSDK trigger commands & fast clip auto-transfer |
| 1 | **SanDisk 2TB External Portable SSD** | USB-C 3.2 Gen 2 (`~1050 MB/s`); dedicated high-speed drive for raw 120fps ingest, FFmpeg scratch/output, and multi-take event archive |
| 1 | **Dummy Battery (NP-FZ100) or USB-C PD Supply** | Continuous AC power so the camera never dies mid-event |
| 1–2 | **150W–300W Continuous LED Lights (Flicker-Free)** | Mandatory for `1/250 s` shutter speed at `120 fps` without banding |
| 1 | **Heavy Steel Pedestal + E-Stop + Safety Mat/Zone** | Anchors the KR1410 base against high-acceleration reaction torque |

### Tools & Equipment

- 3-axis CNC vertical machining center (designed for **Makino PS105** with Ø8 / Ø10 endmills — all internal corners `R5.0 mm` / `R6.0 mm`).
- Metric hex keys (`5 mm` for M6), torque wrench (`8–10 Nm` for M6), blue Loctite 243.
- Velcro cable ties & braided cable sleeve for dressing HDMI + USB-C along robot links.

---

## Mechanical & FEA design

### Key EOAT V2 Dimensions

| Feature | Dimension | Engineering Rationale |
|---|---|---|
| Total EOAT + Camera Payload | `~2.97 kg` (`29.7%` of `10 kg`) | Leaves >70% torque margin for crisp high-speed sweeps |
| L-Bracket Outer Envelope | `156.0 × 121.0 × 92.0 mm` | Compact cantilever keeping CoG close to wrist axis |
| Inner Clear Span Between Ribs | `136.0 mm` | Clears Sony A7 IV body (`131.3 mm`) by `2.35 mm/side` (zero contact) |
| CNC Rubber Retaining Pocket | `124.0 × 62.0 × 1.0 mm` (`R4`) | Locks base rubber pad against shear under 5G braking |
| Base Rubber Pad Protrusion | `2.0 mm` proud above aluminum | Guarantees **only elastomer** touches the camera body |
| `+X` Rib HDMI/USB-C Window | Triangular truss, `R6.0 mm` corners | Full door-opening & plug access while keeping `≥12 mm` load-bearing frame |
| Cable Strain-Relief Slot | `6.0 × 18.0 mm` on back flange | Zip-tie/Velcro anchor point preventing connector yank |

### 5G Emergency Braking FEA (SolidWorks COSMOSWorks)

Static linear analysis on `SonyA7IV_Offset_L_Bracket_V2.SLDPRT` (`6061-T6 (SS)`, yield `275 MPa`) with fixed rear mounting face (`Z = 0`) and `100.0 N` (`-Y`) braking load (`5G × 2.0 kg`) on the camera shelf:

| Mesh Pass | Element Size | Nodes | Elements | Peak von Mises | Max Displacement |
|---|---:|---:|---:|---:|---:|
| Coarse | `5.0 mm` | `70,523` | `44,747` | `1.133 MPa` | `0.00318 mm` |
| Medium | `3.5 mm` | `135,853` | `89,083` | `1.216 MPa` | `0.00319 mm` |
| Fine (Converged) | `2.98 mm` | `194,495` | `129,482` | **`1.183 MPa`** | **`0.00319 mm`** |

- **Result:** `FoS ≈ 232×` against yield, `0.0%` displacement drift, `2.79%` stress drift (`trusted`). Peak deflection of `3.19 µm` eliminates mechanical micro-blur at `120 fps`.

---

## Electrical & signal architecture

<img width="1200" alt="GlamBOT Hardware and Software Co-Design Architecture including SanDisk 2TB SSD" src="docs/images/hw_sw_architecture.svg" />

> [!TIP]
> **Interactive Tabbed Diagram (Live Web App):** GitHub README disables JavaScript for security, so the SVG above uses pure CSS animated signal arrows. Open the **[Interactive 7-Tab Architecture Explorer (GitHub Pages)](https://jessekayman.github.io/GlamBOT-KR1410-SonyA7IV/)** to click through **Hardware**, **GlamBOT Studio**, and **Steps 1 → 4** live!

```text
                       ┌──────────────────────────────────────┐
                       │         LAPTOP / KIOSK PC            │
                       │    (GlamBOT Studio Orchestrator)     │
                       └──┬──────────┬──────────┬──────────┬──┘
                          │          │          │          │
        Ethernet LAN      │   USB3   │   USB-C  │  HDMI    │  Wi-Fi
      (TCP/IP / ROS2)     │  (UVC)   │ (CrSDK)  │   Out    │  (HTTP)
                          ▼          │          │          ▼
               ┌──────────────────┐  │          │   ┌─────────────┐
               │ Kassow KR1410    │  │          │   │ Client TV / │
               │ Controller Box   │  │          │   │ QR Download │
               └────────┬─────────┘  │          │   └─────────────┘
                        │            │          │
                 Robot Arm Cable     │    ┌─────┴─────┐
                        │            │    │  USB-C    │  (90° High-Flex,
                        ▼            │    │  10Gbps   │   zip-tied to
               ┌──────────────────┐  │    └─────┬─────┘   L-Bracket slot)
               │ ISO-50 Flange +  │  │          │
               │ EOAT V2 + Pads   │  │          ▼
               │  ┌────────────┐  │  │   ┌────────────────┐
               │  │ Sony A7 IV ├──┼──┴───┤ USB Capture    │
               │  └────────────┘  │ HDMI │ Card (4K60)    │
               └──────────────────┘ 90°  └────────────────┘
```

### Communication Interfaces

| Link | Physical Layer | Protocol / API | Data Exchanged |
|---|---|---|---|
| Laptop ↔ KR1410 | Ethernet Cat6 LAN | `TCP/IP Socket (JSON)` or `ROS 2 DDS` via CBun | Trajectory ID, speed scale, `START/STOP/HOME`, `50–100 Hz` joint feedback, `MOTION_DONE` |
| Laptop ↔ Sony A7 IV | `USB-C 10Gbps` High-Flex | `USB PTP/MTP` via **Sony CrSDK** | `Rec Start/Stop` trigger, `120 fps` config, auto-download raw clip (`2–4 s`) |
| Sony A7 IV ↔ Laptop | `HDMI Type-A` → Capture Card | `Clean HDMI 1080p60/4K60` → `UVC` | Zero-lag live video feed for client framing |
| Laptop ↔ SanDisk 2TB SSD | `USB-C 3.2 Gen 2` (10Gbps) | Direct Block Storage (`exFAT` / `NTFS`, `~1050 MB/s`) | Direct raw clip ingest (`raw/`), FFmpeg Speed-Ramp scratch/output (`rendered/`), SQLite session archive |
| Laptop ↔ Client | HDMI Out + Wi-Fi LAN | Display + `HTTP/REST` QR Server | Full-screen review Kiosk + instant phone download |

> [!WARNING]
> **Hardware gotchas before powering on:**
> 1. **Remove the Sony neck-strap triangular rings.** Under 5G acceleration, loose metal strap rings rattle loudly and can strike the side gusset ribs.
> 2. **Always leave service loops at Joints 5, 6, and 7.** Tightly taped cables will shear internal HDMI conductors after a few dozen wrist rotations.
> 3. **Anchor both cables to the `6 × 18 mm` strain-relief slot** on the L-Bracket V2 back flange with a Velcro strap — never let cable weight hang directly on the Sony HDMI or USB-C ports.
> 4. **Use Flicker-Free LED lights.** Standard office LEDs flicker at 50/60 Hz and produce dark rolling bands at `1/250 s` shutter speed.

---

## Build guide

### Step 1: CNC machine the aluminum parts & cut the rubber pads
Machine `KR1410_ISO50_Adapter_Plate.STEP` and `SonyA7IV_Offset_L_Bracket_V2.STEP` from **Aluminum 6061-T6** (optional matte black anodizing to eliminate lens reflections). Laser-cut or waterjet the two `3.0 mm` EPDM/Silicone pads from `SonyA7IV_Rubber_Damping_Pads.STEP`.

✅ **Check:** The base rubber pad drops cleanly into the `124 × 62 × 1.0 mm` pocket and sits `2.0 mm` proud above the aluminum shelf.

### Step 2: Assemble the ISO-50 Adapter Plate onto KR1410
Insert the `Ø6 mm` dowel pin into the KR1410 `Tool IO house 50` flange, seat the `Ø31.5 mm` spigot flush, and torque the `4× M6×20 mm` bolts in a star pattern (`8–10 Nm` with blue Loctite 243).

✅ **Check:** Zero axial play; alignment pin fully engaged.

### Step 3: Mount L-Bracket V2 & apply rubber pads
Bolt `SonyA7IV_Offset_L_Bracket_V2` to the Adapter Plate using `4× M6×16 mm` SHCS on PCD 70. Bond the base rubber pad into the CNC pocket and the rear bumper pad (`112 × 32 × 3 mm`) onto the inner back wall using 3M VHB / 467MP adhesive.

✅ **Check:** All M6 heads sit completely flush below the counterbores (`6.5 mm` deep).

### Step 4: Mount Sony A7 IV & balance Center of Gravity
Remove the camera's triangular strap rings. Mount the Arca-Swiss clamp onto the `6.6 × 30 mm` shelf slot, attach the Sony A7 IV, and slide the plate fore/aft until the lens+body CoG sits centered over the shelf.

✅ **Check:** Camera bottom rests exclusively on the `2 mm` proud rubber pad; both side ribs clear the body by `~2.35 mm/side` with zero contact.

### Step 5: Route HDMI & USB-C through the `+X` rib window
Open the Sony A7 IV left I/O doors through the `+X` rib window, plug in the 90° HDMI Type-A and 90° USB-C cables, and lock both cables to the `6 × 18 mm` rear strain-relief slot using a Velcro strap. Route the braided bundle along the KR1410 links with generous service loops.

✅ **Check:** Jog Wrist Joints 5–7 through their full trajectory at 10% speed — verify zero cable tension or snagging.

### Step 6: Configure Sony A7 IV for Tethered Slow-Mo
Set Sony A7 IV to:
- **Movie Mode:** `100p / 120p` (or `S&Q 120fps → 24fps`), Shutter `1/250 s`, Manual Focus or Continuous Eye-AF.
- **HDMI Info Display:** `Off` (Clean HDMI feed).
- **USB Connection:** `PC Remote` (enables CrSDK trigger & auto-transfer).

✅ **Check:** Live View appears cleanly on the laptop via Capture Card and CrSDK triggers a test recording.

### Step 7: Dry-run the Orchestrator & Safety Interlocks
Run a low-speed (`20%`) dry run of the full cycle (`Countdown → Rec Start → Sweep → Rec Stop → Transfer → FFmpeg Speed Ramp → Kiosk Review`) before ramping up to full GlamBOT speed.

✅ **Check:** Rendered slow-motion clip plays back automatically on the Kiosk screen within ~10–15 seconds of robot completion.

---

## Software architecture & orchestrator

### Complete Software Stack

1. **CAD / Simulation / Offline Trajectory:** `SOLIDWORKS 2025 + COSMOSWorks` (EOAT & FEA), `MATLAB Robotics System Toolbox` or `ROS 2 + MoveIt 2` (7-DoF IK, S-curve trajectories, Look-At TCP orientation lock).
2. **Robot Controller Layer:** `Kassow CBun / Teach Pendant OS` (real-time trajectory execution, ISO/TS 15066 collaborative safety, TCP/IP & ROS 2 interface).
3. **Camera & Live View Layer:** `Sony Camera Remote SDK (CrSDK)` over USB-C + `OpenCV / DirectShow (UVC)` for Clean HDMI capture.
4. **Post-Processing & Sharing Layer:** `FFmpeg` (NVENC hardware-accelerated Speed Ramp + music + logo overlay) + `FastAPI / Local QR Server`.
5. **Central Orchestrator (Custom App):** **`GlamBOT Studio Orchestrator`** (Python + PyQt6 or Electron + React) tying all 4 layers into a single state machine:

```text
IDLE → LIVE_PREVIEW → COUNTDOWN (3-2-1) → RECORDING_MOTION → AUTO_TRANSFER → RENDER_SPEEDRAMP → CLIENT_REVIEW → EXPORT_QR
```

### Why a dedicated Orchestrator software is required

Running disconnected off-the-shelf tools (Teach Pendant + Sony Imaging Edge + Windows Explorer + CapCut) breaks down immediately in real operation:
- **Timing Desync (1–3 s error):** Manually pressing record and then launching the robot creates inconsistent offsets, ruining automated Speed Ramp curves. The Orchestrator triggers `Rec Start` exactly `200 ms` before `Motion Start` (`<20 ms` jitter).
- **15-Second vs. 10-Minute Turnaround:** One click handles countdown, synchronized capture, USB-C ingest, FFmpeg slow-motion rendering, and full-screen Kiosk playback automatically.
- **Live Take Selection:** Clients can watch Live View, exit to compare `Take 1 / Take 2 / Take 3` side by side, hit **Retake**, or scan a **QR code** for their favorite clip.
- **Centralized Safety Interlock:** Blocks robot motion unless `Robot == READY`, `Camera == CONNECTED`, `SanDisk 2TB SSD == MOUNTED (> 20 GB free)`, and `Safety Zone == CLEAR`.

---

## Using it

| Action | When | What happens |
|---|---|---|
| **Select Trajectory** | `IDLE` | Loads preset 7-DoF Look-At path (*Sweep*, *Orbit*, or *Low-to-High*) |
| **Live View Mode** | `LIVE_PREVIEW` | Displays full-screen Clean HDMI feed on the client Kiosk monitor |
| **Click `START`** | `LIVE_PREVIEW` | Runs 3-2-1 countdown → triggers Sony A7 IV → executes KR1410 sweep |
| **Review Takes** | `CLIENT_REVIEW` | Loops rendered Slow-Motion clip; switch between Take 1 / 2 / 3 |
| **Click `Export QR`** | `CLIENT_REVIEW` | Generates local Wi-Fi QR code so the client downloads the MP4 immediately |
| **Press `E-Stop`** | Anytime | Immediately cuts robot drive power and aborts recording |

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Dark rolling horizontal bands in 120 fps video | Room lights are flickering at 50/60 Hz. Switch to Flicker-Free continuous LED lights and match shutter to `1/200 s` or `1/250 s`. |
| Sony A7 IV doesn't respond to USB-C trigger | Verify camera menu `USB Connection = PC Remote` and close Sony Imaging Edge Desktop (only one app can hold the CrSDK USB handle). |
| HDMI Live View shows camera menus/icons | Set `Setup → External Output → HDMI Info. Display = Off`. |
| Micro-blur during fast robot sweeps | Confirm all 8× M6 bolts are torqued with Loctite, camera is centered on the CoG slot, and the pedestal is rigidly anchored. |
| Cable tugging near Wrist Joint 7 | Add a `10–15 cm` service loop between Joint 6 and the L-Bracket rear strain-relief slot. |

---

## CAD & render gallery

<img width="1200" alt="EOAT V2 with rubber damping pads and Sony A7 assembled" src="docs/images/eoat_v2_rubber_pads_sony_a7.png" />

<img width="1200" alt="L-Bracket V2 5G FEA von Mises stress contour" src="docs/images/fea_5g_stress_v2.png" />

<img width="1200" alt="KR1410 ISO-50 Adapter Plate 2D/3D technical guide" src="docs/images/adapter_plate_2d_guide.png" />

<img width="1200" alt="6-view EOAT hardware breakdown" src="docs/images/eoat_6views_render.png" />

<img width="1200" alt="6-view Full Kassow KR1410 with Sony A7" src="docs/images/kr1410_6views_render.png" />

---

## Limits and ideas for v2

- **Real-time Dynamic Look-At Tracking:** Integrate a depth/vision sensor (RealSense / OpenCV face tracker) over ROS 2 so the TCP tracks a moving subject dynamically rather than a fixed target coordinate.
- **DMX Lighting Sync:** Trigger studio strobe/LED intensity ramps synchronized with the slow-motion peak frame.
- **Motorized Follow-Focus:** Add a lightweight wireless FIZ motor (Tilta Nucleus-Nano) triggered by the Orchestrator as the camera-to-subject distance changes along the sweep.
- **Wireless Tally & Countdown LED Ring:** Mount a small RGB LED ring above the lens driven via KR1410 Tool I/O so the subject always knows exactly when to look at the lens.

---

## License

MIT License — Built by **Vo Ho Duy Khang** (Robotics Thesis Project).
