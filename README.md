# NEXT RAILS — Railway Operations Simulator

A browser-based 3D railway driving experience built with Three.js and Vite.

## Features
- Real-time 3D railway environment with terrain, trees, track, catenary and a six-car electric train
- Train traction and braking controls with keyboard support
- Speed, distance and mission progress telemetry
- Cab-follow and external chase camera modes
- Responsive operations dashboard and fullscreen mode

## Run locally
```bash
npm install
npm run dev
```

Build with `npm run build`.

## Controls
- W: throttle (hold)
- S: brake (hold)
- H: horn
- C: switch camera
- R: reset
- Use the on-screen sliders and buttons for touch or mouse controls.

## Deployment
This is a static Vite app. Build using `npm run build` and publish the `dist` directory to Cloudflare Pages (build command: `npm run build`, output directory: `dist`).

## Technical note
The current release is a playable prototype with a procedural scenic route and simplified train dynamics. It does not yet implement signaling interlocking, timetable AI, authentic rolling-stock data, multiplayer networking or a calibrated Open Rails physics model.
