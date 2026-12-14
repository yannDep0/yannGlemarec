---
layout: default
title: MAVIS — Mise en scène d’agents virtuels crédibles
description: "MAVIS associe psychologie et informatique pour étudier la compréhension des interactions sociales à l’aide d’agents virtuels crédibles et d’environnements contrôlés."
permalink: /MAVIS/
favicon: /pictures/MAVIS_Embleme.ico
---

<style>
  .mavis-page { color: #302a42; }
  .mavis-page .mavis-intro { text-align: center; margin-bottom: 2rem; }
  .mavis-page .mavis-logo { display: block; width: 100%; max-width: 700px; height: auto; margin: 0 auto 1.5rem; }
  .mavis-page h1 { margin-bottom: .35rem; }
  .mavis-page .mavis-subtitle { font-size: 1.2rem; }
  .mavis-page h2 { margin-top: 2.25rem; color: #493967; }
  .mavis-page h3 { margin-top: 1.5rem; }
  .mavis-page .mavis-notice { margin: 1.5rem 0; padding: 1.2rem; border-left: 4px solid #8271ae; background: #f5f3f8; }
  .mavis-page .mavis-notice > :last-child { margin-bottom: 0; }
  .mavis-page .mavis-summary { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1rem; margin: 1.5rem 0; }
  .mavis-page .mavis-summary div { padding: 1rem; background: #f2f7f5; border-top: 3px solid #78a99b; border-radius: 4px; }
  .mavis-page .mavis-summary strong { display: block; margin-bottom: .4rem; }
  .mavis-page li { margin-bottom: .6rem; }
  .mavis-page .mavis-footer { display: flex; align-items: center; gap: 1.25rem; margin-top: 2.5rem; }
  .mavis-page .mavis-footer::before, .mavis-page .mavis-footer::after { content: ""; flex: 1; height: 1px; background: #ded8e8; }
  .mavis-page .mavis-emblem { width: 80px; height: auto; }
  @media screen and (max-width: 600px) {
    .mavis-page .mavis-summary { grid-template-columns: 1fr; }
  }
</style>

<article class="mavis-page" lang="fr" markdown="1">

<header class="mavis-intro">
  <img class="mavis-logo" src="{{ '/pictures/logo-mavis%20signature-transparent.png' | relative_url }}" alt="Logo MAVIS — Mise en scène d’agents virtuels crédibles pour l’évaluation expérimentale de la compréhension des interactions sociales">
  <h1>MAVIS</h1>
  <p class="mavis-subtitle">Des agents virtuels crédibles pour étudier la compréhension des interactions sociales</p>
</header>

## Contexte et objectifs

**MAVIS associe psychologie et informatique pour moderniser un outil psychométrique consacré à la compréhension des interactions sociales.** Ce projet inter-instituts brestois vise à adapter cet outil à des études contemporaines, en s'appuyant sur des technologies immersives et adaptatives.

Le projet prend pour point de départ **l'évaluation des faux pas sociaux** : des situations dans lesquelles une personne tient des propos ou adopte un comportement inapproprié sans en comprendre la portée. Leur interprétation mobilise la théorie de l'esprit, c'est-à-dire la capacité à comprendre les intentions, les croyances et les émotions d'autrui. Il s'agit notamment de repérer la maladresse, d'expliquer son caractère non intentionnel et de comprendre le sentiment de la personne qui la subit.

MAVIS propose de mettre ces situations en scène avec des agents virtuels, puis de les présenter sous forme de séquences animées. L'objectif est de se rapprocher des situations de la vie quotidienne et d'étudier une alternative aux supports écrits, dont les exigences langagières et mnésiques peuvent peser sur la réalisation du test. L'évolution vers des environnements immersifs et interactifs ouvrira ensuite de nouvelles possibilités de manipulation expérimentale.

La mise en scène d'agents virtuels doit permettre de présenter des situations sociales dans un environnement dont les comportements et le déroulement peuvent être contrôlés. L'objectif est de fournir aux psychologues un dispositif permettant de conduire des expériences selon un protocole strict, puis d'évaluer cette version modernisée du test.

<div class="mavis-summary">
  <div><strong>Comprendre</strong>Étudier la manière dont les participants interprètent les interactions sociales.</div>
  <div><strong>Mettre en scène</strong>Créer des agents virtuels aux comportements sociaux crédibles et paramétrables.</div>
  <div><strong>Expérimenter</strong>Permettre aux psychologues de préparer et de superviser des situations contrôlées.</div>
</div>

## Cadre scientifique

### Des scènes sociales crédibles et contrôlées

Le volet informatique repose sur la conception d'un environnement peuplé d'agents virtuels capables de produire des comportements sociaux paramétrables. Il s'agit de contrôler finement leurs attitudes, leurs comportements non verbaux et l'évolution du scénario, tout en préservant la crédibilité des scènes présentées.

La première étape consistera à concevoir et intégrer les animations nécessaires à chaque scène du test. Cette base permettra de rejouer les situations selon le protocole expérimental défini avec les psychologues.

L'enjeu en interaction humain-machine est de concilier **expressivité, contrôle expérimental et flexibilité logicielle**. Des modèles d'animation paramétrique permettront d'explorer les variations du regard, des expressions faciales, de la posture et des gestes. Ces paramètres devront produire des attitudes interprétables tout en restant accessibles aux professionnels qui préparent les expériences.

### Une supervision accessible aux psychologues

Une interface graphique de supervision constituera un élément central du dispositif. Elle permettra de préparer, déclencher et ajuster des événements pendant une séance, par exemple en modifiant l'attitude d'un groupe, en introduisant des distracteurs ou en proposant des backchannels.

### Vers des interactions adaptatives et multimodales

Au-delà de la restitution de scènes animées, MAVIS vise à explorer des agents virtuels intelligents et des situations interactives. Des retours visuels, sonores et haptiques pourront enrichir le dispositif. Ces développements seront progressifs, en fonction des choix scientifiques, des compétences mobilisées et de l'avancement du projet.

### Environnement technique

Les animations faciales seront réalisées à l'aide d'outils de capture de mouvement facial intégrés à Unreal Engine. Les animations corporelles pourront être enregistrées avec ces outils ou avec le système OptiTrack du CERV.

Le protocole expérimental sera mis en œuvre directement dans Unreal Engine.

### Évaluation et validation

La conception sera menée avec les professionnels afin de définir les scénarios, les paramètres utiles et les modalités de supervision. Les évaluations porteront sur l'utilisabilité et l'acceptabilité de l'outil, ainsi que sur l'engagement des participants, leurs réactions comportementales, la crédibilité perçue des agents et le sentiment de présence.

L'ambition est ensuite de **valider et de normer l'outil d'évaluation** en étudiant sa fidélité, sa validité et sa sensibilité. Cette étape conditionne la perspective d'une utilisation auprès de populations cliniques ; elle constitue un objectif de recherche du projet.

## Organisation du projet

<aside class="mavis-notice" markdown="1">
**Un projet porté conjointement par la psychologie et l'informatique**

- **Pauline Saliou**, maîtresse de conférences en psychologie, LaTIM.
- **Yann Glémarec**, maître de conférences en informatique, Lab-STICC.

**Période prévue :** septembre 2026 à juin 2028, dans le cadre de l'AAP extraordinaire inter-IB 2026.
</aside>

### Calendrier et contributions

Le travail s'organise autour d'une progression commune à la psychologie et à l'informatique :

1. **Définir les besoins et les situations sociales.** Formaliser les scénarios de faux pas, le protocole expérimental et les possibilités de supervision avec les experts.
2. **Produire les scènes et le dispositif.** Créer les animations, intégrer les agents et construire l'application permettant de présenter les situations de manière contrôlée.
3. **Évaluer l'expérience et les usages.** Étudier la crédibilité des scènes, l'expérience des participants et la prise en main de l'outil par les professionnels, puis ajuster le dispositif.
4. **Préparer la validation psychométrique.** Examiner les qualités du test et sa normalisation dans la perspective des usages visés.

Deux stages contribueront à ce programme :

- **2027 — Informatique (WP2) :** développement du système immersif, création et intégration des animations, mise en œuvre du protocole expérimental.
- **2028 — Psychologie–orthophonie (WP4) :** stage prévu dans le volet psychologie–orthophonie du projet.

### Stage en informatique : système immersif interactif

Le stage portera d'abord sur l'intégration des scènes animées et sur la réalisation d'une application utilisable par les psychologues. Selon l'avancement, il pourra s'étendre aux agents intelligents, aux scènes interactives et aux retours multimodaux. Ces travaux pourront donner lieu à une valorisation scientifique dans une conférence internationale.

- **Début prévu :** premier trimestre 2027.
- **Durée maximale :** six mois.
- **Lieux :** département informatique de l'UBO et bâtiment du CERV, ENIB INP.
- **Encadrement :** Pauline Saliou et Yann Glémarec.
- **Profil recherché :** intérêt pour la recherche, la psychologie ou la médecine ; compétences en informatique graphique et en réalité virtuelle. Une expérience en animation et en capture de mouvement serait un atout.

### Contacts

- [Pauline Saliou](mailto:pauline.saliou@univ-brest.fr)
- [Yann Glémarec](mailto:yann.glemarec@univ-brest.fr)

<div class="mavis-footer" aria-hidden="true">
  <img class="mavis-emblem" src="{{ '/pictures/embl%C3%A8me%20MAVIS%20transparent.png' | relative_url }}" alt="" loading="lazy">
</div>

## Après MAVIS : un prolongement envisagé

Les scènes, les outils et les évaluations développés dans MAVIS pourraient constituer le socle d'un **projet de recherche consacré aux agents virtuels sociaux adaptatifs**. Ce prolongement envisagé dans le cadre d'une collaboration Lab-STICC et LATIM  approfondirait le volet informatique, en lien étroit avec la psychologie : passer de situations préparées à l'avance à des interactions dont les comportements peuvent évoluer pendant l'expérience, tout en restant maîtrisables par les chercheurs et les praticiens.

<aside class="mavis-notice" markdown="1">
**Piste de sujet de thèse :** *Modélisation, supervision et évaluation d'agents virtuels sociaux crédibles et adaptatifs pour l'étude des interactions humaines.*

Cette perspective décrit un prolongement possible de MAVIS, dont le périmètre et le montage restent à préciser.
</aside>

### Question scientifique

**Comment permettre à des agents virtuels d'adapter leurs comportements sociaux au déroulement d'une interaction, tout en préservant leur crédibilité et la reproductibilité du protocole expérimental ?** Cette question associe la modélisation des comportements non verbaux, la conception d'interfaces de supervision et l'évaluation de la perception des agents.

### Trois axes de recherche possibles

1. **Modéliser des comportements sociaux paramétrables.** Relier des attitudes sociales à des combinaisons cohérentes de regards, de postures, de gestes et d'expressions faciales. Il s'agirait d'étudier comment faire varier ces comportements et leurs transitions sans perdre la cohérence du personnage ni la lisibilité de son attitude.

2. **Articuler adaptation et supervision humaine.** Concevoir une architecture permettant aux agents de réagir au déroulement d'une scène dans les limites définies par le protocole. Une interface dédiée permettrait aux professionnels de préparer les situations, d'ajuster les paramètres et de suivre les événements. La traçabilité des variations serait un enjeu pour comparer les séances et reproduire les conditions expérimentales.

3. **Évaluer les effets sur l'interaction sociale.** Comparer des scènes préétablies à des scènes adaptatives, en examinant la compréhension des situations, la crédibilité des agents, l'engagement et le sentiment de présence. L'évaluation intégrerait aussi la charge de supervision, l'utilisabilité et l'acceptabilité du dispositif pour les professionnels.

### Démarche et contributions envisagées

Un travail doctoral pourrait suivre une démarche itérative : formaliser les besoins avec les experts, développer les modèles de comportement et leur supervision, puis conduire des études contrôlées. Les scènes de faux pas de MAVIS offriraient un premier terrain d'expérimentation avant d'envisager d'autres situations sociales.

Les contributions attendues pourraient comprendre un **modèle de comportement social paramétrique**, une **architecture de simulation et de supervision**, ainsi que des **principes de conception évalués avec les utilisateurs**. Cette articulation entre informatique et psychologie prolongerait MAVIS vers des environnements sociaux à la fois adaptatifs, interprétables et exploitables pour la recherche expérimentale.

</article>
