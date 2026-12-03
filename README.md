# DSX POD Demo

**Live:** https://chimin11.github.io/DSX-POD-Demo/

An interactive 3D educational walkthrough of the NVIDIA Vera Rubin DSX POD — the container is the AI factory. Runs in the browser on desktop and mobile, English by default with a 中文 toggle.

## Chapters

1. **One Rack, One Computer** — an uncabled Vera Rubin NVL72 rack
2. **Line Up the Racks, Then Cable** — three rack groups on a polished studio floor, gold rack-to-rack cabling goes in
3. **Integrated Into the Container** — segmented floor assembly, switchgear, control panel, fire suppression, coolant mains, ladder trays and the Spectrum-X cable light-up (10.5 miles of networking cable)
4. **Sealed and Shipped Whole** — the shell closes as glass, then solidifies; 28,500 kg, 10 million components
5. **Dry Coolers** — zero water consumption, fans spin up
6. **800 VDC Power Center** — one power center per POD on a twin busway; DSX MaxLPS for policy-driven power control
7. **The Container Is the AI Factory** — campus scale-out, from studio black to desert dusk

## Controls

- **Chapters / Play** — jump to any chapter or play straight through (~49 s)
- **Open doors** — side doors open onto each rack group
- **Twin** — digital-twin overlay: rack heat map, coolant supply/return flow and power flow, with simulated readouts
- **X-ray** — see through the container shell
- **中文 / EN** — language toggle, remembered per device
- Drag to orbit, scroll or pinch to zoom

## Tech

Single `index.html`, three.js r128 loaded from CDN, all textures drawn in code. No build step.

## Sources

- NVIDIA GTC keynote (Vera Rubin DSX POD segment)
- NVIDIA press release, 2026-10-21
- [NVIDIA DSX POD product page](https://www.nvidia.com/en-us/data-center/products/dsx/pod/), updated 2026-12-01

## Notice

Personal technology-education project (個人科技教育作品), based on NVIDIA's public materials. NVIDIA, Vera Rubin, Spectrum-X and DSX are trademarks of NVIDIA Corporation. Figures are taken from the sources above; the 3D scene, layout and all readouts in the Twin overlay are illustrative. The switchgear faces are textured from a frame of NVIDIA's keynote render.

---

Made by CHIMIN. Design · Threads [@chimin_design](https://www.threads.com/@chimin_design)
