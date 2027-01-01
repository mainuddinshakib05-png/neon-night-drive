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
