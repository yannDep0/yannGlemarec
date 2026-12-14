---
layout: default
title: M2 SIIA - RV/RA
description: "Virtual and augmented reality: lecture content and key concepts for 3D rendering, modelling, interaction and navigation."
permalink: /SIIA/
favicon: /pictures/VR_3D_Embleme_192.ico
---

<style>
  .siia-page { color: #23334c; }
  .siia-page .siia-intro { text-align: center; margin-bottom: 2rem; }
  .siia-page .siia-logo { display: block; width: 180px; max-width: 100%; height: auto; margin: 0 auto 1.25rem; }
  .siia-page h1 { margin-bottom: .4rem; }
  .siia-page .siia-subtitle { font-size: 1.2rem; }
  .siia-page h2 { margin-top: 2.5rem; padding-bottom: .5rem; border-bottom: 1px solid #dce2f2; color: #173455; }
  .siia-page h3 { margin-top: 1.5rem; }
  .siia-page .siia-resources { margin: 1.5rem 0; padding: 1.2rem; background: #f0f3fb; border-left: 4px solid #697bdf; }
  .siia-page .siia-resources > :last-child { margin-bottom: 0; }
  .siia-page .siia-concepts { margin: 1.25rem 0; padding: 1.2rem; background: #f5f6fc; border-left: 4px solid #8794e6; border-radius: 0 6px 6px 0; }
  .siia-page .siia-concepts h3 { margin-top: 0; }
  .siia-page .siia-concepts > :last-child { margin-bottom: 0; }
  .siia-page li { margin-bottom: .45rem; }
  .siia-page .siia-nav { display: flex; flex-wrap: wrap; gap: .5rem; margin: 1.5rem 0; }
  .siia-page .siia-nav a { padding: .4rem .7rem; border: 1px solid #dce2f2; border-radius: 4px; }
  .siia-page .siia-footer { display: flex; align-items: center; gap: 1.25rem; margin-top: 2.5rem; }
  .siia-page .siia-footer::before, .siia-page .siia-footer::after { content: ""; flex: 1; height: 1px; background: #dce2f2; }
  .siia-page .siia-emblem { width: 60px; height: auto; }
</style>

<article class="siia-page" lang="en" markdown="1">

<header class="siia-intro">
  <img class="siia-logo" src="{{ '/pictures/VR_3D_Embleme.svg' | relative_url }}" alt="VR and 3D emblem" width="1024" height="1024">
  <h1>M2 SIIA — RV/RA</h1>
  <p class="siia-subtitle">Virtual Reality, Augmented Reality &amp; 3D Interaction</p>
</header>

This module introduces the foundations of virtual environments, from perception and rendering to modelling, interaction, navigation and collaboration. Each chapter lists its lecture content and, where applicable, the key concepts to review.

<aside class="siia-resources" markdown="1">
**Course resources**

- [Lecture slides on Moodle](https://moodlesciences.univ-brest.fr/moodle/course/view.php?id=1116)
- [Interactive WebGL renderer](https://yanndep0.github.io/webgl-shader-editor/dist/index.bundle.html)

**Revision guide:** the key concepts below are drawn from the supplied assessments. For each concept, practise giving a definition, explaining how it works and illustrating it with an example. For interaction and navigation techniques, also identify the input interface, benefits and limitations.
</aside>

<nav class="siia-nav" aria-label="Course chapters">
  <a href="#introduction">1. Introduction</a>
  <a href="#rendering">2. Rendering</a>
  <a href="#modelling">3. Modelling</a>
  <a href="#interaction">4. Interaction</a>
  <a href="#navigation">5. Navigation</a>
  <a href="#collaboration">6. Collaboration</a>
</nav>

## 1 — Introduction to Virtual Reality
{: #introduction }

### Lecture content

- Introduction to eXtended Reality (XR)
- History of Virtual Reality
- Technical foundations
- Theoretical definitions
- Applications

<section class="siia-concepts" markdown="1">
### Key concepts

- **Historical landmarks:** identify the terminology associated with Jaron Lanier and VPL Research in the history of VR.
- **Immersion and presence:** define both concepts, distinguish the characteristics of the system from the user's experience, and explain the factors affecting each.
- **Vestibular system and cybersickness:** explain the role of the vestibular system and the possible causes of discomfort in VR.
- **Sensory modalities:** identify at least four modalities involved in the user experience and explain what each refers to.
- **Embodiment:** define the concept and explain its three associated dimensions.
- **Proteus effect:** explain how an avatar's characteristics can influence the user's behaviour and illustrate this with a concrete situation.
</section>

## 2 — 3D Rendering
{: #rendering }

### Lecture content

- Rendering pipeline
- 3D geometry and scene representation
- Geometric transformations
- Projections
- View pyramid/frustum and clipping
- Visibility and hidden-surface removal
- Rendering algorithms
- Interpolation and shading
- Lighting models
- Shadows
- Texture mapping / texture veneer
- Transparency and blending
- Aliasing and image quality
- Acceleration structures and optimization
- Modern GPU rendering pipeline
- Advanced and modern rendering

<section class="siia-concepts" markdown="1">
### Key concepts

- **Real-time and offline rendering:** explain their differences and the constraints associated with each approach.
- **Rendering pipeline:** identify and order the main stages that transform a 3D scene into an image.
- **Shaders:** define a shader and explain its role in the programmable rendering pipeline.
- **Perspective projection:** explain the effect of depth through the `1/z` relationship and the roles of the model, view and projection transformations. Distinguish clip coordinates from normalized device coordinates obtained after the perspective divide.
- **Rasterization:** explain how projected primitives generate fragments and describe a rasterization technique, using a diagram if helpful.
- **Fragment shader:** describe its inputs, its per-fragment computations and its outputs; explain how it contributes to the final image.
- **Lighting and materials:** identify the model combining ambient, diffuse and specular components, and distinguish it from the physically based rendering (PBR) approach used in modern game-engine materials.
</section>

Use the [interactive WebGL renderer](https://yanndep0.github.io/webgl-shader-editor/dist/index.bundle.html) to explore the relationship between shader code and the resulting image.

## 3 — 3D Modelling
{: #modelling }

### Lecture content

- Virtual environments and 3D scenes
- 3D modelling (mesh)
- Primitive solids
- Parametric modelling
- Surface modelling
- Point clouds (unstructured data)
- Data acquisition

<section class="siia-concepts" markdown="1">
### Key concepts

*The following review points are based on the lecture outline.*

- **Scene and object representation:** distinguish a virtual scene from the geometric representations of the objects it contains.
- **Meshes and primitive solids:** understand how basic shapes and mesh geometry are used to construct 3D objects.
- **Parametric and surface modelling:** distinguish these modelling approaches and explain how a model's shape is defined or modified.
- **Point clouds:** distinguish unstructured sampled points from a mesh with explicit connectivity.
- **Data acquisition:** explain how captured data can contribute to the creation of a 3D representation.
</section>

## 4 — 3D Interactions
{: #interaction }

### Lecture content

- 3D user interfaces
- Input devices
- Task decomposition
- 3D object selection
- Manipulation
- Application control

<section class="siia-concepts" markdown="1">
### Key concepts

- **Selection and manipulation:** distinguish selecting an object from acting on its properties or spatial configuration.
- **Input devices:** name at least four types of VR input devices and relate them to interaction tasks.
- **Task decomposition:** explain why a complex interaction is broken down into elementary tasks; identify and describe the four basic tasks presented in the course.
- **3D positioning:** describe two techniques for specifying a position in three-dimensional space.
- **Collocated and non-collocated interaction:** explain the spatial relationship between the user's action and the virtual interaction. This concerns interaction mapping, rather than the collaboration chapter.
- **Selection assistance:** explain why techniques such as the bubble cursor are used and how they help users acquire a target.
- **Disambiguation:** describe a mechanism for resolving a selection when several virtual objects are potential targets.
</section>

## 5 — 3D Navigation
{: #navigation }

### Lecture content

- Introduction to navigation tasks
- Basic navigation techniques
- Locomotion techniques
- Steering techniques
- Manipulation techniques
- Route-planning techniques

<section class="siia-concepts" markdown="1">
### Key concepts

- **Navigation:** define the task and distinguish its two fundamental components, travel and wayfinding.
- **Exploration:** explain the purpose of exploring a virtual environment and distinguish it from travelling to a known destination.
- **Task decomposition:** identify and explain the three navigation subtasks introduced in the lecture.
- **Locomotion:** describe a locomotion technique, its input interface, benefits and limitations.
- **Steering:** explain how a steering technique controls movement and discuss its interface and trade-offs.
- **Navigation by manipulation:** describe a technique that uses manipulation to change the user's viewpoint or relationship to the environment, with its benefits and limitations.
- **Short-range manoeuvring:** provide and justify a design guideline for precise movement near a target.
</section>

## 6 — Collaboration
{: #collaboration }

*This chapter is not assessed.*

### Lecture content

- Collaboration in MR: remote and co-located collaboration
- Awareness and communication
- Collaborative interaction: navigation and co-manipulation

## Credits

- Ferran Argelaguet
- Cédric Fleury
- Anne-Gwenn Bosser

<div class="siia-footer" aria-hidden="true">
  <img class="siia-emblem" src="{{ '/pictures/VR_3D_Embleme.png' | relative_url }}" alt="" width="1024" height="1024" loading="lazy">
</div>

</article>
