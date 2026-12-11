# VEKTAR :: Volumetric Surgical Navigator
[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-LAUNCH_VEKTAR-ff5500?style=for-the-badge)](https://vvvdnt.github.io/vektar-surgical-navigator/)


**Zero-hardware, browser-native touchless cranial imaging interface powered by real-time computer vision.**

VEKTAR turns any standard RGB webcam into a spatial medical scan controller. Designed for high-contrast, low-glare environments, it enables clinicians, medical students, and field medics to magnify, pan, and contrast-shift axial brain imaging without touching a mouse, keyboard, or proprietary depth sensor.

---

## Real-World Use Cases

Most touchless medical interfaces target expensive operating theaters using specialized infrared arrays or LiDAR hardware. VEKTAR focuses on environments where dedicated sensor rigs are not practical:

1. **Neuroanatomy & Cadaver Dissection Labs**  
   Medical students and residents working with formalin-preserved specimens cannot handle laptops or tablets to cross-reference physical anatomy against axial MRI slices. VEKTAR enables hands-free inspection on any standard lab monitor.
2. **Austere & Field Medical Triage**  
   Mobile field hospitals, disaster response units, and resource-constrained clinics rarely have access to specialized touchless radiology consoles. VEKTAR runs completely client-side in a browser with zero backend infrastructure or external sensor hardware.
3. **Bio-Isolation & Neuro-ICU Bedside Consults**  
   During infectious isolation or emergency trauma intake, clinicians wearing full PPE can magnify cranial structures and toggle inverted contrast modes from a distance without contaminating shared workstations.

---

## Gesture Control Matrix

VEKTAR tracks 21 3D hand landmarks in real time and calculates Euclidean distances between key joints (`Thumb Tip [4]`, `Index Tip [8]`, `Middle Tip [12]`, `Middle MCP [9]`, and `Wrist [0]`) to execute commands:

| Gesture | Visual Trigger | Action | HUD State |
| :--- | :--- | :--- | :--- |
| **Pinch & Move** | Thumb + Index distance `< 0.05` | Engages **4.0x magnification** and maps hand X/Y coordinates to live spatial panning | `PINCH: INSPECT & PAN` |
| **Open Palm** | Default resting state | Releases magnification lock and snaps back to **1.0x full-field** cranial view | `PALM: FULL VIEW` |
| **Closed Fist** | Middle Tip to Wrist distance `< 0.25` | Toggles **Inverted High-Contrast Mode** (`invert + hue-rotate`) to isolate high-density tissue boundaries | `FIST: CONTRAST LOCK` (Red Alert UI) |

---

## Technical Architecture

* **Core Engine:** Vanilla HTML5, CSS3, and ES6 JavaScript (zero build step, zero framework overhead).
* **Computer Vision:** Google **MediaPipe Hands** running client-side via WebAssembly for low-latency 21-point skeletal tracking.
* **Telemetry & HUD:** Dual-pane split viewport rendering a mirrored HTML5 Canvas skeletal cyber-mesh overlay alongside hardware-accelerated (`will-change: transform`) cranial imaging, live X/Y coordinate readouts, and a central targeting reticle.
* **Privacy by Design:** All camera processing runs locally in browser memory. No video frames or imaging data are sent to external servers.

---

## Project Structure

    VEKTAR medical-slicer/
    ├── index.html              # Self-contained tracking engine, HUD styling, and gesture controller
    ├── cosmos_406759264.gif    # Dynamic axial brain MRI sequence
    └── README.md               # Documentation

---

## Quick Start

1. Clone or download this repository.
2. Open the folder in **VS Code**.
3. Start a local server (such as the **Live Server** extension) and launch `index.html`.
   * *Note: Browser security policies require `localhost` or `HTTPS` to grant webcam access.*
4. Allow camera permissions and hold one hand upright in view of the webcam.

---

## Engineering Roadmap

- [ ] **Native DICOM / NIfTI Parsing:** Integrate `Cornerstone.js` or `Niivue` to scrub directly through multi-slice `.dcm` and `.nii` volumetric datasets via hand elevation.
- [ ] **Signal Smoothing:** Add a 1D Kalman or exponential moving average filter on landmark coordinates to reduce micro-jitter at high zoom levels.
- [ ] **Two-Hand Spatial Controls:** Add dual-hand pinch-to-scale and 3D rotational axes for full volumetric mesh inspection.

---

## Disclaimer

VEKTAR is an experimental computer vision prototype built for educational, research, and demonstration purposes. It is not a certified medical device and is not intended for clinical diagnosis or surgical decision-making.
