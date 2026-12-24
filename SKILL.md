---
name: floorplan-to-3d
description: "Turn a floor-plan image (for example a builder's brochure page) into one self-contained HTML file with an interactive 3D model of the flat: dollhouse and top views, a GTA-style third-person walk-through with an animated avatar, a phone joystick, modern minimal furniture that can be switched off, and headless-Chrome checks. Use when the user shares a floor plan and asks for a 3D view, 3D model, walk-through or virtual tour of a flat, apartment or house, or asks to change a model built this way."
---

# Floor Plan to 3D Walk-Through

Turn a floor plan into one HTML file that shows the flat in 3D. The model has a dollhouse view, a top view and a game-style walk-through with a third-person avatar. It runs in a modern browser on a computer or a phone.

This file records everything learned while building the first model: the client rules, every correction, the build steps, the technical design, the checks and the pitfalls. Follow it to get the finished result on the first attempt instead of after five rounds of feedback.

✅ IMPLEMENTED: the reference model [reference/apartment-3d.html](reference/apartment-3d.html) (Flat 4 · 2 BHK, west facing, 1355 sft) passes every check in [scripts/](scripts/). Last verified on 24 December 2026.

## Contents

- [One-Click Use](#one-click-use)
- [What the Model Includes](#what-the-model-includes)
- [Rules From Client Feedback](#rules-from-client-feedback)
- [Corrections Log](#corrections-log)
- [Inputs and Defaults](#inputs-and-defaults)
- [Build Workflow](#build-workflow)
- [Plan Data Format](#plan-data-format)
- [Architecture](#architecture)
- [Verification](#verification)
- [Lessons Learned](#lessons-learned)
- [Common Tweaks](#common-tweaks)
- [Known Limits](#known-limits)
- [Files in This Skill](#files-in-this-skill)
- [Worked Example: Flat 4](#worked-example-flat-4)

## One-Click Use

### Start a new model

Attach the floor-plan image in a chat and send this message. Only the image is required:

```text
Use the floorplan-to-3d skill on the attached floor plan.
Flat: <name, for example "Flat 7 · 3 BHK">
Facing: <for example "east">   Area: <for example "1620 sft">
Ceiling height: <leave out to use 10 ft>
Anything special: <for example "for a client presentation">
```

The agent fills any gaps with the values in [Inputs and Defaults](#inputs-and-defaults) and lists each assumption in its reply.

### Change an existing model

```text
Use the floorplan-to-3d skill. In <path to the .html file>, swap the L-shaped sofa for a 3-seater and a 1-seater.
```

### What you get back

- One HTML file. Double-click it to open it; there is nothing to install and no server.
- The file needs an internet connection, because three.js and the character load from the jsDelivr CDN.
- A plain-language summary of what was built, how it was checked, and the assumptions made.

### Install on another computer

Copy the whole `floorplan-to-3d` folder into `~/.copilot/skills/` on that computer. The checks need Node.js 22 or newer and Google Chrome.

## What the Model Includes

✅ IMPLEMENTED in the reference model.

### Views

- **Dollhouse**: the flat from above at an angle, without the ceiling. Drag to rotate, scroll to zoom, right-drag to pan. A slider lowers the walls from 10 ft to 1 ft. Room labels with sizes can be switched off.
- **Top view**: straight down, like the brochure plan.
- **Walk-through**: inside the flat at eye level, with the ceiling, lights, turning fans and a city outside the windows.

### Walk-through

- A third-person avatar (an animated Ready Player Me character) with a GTA-style camera behind the right shoulder. A 1st-person option is in the menu.
- Room buttons jump to a good starting spot in each room. A tag at the bottom of the screen shows the current room and its size.
- Walls, the shut main door, the closed half of the sliding door, railings and furniture stop the avatar.

### Realism

- Windows with frames, glass, a centre mullion and granite sills; curtains and a roller blind; toilet ventilators and a utility grill where the plan shows them.
- Door frames, wooden doors (interior doors shown open), a shut main door, granite thresholds and a glass sliding door to the sitout.
- Procedural paintings, a wall clock that shows the real time, ceiling lights, warm spotlights and turning ceiling fans.
- Skirting and cornice lines, tiled bathrooms, a subway-tile kitchen backsplash and soft ambient-occlusion shadows in corners.
- A made-up city skyline about 22 floors below the flat, seen through the windows.

### Furniture toggle

- "Furniture & decor" on: modern furniture and decor.
- Off: an empty flat that keeps only the builder fittings (kitchen platform, sink and backsplash, WCs, vanities and showers).

### Phones

- A joystick at the bottom left, Look ▲ ▼ buttons on the right, and drag-the-screen to look around.
- The menu collapses by itself in the walk-through. Portrait screens get a wider field of view, and graphics settings are lighter for speed.

## Rules From Client Feedback

Apply these by default. They come from five rounds of corrections on the first model; the [Corrections Log](#corrections-log) shows where each one came from.

### Look and furniture

1. Keep it clean and client-ready: modern, minimal and spacious. When in doubt, leave it out.
1. Living room: one sofa set only, either an L-shaped sectional or a 3-seater plus a 1-seater. Add a round coffee table, a rug, and a floating TV console with a wall-mounted TV. No armchairs.
1. No TV in any bedroom.
1. No fridge or other free-standing appliance on show in the living or dining area. The washing machine stays in the utility area.
1. Bedrooms: a platform bed, two nightstands and one wardrobe. Only the master bedroom gets a study desk, by the window.
1. Dining: a table for four and nothing else on the floor, with a wall clock above it.
1. Kitchen: handleless cabinets, a quartz top, a subway-tile backsplash, a hob with a chimney, the sink by the window, and wall cabinets.
1. Balcony or sitout: two lounge chairs, a small round table and at most three plants.
1. Keep walkways clear, about 3 ft wide where the room allows (beside the bed in a small bedroom about 2 ft is acceptable), and keep every door swing and window clear.
1. Add real-home details everywhere: window frames and sills, curtains, paintings, a clock, door frames, ceiling lights, fans, skirting and cornice.

### Empty flat

1. The furniture toggle hides furniture and decor but keeps builder fittings.
1. Empty rooms must still read clearly: a pure white ceiling, warm off-white walls, a darker skirting line, a white cornice and ambient-occlusion shadows where surfaces meet.

### Walk-through and camera

1. Make it feel like a game, with a third-person avatar walking ahead of the camera.
1. Use a GTA-style indoor camera: low, close and over the right shoulder. It must never rise above the head or look down from the ceiling.
1. The camera always stays behind the avatar. Left or right on the joystick (or A / D, ← / →) turns him, and the camera swings round with him. The user never has to correct the camera.
1. Up or down on the joystick walks forward or steps back. Stepping back keeps him facing forward.
1. Looking up and down works three ways: the ▲ ▼ buttons, the R / F keys, and dragging with the mouse or a finger.
1. The avatar must look like a real person and animate (idle, walk, run). A capsule figure is only an offline fallback.
1. The camera must not pass through walls, the ceiling or tall furniture.

### Phones

1. Show the joystick only on touch screens.
1. Collapse the menu in the walk-through on narrow screens.
1. Stop phones from enlarging the text.

### Talking to the user

1. Reply in plain language: what changed, how it was checked, what is assumed, and what was not checked.
1. Remind the user to reload the page after a change.
1. Present the ceiling height, colours and decor as assumptions; only room sizes and openings come from the plan.

## Corrections Log

Each round of feedback on the first model, what changed, and the rule it left behind.

| Round | User asked | What changed | Rule kept |
|-------|------------|--------------|-----------|
| 1 | Turn the brochure floor plan into a 3D view of the flat | One HTML file with walls, door and window openings, floors, furniture and room labels; dollhouse, top and walk-through views; a wall-height slider; walking collision | Room sizes must match the plan labels; deliver one self-contained file |
| 2 | Look more like a real house: windows, paintings, a wall clock. Add an option to remove all furniture. Make the walk-through game-like with a third-person avatar, all-direction movement, looking up and down by button or mouse, and a joystick on phones | Window frames, glass and granite sills; curtains and a roller blind; procedural paintings; a live wall clock; door frames; ceiling lights and fans; a city outside. A "Furniture & decor" toggle that keeps builder fittings. An avatar with a follow camera; R / F keys and ▲ ▼ buttons; scroll zoom; a 1st-person option; a touch joystick; a collapsible menu; a shut main door | Real-home details by default; the empty flat keeps builder fittings |
| 3 | The camera goes way up; make it look like GTA 6 inside a house. Make the avatar better looking | An over-the-shoulder camera at neck height with tight tilt limits that pushes in at walls; an animated Ready Player Me character; a warm low sun, room spotlights, a vignette and a wider field of view on phones | The camera stays low behind the shoulder; the avatar is a real-looking, animated person |
| 4 | More spacious, modern furniture with fewer pieces: one L-shaped sofa (or a 3-seater and a 1-seater), no TV in the bedrooms, a fridge in the dining area, skip some furniture. With furniture removed the walls all look alike: add shadows and separate the ceiling from the walls | An L-shaped sectional, round coffee table, floating TV console, modern beds and wardrobes and a charcoal kitchen. Removed the armchairs, bedroom TVs, Bedroom 2 desk, office chairs, second master wardrobe and extra plants. Warm walls, a white ceiling, skirting and cornice, and ambient occlusion | Fewer, modern pieces; no bedroom TVs; empty rooms need depth cues |
| 5 | Remove the fridge: it does not look good for clients, keep it clean. Keep the camera behind him in third person, so moving the joystick right turns him and the camera | Removed the fridge. Left and right now turn the avatar and the camera follows behind him; stepping back keeps him facing forward | No appliances on show in living or dining areas; the camera follows on its own |

## Inputs and Defaults

### Read from the floor plan

- Flat name, type (for example 2 BHK), facing and area.
- Each room's name and inside size label, for example `10'5" × 16'11"`.
- The wall layout, and which walls are outer walls.
- Doors: position, width, hinge end and swing side, and which door is the main door.
- Windows, toilet ventilators, kitchen windows, utility grills, sliding doors and open arches.
- The balcony or sitout outline and its railing.
- AC ledges or shafts outside the flat.
- Builder fittings drawn on the plan: kitchen platform and sink, WCs, wash basins and showers.

Brochure plans label room sizes but rarely door or window positions. Measure those in pixels against a labelled room width. A short Python script with Pillow in a throwaway virtual environment works; delete the environment afterwards.

### Defaults when the plan is silent

| Item | Default | Where in the code |
|------|---------|-------------------|
| Ceiling height | 10 ft | `H` |
| Door height | 7 ft | `DOOR_H` |
| Window | sill 3 ft, head 7 ft | `WALLS` openings |
| Toilet ventilator | 5.25 ft to 7 ft | `WALLS` openings |
| Kitchen-to-utility window | 3.5 ft to 7 ft | `WALLS` openings |
| Outer wall | 9 in (0.75 ft) | wall lines |
| Main inner wall | about 7 in (0.6 ft) | wall lines |
| Toilet and puja partitions | 4 in (0.33 ft) | wall lines |
| Balcony railing | 3.5 ft: 1.25 ft solid plus glass | `PARAPETS` |
| AC ledge wall | 3 ft | `PARAPETS` |
| Eye height in 1st person | 5.25 ft | `EYE` |
| Floor level | about 22 floors up (city 220 ft below) | `city` block |
| Walk-through sun | warm, low, from the balcony side | `SUN_WALK` |
| Colours | warm off-white walls, white ceiling, light floor tiles, pink bathroom tiles | `M` |
| Style | modern minimal | `buildFurniture` |

Ask the user only when the plan cannot be read, for example an unclear room size or door. Otherwise use the defaults and list them in the reply.

## Build Workflow

Start from the reference model rather than writing a new one. It already has every feature and fix below, so a new flat only needs new plan data, furniture and checks.

1. **Read the plan.** List each room with its size and convert feet and inches to decimal feet (10'5" = 10.417 ft). Check that room sizes plus wall thicknesses add up across the plan, and note any mismatch.
1. **Set up coordinates.** Put the origin at the plan's top-left outer corner, with +x to the right, +z down the plan and y up, all in feet. Write down the wall lines, for example `X1 = 0.75` after a 9 in outer wall and `X2 = X1 + 10.417` at the next wall face.
1. **Copy the reference.** Copy [reference/apartment-3d.html](reference/apartment-3d.html) into the output folder, for example `<workspace>/apartment-3d/apartment-3d.html`.
1. **Replace the plan data and every plan-specific spot.** Work through [Places to change in the reference](#places-to-change-in-the-reference).
1. **Lay out furniture** with `place()`, following [Rules From Client Feedback](#rules-from-client-feedback) and [Furniture placement](#furniture-placement).
1. **Set viewpoints and room buttons.** See [Viewpoints](#viewpoints).
1. **Run the checks** in [Verification](#verification). Write a plan-specific check file with routes between rooms and points that must be blocked. Fix and rerun until everything passes with `errors: []`.
1. **Review screenshots** of the dollhouse, the top view, the empty dollhouse and every room in third person. Compare them with the plan: room proportions, doors, windows and fittings.
1. **Clean up.** Delete screenshots and temporary folders, and keep test files out of the delivered folder.
1. **Report** to the user in plain language, using [Talking to the user](#talking-to-the-user).

## Plan Data Format

All plan data sits in one block near the top of the script, under the comment "Plan data, in feet".

### Rooms

```javascript
{ id: 'drawing', name: 'Drawing', size: `10'5" × 16'11"`, rect: [X1, Z1, X2, ZD], floor: 'tile', label: [6, 12.6] },
```

- `rect` is the room's inside faces, `[x0, z0, x1, z1]`.
- `floor` is `tile`, `bath`, `grey` (utility and balcony) or `concrete` (ledges).
- Leave out `name` for areas that are not rooms, such as AC ledges. They get no label, room button or ceiling light.
- `size` is the label text shown in the dollhouse and in the room tag.

### Walls and openings

```javascript
{ r: [X5, ZU, X6, ZU2], open: [                                       // kitchen | utility
  { a: 19.71, b: 22.46, y0: 0, y1: DOOR_H, kind: 'door', hinge: 'a', into: 1 },
  { a: 22.76, b: 25.2, y0: 3.5, y1: 7, kind: 'window' },
] },
```

- `r` is the wall footprint, `[x0, z0, x1, z1]`. The longer side sets the wall's direction.
- `a` to `b` is the opening's span along the wall in plan coordinates, and `y0` to `y1` is its height.
- `kind` is one of:
  - `window`: frame and glass, plus a centre mullion when wider than 3 ft and a granite sill when the sill is below 5 ft.
  - `door`: a frame and a leaf, with interior doors drawn open at 80°. `hinge` is `'a'` or `'b'` (the hinge end), and `into` is `1` or `-1` (the side of the wall the leaf swings into).
  - `door` with `main: true`: dark wood, drawn shut, and it blocks walking.
  - `slider`: two glass panels with the open half at the `a` end. The closed panel blocks walking.
  - `grill`: vertical bars every 0.4 ft, for the utility area.
  - `open`: an arch with no door, such as dining to kitchen.
- Openings that start at the floor get a granite threshold.
- Wall pieces that start below 4.5 ft block walking. The pieces above doors do not.

### Low walls

```javascript
{ r: [X7, 11.6, 34.18, SZ0], h: 3.5, glass: true },
```

With `glass: true` the wall is a 1.25 ft solid base with a glass panel and a metal rail up to height `h`.

### Viewpoints

```javascript
drawing: [[7.4, 13.4], [3.2, 3.6]],          // [standing point, point to look at]
sitout: [[29.0, 15.4], [34, 15.9], -0.25],   // optional pitch, used in 1st person
```

- Stand near the room's entrance and look at its best side (a window, the bed or the TV wall), with open floor in front.
- In third person the avatar steps up to 3 ft further into the room if that gives the camera at least 0.25 ft more room behind him.
- `ROOM_BUTTONS` lists `[id, label]` pairs for the room buttons, in order.

### Places to change in the reference

Search for these when adapting the reference to a new plan.

| What | Search for | Notes |
|------|-----------|-------|
| Page title and menu header | `<title>`, `<h1>`, `class="sub"` | Flat name, facing and area |
| Assumptions note | `class="note"` | Ceiling height and what is illustrative |
| Heights | `const H`, `DOOR_H`, `EYE` | |
| Wall lines | `const X1`, `const Z1`, `const SX` | |
| Rooms, walls and low walls | `ROOMS`, `WALLS`, `PARAPETS` | |
| Viewpoints and buttons | `VIEWPOINTS`, `ROOM_BUTTONS` | |
| Middle of the flat | `CENTER` | The sun and the dollhouse camera aim here |
| Slab and ceiling outlines | `FOOTPRINTS` | Flat, balcony and ledges |
| Rooms with warm spotlights | `for (const id of ['drawing'` | Living, dining, kitchen and bedrooms |
| Ceiling fans | `fanBlades` | Living room and bedrooms |
| Exterior wall faces | `faceMat` | Balcony and ledge rooms get exterior paint |
| Furniture and decor | `buildFurniture` | The whole layout |
| Walk-through start room | `gotoRoom('drawing')` in `setMode` | Use the living room's id |
| Sun direction | `SUN_WALK`, `SUN_DOLL` | The walk-through sun comes in from the balcony side |
| Shadow area | `sun.shadow.camera` | ±32 ft must cover the whole flat |
| Floor level | `-220` in the city block | About 10 ft per floor |
| Dollhouse and top framing | camera positions in `setMode` | Scale them up for bigger flats |
| Wall slider | `id="wallH"` | `max` must equal `H` |

### Furniture placement

```javascript
place(piece, x, z, rotation, { solid = true, y = 0.02, group = furniture });
```

- Every builder makes a piece whose front faces +z. `rotation` turns it about the vertical axis: `0` faces +z (down the plan), `Math.PI` faces −z, `Math.PI / 2` faces +x and `-Math.PI / 2` faces −x.
- A `solid` piece gets a walking collider from its bounding box, but only if it starts below 3 ft, so wall cabinets and paintings never block.
- Inside `buildFurniture`, `fit` puts a piece in the `fittings` group, which stays in the empty flat. `deco(y)` hangs non-solid decor at height `y`.

| Builder | What it makes |
|---------|---------------|
| `sofaPart(w, d, seats, { armL, armR, cornerR, pillows })` | Low modern sofa section on black legs; two sections make an L |
| `coffeeTable()` | Round marble top on a black pedestal, with a book and a vase |
| `mediaWall(w, tvW, tvH)` | Floating oak console with a wall-mounted TV |
| `diningSet()` | 5 × 3 ft oak table for four with upholstered chairs |
| `bed(W, L, headH)` | Platform bed with a channel headboard, pillows and a throw |
| `nightstand(s)` | Floating drawer with a globe lamp |
| `wardrobe(w, d, h)` | Oak wardrobe with slim black handles |
| `desk(w, d)` and `diningChair()` | Study desk and chair |
| `counterRun(len)`, `wallCabinets(len)`, `hob()`, `chimney()`, `kitchenSink()` | Kitchen |
| `washer()` and `utilitySink()` | Utility area |
| `wc()`, `vanity(len)` and `shower()` | Bathrooms |
| `mandir()` | Puja unit |
| `loungeChair()`, `roundTable()` and `plant(seed)` | Balcony |
| `odu()` | AC outdoor unit |
| `flat(w, d, mat)` | Rug or floor patch |
| `curtains(width, top, bottom, mat)` and `rollerBlind(width, top, drop)` | Window dressing |
| `painting(w, h, kind)` | Procedural art: 0 sunset, 1 colour fields, 2 circles, any other number a seascape |
| `wallClock(r)` | Clock that shows the real time |

Sizes that worked in the reference rooms, which are 10 to 11 ft wide:

- Living room: L-sectional sections of 7.8 ft and 3.4 ft, 3 ft deep; a 2.8 ft round coffee table; a 6.4 ft TV console with a 4 × 2.3 ft TV; a 7.4 × 7 ft rug.
- Beds: 6 × 6.8 ft in the master bedroom and 4.8 × 6.6 ft in Bedroom 2. Wardrobes 2 ft deep and 7.5 ft high.
- Kitchen: counters 2 ft deep with the top at 2.75 ft; wall cabinets from 4.9 ft.

## Architecture

### Libraries

| Library | Version and source | Used for |
|---------|--------------------|----------|
| three.js | 0.170.0 (r170) ES modules from jsDelivr, through an import map | All 3D work |
| three.js add-ons | Same version | `OrbitControls`, `CSS2DRenderer` (labels), `RoundedBoxGeometry`, `RoomEnvironment`, `GLTFLoader`, `SkeletonUtils`, `EffectComposer`, `RenderPass`, `GTAOPass`, `OutputPass` |
| Character models | three.js r170 examples on the jsDelivr GitHub CDN | `readyplayer.me.glb` (the person) and `Xbot.glb` (idle, walk and run clips) |

There is no build step, no npm install and no local server.

### File layout

The HTML file runs top to bottom in these sections:

1. CSS and the HTML for the menu, room tag, look buttons, joystick, vignette and load-error message.
1. Error capture into `window.__errors`, and a "couldn't start" message after 12 seconds.
1. Imports and touch detection (`isTouch`).
1. Plan data.
1. Materials: canvas textures (floor tiles, subway tiles, paintings, building fronts) and the `M` material table.
1. Mesh helpers `add`, `box`, `rbox`, `cyl` and `disc`, where y is the bottom of each part.
1. Scene setup: renderer, label renderer, sky, environment, lights, camera, orbit controls and ambient occlusion.
1. Floors, slab, ceiling, ceiling lights, fans and the city.
1. Walls with openings (`buildWalls`, rebuilt when the wall slider moves).
1. Furniture builders and `buildFurniture`.
1. Room labels.
1. Walk-through: collision, camera, avatar, character loading, controls and joystick.
1. UI and modes (`setMode`) and the render loop.
1. The `window.app` test hook.

### Rendering and lighting

| Setting | Dollhouse and top view | Walk-through |
|---------|------------------------|--------------|
| Sun position, from `CENTER` | (−25, 45, 20) | (60, 17, 6): low, from the balcony |
| Sun colour and intensity | `0xfff1dc`, 2.2 | `0xffc58a`, 5 |
| Hemisphere light | 0.6 | 0.45 |
| Environment light | 0.6 | 0.5 |
| Ceiling, lights, fans and city | Hidden | Shown |
| Room labels | Shown (toggle) | Hidden |

- Tone mapping is Neutral. The environment is `RoomEnvironment` through a PMREM generator.
- Shadows are PCF soft from the sun only: a 4096 px map (2048 on phones) covering ±32 ft, bias −0.0004, normal bias 0.02.
- Warm spotlights (`0xffc98f`, intensity 60, range 17 ft, no shadows) light the living room, dining area, kitchen and bedrooms. Each room also has a glowing ceiling disc.
- Ambient occlusion runs through an `EffectComposer` on a half-float target (4× MSAA on computers, none on phones): `RenderPass`, then `GTAOPass` (radius 1.5, thickness 1.5, 16 samples or 8 on phones), then `OutputPass`.
- The pixel ratio is capped at 2 (1.5 on phones). Fog from 400 to 1800 ft hazes only the city. A CSS vignette darkens the walk-through's edges.

### Colours and finishes

| Surface | Value |
|---------|-------|
| Painted walls | `0xe4ddd2`, roughness 0.92 |
| Ceiling and cornice | `0xffffff` |
| Skirting | `0xb9ae9f`, 0.33 ft high, 0.05 ft deep |
| Cornice size | 0.22 ft high, 0.12 ft deep |
| Exterior walls | `0xe0d9cb` |
| Cut wall tops in the dollhouse | `0x77736e` |
| Floors | 2 ft tiles in `#eae2d7` |
| Bathrooms | 1 ft pink floor tiles and 1 ft white wall tiles |
| Sofa | `0x8f8c87` fabric with `0xc8963e` accent pillows |
| Wood | light oak `0xc9a77c`, dark wood `0x4a3222` |
| Kitchen | charcoal `0x4b4e52` cabinets, quartz `0xe8e5df` top |

### Walls

- `buildWalls(cap)` cuts each wall into boxes around its openings. Each box is split at room edges so every face gets the finish of the room it faces: paint, bathroom tile or exterior paint.
- Tile textures use world-space UVs in feet (`worldUV`), so tiles keep their real size on any surface.
- `wallTrims` adds skirting and cornice as thin strips on painted faces only.
- The wall slider rebuilds the walls at a lower height. The walk-through always uses full height.

### Collision

- The walker is a circle of 0.5 ft radius, tested against boxes: walls, the shut main door, the closed slider panel, low walls, and solid furniture and fittings.
- Movement is tested on x and z separately, so the avatar slides along walls.
- The walker must stay within 0.8 ft of a named room, which keeps him inside the flat.
- Hidden furniture does not block. If the walker starts inside a collider, for example after furniture is switched back on, he moves freely until he is out.

### Third-person camera

| Setting | Value |
|---------|-------|
| Pivot | The avatar's neck, 5.0 ft up |
| Offset | 1.1 ft to the right and 0.5 ft up |
| Distance | 7 ft; scroll changes it between 2.5 and 9 ft |
| Default tilt | −0.12 rad (slightly down) |
| Tilt limits | −0.6 to 0.45 rad (±1.2 rad in 1st person) |
| Follow | The camera's heading eases towards the avatar's at a rate of 6 per second |
| Walls | A ray from the pivot stops the camera 0.35 ft short of walls, glass, the ceiling and large furniture, and never closer than 0.3 ft |
| Smoothing | Snaps in at once, eases out at a rate of 4 per second |
| Height | Kept between 1 ft and 0.5 ft below the ceiling |
| Avatar fade | Fades down to 25% opacity when the camera is within about 1.8 ft, hidden under 0.9 ft |
| Field of view | 70°, or 82° in portrait |

The camera's ray tests wall and ceiling meshes, plus furniture and fittings whose bounding radius is over 0.4 ft. Small parts such as handles and pipes are skipped so the camera does not jitter. The list is rebuilt when walls change and when the furniture toggle changes.

### Controls

| Action | Computer | Phone |
|--------|----------|-------|
| Walk forward or step back | W / S or ↑ / ↓ | Joystick up or down |
| Turn (the camera follows) | A / D or ← / →, also Q / E | Joystick left or right |
| Look around | Drag the mouse | Drag the screen |
| Look up or down | R / F, Page Up / Page Down, or the ▲ ▼ buttons | The ▲ ▼ buttons |
| Run | Hold Shift | Not available |
| Camera distance | Scroll | Not available |

- Speeds: walk 4.5 ft/s, run 9 ft/s, step back 2.7 ft/s; turn 1.8 rad/s; look buttons 1.2 rad/s; dragging 0.005 rad per pixel.
- The joystick has a 0.2 dead zone.
- Dragging turns the camera and the avatar together, with no lag. Only key and joystick turns ease the camera round.
- Stepping back plays the walk clip in reverse. Turning on the spot plays small steps.
- Held keys are released when the window loses focus and when the mode changes.

### Character

1. Load `readyplayer.me.glb` and `Xbot.glb` from `https://cdn.jsdelivr.net/gh/mrdoob/three.js@r170/examples/models/gltf/`.
1. Map bone names with `'mixamorig' + bone.name`.
1. Build per-bone offsets (`boneOffsets`) that first turn each avatar bone to point the same way as its X Bot bone. This changes the avatar's A-pose rest into X Bot's T-pose, so the arms come out right.
1. Retarget the idle, walk and run clips with `SkeletonUtils.retargetClip`, with `scale` set to the ratio of hip heights so the feet stay on the floor. Do this before scaling the model.
1. Scale the model by 3.28084 (metres to feet) and turn it by π, because the model faces +z and the avatar faces −z.
1. Blend idle, walk and run by speed. Scale the walk clip's speed by speed ÷ 4.3 and the run clip's by speed ÷ 9.5 so the feet match the ground.
1. Set `frustumCulled = false` on the skinned meshes.
1. If loading fails, keep the simple built-in figure.

### User interface

- The menu holds the flat name and subtitle, mode buttons, the furniture toggle, and the assumptions note. In the dollhouse it also has the wall slider and the labels toggle. In the walk-through it has the 3rd/1st person buttons, room buttons and control hints. The – / ☰ button collapses it.
- Touch screens get the `touch` class on `body`, which shows the joystick in the walk-through and raises the room tag above it.
- The hints change with the device and must always match the real controls.
- A message appears if the 3D view has not started after 12 seconds, which usually means there is no internet connection.

### Test hook

`window.app` exposes `setMode`, `setView`, `gotoRoom`, `walk`, `joy`, `avatar`, `camera`, `sun`, `blocked`, `roomAt`, `wallColliders`, `furnColliders` and `ROOMS` for the checks. `window.__errors` collects page errors.

## Verification

### Run the checks

Point `MODEL` at the model's HTML file and run the two general suites. Each suite takes about a minute, prints one line per check, and saves screenshots in `OUT`.

```bash
SKILL=~/.copilot/skills/floorplan-to-3d
MODEL="file://$HOME/path/to/apartment-3d.html"
OUT=$(mktemp -d)
for suite in desktop phone; do node "$SKILL/scripts/shoot.mjs" "$MODEL" "$OUT" "$SKILL/scripts/$suite.json"; done
```

Run the plan-specific file the same way. Set `CHROME=/path/to/chrome` if Google Chrome is not in `/Applications`.

### Step format

Each suite is a JSON array of steps. Within a step the harness does: `touch`, `js`, `keyDown`, mouse actions, `touchStart`, `wait`, `shot`, `keyUp`, `touchEnd`, then `after`.

| Field | Meaning |
|-------|---------|
| `name` | Step name; also the screenshot's file name |
| `touch` | `[width, height]`: switch to phone emulation and reload the page |
| `js` | JavaScript to run first; its value is printed |
| `keyDown`, `keyUp` | Press or release `KeyW`, `KeyS`, `KeyA`, `KeyD`, `KeyR`, `KeyF`, `ArrowLeft` or `ShiftLeft` |
| `mouseDrag` | `[x0, y0, x1, y1]` |
| `mouseHold` | `[x, y, milliseconds]` |
| `wheel` | `[x, y, deltaY]` |
| `touchStart` | `[x, y, x2, y2]`: put a finger down, drag it and keep holding |
| `touchEnd` | Lift the finger |
| `wait` | Milliseconds to wait; the default is 2000 |
| `shot` | Save a screenshot |
| `after` | JavaScript to run at the end; its value is printed |
| `note` | Free text that the harness ignores |

On the 390 × 844 phone screen the joystick centre is (91, 753) and the look-up button is at (348, 381).

### Expected results

| Check | Passes when |
|-------|-------------|
| Every suite's first and last lines | `errors: []` |
| `d05-toggle-collisions` | Fittings still block when the flat is empty, furniture blocks when shown, and every furniture collider is free when hidden |
| `d06-walk-start`, `m02-walk` | `characterLoaded: true`; on the phone the menu is collapsed and the touch hint is shown |
| `d07-start-points` | `blockedStarts: []` and `crampedCamera: []` |
| `d08-room-*` | `cameraFt` of at least 3 in every room |
| `d20-key-W`, `m03-joystick-up` | `forwardFt` about 3.6 on the computer and over 3 on the phone, with `turned: 0` |
| `d21-key-D`, `m04-joystick-right` | `turned` about −1.4 or lower and `movedFt: 0`; on the phone `camTrailsBy` is above 0 mid-turn |
| `d22-camera-behind`, `m05-camera-behind` | `camMinusFacing: 0` and `behindDot` about −0.99 (−1 is straight behind) |
| `d23-key-S`, `m06-joystick-down` | `forwardFt` below 0 and `avatarMinusFacing: 0`; on the phone `walkTimeScale` is below 0 |
| `d24-mouse-drag`, `m07-swipe-look` | `turned` equals `camTurned` (−0.5) |
| `d25-first-person` | `avatarVisible: false` and `eyeFt: 5.25` |
| `m08-look-up-button` | Pitch rises to 0.45 |
| `m09-first-person-turn` | Turns without moving, with `cameraFollows: true` |
| Plan-specific file | `failedRoutes: []`, `mustBlockFailures: []`, the doorway walk ends in the next room, and the stuck avatar walks out |

### Plan-specific checks

Copy [scripts/plan-flat4.json](scripts/plan-flat4.json), keep it outside the delivered folder, and rewrite its coordinates for the new plan:

- **Routes**: lines through each doorway between rooms, for example entrance to living to dining to kitchen to utility, and passage to each bedroom and toilet. Every point at 0.1 ft spacing must be walkable.
- **Must block**: a point outside the main door, a line through a wall between two rooms, the closed slider panel, a window sill, and the main door itself.
- **Doorway walk**: hold W through a doorway and check that the room changes.
- **Stuck escape**: start inside a furniture collider and check that the avatar can walk out.

### Screenshot review

- Dollhouse and top view: every room is in the right place and proportion, doors and windows match the plan, and wall tops do not flicker.
- Empty dollhouse: only the builder fittings remain.
- Each room in third person: the avatar is visible, the camera is behind his shoulder, nothing cuts through walls, and the room looks clean.
- Phone: the joystick, look buttons and room tag do not overlap, and the menu is collapsed.
- Look only at the screenshots that matter, because image views per chat are limited, then delete them.

### Definition of done

- [ ] Room sizes match the plan labels, and doors, windows and fittings are where the plan shows them.
- [ ] The desktop, phone and plan-specific checks pass with `errors: []`.
- [ ] Screenshots of the dollhouse, top view, empty flat and every room have been reviewed.
- [ ] Every rule in [Rules From Client Feedback](#rules-from-client-feedback) holds.
- [ ] No unused builders or materials remain (run the cross-check below).
- [ ] Screenshots and temporary folders are deleted, and only the HTML file is delivered.
- [ ] The reply lists the changes, the checks, the assumptions and anything not checked.

Cross-check materials and builder functions after adding or removing furniture:

```bash
python3 - path/to/apartment-3d.html <<'PY'
import re, sys
src = open(sys.argv[1]).read()
start = src.index('const M = {')
block = src[start:src.index('\n};', start)]
defined = set(re.findall(r'^\s+([a-zA-Z]+):', block, re.M))
used = set(re.findall(r'\bM\.([a-zA-Z]+)\b', src))
print('materials used but not defined:', sorted(used - defined) or 'none')
print('materials defined but unused:', sorted(defined - used) or 'none')
unused = [f for f in re.findall(r'^function (\w+)\(', src, re.M) if len(re.findall(r'\b%s\b' % f, src)) == 1]
print('functions never called:', unused or 'none')
PY
```

## Lessons Learned

### Environment and tools

- The npm registry on this machine is ADP's internal Artifactory, which has no `three` or `esbuild` package. Load three.js 0.170.0 from jsDelivr with an import map instead; with no build step, the page opens straight from `file://`.
- jsDelivr's flat file listing for the three.js GitHub repository returns 403. List the example models through the GitHub contents API instead: `https://api.github.com/repos/mrdoob/three.js/contents/examples/models/gltf?ref=r170`.
- The VS Code browser screenshot tool returned stale frames for this WebGL page. [scripts/shoot.mjs](scripts/shoot.mjs) drives Chrome over the DevTools protocol with real key, mouse and touch events instead.
- Headless Chrome needs `--enable-unsafe-swiftshader` for WebGL; the harness sets it.
- Phone emulation only takes effect after a reload, because the page detects touch support when it loads. The harness reloads on a `touch` step.
- Node.js 22 has a built-in WebSocket, so the harness needs no packages.
- Image views per chat are limited, so look only at the screenshots that matter.

### Rendering

- Raycasts that run before the first render miss newly built meshes. Call `wallGroup.updateMatrixWorld(true)` right after rebuilding the walls.
- With furniture hidden, rooms whose walls and ceiling share a colour look flat. A white ceiling, warmer walls, skirting, cornice and GTAO ambient occlusion fixed this.
- Trim strips that touched the cut wall tops flickered (z-fighting) in the dollhouse. Trims now sit only on painted faces, as thin strips outside the face.
- Without splitting walls at room edges, a wall shared by a bedroom and a bathroom shows the wrong finish on one side.
- GTAO ignores glass transparency. The slight darkening behind windows is acceptable.
- Spotlights without shadows keep the frame rate up; only the sun casts shadows.
- The city is low-detail boxes with a building-front texture, and it is hidden outside the walk-through.

### Camera and controls

- A freely orbiting follow camera rose above the head and showed the room from the ceiling ("the camera goes way up"). A fixed over-the-shoulder rig with tight tilt limits fixed it.
- Without collision the camera passed through walls. A ray from the neck to the camera spot fixed it, and skipping small meshes stops jitter.
- Snapping in and easing out stops the camera popping when walls come and go.
- Strafing with the joystick, while the avatar turned towards his walking direction, meant the user kept having to fix the camera. Turning with left and right, with the camera easing behind, fixed it.
- Joystick drift made the avatar creep; a 0.2 dead zone fixed it.
- Start points inside furniture trapped the avatar. Check every start point, and let the walker move freely when he starts inside a collider.
- Keys stayed pressed after switching windows. Clear them when the window loses focus.
- An open main door let the avatar walk out of the flat. It is drawn shut and blocks walking.

### Character

- The Ready Player Me avatar rests in an A-pose, but X Bot's clips assume a T-pose. Without per-bone offsets the arms bend the wrong way.
- Retarget while both skeletons are in metres, then scale the model to feet.
- Skinned meshes vanish at some angles unless `frustumCulled = false` is set.
- Switching a material to transparent for the avatar fade needs `needsUpdate = true`.
- Keep the simple fallback figure for when the CDN is blocked.

### Phones

- Phone browsers can enlarge text on their own unless `text-size-adjust: 100%` is set.
- Portrait screens need a wider field of view (82°) to show the room.
- For speed: pixel ratio up to 1.5, a 2048 px shadow map, 8 ambient-occlusion samples and no MSAA.
- `touch-action: none` on the canvas, joystick and buttons stops the page from scrolling or zooming.

### Process

- When removing a piece, also remove its builder and material if nothing else uses them, then run the cross-check in [Verification](#verification).
- Check with real key, mouse and touch input, not only by setting state in JavaScript.
- Keep test files and screenshots outside the delivered folder, and delete screenshots after review.
- Make one change at a time, rerun the checks, then look at the screenshots.

## Common Tweaks

| Request | Change |
|---------|--------|
| A 3-seater and a 1-seater instead of the L | In `buildFurniture`, replace the two `sofaPart` lines with `sofaPart(7.0, 3.0, 3)` against the long wall and `sofaPart(3.0, 3.0, 1)` at its end, both facing the TV |
| A different wall colour | `M.wall`; keep the ceiling white and the skirting darker than the wall |
| A different floor | The colours in `M.floorTile`; tile size is the first argument of `canvasTexture` |
| A higher ceiling | `H` and the wall slider's `max` |
| Remove a piece | Delete its `place(...)` line, plus its builder and material if now unused |
| Keep a piece in the empty flat | Add `fit` to its `place` call |
| Another room button | Add it to `VIEWPOINTS` and `ROOM_BUTTONS` |
| A different avatar | `MODELS` and the file names in `loadCharacter`; the model needs Mixamo-style bone names |
| Faster or slower walking | The paces in `updateWalk`: 4.5 walk, 9 run, 2.7 back |
| Camera closer or further | `dist` in the `walk` object (7) and the scroll range (2.5 to 9) |
| Camera follows faster | The rate 6 in `updateCamera` |
| Sun from another side | `SUN_WALK` and `SUN_DOLL` |
| A different floor level | The `-220` height in the city block |

## Known Limits

- The model needs internet access: three.js and the character load from jsDelivr. Offline, a message appears after 12 seconds.
- The checks run in headless Chrome with software graphics. How smooth it feels on a real phone has not been tested.
- The character is the stock three.js example avatar, in a hat and a long coat.
- Ceiling height, colours, furniture, decor and the outside view are illustrative. Only room sizes and openings come from the plan.
- Doors do not open or close.
- One floor only, with no stairs.

## Files in This Skill

| File | Purpose |
|------|---------|
| [reference/apartment-3d.html](reference/apartment-3d.html) | The finished Flat 4 model; copy it to start a new one |
| [scripts/shoot.mjs](scripts/shoot.mjs) | Headless-Chrome checker that runs a step file and saves screenshots |
| [scripts/desktop.json](scripts/desktop.json) | Computer checks that work for any plan |
| [scripts/phone.json](scripts/phone.json) | Phone checks that work for any plan |
| [scripts/plan-flat4.json](scripts/plan-flat4.json) | Route and wall checks for Flat 4, and the template for new plans |

## Worked Example: Flat 4

### Plan facts

- Flat 4 · 2 BHK, west facing, 1355 sft, from the builder's typical-floor brochure plan.
- The main door is on the left (west) wall and opens into the drawing room. The sitout is on the right (east) side, through a sliding door from the dining area, so the morning sun comes in there.

### Wall lines

```javascript
const X1 = 0.75, X2 = 11.167, X3 = 11.767, X4 = 16.85, X5 = 17.18, X6 = 27.68, X7 = 28.43;
const Z1 = 0.75, ZT = 8.125, ZT2 = 8.455, ZB = 11.75, ZB2 = 12.35, ZD = 17.667, ZM = 18.267,
  ZK = 22.683, ZK2 = 23.283, ZP = 26.308, ZP2 = 26.638, ZU = 30.325, ZU2 = 30.655, ZS = 34.35, ZS2 = 35.1;
const SX = 33.68, SZ0 = 12.1, SZ1 = 23.0;   // sitout floor: x X7..SX, z SZ0..SZ1
```

### Room sizes

| Room | Size on the plan | Inside faces `[x0, z0, x1, z1]` |
|------|------------------|---------------------------------|
| Drawing | 10'5" × 16'11" | X1, Z1, X2, ZD |
| Dining | 15'11" × 10'4" | X2, ZB2, X6, ZK |
| Kitchen | 10'6" × 7'0½" | X5, ZK2, X6, ZU |
| Utility | 3'11" wide | X5, ZU2, X6, ZS |
| Master bedroom | 10'5" × 16'1" | X1, ZM, X2, ZS |
| Master toilet | 5'1" × 7'8½" | X3, ZP2, X4, ZS |
| Puja | 5'1" × 3'7½" | X3, ZK, X4, ZP |
| Bedroom 2 | 10'6" × 11'0" | X5, Z1, X6, ZB |
| Toilet 2 | 5'1" × 7'4½" | X3, Z1, X4, ZT |
| Wash | 5'1" × 3'11" | X3, ZT2, X4, ZB2 |
| Sitout | 5'3" wide | X7, SZ0, SX, SZ1 |
| AC ledges | Not labelled | Outside the top and bottom walls, by the toilets |

### Openings

- Main door: left outer wall, z 13.2 to 16.6, shut.
- Sliding door to the sitout: right outer wall, z 13.6 to 21.4.
- Windows with a 3 ft sill: drawing room (top wall, x 8.6 to 11.0), master bedroom (bottom wall, x 6.9 to 10.9) and Bedroom 2 (right wall, z 3.4 to 7.2). The kitchen-to-utility window (x 22.76 to 25.2) has a 3.5 ft sill.
- Ventilators from 5.25 to 7 ft: Toilet 2 (top wall) and the master toilet (bottom wall).
- Utility grill: bottom wall, x 19.05 to 24.9.
- Doors: master bedroom (from the passage), master toilet (from the master bedroom), Bedroom 2 and Toilet 2 (both from the wash area), and kitchen to utility. An open arch joins the dining area and the kitchen.

### Furniture in the final version

- Drawing room: L-shaped sectional, round coffee table, rug, floating TV console with a wall TV, a sunset painting above the sofa, curtains and a fan.
- Dining: a table for four, a wall clock, and a seascape painting on the kitchen wall. No fridge.
- Kitchen: charcoal L-shaped counter with a quartz top, hob, chimney, sink, wall cabinets and a subway-tile backsplash.
- Master bedroom: platform bed, two nightstands, one wardrobe, a study desk and chair by the window, a roller blind, a colour-fields painting and a fan.
- Bedroom 2: bed, two nightstands, wardrobe, blue curtains, a circles painting and a fan.
- Toilets: WC, vanity and shower. Wash area: vanity. Puja: mandir. Utility: washing machine and utility sink.
- Sitout: two lounge chairs, a round table and three plants. AC ledges: outdoor units.
- Removed after feedback: armchairs, bedroom TVs, the Bedroom 2 desk and office chairs, the second master wardrobe, extra plants and the fridge.

### Start points

| Room | Stand at | Look at |
|------|----------|---------|
| Drawing | (7.4, 13.4) | (3.2, 3.6) |
| Dining | (22.5, 20.6) | (34, 22) |
| Kitchen | (20.85, 23.9) | (21.6, 29.5) |
| Master bedroom | (8.9, 27.6) | (8.9, 19.5) |
| Master toilet | (11.6, 30.6) | (16.2, 32.2) |
| Bedroom 2 | (18.2, 10.1) | (26, 5.6) |
| Toilet 2 | (15.2, 7.6) | (13, 1.5) |
| Puja | (12.4, 20.9) | (16.0, 24.8) |
| Utility | (21.1, 30.9) | (25, 33.6) |
| Sitout | (29.0, 15.4) | (34, 15.9), pitch −0.25 |

---

**Version**: 1.0
**Last updated**: 2026-12-24
