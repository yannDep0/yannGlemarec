---
layout: page
title: Portfolio
permalink: /portfolio/
---

<style>
.page-content p {
  text-align: justify;
}

.intro {
  font-size: 1.1em;
  line-height: 1.6;
  margin-bottom: 25px;
}

.research-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 25px 0;
}

.research-nav a {
  padding: 8px 14px;
  border: 1px solid #ddd;
  border-radius: 20px;
  text-decoration: none;
  font-size: 0.95em;
}

.research-nav a:hover {
  background: #f5f5f5;
}

.project-card {
  border: 1px solid #e5e5e5;
  border-radius: 12px;
  padding: 22px;
  margin: 35px 0;
  background: #fff;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
}

.project-card img {
  display: block;
  max-width: 100%;
  border-radius: 10px;
  margin: 0 auto 18px auto;
}

.project-card .project-logo {
  width: 420px;
  height: auto;
}

.project-card .project-logo-sam {
  width: 220px;
}

.project-meta {
  color: #666;
  font-size: 0.95em;
  margin-bottom: 12px;
}

.project-links {
  margin-top: 15px;
}

.project-links a {
  display: inline-block;
  margin-right: 8px;
  margin-bottom: 8px;
  padding: 6px 12px;
  border-radius: 6px;
  background: #f2f2f2;
  text-decoration: none;
  font-size: 0.9em;
}

.project-links a:hover {
  background: #e6e6e6;
}
</style>
--- 
# Research Portfolio

<div class="research-nav">
  <a href="#publications">Publications</a>
  <a href="#projects">Current Projects</a>
  <a href="#thesis">PhD Thesis</a>
</div>
 
---

# Publications {#publications}

<img src="{{ '/pictures/SpatializationExample.png' | relative_url }}" alt="User Study figure depicting the vibrotactile feedback propagation." width="500" style="display: block; margin: 0 auto; margin-top: 15px;" />

## 📰 Beyond Audio-to-Haptic: A Comparative User Study of Vibrotactile Design Strategies for Cinematic Experiences

Seamless, Inria, Univ. Rennes, France & Lab-STICC CNRS UMR 6285, Univ. Brest, France | 2026 | <a id="raw-url" href="">DOI</a> 
Yann Glémarec, Tom Roy, Quentin Galvan, Gurvan Lécuyer, Ferran Argelaguet |  | EuroHaptics (July 2026)

### Abstract

The design of vibrotactile content remains less standardized than that of audio or video, and the impact of different rendering strategies on haptic user experience is still not well understood. In this work, we investigate the relevance of the haptic user experience concept for comparing vibrotactile rendering strategies in a passive movie-viewing context. We compare several vibrotactile rendering approaches applied to the same animated short movie. While all the methods evaluated are audio-driven rendering methods they differ in their degree of signal customization across actuators, body locations and feedback spatialization. To evaluate their perceptual impact, we conducted a user study in which participants experienced multiple vibrotactile versions of the same movie sequence. Haptic experience was assessed using the HXI questionnaire. Our results show that direct audio-to-haptic methods and frequency bands approach alone provide a poor haptic experience. Overall, this work demonstrates that design methods based solely on audio-driven rendering, even when adapted to specific hardware constraints, are insufficient to produce a high-quality haptic user experience. Our approach, relying on body-part-specific rendering strategies along with diegetic and non-diegetic effects, appears promising but requires further investigation to establish an optimal design pipeline and to better understand their impact on user perception.

--- 

<img src="{{ '/pictures/Diag_FridgeMovements.png' | relative_url }}" alt="User Study figure depicting the vibrotactile feedback propagation." width="500" style="display: block; margin: 0 auto; margin-top: 15px;" />

## 📰 Modulating Effort Sensation in virtual reality: A Parameter-Based Haptic Feedback Approach

Seamless, Inria, Univ. Rennes, France | 2026 | <a id="raw-url" href="https://ieeexplore.ieee.org/abstract/document/11363430">DOI</a> 
Yann Glémarec, Tom Roy, Quentin Galvan, Gurvan Lécuyer, Ferran Argelaguet, Anatole Lécuyer |  | TVCG

### Abstract

Virtual reality is becoming increasingly popular, and modern haptic equipment, such as vibrotactile suits, haptic gloves, and force-feedback controllers, offers new means of interaction within virtual environments, significantly enhancing user experience. When interacting with virtual objects, combined visual and haptic feedback simulates the physical sensations of grasping, lifting, or moving real objects. This sensorimotor feedback is essential for inducing a sense of presence and agency, yet it remains challenging to reproduce in the absence of reliable haptic cues. In this study, we design and evaluate several haptic metaphors using combinations of vibrotactile design parameters to simulate the lifting effort associated with light to heavy objects. These parameters include primitive signals, intensity, spatial density, propagation, and temporal density. Our contribution is threefold. First, we propose a method for modulating perceived physical effort by extending signal intensity with spatial and temporal density, which together reflect the effort required to lift an object. Second, we present a user study in which participants compared haptic effects and ranked them according to perceived lifting effort, comfort, and confidence, allowing us to assess the influence of each parameter. Third, we report the results of a second study in which participants evaluated vibrotactile effects when lifting different virtual objects. The findings confirm the importance of intensity and spatial density, as well as the influence of graphical representation on perceived effort. This research provides practical insights for designing haptic-enabled virtual reality systems and offers guidance for developers seeking to create more expressive and believable vibrotactile interactions.

---

<img src="{{ '/pictures/RealBoothHorizontalVirtual.jpg' | relative_url }}" alt="On the left the real study environment and on the right the virtual one which copy the real one." width="500" style="display: block; margin: 0 auto; margin-top: 15px;" />

## 📄 Towards Virtual Audience Simulation For Speech Therapy

HCI Group, University of Würzburg (Germany) & Lab-STICC, ENIB (France) | 2022 | [DOI](https://doi.org/10.1145/3570945.3607348) 
Yann Glémarec, Jean-Luc Lugrin, Amelie Hörman, Cédric Buche, Norina Lauer, Marc Erich Latoschik |  | IVA'23

### Details

This project served as a proof of concept for the use of our virtual audience simulation system in virtual reality for exposure therapy. In collaboration with Prof. Norina Lauer and her student, Amelie Hörman, we conducted a preliminary user study to evaluate its potential application at the Logopädie Plus Praxis. The study identified key features relevant to exposure therapy, as well as limitations that, according to patients, mainly reduced the believability of the simulation. From the therapists’ perspective, we primarily evaluated the acceptability and usability of both the system and the web-based application developed to supervise the simulation, that is, to control the therapeutic scenario.

### 📝 Abstract 

Virtual reality (VR) technology has shown promise in various therapeutic applications, particularly in exposure therapy for reducing fear of certain objects or activities, e.g., fear of heights or negative evaluation of others in social situations. VR has been shown to yield positive outcomes in follow-up studies and provides a safe and ecological therapeutic environment for therapists and their patients. This paper presents a collaborative effort to develop a VR speech therapy system that simulates a virtual audience for users to practice their public speaking skills. We describe a novel web-based graphical user interface that enables therapists to manage the therapy session using a simple timeline. Lastly, we present the results from a qualitative study with therapists and teachers with functional dysphonia, highlighting the potential of such an application to support and augment the therapists' work and the remaining challenges regarding the design of natural interactions, agent behaviors, and scenario customization for patients.

--- 

<img src="{{ '/pictures/teaserFigure.jpeg' | relative_url }}" alt="The three point of view in the STAGE, teacher, student in VR, and student in AR." width="700" style="display: block; margin: 0 auto; margin-top: 15px;" />


## 📰 Controlling the Stage: A High-Level Control System for Virtual Audiences in Virtual Reality

HCI Group, University of Würzburg (Germany) & Lab-STICC, ENIB (France) | 2022 | [DOI](https://dx.doi.org/10.3389/frvir.2022.876433) 
Yann Glémarec, Jean-Luc Lugrin, Anne-Gwenn Bosser, Cédric Buche, Marc Erich Latoschik|  | Front. In VR

### Details

This paper introduces a large project in which we designed an educative application to let students practice their oral exams during covid. It is composed of a virtual reality application that let students use their slides using Decker, a markdown slide tool developped in Würzburg, and a supervisor decktop application to monitor the virtual audience behaviour which listen to the presentation and to the student's presentation as well. It also includes various features, such as automatic feedback to analyse the student's behaviour, a REST API to control the system from a simple web browser. This virtual audience's behaviours is based on a rule based model I design earlier during my thesis that provide non-verbal behaviours (posture, facial expression, head movement, gaze), phatic expressions (e.g., 'mmhmm' with a nod while listening) and interactions between agents and the users (e.g., proxemics, scripted events like a character coming late). 

### 📝 Abstract 

This article presents a novel method for controlling a virtual audience system (VAS) in a Virtual Reality (VR) application called STAGE, which was initially designed for supervised public speaking training in university seminars dedicated to preparing and delivering scientific talks. We are interested in creating pedagogical narratives: narratives encompass affective phenomena, and rather than organizing events changing the course of a training scenario, pedagogical plans using our system focus on organizing the affects it arouses for the trainees. Efficiently controlling a virtual audience towards a specific training objective while evaluating the speaker’s performance presents a challenge for a seminar instructor: the high level of cognitive and physical demands required to be able to control the virtual audience whilst evaluating the speaker’s performance, adjusting and allowing it to react to the user’s behaviors and interactions quickly. A critical limitation of a number of existing systems is that they rely on a Wizard of Oz approach, where the tutor drives the audience in reaction to the user’s performance. We address this problem by integrating with a VAS a high-level control component for tutors, which allows for using predefined audience behavior rules, defining custom ones, as well as intervening during run-time for finer control of the unfolding of the pedagogical plan. At its core, this component offers a tool to program, select, modify, and monitor interactive training narratives using a high-level representation. The STAGE offers the following features: i) a high-level API to program pedagogical narratives focusing on a specific public speaking situation and training objectives, ii) an interactive visualization interface, iii) computation and visualization of user metrics, iv) a semi-autonomous virtual audience composed of virtual spectators with automatic reactions to the speaker and surrounding spectators while following the pedagogical plan V) and the possibility for the instructor to embody a virtual spectator to ask questions or guide the speaker from within the Virtual Environment. We present here the design and implementation of the tutoring system and its integration in STAGE and discuss its reception by end-users.


--- 
# Research projects {#projects}

<section class="project-card" markdown="1">

<img class="project-logo" src="{{ '/pictures/logo-mavis%20signature-transparent.png' | relative_url }}" alt="Logo MAVIS" loading="lazy">

## MAVIS
### *Mise en scène d’agents virtuels crédibles pour l’évaluation expérimentale de la compréhension des interactions sociales*

<p class="project-meta">LaTIM &amp; Lab-STICC · Pauline Saliou &amp; Yann Glémarec · Sept. 2026 – June 2028</p>

<div lang="fr" markdown="1">
**FR —** MAVIS associe psychologie et informatique pour moderniser l'évaluation des faux pas sociaux et de la compréhension des intentions et émotions d'autrui. Des scènes animées sous Unreal Engine, peuplées d'agents virtuels crédibles, permettront de présenter des situations contrôlées et reproductibles. Le projet articule conception des comportements non verbaux, supervision par les psychologues, évaluation des usages et validation psychométrique.

Un prolongement doctoral est envisagé autour d'agents sociaux adaptatifs : faire évoluer leurs comportements pendant l'interaction tout en préservant leur crédibilité et la maîtrise du protocole expérimental.
</div>

<div lang="en" markdown="1">
**EN —** MAVIS brings together psychology and computer science to modernize the assessment of social faux pas and the understanding of others' intentions and emotions. Animated scenes in Unreal Engine will provide controlled, reproducible situations featuring believable virtual agents. The project combines non-verbal behaviour design, supervision tools for psychologists, user evaluation and psychometric validation. A possible doctoral follow-up would investigate adaptive social agents while preserving experimental control.
</div>

<div class="project-links">
  <a href="{{ '/MAVIS/' | relative_url }}">Découvrir MAVIS / Explore MAVIS</a>
</div>

</section>

<section class="project-card" markdown="1">

<img class="project-logo project-logo-sam" src="{{ '/pictures/SAM_logo_original_fond_blanc.png' | relative_url }}" alt="Logo SAM" width="887" height="887" loading="lazy">

## SAM
### *Systèmes Auto-organisés Multimodaux*

<p class="project-meta">Lab-STICC · Équipe INUIT · Université de Brest</p>

<div lang="fr" markdown="1">
**FR —** SAM étudie la co-création artistique entre plusieurs personnes et un système autonome auto-organisé. Le projet porte sur le partage de l'initiative, la coordination et la compréhension des comportements collectifs. Son sous-projet **MultiSENSE** explore la manière de rendre ces dynamiques perceptibles par des retours visuels, sonores et haptiques, en limitant la surcharge cognitive.

Un **POC est en préparation pour une participation au festival RESSAC à Brest** : une application Unreal Engine utilisera l'animation sans marqueurs pour faire réagir des essaims à la danse d'un participant. L'énergie estimée à partir des mouvements modulera leur comportement, de l'immobilité au chaos.
</div>

<div lang="en" markdown="1">
**EN —** SAM investigates artistic co-creation between people and a self-organising autonomous system, focusing on shared initiative, coordination and the understanding of collective behaviour. Its **MultiSENSE** subproject explores visual, auditory and haptic feedback to make these dynamics intelligible while limiting cognitive overload. A proof of concept is being prepared for participation in Brest's RESSAC festival, using markerless animation in Unreal Engine to let a dancer influence virtual swarms through movement energy.
</div>

<div class="project-links">
  <a href="{{ '/SAM/' | relative_url }}">Découvrir SAM / Explore SAM</a>
</div>

</section>

---

<img src="{{ '/pictures/ScannedAvatar.jpg' | relative_url }}" alt="Three point of view of my scanned avatar in the STAGE application." width="700" style="display: block; margin: 0 auto; margin-top: 15px;" />

# 📓 Thesis: Audience simulation and perception in virtual reality. {#thesis}

HCI Group, University of Würzburg (Germany) & Lab-STICC, ENIB (France) | 2023 | [HAL](https://hal.science/tel-04182915v1) 

### 📝 Abstract

Many training or exposure therapy applications simulate audiences in virtual reality (VR) to provide safe and ecological environments. However, audience simulation in VR presents many challenges related to creating attitudes from the agents' non-verbal behaviour. Furthermore, in VR, the animations and the realism of the characters, also called agents, can also create performance problems. The behaviour models used in these systems are not directly evaluated in VR and rely on online studies or the application domain experts' knowledge. Thus, the difference in technology and the subjectivity of user perception could influence evaluation results. Therefore, we propose an audience behaviour model evaluated in VR that generates the non-verbal behaviours of its members from a given attitude to improve the audiences' quality and facilitate their use in educational and therapeutic scenarios. We present a series of performance and user perception evaluations in VR aiming at validating the system's ability to simulate different types of attitudes (bored, interested, or critical) while preserving an optimal VR experience and providing a high-level control application facilitating seamless attitude change in real-time, notably for the creation of training scenarios. Finally, we validate the deployment feasibility of this model in training and exposure therapy applications used by professionals.

