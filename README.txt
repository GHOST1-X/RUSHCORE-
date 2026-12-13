RUSHCORE  -  how to run
=======================

OPTION 1 (easiest)  Double-click index.html. Needs internet the first time (loads Three.js r128 from cdnjs).

OPTION 2 (recommended for phones / testing on LAN)  Run a tiny local server:
  Windows: double-click start.bat        Mac/Linux: ./start.sh
  Then open  http://localhost:8080  (on a phone use http://<your-pc-ip>:8080, landscape).

OFFLINE: download https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js
and save it as  vendor/three.min.js  (the game uses it first, CDN only as fallback).

CONTROLS
  Touch: left thumb = move (push fully to sprint), right side = look. Buttons: FIRE, JUMP, SLIDE, CROUCH, AIM, RELOAD, DODGE, EXECUTE.
  Keyboard: WASD move, Space jump, Z slide, C crouch, X/Shift dodge, R reload, V aim, F fire, E execute, T inspect, 1-5 / Q weapons.
  Jump into a tall wall (up to 16m) to CLIMB. Low walls mantle.

START: launch logo, then a character loading slideshow (tap SKIP or wait), then TAP TO START.

LOBBY: LOBBY / LEGEND (suits, hair, outfits) / ARMORY (stats + inspect) / FINISHERS (rank-locked executions) / ONLINE (region, ping, friends, leaderboard - simulated, no live servers yet) / SETTINGS (preset, weather, time of day, FPS).
