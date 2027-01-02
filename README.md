# Neon Night Drive

A Three.js night-driving game built from scratch: hard-surface detailed car
(lofted shell, panel gaps, mesh grille, slatted vents, roof scoop, mirrors,
rear wing, diffuser, exhaust, housing/ring/lens lamps), clear-coat paint with
a CubeCamera environment captured from the street, wet-road planar reflections
with puddle mask and Fresnel, neon bloom (threshold 1, HDR), volumetric raymarched (24-step, depth-based)
headlight/street-lamp cones with rain, velocity-buffer motion blur + FOV widening,
GTAO + contact shadows + following shadow camera, surface imperfection
(dirt, cracks, tyre marks, worn lane lines), spring chase camera with lean,
and an ACES teal/orange colour grade with sliders (press G).

Controls: WASD / arrows to drive, Space brake, 1/2/3/4 = Back/Side/Front/Drive
views, P photo mode (depth of field), G grade panel. Touch buttons on mobile.

Maps: Neon City, Harbor, Sakura (signs, fog, lamps and props change).
Modes: Roam (free drive), Race (countdown, 10 checkpoint gates, timer,
miss penalty, best time saved), Showroom (room with turntable car, 1/2/3 views).
Friend Room: Create Room to get a code, friend joins with the code
(peer-to-peer WebRTC). You see each other's car, map changes sync,
and starting Race starts it for both.

Big upgrade (prompt pack): 5 cars + garage (paint, wing, engine/brake/tire
upgrades, credits/XP/level saved), vehicle physics (gears, RPM, acceleration
curves, braking/reverse, handbrake drift + tire smoke, wet grip, weight
transfer, suspension), AI traffic with lane keeping and collisions, 5 AI race
opponents with position tracking, 5 maps (Neon City, Harbor, Sakura, Mountain,
Countryside), weather (rain/clear/storm thunder) and day/dusk/night, engine
audio that follows RPM, minimap, RPM/gear HUD, chase/close/hood/cockpit
cameras (C), manual gears (M, Shift/Ctrl), pause (Esc), Ultra quality,
mobile handbrake, Friend Room leave button.
Honest limits: cars are procedural variants of one detailed model (not GLB
assets), world is themed endless streets per map (not one connected open
world), multiplayer is peer-to-peer prototype (no authoritative server).

Arcade upgrade (Forza/Asphalt feel, original cars/art): curved track with
hills (road, buildings, traffic, gates and multiplayer follow the curve),
nitro (N / touch flame, filled by drift + near misses, exhaust flames, FOV
kick), drift angle + combo multiplier with floating points, near-miss bonus,
speed lines, wall sparks + crash slow motion, skid marks, 3-lap races with
7 AI opponents and a results screen, main menu + 12 career events with stars,
clean HUD (H), auto quality drop under 42 FPS, and extra car detail
(interior with seats/dashboard/steering wheel, brake calipers, carbon-fiber
aero, license plate, rear light bar).
Dhaka map (inspired by Dhaka street racing videos, original art): UIU / East
West University / Metro Rail / Expressway / National Parliament signs, moving
metro train on elevated track, parliament silhouette, lotus sculpture,
location labels, and a red Dhaka Sedan in the garage.
