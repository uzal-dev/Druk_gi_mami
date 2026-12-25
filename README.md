# NEON COAST — Browser Edition

A browser-playable 3D open-world city driving and delivery game, adapted from the original Python/Panda3D concept.

## Play locally
Because this project uses JavaScript modules, serve it from a local web server rather than opening `index.html` directly.

### Option A: Python
```bash
python3 -m http.server 8000
```
Then visit http://localhost:8000

### Option B: VS Code
Install the Live Server extension, right-click `index.html`, and choose **Open with Live Server**.

## Deploy to Vercel
1. Create a new GitHub repository.
2. Upload `index.html`, `style.css`, and `game.js` to the repository root.
3. Import the repository at https://vercel.com/new.
4. Keep the framework preset as **Other**.
5. Leave Build Command and Output Directory empty (or use `.` as the output directory if prompted).
6. Deploy.

The project is static and does not require a Python runtime, build command, or environment variables.

## Controls
- W/A/S/D: walk / accelerate, reverse, steer
- Shift: sprint on foot
- Space: brake while driving
- F: enter or exit the orange car
- R: reset the car
- H: show help
- Mobile: on-screen controls

## Notes
- Three.js is loaded from jsDelivr, so an internet connection is needed.
- This browser edition focuses on exploration, driving, traffic, and delivery missions.
- It does not reproduce the original desktop-only Panda3D runtime.
