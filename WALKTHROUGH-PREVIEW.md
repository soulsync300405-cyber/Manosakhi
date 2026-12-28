# ManoSakhi walkthrough preview (preview branch only)

Branch: `walkthrough-videocall-preview` — production, demo and backend are untouched. This is a standalone preview; it does not call Supabase, ElevenLabs or any ManoSakhi backend.

## Preview URL
https://raw.githack.com/soulsync300405-cyber/Manosakhi/walkthrough-videocall-preview/walkthrough-preview.html

(githack shows a one-time external-content notice; choose Continue. Alternatively open `walkthrough-preview.html` from this branch and serve it with any static server.)

## What is implemented
- Restored 3D room world (12 × 9 m): wood floor, rug, window/curtains, sofa, coffee table, chairs, table, bookshelf, desk, plant, lamp, counter, wall art, warm + daylight lighting and shadows.
- Dual camera: seamless blended first-person / third-person toggle with `V` or the on-screen button; drag to look, scroll to zoom in third person.
- Movement: `WASD`/arrows, `Shift` to run, `E` to sit/stand (sofa and chairs; companion sits beside you), `Esc` closes the studio/releases pointer lock. Circle-vs-AABB collision against furniture and room bounds.
- Mobile: virtual joystick, drag-look, and Run / E / V touch buttons on coarse pointers.
- Companion: A* pathfinding on a 0.5 m grid with obstacle avoidance, replanning as you move, follow distance, facing you when idle, sitting beside you.
- Player + companion selection/customisation: male/female, face width, eye/lip colour, hair style (long/short/bun/ponytail/curly/bob/bald) and colour, skin tone, height, body build, wardrobe — kurta, saree, sherwani, lehenga (Indian) and T-shirt/hoodie/dress/shirt+jeans (casual) — outfit/accent colours, glasses, earrings, bindi, watch, scarf/dupatta, cap. Saved in `localStorage` (`manosakhi-walkthrough-preview-v1`) only.
- Procedural animation: idle breathing/sway, walk, run, sit, wave, speaking lip movement and head motion, periodic blink.
- HUD: live FPS, camera mode, position, companion state (including A* waypoint count).

## Honest limitations
- Characters are original procedural stylised figures built from primitives in code. They are **not photoreal and not MetaHuman**, and no external character assets are used.
- Voice uses the browser's built-in `speechSynthesis` if available (preferring an en-IN voice). It is not a recorded human and not ElevenLabs; if unavailable, only lip/head animation is shown and the UI says so. Lip movement is approximate, not phoneme-accurate lip-sync.
- FPS depends on the device GPU; the HUD shows the real measured rate. In the cloud test browser (software rendering, 1920 × 959) it measured about 6 FPS; expect substantially higher on a normal GPU laptop/phone.
