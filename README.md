# Lythos Robot Showroom

An interactive 3D showroom for **Lythos**, a 5.6-metre battle robot painted in battle-worn yellow. Drag to turn it and scroll to explore its armour, scale and specs. You can also make it wave or fire its arm cannon.

**Live demo:** https://grazyy-me.github.io/lythos-robot-showroom/

![Lythos showroom hero](screenshots/hero.jpg)
![Scale section](screenshots/scale.jpg)

## Features

- Real-time 3D robot with studio lighting and reflections
- **Drag** to rotate the robot and **scroll** to move the camera through each section (Armour, Scale, Eyes, Paint, Sheet)
- **Motions:**
  - **Wave:** the robot turns to the camera and waves its right hand, palm facing the screen
  - **Fire:** it turns side-on and fires its left arm cannon, with muzzle flashes, tracer rounds and big explosions with sparks
  - **Wave, then fire:** both, one after the other
- Idle animation: the head looks around
- Live armour repaint and eye-glow colour switch
- Turntable mode and a full design spec sheet
- Worn-paint shader: edge wear, chips and dirt drawn on the GPU
- Single HTML page with no build step and no framework

## Built with

| Part | Tool |
| --- | --- |
| 3D rendering | [three.js](https://threejs.org/) r147 (GLTFLoader, RoomEnvironment) |
| Page | Plain HTML, CSS and JavaScript |
| Model prep and paint | [Blender](https://www.blender.org/): FBX import, procedural battle-worn materials, decimation, simple rig for the head and arms |
| Model optimisation | [glTF-Transform](https://gltf-transform.dev/) (weld, quantize, prune) |
| AI assistant | Built with [Claude](https://claude.ai) by Anthropic |

![Blender render of the painted robot](screenshots/blender-render.jpg)

## Run it locally

```bash
git clone https://github.com/grazyy-me/lythos-robot-showroom.git
cd lythos-robot-showroom
npx serve .
# or: python -m http.server 8000
```

Then open http://localhost:8000. The page needs a web server because the model is loaded with `fetch`.

## Project structure

```
index.html          the whole site: layout, styles, 3D scene, motions and effects
lythos-model.js     the rigged robot, embedded as base64
models/lythos.glb   the same rigged robot as a normal .glb file
screenshots/        images used in this README
```

The rig is made of named nodes in the glTF: `Robot`, `Head_Pivot`, `ArmR_Shoulder` → `ArmR_Elbow`, and `ArmL_Shoulder` → `ArmL_Elbow` → `ArmL_Muzzle`. The motions in `index.html` rotate these nodes.

## Deploy on GitHub Pages

Go to **Settings → Pages**, set the source to **Deploy from a branch**, then choose `main` and `/ (root)`.

## Credits

- **3D model:** *Lythos* by **Megalord** (free model on CGTrader). For this project it was repainted, reduced to about 246k triangles and rigged.
- The code is released under the MIT License (see [LICENSE](LICENSE)). The 3D model is not covered by it and keeps its creator's licence.

## Author

**Prajwal**, [@grazyy-me](https://github.com/grazyy-me)
