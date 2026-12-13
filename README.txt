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

v7 CHANGES
  - Minimap: small circle (top-left); TAP it to expand to the full map with POI names, tap again to close.
  - HUD: FIRE / JUMP / SLIDE / CROUCH / AIM / RELOAD / DODGE / EXECUTE are now icon-only circles in a thumb arc.
  - New 3D maps (pick in LOBBY, above SOLO/SQUAD): ALPINE HAVEN (snow research base + helipad),
    DUST TOWN (desert town, pylons, substation), NEON LOTUS (twin towers, lotus plaza, bay).

v8 CHANGES
  - Lobby restyled (Free Fire layout): profile/RP + LOGIN placeholder, tap-to-cycle MAP/MODE/WEATHER/TIME list,
    bottom bar LEGEND/WEAPON/FINISHERS/ONLINE, big START button with match card. Works as GUEST (no login needed).
  - SETTINGS (gear, top-right): IN-MATCH (look sensitivity, button size/opacity, minimap, double jump, HUD layout editor),
    DISPLAY (graphics, performance mode, high-res, shadow, filter, FPS, weather, time), SOUND (master volume, mute),
    ACCOUNT & BASIC (guest status, login placeholders, language, backup/restore, reset).
  - In-match: players-alive and kills chips (top-right). HUD editor: drag any action button, save.

v9 CHANGES
  - In-game gear icon (top-right, next to the alive/kills chips; Esc on keyboard) pauses the match and opens
    IN-MATCH / DISPLAY / SOUND settings, the HUD layout editor (CUSTOMIZE) and EXIT TO LOBBY. X resumes.

v10 CHANGES (Cyber-Hunter-inspired, original designs)
  - GLIDE: tap the wing button (or G) while airborne above ~2.5 m. Slow fall + forward speed, wings on avatar.
  - HUNTER ABILITIES: pick in LOBBY (ABILITY): DASH (invulnerable burst), SHIELD (80% damage cut), SCAN (enemy markers through walls), JET (rocket lift).
    In-match ability button (or Q) with cooldown ring. Both buttons can be moved in the HUD layout editor.
  - AVATAR: cyber kit on every character (visor, shoulder plates, chest core, thruster pack, glide wings).
  - MAP: ORIGIN CITY (core tower, stepped skyline rooftops, docks, terraces, reactor ruins, floating islands, monorail).
  - Display filter: new "Cyber" colour grade.

v11 CHANGES
  - New map ISLAND CITY (lobby MAP list): floating island with white/red/orange district, tower cluster, arena ring,
    helipad plazas, roads and water channels, rocky cliff rim. Same layout is exported as island_city.glb (open in Blender / any glTF viewer).

v12 CHANGES
  - AVATAR (lobby left list, 6th entry): CLASSIC / R-SERIES MALE / R-SERIES FEMALE. Blue-black tech jacket with R logo,
    white belt, cargo pants with blue panels, blue/white sneakers, fingerless cyan-cuff gloves, curly hair (male) / long hair + ponytail (female).
    Applies to the lobby hero and in-match player, fully animated on the existing rig.
