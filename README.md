# VisAnatomy

**See through the body.** VisAnatomy is an interactive 3D anatomy viewer for the browser and for VR and mixed-reality headsets. It is built around the *Anatomy Lens*, a way to look at hidden structures without losing what surrounds them.

### [▶ Launch VisAnatomy (VR, MR and desktop)](https://farazahmad47.github.io/visanatomy-vr/)

`https://farazahmad47.github.io/visanatomy-vr/`

This repository is part of the MS thesis *"Seeing Through the Body: A User-Centred Visualization Framework for Occlusion Management and Labelling in Immersive Anatomy Learning"* by **Faraz Ahmad**, Department of Computer Games Development, Air University, Islamabad (2026).

---

## Contents

- [What it is](#what-it-is)
- [The problem](#the-problem)
- [Research background](#research-background)
- [Features](#features)
- [How to use it](#how-to-use-it)
- [How it was built](#how-it-was-built)
- [Evaluation and key findings](#evaluation-and-key-findings)
- [Limitations](#limitations)
- [Author](#author)
- [Citation](#citation)
- [Credits and licence](#credits-and-licence)

---

## What it is

Anatomy is a spatial subject. To understand the heart you need to know its shape, and also what lies in front of it, behind it and around it. Immersive VR and mixed reality can put a life-size, stereoscopic body in front of a learner. But most important structures are hidden behind skin, muscle, bone and other organs, so every anatomy app has to decide two things: how to **reveal** what is hidden, and how to **label** it without covering it up.

VisAnatomy is a user-centred visualization framework for exactly those two decisions. Its central technique, the **Anatomy Lens**, is a movable focus region. Inside the lens, the layers in front of a structure fade away but keep their outlines. Outside it, the rest of the body stays visible as normal. Labels sit around the edge of the lens with leader lines that don't cross, so they never cover the structure you are looking at.

## The problem

Recent meta-analyses show that immersive VR and AR anatomy learning gives moderate knowledge gains on average, but the results vary widely, and immersion can also raise cognitive load and cybersickness. The thesis argues that **immersion alone is not enough. What matters is how anatomy is visualized.**

- Anatomy apps differ a lot in how they reveal and label hidden structures, and these choices are rarely evaluated.
- Visualization research has techniques for this (cutaways, X-ray views, focus-and-context lenses, occlusion-aware label placement). These were tested mainly for surgical guidance and general AR tasks, not for anatomy learning.
- Spatial ability affects how much learners gain from 3D displays, but no visualization technique had been designed to support learners with low spatial ability.

> There is no user-centred, empirically validated visualization framework that tells designers how to reveal and label hidden anatomy in immersive environments so as to maximise spatial understanding and learning while minimising cognitive load.

## Research background

The project follows **Design Science Research** combined with a **user-centred design** process, in three phases:

1. **Requirements:** a PRISMA 2020 systematic review of 24 studies (2021–2026), semi-structured interviews with 6 anatomy faculty and 12 students, task analysis and personas.
2. **Design and development:** three prototype iterations, each reviewed by 3 HCI experts and 2 anatomy lecturers.
3. **Evaluation:** two controlled user studies (see [below](#evaluation-and-key-findings)).

### Research objectives

- **RO1.** Identify the visualization needs of anatomy learners and educators, and derive a design space and evidence-based design guidelines for immersive anatomy visualization.
- **RO2.** Design and implement VisAnatomy, a visualization framework with a new focus-and-context technique, the Anatomy Lens, and occlusion-aware labelling for mixed reality.
- **RO3.** Evaluate how visualization techniques affect spatial task performance, cognitive load, usability and cybersickness, and how the complete framework affects learning, including whether spatial ability changes the effect.

### Research questions

- **RQ1.** What visualization requirements do anatomy learners and educators have for immersive environments, and how can these be organised into a design space and guidelines?
- **RQ2.** How do occlusion management techniques (X-ray transparency, cutaway, layer peeling and the Anatomy Lens) compare on spatial task accuracy, completion time, cognitive load, usability and cybersickness?
- **RQ3.** Does the VisAnatomy interface improve anatomy learning and reduce cognitive load compared with a baseline immersive interface, and does spatial ability moderate this effect?

### Design space

| Dimension | Main risk | VisAnatomy choice |
|---|---|---|
| Occlusion management | Clutter (transparency) or loss of context (cutaway) | Hand-controlled focus-and-context lens with importance-driven transparency |
| Spatial reference | Disorientation in 3D | Cross-section plane that can be turned on inside the lens |
| Annotation | Labels cover structures, crossings, jitter | Occlusion-aware labels around the lens rim with non-crossing leader lines |
| Depth cues | Weak depth under transparency | Depth fog and silhouettes inside the lens, head-coupled parallax |

### Twelve design guidelines (summary)

1. Reveal locally, not globally.
2. Fade occluders by their importance to the current task, not all equally.
3. Keep the silhouettes of faded layers.
4. Never place a label over the structure it names or over the focus region.
5. Use non-crossing leader lines and keep labels stable as the head moves.
6. Show only task-relevant labels, with more available on demand.
7. Add depth cues beyond stereo, such as fog and parallax.
8. Link 3D views to a cross-section when spatial relationships are hard to judge.
9. Keep controls few and two-handed: one hand holds the lens, the other selects.
10. Support low-spatial learners with guided reveals.
11. Keep the body still and the learner in control of motion, to limit cybersickness.
12. Keep sessions short and structured, with a recap.

## Features

What you can do in this web app:

- **Full-body 3D anatomy** from BodyParts3D, with more than 3,000 searchable structures.
- **Search** any structure by name (press `/`), for example *heart* or *femur*.
- **Regions and systems:** filter by region (head & neck, thorax, abdomen, pelvis, arms, legs) and turn body systems on or off (skeleton, muscles, organs, vessels). *Context* keeps the rest of the body faintly visible.
- **Look-inside tools:** the four occlusion techniques compared in the thesis:
  - **Anatomy Lens:** a focus-and-context lens that peels layers only inside the lens. It follows your pointer, can be locked to a selection, and becomes a spherical lens in XR.
  - **X-ray:** fades the outer layers everywhere.
  - **Cutaway:** cuts away a region of the outer layers.
  - **Peel:** removes whole layers.
  - For each tool you choose how deep to look: skin, muscle, bone or vessels.
- **Occlusion-aware labels:** each label checks whether its structure is visible, and labels are laid out with leader lines. A dashed label means the structure is hidden behind something.
- **Structure cards:** click any part to *Highlight* it, *Focus* on it (it stays solid while the rest fades), *Isolate* it, or *Zoom to* it.
- **Explode view:** pull the body apart by system or piece by piece.
- **Preset views:** ¾, front, side and back.
- **WebXR:** immersive VR, or mixed reality (passthrough AR) on headsets that support it, with controllers or hand tracking, 3D labels and an info panel.
- **Research mode:** open [`/#research`](https://farazahmad47.github.io/visanatomy-vr/#research) to run the two thesis studies (Study 1 technique comparison; Study 2 VisAnatomy vs baseline, with retention sessions). Responses are stored locally on the device and can be exported as CSV.

## How to use it

### In a VR or MR headset (e.g. Meta Quest)

1. Open the headset's browser (e.g. **Meta Quest Browser**).
2. Go to **https://farazahmad47.github.io/visanatomy-vr/**
3. Wait for the anatomy to load, then press **Enter VR** (or **Enter MR** if the headset supports passthrough mixed reality).
4. Point and pull the trigger (or pinch) to select structures and press buttons. Grab with the grip button (or a fist) to move the body. Pull apart with both hands to resize it.

Headsets load a lighter version of the model automatically for smooth performance. To force the full model, add `?full` to the address: `https://farazahmad47.github.io/visanatomy-vr/?full`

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

## How it was built

**This web version**

- A single self-contained `index.html` (HTML, CSS and JavaScript) with the anatomy data embedded, so there are no server or build steps.
- [three.js](https://threejs.org/) for 3D rendering, and the **WebXR Device API** for `immersive-vr` and `immersive-ar` sessions (local-floor reference space, optional hand tracking).
- Anatomical models from **BodyParts3D** (DBCLS).
- Hosted on **GitHub Pages**.

**Thesis prototype (as described in the thesis)**

- Meta Quest 3 standalone headset (passthrough colour mixed reality, built-in hand tracking), running natively at 72 Hz.
- Unity with the Universal Render Pipeline, OpenXR and the XR Interaction Toolkit. The thoracic model has about 120 labelled structures from BodyParts3D, cleaned and decimated.
- **Importance-driven transparency:** each structure gets an importance value for the current task (1 for the target, 0.6 for structures named in the task, lower for others). Occluders in front of the target fade by importance, down to a minimum opacity of 0.08 so every layer keeps its outline. Silhouettes are drawn at full opacity, and depth fog improves depth judgement.
- **Occlusion-aware labelling:** candidate label positions around the lens ring are scored by leader-line length, crossings, overlap and movement. The lowest-cost position wins, with hysteresis to stop jitter and at most five labels shown at once.
- **Guided reveal:** an optional animation moves the lens from the body surface to the target, fading and naming one layer at a time, to help learners with low spatial ability.
- **Interaction:** the non-dominant hand moves the lens, a two-hand pinch resizes it (5–20 cm), a wrist rotation changes reveal depth, the dominant hand points and pinches to select, and a palm-up menu toggles the cross-section.

## Evaluation and key findings

All numbers below are as reported in the thesis.

### Study 1: Comparing occlusion techniques (RQ2)

Within-subjects study, **24 students**, Meta Quest 3. Four techniques (X-ray transparency, cutaway, layer peeling, Anatomy Lens) were compared on *locate, relate, trace* and *identify* tasks.

| Measure | X-ray | Cutaway | Layer peeling | **Anatomy Lens** |
|---|---|---|---|---|
| Overall accuracy (%) | 51.2 | 65.0 | 74.5 | **84.5** |
| Completion time (s) | 110 | 82 | 68 | **52** |
| Workload, NASA-TLX (lower is better) | 62.0 | 48.0 | 35.0 | **28.0** |
| Usability, SUS (higher is better) | 52.0 | 68.0 | 76.0 | **82.0** |
| Cybersickness, SSQ (lower is better) | 24.0 | 18.0 | 12.0 | **10.0** |
| Preference rank (1 = best) | 3.9 | 2.5 | 2.2 | **1.5** |

Omnibus Friedman tests: all p < .001. The Anatomy Lens was the most accurate and fastest technique, with the lowest workload, highest usability and least cybersickness, and participants ranked it first.

### Study 2: Learning with VisAnatomy (RQ3)

Randomised between-subjects study, **60 students**, thoracic anatomy (heart, lungs, mediastinum, phrenic and vagus nerves), 20-minute learning session. The full VisAnatomy interface was compared with a baseline immersive interface (global transparency slider, fixed billboard labels, no guided reveal), using the same models, headset, content and time.

| Measure | Baseline | **VisAnatomy** | Result |
|---|---|---|---|
| Post-test score (30 items) | 17.2 | **23.8** | F = 20.74, p < .001, partial η² = .27 |
| Retention after 2 weeks | 15.1 | **21.4** | F = 16.29, p < .001, partial η² = .22 |
| Workload, NASA-TLX | 61.2 | **36.8** | d = 1.37 |
| Usability, SUS | 58.1 | **81.4** | d = 1.19 |
| Cybersickness, SSQ | 42.7 | **18.6** | d = 1.37 |
| Presence, IPQ | 48.3 | **73.1** | d = 1.71 |

No significant moderation by spatial ability was found (p = .802). The thesis notes that this does **not** show equal benefit for low- and high-spatial learners.

### Answers in short

- **RQ1:** Learners and educators need hidden relationships revealed without clutter or loss of context, labels that don't cover structures, guidance for novices, and comfort. These needs became a four-dimension design space and twelve guidelines.
- **RQ2:** The Anatomy Lens outperformed X-ray transparency, cutaway and layer peeling on every measure (H1 supported at the level of the omnibus tests).
- **RQ3:** VisAnatomy improved immediate and two-week learning and lowered workload compared with the baseline (H2 supported). The benefit was not shown to be larger for low-spatial learners (H3 not supported).

**Takeaway:** visualization choices, not immersion alone, shape what anatomy learners see and understand.

## Limitations

As stated in the thesis: a single institution and one body region (the thorax); importance values set per task by researchers and faculty; hand-tracking accuracy limits fine selection; retention measured at two weeks only; models from a curated atlas, so anatomical variation is not represented. In Study 1 the lens used task-specific importance values, which may favour it. In Study 2 the two interfaces differed in several features at once, so the effect can't be attributed to any single feature.

**Future work** includes adaptive importance learned from behaviour and gaze, eye-tracking-based label placement, collaborative instructor-led lenses in shared MR, more body regions and patient-specific models, and longitudinal multi-centre evaluation.

## Author

**Faraz Ahmad**
MS Computer Games Development, Department of Computer Games Development, Air University, Islamabad
Supervisor: Dr. Hameedur Rehman, Head of Department, Computer Games Development, Air University

With thanks to Prof. Dr. Kiran Kamran (Head of Anatomy, Fazaia Medical College) for anatomy expertise.

## Citation

If you use or refer to this work, please cite:

> Faraz Ahmad. *Seeing Through the Body: A User-Centred Visualization Framework for Occlusion Management and Labelling in Immersive Anatomy Learning.* MS thesis, Department of Computer Games Development, Air University, Islamabad, 2026.

```bibtex
@mastersthesis{ahmad2026visanatomy,
  author = {Ahmad, Faraz},
  title  = {Seeing Through the Body: A User-Centred Visualization Framework for Occlusion Management and Labelling in Immersive Anatomy Learning},
  school = {Air University},
  address = {Islamabad, Pakistan},
  type   = {{MS} thesis},
  note   = {Department of Computer Games Development. Supervisor: Dr. Hameedur Rehman},
  year   = {2026},
  url    = {https://github.com/FarazAhmad47/visanatomy-vr}
}
```

## Credits and licence

- Anatomy data: **BodyParts3D**, © The Database Center for Life Science (DBCLS), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- 3D rendering: [three.js](https://threejs.org/) (MIT licence).
- Thesis text and research content © Faraz Ahmad 2026. All rights reserved.
