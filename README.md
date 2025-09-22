# Butterfly Loop - Static Version

This is the static web deliverable version of your butterfly WebGL demo.

## Files needed for deployment:
- `index.html` - Main HTML file
- `scene.splinecode` - Spline 3D scene data
- `draco_decoder.wasm` - WASM decoder for 3D geometry
- `draco_wasm_wrapper.js` - JavaScript wrapper for WASM

## How to run:
1. **Local testing**: Any HTTP server (avoid file:// protocol due to CORS)
   ```bash
   python3 -m http.server 8000
   # or
   npx serve .
   # or
   php -S localhost:8000
   ```

2. **Deploy anywhere**: Upload all 4 files to any web host
   - GitHub Pages
   - Netlify
   - Vercel
   - Any static hosting service

## What was removed:
- Next.js framework dependency
- React dependencies
- Node.js server requirement
- All build processes

## Result:
- 100% portable static files
- Works on any web server
- No Node.js required
- Same WebGL performance