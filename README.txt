GrandM Portable Launcher - Ready to build
=========================================

This folder is ready to be built into a portable Windows .exe using electron-builder.
The final executable name will be "GrandM.exe" (productName is GrandM).

Steps to build (on Windows):
  1. Install Node.js LTS (>=18) for Windows: https://nodejs.org/
  2. Open PowerShell in this folder.
  3. Run:
     npm install
     npx electron-builder --win portable --x64
     # or: npm run dist:portable
  4. After building, find the portable exe in the ./dist folder.
     It will be named like: GrandM-Portable-0.1.0.exe or similar depending on builder.

Notes:
  - Replace assets/startup.wav with your trap-style MP3/WAV for the intro.
  - Replace assets/icon.ico if you want a different icon.
  - The app is offline demo-only and won't connect to GTA or external servers by default.
