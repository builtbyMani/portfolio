# Manikanta Srigade — Personal Portfolio

Systems engineering portfolio covering physical computing, bio-hardware, embedded controls, computer vision, and applied ML.

## Tech Stack
- Vanilla Semantic HTML5
- Responsive Modern CSS (dark/light color-scheme support, reduced-motion compliance)
- Vanilla JavaScript (IntersectionObserver scroll reveals, dynamic year)
- Deployable directly to Vercel, Cloudflare Pages, or GitHub Pages

## Projects Featured
1. **HOTARU 2.0** — Animated desk companion lamp with 4-DOF servo kinematics, ESP32-S3 voice perception, and pure-Python parametric CAD.
2. **CELL-4B** — Airgapped hardware security module on Raspberry Pi 4B with 6-tier bio-spectrometry & laser speckle proof-of-life gating.
3. **MotorDriver II** — 3-phase induction motor speed control using MediaPipe gesture recognition, rolling smoother, and ESP32 DAC.
4. **Schemdraw Skills** — Coding model skills for generating electrically accurate schematics and circuit diagrams.
5. **State of Charge** — Battery SoC estimation integrating Extended Kalman Filter with LightGBM residual correction.
6. **DIY Flight Controller** — ESP32 quadcopter flight controller with MPU6050 sensor fusion and dual-loop PID.
7. **Gesture Motor Control** — Real-time OpenCV & MediaPipe gesture pipeline streaming directional motor commands over Wi-Fi.
8. **AlgoDevs** — Decentralised task bounty and payout marketplace governed by Algorand smart contracts.

## Deployment to Vercel

```bash
# Push to your GitHub repository
git init -b main
git add .
git commit -m "feat: complete portfolio with HOTARU 2.0 and CELL-4B"
git remote add origin https://github.com/builtbyMani/<YOUR-REPO-NAME>.git
git push -u origin main
```

Then import the repository directly on [Vercel](https://vercel.com/new). No build step required (Root Directory: `./`).
