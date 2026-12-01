# VisAnatomy

**See through the body.** VisAnatomy is an interactive 3D human anatomy viewer that runs in your browser and in VR and mixed-reality headsets.

### [▶ Launch VisAnatomy (VR, MR and desktop)](https://farazahmad47.github.io/visanatomy-vr/)

`https://farazahmad47.github.io/visanatomy-vr/`

## About this project

- **Author:** Faraz Ahmad
- **Thesis project:** VisAnatomy is my MS thesis project, MS Computer Games Development, Air University, Islamabad.
- **Thesis title:** *Seeing Through the Body: A User-Centred Visualization Framework for Occlusion Management and Labelling in Immersive Anatomy Learning*

**Supervisor:** Dr. Hameedur Rehman, Chairperson / Head of Department, Department of Computer Games Development, Air University

---

## What it is

Most of the body's important structures are hidden behind skin, muscle, bone and other organs. VisAnatomy lets you explore a full 3D human body and look inside it to see how the parts sit in front of, behind and around each other.

Its main idea is the **Anatomy Lens**. Think of it as a magnifying glass that sees through layers. Point it at the body and, inside the lens, the outer layers peel away so you can see what's underneath. Outside the lens, the rest of the body stays as it is, so you never lose your bearings. Labels sit around the lens with leader lines, so they don't cover the part you're looking at.

## Features

- **Full-body 3D anatomy** from BodyParts3D, with more than 3,000 searchable structures.
- **Search** any structure by name (press `/`), for example *heart* or *femur*.
- **Regions and systems:** show one region (head & neck, thorax, abdomen, pelvis, arms, legs) and turn body systems on or off (skeleton, muscles, organs, vessels). *Context* keeps the rest of the body faintly visible.
- **Look-inside tools:**
  - **Anatomy Lens:** peels layers only inside the lens. It follows your pointer, can be locked to a selection, and becomes a 3D lens in VR.
  - **X-ray:** fades the outer layers everywhere.
  - **Cutaway:** cuts away a region of the outer layers.
  - **Peel:** removes whole layers.
  - Choose how deep to look: skin, muscle, bone or vessels.
- **Smart labels:** labels are laid out with leader lines. A dashed label means the structure is hidden behind something.
- **Structure cards:** click any part to *Highlight* it, *Focus* on it (it stays solid while the rest fades), *Isolate* it, or *Zoom to* it.
- **Explode view:** pull the body apart by system or piece by piece.
- **Preset views:** ¾, front, side and back.
- **VR and mixed reality (WebXR):** step into the model in a headset, with controllers or hand tracking, 3D labels and an info panel.

## How to use it

### In a VR or MR headset (e.g. Meta Quest)

1. Open the headset's browser (e.g. **Meta Quest Browser**).
2. Go to **https://farazahmad47.github.io/visanatomy-vr/**
3. Wait for the anatomy to load, then press **Enter VR** (or **Enter MR** if your headset supports passthrough mixed reality).
4. Point and pull the trigger (or pinch) to select structures and press buttons. Grab with the grip button (or a fist) to move the body. Pull apart with both hands to resize it.

Headsets load a lighter version of the model automatically so it runs smoothly. To load the full model instead, use `https://farazahmad47.github.io/visanatomy-vr/?full`

### On a desktop or laptop

Open the link in a modern browser (Chrome, Edge or Firefox).

| Action | Control |
|---|---|
| Rotate | Drag |
| Zoom | Scroll or pinch |
| Pan | Right-drag or two-finger drag |
| Search | `/` |
| Regions | `0`–`6` |
| Look-inside tools | `L` |
| Labels on/off | `T` |
| Highlight / Focus / Isolate | `H` / `F` / `I` |
| Zoom to selection | `Z` |
| Explode | `E` |
| Reset | `R` |
| Close | `Esc` |

> WebXR only works over HTTPS, which is why the app is hosted on GitHub Pages.

## Tech stack

- A single self-contained `index.html` (HTML, CSS and JavaScript) with the anatomy data built in, so there's no server or build step.
- [three.js](https://threejs.org/) for 3D rendering.
- The WebXR Device API for VR and mixed-reality sessions.
- Hosted on GitHub Pages.

## Credits

- Anatomy data: **BodyParts3D**, © The Database Center for Life Science (DBCLS), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- 3D rendering: [three.js](https://threejs.org/) (MIT licence).
