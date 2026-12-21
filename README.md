# SonoSim POCUS

An open-source, browser-based Point-of-Care Ultrasound (POCUS) training simulator built with HTML5, JavaScript, and Three.js.

- **Live Simulator:** https://sonosim.netlify.app/
- **Repository:** https://github.com/shahz99/sonosim-pocus

## Overview
Commercial Point-of-Care Ultrasound (POCUS) simulators often cost thousands of dollars, limiting bedside knobology and clinical interpretation practice for medical students, residents, and International Medical Graduates (IMGs). **SonoSim POCUS** removes hardware and financial barriers by delivering interactive bedside ultrasound simulation directly in any modern web browser.

## Key Features
- **Imaging Modes:** Interactive **B-Mode** (default startup), **M-Mode**, **Color Doppler**, **Power Doppler**, and **Pulsed-Wave (PW) Doppler**.
- **Knobology & Measurement Controls:** Real-time Gain, Depth, Freeze/Unfreeze, and interactive **electronic calipers** for distance measurements.
- **3D Anatomical Visualization:** Interactive Three.js / WebGL anatomical reference views synchronized with ultrasound probe orientation.
- **Clinical Protocols & Diagnostic Algorithms:** Structured teaching workflows aligned with **ACEP**, **ATLS (eFAST)**, **Lung BLUE**, **ASE FoCUS**, and **WINFOCUS** guidelines.
- **Zero-Install Web Architecture:** Runs entirely client-side with no backend server, accounts, or proprietary plugins required.

## Tech Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **3D & Graphics:** Three.js (WebGL) + HTML5 2D Canvas
- **Hosting / Deployment:** Netlify / GitHub Pages

## Quick Start (Run Locally)
1. Clone this repository:
   ```bash
   git clone https://github.com/shahz99/sonosim-pocus.git
   cd sonosim-pocus
   ```
2. Open `index.html` directly in Chrome, Safari, Firefox, or Edge, **or** serve it with Python:
   ```bash
   python3 -m http.server 8000
   ```
3. Navigate to `http://localhost:8000`.

## Project Structure
```text
sonosim-pocus/
├── index.html          # Self-contained POCUS simulator web application
├── README.md           # Documentation, protocols, and setup instructions
├── LICENSE             # MIT License (OSI-approved)
├── CONTRIBUTING.md     # Guidelines for clinical & code contributors
├── CODE_OF_CONDUCT.md  # Community standards
├── netlify.toml        # Static deployment configuration for Netlify
└── .gitignore          # Ignored local OS and editor files
```

## Contributing
Contributions from clinicians, medical educators, and web developers are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request or issue.

## Clinical & Educational Disclaimer
SonoSim POCUS is developed strictly for **educational and simulation purposes**. It is not an FDA-cleared or certified medical device and must **not** be used for patient diagnosis, clinical decision-making, or medical treatment. Protocol summaries are for learning reference only; always consult primary guidelines from ACEP, ATLS, ASE, and WINFOCUS.

## License
This project is licensed under the [MIT License](LICENSE).
