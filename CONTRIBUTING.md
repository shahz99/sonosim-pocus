# Contributing to SonoSim POCUS

Thank you for your interest in improving **SonoSim POCUS**! We welcome contributions from physicians, medical students, sonographers, and developers.

## Ways to Contribute
- **Clinical Modules & Protocols:** Propose new POCUS views, diagnostic flowcharts, or pathology modules aligned with ACEP, ATLS, Lung BLUE, ASE FoCUS, or WINFOCUS guidelines.
- **Visual & Shader Improvements:** Improve WebGL/Three.js anatomical models, acoustic speckle rendering, or Doppler physics.
- **Open-Access Case Integration:** Link properly attributed, de-identified CC-licensed educational clips (never upload Protected Health Information / PHI).
- **Bug Fixes & UI/UX:** Report browser issues, mobile layout bugs, or accessibility improvements.

## Submitting a Pull Request
1. Fork the repository and create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. Test your changes locally in a browser (`python3 -m http.server 8000`).
3. Ensure no patient-identifiable data (PHI) or copyrighted proprietary media is included.
4. Commit your changes with clear messages and open a Pull Request describing the clinical or technical change.

## Attribution & Data Privacy
All contributed clinical media must be fully de-identified and compatible with open-source distribution (e.g., CC BY / CC BY-SA or original procedural assets).
