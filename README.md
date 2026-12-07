# karankothari.com

My portfolio, built as a room you can walk around in. Live at **[karankothari.com](https://karankothari.com/)**.

![The room](room/poster-wide.jpg)

I make films, design in 3D and on screen, and build AI agents. Instead of three pages of thumbnails, each practice gets a corner of one room: the projector wall is video, the screen wall is agents, the workbench is design. You stand inside it, look around, and click things.

It is plain three.js, with no framework and no game engine. Apart from my avatar and three showcased models, nothing is a downloaded asset: the walls, furniture, textures, cat and guide robot are all generated in code when the page loads.

## Run it

```
git clone https://github.com/TheLightingEmperor/karankothari.com.git
cd karankothari.com
node serve.js 4329
```

Then open http://localhost:4329. Nothing needs installing to run it: the local server loads the source modules directly.

## What is in the room

- **Three corners**: Videos (a projector that plays the reel), AI Agents (nine live screens and a shelf of cartridges), Design & 3D (workbench, 3D printer, turntable, an arcade cabinet that plays a real game).
- **Kuru**, a hovering guide robot who offers a tour, flies to each piece and tells you what it is. He has thirteen expressions that follow what is happening: he looks determined in flight, gets heart eyes when you find a secret, and falls asleep if you leave him alone.
- **27 secrets**. Most things answer a click: the cat, the lamp, the light switch, the fridge, the telescope, the guitar.
- **First-person walking** with route-finding round the furniture, on mouse, keyboard or touch.
- **Sound**, off until you ask for it, synthesised in the browser: soft rain, slow chords, sparse bells.

## Controls

Drag to look. Click the floor, or use `W A S D` / the arrow keys, to walk. Scroll to step forward and back. `1`–`5` glide to a corner, `0` returns to the entrance, `Esc` steps back, `M` toggles sound. Deep links work: `/#videos`, `/#ai`, `/#design`, `/#about`, `/#contact`, `/#d-scrambler`.

## How it is built

| Path | What |
|---|---|
| `index.html`, `room/room.css` | Page shell, loader, navigation, panels, viewer overlay, contact form |
| `room/js/main.js` | Renderer, post-processing chain, staged build, frame loop, quality governor |
| `room/js/content.js` | All portfolio text, links and video IDs |
| `room/js/shell.js` | Floor, walls, rainy window, beams, door, string lights |
| `room/js/desk.js`, `man.js` | Workstation and live screens; the seated avatar |
| `room/js/zone_video.js`, `zone_ai.js`, `zone_design.js` | The three corners |
| `room/js/cozy.js`, `cat.js` | Couch, bookshelf, plants, lamps, fridge, door corner; the cat |
| `room/js/guide.js`, `kuru.js` | Kuru's tour and speech; his body, face and moods |
| `room/js/nav.js`, `ui.js` | Walking, focus views, hotspots, keys, deep links; panels and overlays |
| `room/js/eggs.js`, `audio.js` | The secrets; all sound |
| `room/js/kit.js`, `tex.js`, `mats.js`, `screens.js` | Geometry helpers, painted textures, materials, live canvases |
| `room/vendor/three/` | three.js r186 and the add-ons used |
| `tools/` | Build script and headless review tools |

A few things that were interesting to solve:

- **Everything is procedural.** Wood grain, brick, the rug, book spines and screen contents are painted onto canvases at load; furniture is lofted, lathed and extruded from a small kit of helpers (`kit.js`).
- **The cat's fur is geometry.** Each furred part is drawn again as a stack of thin shells pushed out along the surface, and each shell keeps only the cross-sections of the hairs that reach that height (`cat.js`). A smooth dark shape with a bumpy texture read as clay; this reads as a coat.
- **First-visit load time.** The slow part of a first visit is not the download, it is the browser compiling shaders. The room sets a blank environment map before compiling so each material is compiled once, in its final form; shares shaders between materials that differ only in plain maps; warms the post-processing shaders alongside the scene's; and refreshes shadows through a camera that sees nothing, so the room is not redrawn. That took a cold load from about 17 seconds to about 5 on the same machine. `?cold` forces a first-visit compile so it can be measured.
- **Phones get a lighter build**: smaller painted textures, fewer real lights, no ambient-occlusion pass. `?phone=1` forces it.
- **The room lights itself.** Reflections come from an environment map captured from inside the room at load, so nothing external is fetched for lighting.

## Changing it

The live page loads one built file, `room/dist/room-<hash>.js`. After changing anything in `room/js`:

```
npm install        # once: installs esbuild, the only build tool
npm run build      # rebuilds the file and points index.html at it
```

To add a project, add an entry to `ITEMS` in `room/js/content.js`, then register its object in the matching zone file with `ctx.hit(mesh, { id: 'item:<id>', label })` and `ctx.spot('<id>', [x, y, z], { cam, look })`. The panel, list entry, marker and deep link follow from those two steps.

Useful URL switches while developing: `?skip` (no loader), `?only=desk,cozy` (build only some parts), `?noao`, `?nobloom`, `?q=0.7` (render scale), `?dist` (use the built file locally). `tools/shot.sh` and `tools/cdp.mjs` take headless stills with Chrome; they assume macOS paths.

## Licence

The **code** is MIT: take it, learn from it, build your own room.

The **content** is not: the portfolio text, the avatar (a likeness of me), the models, images, video, and the games and films under `design/` are mine or their credited owners', all rights reserved. If you build on this, please swap them for your own. Details and third-party credits are in [LICENSE](LICENSE).

## Credits

three.js by the three.js authors (MIT). Wasteland Scrambler concept by @nora.pragmatik. The tiger in the Vanraj film is "Tiger" by Blender Artist (CC BY 4.0).
