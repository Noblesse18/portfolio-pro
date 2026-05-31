# RENAISSANCE — Portfolio narratif & cinématographique

> Document de conception créative & technique
> Version 1.1 — Direction Artistique + Lead Frontend
> Thème : **La Renaissance** — d'étudiant en recherche de sa voie à développeur Full Stack qui construit de vrais produits.

### Profil (données réelles)
- **Nom** : Narayanasamy COMARAVEL
- **Formation** : BTS SIO option **SLAM** (Solutions Logicielles et Applications Métiers)
- **Objectif actuel** : **recherche d'alternance** en développement web — disponible **mars 2026**
- **Le tournant (la Renaissance)** : stage de 2ᵉ année chez **Inside Runway** (startup mode/tech)
- **Portfolio actuel de référence** : https://noblesse18.github.io/portfolio-bts/

> ⚠️ Le parcours pré-développement (Bac S option Sciences de l'Ingénieur, Licence Physique-Chimie) provient du brief personnel et n'apparaît pas encore dans le portfolio en ligne : il enrichit le Chapitre 2 (La Recherche).

---

## Sommaire

1. [Vision artistique](#1-vision-artistique)
2. [Direction créative](#2-direction-créative)
3. [Storytelling détaillé](#3-storytelling-détaillé)
4. [Palette de couleurs finale](#4-palette-de-couleurs-finale)
5. [Typographie recommandée](#5-typographie-recommandée)
6. [Architecture des pages](#6-architecture-des-pages)
7. [Wireframe détaillé de chaque section](#7-wireframe-détaillé-de-chaque-section)
8. [Animations GSAP section par section](#8-animations-gsap-section-par-section)
9. [Système de design](#9-système-de-design)
10. [Structure du projet Next.js](#10-structure-du-projet-nextjs)
11. [Arborescence des composants](#11-arborescence-des-composants)
12. [Roadmap de développement](#12-roadmap-de-développement)
13. [Conseils UX/UI](#13-conseils-uxui)
14. [Risques à éviter](#14-risques-à-éviter)

---

## 1. Vision artistique

### Le pitch en une phrase
> Un voyage qui commence dans l'obscurité du doute et se termine dans la lumière de la maîtrise — le scroll **est** le récit de ma transformation.

### Le principe directeur : « La lumière comme métaphore »
Le site n'est pas une vitrine, c'est une **traversée**. Le visiteur ne consulte pas des sections, il **descend dans une histoire**. À mesure qu'il scrolle :

- L'arrière-plan passe de la **nuit profonde** à la **lumière**.
- La densité visuelle se clarifie (du brouillard à la netteté).
- Le rythme typographique s'ouvre (de l'étroit et hésitant vers l'ample et assumé).
- Le contraste émotionnel s'inverse (de l'introspection au rayonnement).

L'arc lumineux global agit comme une **timeline émotionnelle** : on ne lit pas seulement le parcours, on le **ressent** physiquement par la luminosité de l'écran.

### Les trois piliers
1. **Récit avant effet** — chaque animation justifie sa présence par le sens qu'elle ajoute. Si une animation n'aide pas à raconter, elle disparaît.
2. **Silence et respiration** — le luxe se manifeste par le vide. Beaucoup d'espace négatif, peu d'éléments simultanés, des transitions lentes et maîtrisées.
3. **Crédibilité professionnelle** — derrière la poésie, on prouve : projets réels, décisions techniques expliquées, vision produit. Le visiteur doit penser « c'est beau » ET « il sait construire ».

### Le sentiment cible à la sortie
- « Compétent. »
- « Il a beaucoup travaillé. »
- « Il sait construire de vrais produits. »
- « Il est prêt pour le marché. »
- « Il a déjà une vision produit et chef de projet. »

---

## 2. Direction créative

### Mood & registre
- **Cinématographique** : cadrage généreux, plans qui s'enchaînent, fondus, profondeur de champ (parallaxe douce, flou d'arrière-plan).
- **Minimalisme sophistiqué** : une idée par écran, un point focal clair, hiérarchie typographique forte.
- **Premium & éditorial** : proche d'un magazine d'auteur / d'un long-format narratif, pas d'une landing SaaS.

### Métaphore visuelle filée : l'aube
Le site suit la course d'un **lever du jour intérieur**.

| Chapitre | Moment de la journée | Lumière | Émotion |
|---|---|---|---|
| L'Appel | Nuit noire | Presque absente, une lueur | Mystère, curiosité |
| La Recherche | Heure bleue | Froide, indigo | Doute, exploration |
| La Construction | Avant l'aube | Violet montant | Effort, progression |
| La Renaissance | Lever du soleil | Bascule lumineuse | Émotion, révélation |
| Les Outils | Matin clair | Lumière nette | Maîtrise, calme |
| Les Réalisations | Plein jour | Clarté assumée | Confiance, preuve |
| Le Futur | Horizon ouvert | Lumière haute | Ambition |
| Conclusion | Ciel ouvert | Apaisée | Sérénité, invitation |

### Vocabulaire de motion
- **Reveal** par masque (clip-path / translation + fade), jamais de simple `opacity` brute.
- **Easings doux et lents** : `power3.out`, `expo.out`, durées 0.8–1.4 s pour les moments narratifs.
- **Parallaxe légère** : 2–3 plans de profondeur maximum, amplitude faible (≤ 15 %).
- **Lumière diégétique** : halos / dégradés radiaux qui suivent le scroll, pas de particules.

### Ce qu'on bannit (cohérence du parti pris)
Design gamer, néons criards, glitch, particules, compteurs de skills, barres de progression, curseurs custom gadget, sons automatiques, parallaxe agressive.

---

## 3. Storytelling détaillé

L'arc dramatique suit une structure classique en 3 actes, redécoupée en 8 chapitres.

### ACTE I — Le manque (Chapitres 1-2)

**Chapitre 1 — L'Appel**
Écran noir, une seule phrase qui apparaît dans le vide. Pas de menu visible, pas de bruit. On installe le mystère. Le visiteur se demande : *« Qui est cette personne ? »*. Indice de scroll discret (« Descendez »). L'identité (nom + une ligne de positionnement) se dévoile en fin de chapitre.

**Chapitre 2 — La Recherche**
Le parcours **avant** le code. On raconte l'élève scientifique (Bac S SI, Licence Physique-Chimie) qui cherche sa voie. Ton honnête : ce n'était pas une ligne droite. On valorise la **rigueur scientifique** comme socle (méthode, logique, résolution de problèmes). On plante la graine : *« Et puis, un jour, j'ai écrit ma première ligne de code. »* Question résolue : *« D'où vient-il ? »*

### ACTE II — La lutte (Chapitres 3-4)

**Chapitre 3 — La Construction**
La réorientation : BTS SIO option SLAM, l'apprentissage du développement Full Stack. **Timeline animée** scroll-driven jalonnée par les **vraies expériences** :
- **Juin–Août 2025** — Stage 1ʳᵉ année chez **SAS Guerfi** (TPE) : application mobile de découverte des musées à proximité par géolocalisation (React Native, Expo, Google Maps API, AppWrite). Première confrontation au réel.
- **Projets de formation** : **Evencia** (plateforme fullstack de gestion d'événements, multi-rôles, paiement Stripe), son app mobile compagnon, le portfolio.
On montre l'effort, la courbe d'apprentissage, les premiers vrais livrables. La couleur monte vers le violet. Question : *« Comment a-t-il progressé ? »*

**Chapitre 4 — La Renaissance** ⭐ **PIC ÉMOTIONNEL**
Le **stage de 2ᵉ année chez Inside Runway** (15 décembre 2025 → 28 février 2026), une **startup mode/tech** éditant une plateforme de mise en relation entre **stylistes et marques**. C'est le cœur du site, le point de bascule lumineux. On ne liste pas des tâches, on raconte une **métamorphose** :
- contribuer à un **vrai produit en production** (front Next.js/TypeScript/Tailwind + back FastAPI/MongoDB, WebSocket temps réel, ClickHouse, Docker/Kubernetes sur Scaleway)
- l'organisation et l'autonomie dans un environnement startup
- la communication des choix techniques
- le reporting, rendre compte de son travail
- la confiance gagnée auprès de professionnels
- **le passage d'étudiant à développeur**

C'est ici que l'écran bascule du sombre vers le lumineux (moment spectaculaire des 5 %). Question : *« Pourquoi est-il devenu développeur ? »* — Réponse émotionnelle : parce qu'il a découvert qu'il pouvait **construire des choses réelles et utiles, en équipe**.

> Le **freelance Bergens** (février 2026, admin & commandes MyCheckr — Python/Flask, Azure, Scaleway) peut servir d'épilogue au chapitre : la confiance acquise se traduit déjà en mission rémunérée et livrée en autonomie.

### ACTE III — La maîtrise (Chapitres 5-8)

**Chapitre 5 — Les Outils du Bâtisseur**
Compétences présentées comme des **outils au service de solutions**, jamais comme un score. Regroupées par intention plutôt que par catégorie technique brute. Aucune barre, aucun pourcentage. Stack réelle à répartir :
- **Concevoir / Front** : React, Next.js, TypeScript, Tailwind, Framer Motion, Zustand · mobile React Native, Expo, NativeWind, Flutter.
- **Construire / Back** : Node.js, Express.js, Python (FastAPI, Flask), PHP · bases MySQL, MongoDB, ClickHouse, SQLite, Supabase, AppWrite · Drizzle ORM, WebSocket, JWT, Stripe, Swagger.
- **Déployer / DevOps** : Git, GitHub, Docker, Kubernetes, Ansible, Linux · Scaleway, Vercel, Render, Azure, AWS · Vite, n8n.
- **Collaborer / Méthode** : reporting, communication des choix techniques, autonomie startup, veille (sécurité web, IT-Connect, Korben, GitHub Trending).

**Chapitre 6 — Les Réalisations**
Projets en **sections sticky** cinématographiques. Chaque projet déroule : **Problème → Réflexion → Solution → Résultat**. On prouve la vision produit et la rigueur d'ingénieur. Projets réels à mettre en récit (ordre d'impact suggéré) :
1. **Evencia — plateforme web fullstack** (gestion d'événements, multi-rôles participant/organisateur/admin, dashboard, paiement Stripe, doc Swagger — Next.js, TS, Express.js, MySQL, Drizzle ORM, Zustand, Framer Motion, Docker, JWT). *Le projet vitrine de la vision produit.*
2. **Inside Runway — site startup** (contribution au produit en stage : composants front, fonctionnalités back, UX — Next.js, TS, Tailwind, FastAPI, MongoDB, WebSocket, ClickHouse, Docker, Kubernetes, Scaleway). *La preuve du travail en équipe sur du réel.*
3. **Bergens — admin & commandes MyCheckr** (back Python/Flask, stockage PDF OneDrive, migration Azure, déploiement VM Ubuntu/Scaleway). *La mission freelance livrée en autonomie.*
4. **Application Musées** (mobile, géolocalisation des musées — React Native, Expo, Google Maps API, AppWrite). *Le premier produit né en entreprise.*
5. **Evencia — app mobile** (compagnon de la plateforme — React Native, Expo, NativeWind, Axios, AsyncStorage).

**Chapitre 7 — Le Futur**
Vision et ambitions : quel développeur je veux devenir, quels produits je veux construire, quelle direction professionnelle. On projette le visiteur dans une **alternance** (l'objectif concret immédiat) puis au-delà.

**Chapitre 8 — Conclusion / Contact**
Fin élégante. La lumière est haute, sereine. Message clair : **disponible pour une alternance en mars 2026**. Invitation directe à entrer en contact. Pas de formulaire lourd en priorité : une phrase, un e-mail, GitHub/LinkedIn, le CV. On referme l'histoire.

### Fil rouge textuel
Un motif de phrase revient pour relier les chapitres (ex. variations autour de *« construire »*) : *chercher → apprendre → construire → transmettre*. Ce leitmotiv crée la cohésion narrative.

---

## 4. Palette de couleurs finale

Palette affinée à partir de la proposition initiale, organisée comme un **gradient narratif** du chapitre 1 au chapitre 8.

### Couleurs de fond (l'arc lumineux)

| Token | Hex | Usage narratif |
|---|---|---|
| `night-950` | `#050816` | Nuit profonde — Chapitre 1 (L'Appel) |
| `night-900` | `#0A0F24` | Obscurité — transition |
| `indigo-900` | `#131B38` | Heure bleue — Chapitre 2 (La Recherche) |
| `indigo-700` | `#312E81` | Avant l'aube — Chapitre 3 |
| `indigo-600` | `#4F46E5` | Montée — bascule Chapitre 3→4 |
| `violet-600` | `#7C3AED` | Renaissance — Chapitre 4 |
| `violet-500` | `#A855F7` | Éclat — pic lumineux |
| `light-100` | `#F8FAFC` | Lumière — Chapitres 6-8 |

### Couleurs fonctionnelles & accents

| Token | Hex | Rôle |
|---|---|---|
| `accent` | `#A855F7` | Accent principal (liens, focus, soulignés) |
| `accent-soft` | `#C4B5FD` | Accent désaturé sur fond clair |
| `gold` | `#F5C97B` | Lueur de l'aube — réservé au pic émotionnel (Ch.4) uniquement |
| `text-hi` | `#F8FAFC` | Texte principal sur fond sombre |
| `text-mid` | `#C7CBE0` | Texte secondaire sur fond sombre |
| `text-lo` | `#8A90B8` | Texte tertiaire / légendes |
| `ink` | `#0A0F24` | Texte principal sur fond clair |
| `ink-mid` | `#3A4060` | Texte secondaire sur fond clair |
| `line` | `rgba(168,85,247,0.18)` | Filets, séparateurs, bordures discrètes |

### Dégradés signatures
- **Halo nocturne** : `radial-gradient(60% 60% at 50% 30%, #1B2150 0%, #050816 70%)`
- **Aube (Ch.4)** : `radial-gradient(80% 80% at 50% 100%, #7C3AED 0%, #4F46E5 35%, #131B38 75%)`
- **Lumière (fin)** : `linear-gradient(180deg, #EEF0FF 0%, #F8FAFC 100%)`

> Règle : le `gold` est l'unique couleur chaude du site. Sa rareté en fait l'événement visuel de la Renaissance.

### Accessibilité couleur
- Texte principal sur fond sombre : `#F8FAFC` sur `#050816` → contraste ~17:1 (AAA).
- Vérifier chaque palier de fond : maintenir un ratio ≥ 4.5:1 pour le corps de texte, ≥ 3:1 pour les titres ≥ 24 px.
- Ne jamais poser `accent` (#A855F7) comme texte courant sur fond clair sans assombrir (`#7C3AED` min).

---

## 5. Typographie recommandée

### Système à deux familles + une mono

| Rôle | Police | Pourquoi |
|---|---|---|
| **Display / Titres** | **Fraunces** (serif variable, optical size) ou **Canela / PP Editorial New** | Touche éditoriale, premium, cinématographique. Contraste élégant pour les grands titres de chapitre. |
| **Texte courant / UI** | **Inter** ou **General Sans** (variable) | Neutralité moderne, lisibilité parfaite, excellent rendu écran. |
| **Mono / Détails techniques** | **JetBrains Mono** ou **Geist Mono** | Légende des projets, labels « code », numéros de chapitre. Signale la crédibilité technique. |

> Alternative 100 % gratuite & self-host : **Fraunces** (Google/OFL) + **Inter** (OFL) + **JetBrains Mono** (OFL). À privilégier pour la performance (self-host via `next/font/local`).

### Échelle typographique (fluide, `clamp`)

| Token | Taille (clamp) | Usage |
|---|---|---|
| `display-xl` | `clamp(3rem, 9vw, 8rem)` | Titre d'ouverture (Ch.1, Ch.4) |
| `display-lg` | `clamp(2.5rem, 6vw, 5rem)` | Titres de chapitre |
| `h2` | `clamp(1.75rem, 3vw, 2.75rem)` | Sous-titres / projets |
| `h3` | `clamp(1.25rem, 2vw, 1.75rem)` | Intertitres |
| `body-lg` | `clamp(1.125rem, 1.4vw, 1.375rem)` | Paragraphes narratifs |
| `body` | `1rem` | Texte courant |
| `caption` | `0.8125rem` | Légendes, labels mono (uppercase, letter-spacing 0.12em) |

### Règles
- **Interlignage** généreux pour le récit : `line-height: 1.6` sur le corps, `1.05–1.1` sur les grands titres.
- **Mesure** : 60–75 caractères max par ligne (lisibilité éditoriale).
- Titres serif en **optical-size** élevé sur le display ; éviter le gras lourd, préférer le contraste de taille.
- Numéros de chapitre en **mono uppercase** : `CHAPITRE 04 — LA RENAISSANCE`.

---

## 6. Architecture des pages

Site **one-page narratif** (le scroll = le récit), complété par quelques routes secondaires pour le contenu profond et le SEO.

```
/                     → Expérience narrative complète (8 chapitres)
/projets/[slug]       → Étude de cas détaillée (Problème/Réflexion/Solution/Résultat)
/a-propos             → Version longue, plus factuelle, du parcours (fallback no-JS friendly)
/mentions-legales     → Légal
/api/contact          → Route handler (envoi du message de contact)
sitemap.xml, robots.txt, og image dynamique
```

### Justification
- La **home** porte l'émotion et la démonstration ; elle doit être autosuffisante.
- Les **études de cas** approfondissent pour le recruteur technique qui veut le détail (et nourrissent le SEO + les liens directs en candidature).
- `/a-propos` offre une lecture **rapide et accessible** du même parcours pour qui ne veut pas scroller toute l'expérience (et sert de version dégradée robuste).

---

## 7. Wireframe détaillé de chaque section

Notation : `┃` = bord viewport, `▓` = zone sombre, `░` = zone claire.

### Chapitre 1 — L'Appel  (100vh, fond `night-950`)
```
┃                                         ┃
┃                                         ┃
┃            (lueur radiale centrale)     ┃
┃                                         ┃
┃         « J'ai longtemps cherché        ┃
┃            ma place. »                  ┃   ← display-xl, reveal lettre/mot
┃                                         ┃
┃                                         ┃
┃                  ↓                      ┃   ← indice de scroll qui pulse doucement
┃           Descendez                     ┃
```
- Pas de header visible. Logo/nom minuscule en haut à gauche, opacité faible.
- Une seule phrase. Silence total.

### Chapitre 2 — La Recherche  (≈200vh, fond `indigo-900`)
```
┃ CHAPITRE 02 — LA RECHERCHE              ┃   ← label mono, sticky discret
┃                                         ┃
┃   Bac S · Sciences de l'Ingénieur       ┃   ← items qui se révèlent au scroll
┃        Licence Physique-Chimie          ┃
┃                                         ┃
┃   « La science m'a appris la méthode.   ┃
┃     Mais il manquait quelque chose. »   ┃
┃                                         ┃
┃        (visuel abstrait : grille/       ┃   ← parallaxe légère, arrière-plan
┃         constellation qui se forme)     ┃
```

### Chapitre 3 — La Construction  (≈300vh, fond `indigo-700 → indigo-600`)
```
┃ CHAPITRE 03 — LA CONSTRUCTION           ┃
┃                                         ┃
┃   ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━    ┃   ← TIMELINE verticale animée
┃   │  Découverte du code → BTS SIO SLAM  ┃     trait qui se "dessine" au scroll
┃   │                                     ┃
┃   ●  Été 2025  Stage SAS Guerfi         ┃
┃   │            (app musées, géoloc)     ┃
┃   ●  2025      Evencia (fullstack)      ┃
┃   │                                     ┃
┃   ●  ...       Montée en compétence     ┃
```
- Chaque nœud de timeline = un reveal + court paragraphe.
- Le fond s'éclaircit progressivement vers le bas.

### Chapitre 4 — La Renaissance  ⭐ (≈300–400vh, bascule `indigo → violet → aube`)
```
┃                                         ┃   ← entrée encore sombre
┃         INSIDE RUNWAY.                   ┃   ← le stage startup (déc.25–fév.26)
┃                                         ┃
┃   ── transition lumineuse plein écran ──┃   ← MOMENT SPECTACULAIRE (5%)
┃                                         ┃     halo `gold` qui envahit l'écran
┃   « C'est là que je suis devenu         ┃
┃      développeur. »                     ┃   ← display-xl sur fond qui s'illumine
┃                                         ┃
┃   ┌ Un vrai produit en prod             ┃   ← cartes-récit qui se révèlent
┃   ┌ Communiquer mes choix               ┃
┃   ┌ Rendre compte                       ┃
┃   ┌ La confiance des pros               ┃
┃                                         ┃
┃   D'étudiant  →  Développeur            ┃   ← phrase de bascule, soulignée gold
```

### Chapitre 5 — Les Outils du Bâtisseur  (≈150vh, fond clair montant)
```
┃ CHAPITRE 05 — LES OUTILS DU BÂTISSEUR   ┃
┃                                         ┃
┃  CONCEVOIR        CONSTRUIRE            ┃   ← 4 intentions, pas de scores
┃  Next.js, TS,     FastAPI, Express,     ┃
┃  Tailwind, RN     MongoDB, MySQL        ┃
┃  DÉPLOYER         COLLABORER            ┃
┃  Docker, K8s,     Git, Reporting,       ┃
┃  Scaleway, Vercel veille, autonomie     ┃
┃                                         ┃
┃  « Des outils au service de solutions. »┃
```
- Grille calme, labels qui se révèlent en cascade. Aucune barre/pourcentage.

### Chapitre 6 — Les Réalisations  (sticky par projet, ≈100vh chacun, fond `light-100`)
```
┃ ░░░░░░░░░░░░░░░░░  │  ░░░░░░░░░░░░░░░░░ ┃
┃  EVENCIA (sticky)  │  Problème          ┃   ← colonne gauche STICKY (visuel/titre)
┃                    │  Réflexion         ┃     colonne droite défile (le récit)
┃  [visuel produit]  │  Solution          ┃
┃                    │  Résultat          ┃
┃  Next.js · Stripe  │  → Voir l'étude    ┃
```
- À la fin du contenu, le visuel se "détache" et le projet suivant entre.

### Chapitre 7 — Le Futur  (≈120vh, fond clair lumineux)
```
┃ CHAPITRE 07 — LE FUTUR                  ┃
┃                                         ┃
┃   « Je ne veux pas seulement coder.     ┃
┃     Je veux construire des produits. »  ┃
┃                                         ┃
┃   → Vision produit                      ┃
┃   → Direction technique                 ┃
┃   → Le développeur que je deviens       ┃
```

### Chapitre 8 — Conclusion / Contact  (100vh, fond `light` apaisé)
```
┃                                         ┃
┃        Construisons quelque chose.      ┃   ← display-lg
┃        Disponible en alternance · 03/26 ┃   ← statut clair
┃        contact@...                      ┃   ← e-mail en grand, copiable
┃                                         ┃
┃   GitHub · LinkedIn · CV (PDF)          ┃
┃                                         ┃
┃   Narayanasamy COMARAVEL · © 2026       ┃
```

---

## 8. Animations GSAP section par section

Stack motion : **GSAP + ScrollTrigger** (timelines scroll-driven), **Lenis** (smooth scroll synchronisé via `ScrollTrigger.scrollerProxy` / `lenis.on('scroll', ScrollTrigger.update)`).

> Règle d'or : `prefers-reduced-motion` désactive tout mouvement non essentiel et bascule sur de simples fondus instantanés. Toujours `gsap.matchMedia()`.

### Globales
- **Color scroll** : une timeline maître pilote la couleur de fond (`--bg`) du body en fonction de la progression globale → l'arc lumineux nuit→lumière. Implémenté via `ScrollTrigger` sur `body` avec interpolation entre paliers.
- **Smooth scroll** : Lenis (lerp ~0.08), `requestAnimationFrame` lié à `gsap.ticker`.
- **Lazy reveal** : utilitaire `SplitText`-like (ou découpe maison) pour révéler titres par mots/lignes.

### Ch.1 — L'Appel
- Reveal de la phrase **mot par mot** (`y: 40 → 0`, `opacity 0→1`, stagger 0.08, `expo.out`).
- Lueur radiale qui respire (yoyo lent, scale 1→1.05, 6 s).
- Indice « Descendez » : `y` pulse + fade out dès le premier scroll.

### Ch.2 — La Recherche
- Items du parcours en **fade + clip-path reveal** ancrés au scroll (`scrub: true`).
- Parallaxe arrière-plan (constellation) : `yPercent` -10 sur conteneur, +5 sur points.
- Citation : reveal par lignes au passage du seuil (`start: 'top 70%'`).

### Ch.3 — La Construction (narratif)
- **Timeline qui se dessine** : `drawSVG`-like via `strokeDashoffset` lié au scroll (`scrub`).
- Chaque nœud : `scale 0→1` + apparition du texte quand le trait l'atteint.
- Fond qui s'éclaircit : intégré à la color-scroll globale.

### Ch.4 — La Renaissance (spectaculaire, 5%)
- **Pin** de la section (`pin: true`) le temps de la bascule.
- Transition lumineuse : un calque `gold/violet` en `radial-gradient` passe de `scale 0` au centre à `scale 8` plein écran (`scrub`), révélant le titre.
- Titre « C'est là que je suis devenu développeur » : reveal masqué + léger `blur(8px)→0`.
- Cartes-récit : stagger d'entrée `y:60→0` au défilement.
- Phrase « D'étudiant → Développeur » : soulignement `gold` qui se trace (`scaleX 0→1`, `transform-origin left`).

### Ch.5 — Les Outils
- Cascade des 4 intentions : stagger `opacity/y` (non lié au scrub, déclenché une fois, `start: 'top 75%'`).
- Hover discret sur chaque outil : `y:-2`, légère lueur `accent`.

### Ch.6 — Réalisations
- **Sticky/pin** de la colonne visuelle par projet.
- Cross-fade entre visuels de projets au changement de bloc.
- Parallaxe douce sur le visuel (`yPercent` faible).
- Reveal séquentiel Problème→Réflexion→Solution→Résultat (stagger au scroll).

### Ch.7 — Le Futur
- Reveal de la citation par lignes.
- Items de vision en fade-up séquentiel.

### Ch.8 — Conclusion
- Reveal final apaisé (durées plus longues, easing `power2.out`).
- E-mail : micro-interaction « copié ! » au clic (pas une animation GSAP lourde, un état React).

### Répartition demandée respectée
- **80 % subtil** : tous les fade/clip reveals, parallaxes légères, color-scroll.
- **15 % narratif** : timeline du Ch.3, sticky projets du Ch.6, soulignements.
- **5 % spectaculaire** : la bascule lumineuse du Ch.4 (et elle seule).

---

## 9. Système de design

### Design tokens (à exposer en CSS variables + config Tailwind)

```css
:root {
  /* Backgrounds (arc narratif) */
  --night-950: #050816;
  --night-900: #0A0F24;
  --indigo-900: #131B38;
  --indigo-700: #312E81;
  --indigo-600: #4F46E5;
  --violet-600: #7C3AED;
  --violet-500: #A855F7;
  --light-100: #F8FAFC;

  /* Accents */
  --accent: #A855F7;
  --accent-soft: #C4B5FD;
  --gold: #F5C97B;

  /* Texte */
  --text-hi: #F8FAFC;
  --text-mid: #C7CBE0;
  --text-lo: #8A90B8;
  --ink: #0A0F24;
  --ink-mid: #3A4060;
  --line: rgba(168,85,247,0.18);

  /* Variable pilotée par le scroll */
  --bg: var(--night-950);

  /* Rythme */
  --radius: 14px;
  --ease-narrative: cubic-bezier(0.16, 1, 0.3, 1); /* expo.out */
}
```

### Espacement
Échelle 4 px (`4, 8, 12, 16, 24, 32, 48, 64, 96, 128, 192`). Sections narratives : padding vertical `clamp(6rem, 12vh, 12rem)`.

### Grille
- Conteneur max : `1200px` (contenu), `720px` (colonne de lecture narrative).
- 12 colonnes desktop, marges latérales fluides `clamp(1.25rem, 5vw, 6rem)`.

### Composants UI (variants)
- `Button` : `ghost` (lien souligné), `solid` (accent), `gold` (réservé contact/CTA fort).
- `ChapterLabel` : mono uppercase + filet.
- `Card` (récit/projet) : fond translucide, bordure `--line`, `backdrop-blur` léger.
- `RevealText`, `Parallax`, `StickyMedia` : primitives d'animation réutilisables.

### Iconographie & imagerie
- Icônes : **Lucide** (trait fin, neutre). Pas d'emoji décoratif.
- Visuels projets : mockups épurés, ombres douces, fond cohérent avec la palette.

### États & focus
- Focus visible obligatoire : `outline: 2px solid var(--accent); outline-offset: 3px`.
- Hover sobre (≤ 200 ms, `y`/opacité), pas de scale agressif.

---

## 10. Structure du projet Next.js

App Router, Next.js 15, TypeScript strict, Tailwind, fonts self-hosted.

```
portfolio-pro/
├─ app/
│  ├─ layout.tsx                # <html>, fonts, providers (Lenis), metadata de base
│  ├─ page.tsx                  # Home narrative (assemble les 8 chapitres)
│  ├─ globals.css               # tokens CSS + Tailwind layers
│  ├─ projets/
│  │  └─ [slug]/page.tsx        # Étude de cas (generateStaticParams)
│  ├─ a-propos/page.tsx
│  ├─ mentions-legales/page.tsx
│  ├─ api/contact/route.ts      # Route handler (POST)
│  ├─ sitemap.ts
│  ├─ robots.ts
│  └─ opengraph-image.tsx       # OG dynamique
├─ components/
│  ├─ chapters/                 # 1 composant par chapitre
│  ├─ ui/                       # primitives (Button, Card, ChapterLabel...)
│  ├─ motion/                   # RevealText, Parallax, StickyMedia, ColorScroll
│  └─ layout/                   # Header, Footer, ScrollHint, SmoothScroll
├─ lib/
│  ├─ gsap.ts                   # registerPlugins, helpers matchMedia
│  ├─ lenis.tsx                 # provider Lenis + sync ScrollTrigger
│  ├─ content.ts                # données du récit (chapitres) typées
│  └─ utils.ts                  # cn(), helpers
├─ content/
│  ├─ chapters.ts               # textes narratifs (source unique)
│  └─ projects.ts               # données projets (problème/réflexion/solution/résultat)
├─ public/
│  ├─ fonts/                    # Fraunces, Inter, JetBrains Mono (self-host)
│  └─ images/projects/
├─ types/
│  └─ index.ts
├─ next.config.ts
├─ tailwind.config.ts
├─ tsconfig.json
├─ package.json
└─ README.md
```

### Dépendances clés
```
next@15  react@19  typescript
tailwindcss  @tailwindcss/postcss
gsap  lenis
lucide-react
clsx  tailwind-merge
(optionnel) @radix-ui/* via shadcn/ui pour Button/Dialog si besoin
```

### Rendu & perfo
- Home : majoritairement **Server Components** pour le contenu statique ; animations dans des **Client Components** ciblés (`'use client'` au niveau des primitives motion).
- Images via `next/image`, `priority` uniquement sur le Ch.1.
- Fonts via `next/font/local`, `display: swap`, sous-ensembles latins.
- Pré-rendu statique (SSG) des pages, ISR si besoin pour les études de cas.

---

## 11. Arborescence des composants

```
<RootLayout>
└─ <SmoothScrollProvider>            (Lenis + sync ScrollTrigger)
   ├─ <Header/>                      (nom + nav minimale, masquée au Ch.1)
   ├─ <ColorScroll/>                 (pilote --bg selon progression globale)
   └─ <main> (page.tsx)
      ├─ <ChapterCall/>              Ch.1 — L'Appel
      │   └─ <RevealText/> <ScrollHint/>
      ├─ <ChapterSearch/>            Ch.2 — La Recherche
      │   └─ <Parallax/> <RevealText/>
      ├─ <ChapterBuild/>             Ch.3 — La Construction
      │   └─ <Timeline/> (<TimelineNode/>×N)
      ├─ <ChapterRenaissance/>       Ch.4 — La Renaissance  ⭐
      │   └─ <LightBurst/> <RevealText/> <StoryCard/>×N <Underline/>
      ├─ <ChapterTools/>             Ch.5 — Les Outils
      │   └─ <IntentGroup/>×4 (<ToolItem/>×N)
      ├─ <ChapterWork/>              Ch.6 — Les Réalisations
      │   └─ <StickyMedia/> <ProjectStory/>×N (Problème→Résultat)
      ├─ <ChapterFuture/>            Ch.7 — Le Futur
      │   └─ <RevealText/> <VisionItem/>×N
      └─ <ChapterContact/>           Ch.8 — Conclusion
          └─ <CopyEmail/> <SocialLinks/> <Footer/>

Primitives (components/motion):
  <RevealText> <Parallax> <StickyMedia> <ColorScroll> <LightBurst> <Underline>
Primitives (components/ui):
  <Button> <Card> <ChapterLabel> <Container>
```

Chaque `<Chapter*>` consomme ses données depuis `content/chapters.ts` (séparation contenu / présentation).

---

## 12. Roadmap de développement

### Phase 0 — Fondations (J1)
- Init Next.js 15 + TS + Tailwind, ESLint/Prettier, structure dossiers.
- Tokens CSS + config Tailwind, fonts self-host, `globals.css`.
- Provider Lenis + intégration GSAP/ScrollTrigger + `matchMedia` reduced-motion.

### Phase 1 — Squelette narratif (J2-J3)
- 8 composants chapitres avec contenu réel (textes définitifs) **sans animation**.
- Layout responsive mobile-first, hiérarchie typographique, espacements.
- Header minimal, footer, navigation accessible.
- ✅ Jalon : le récit se lit entièrement, statique, sur mobile et desktop.

### Phase 2 — Motion de base (J4-J5)
- `RevealText`, `Parallax`, `ColorScroll` (arc lumineux global).
- Animations 80 % subtiles sur tous les chapitres.

### Phase 3 — Moments narratifs (J6-J7)
- `Timeline` (Ch.3), `StickyMedia`/`ProjectStory` (Ch.6).
- Réglage fin des easings, durées, seuils ScrollTrigger.

### Phase 4 — Le pic (J8)
- `LightBurst` du Ch.4 (la bascule spectaculaire), pin, calage couleur.
- Polish émotionnel : timing, son du silence visuel.

### Phase 5 — Contenu profond & SEO (J9)
- Pages `/projets/[slug]`, `/a-propos`, mentions légales.
- Metadata, OG dynamique, sitemap/robots, JSON-LD `Person`.

### Phase 6 — Qualité & livraison (J10)
- Audit a11y (clavier, focus, lecteur d'écran, contrastes).
- Lighthouse (Perf/SEO/Best/A11y ≥ 95), CLS ~0, LCP optimisé.
- Tests responsive réels, `prefers-reduced-motion`, déploiement Vercel + domaine.

> Estimation : ~2 semaines à temps partiel, ~6-8 jours à plein temps.

---

## 13. Conseils UX/UI

1. **Le contenu d'abord, l'animation ensuite.** Écris et valide tous les textes avant d'animer quoi que ce soit. Un beau scroll sur un texte faible ne convainc personne.
2. **Mobile-first sérieux.** Sur mobile, simplifie : remplace pin/parallaxe lourds par des reveals simples. La majorité des recruteurs ouvriront sur téléphone.
3. **Donne toujours un repère de progression.** Un fil/indicateur de chapitre discret évite la désorientation du long scroll.
4. **Respecte le temps du visiteur pressé.** Header minimal permettant de sauter au contact ; `/a-propos` comme version rapide. Tout le monde ne scrollera pas 8 chapitres.
5. **Lisibilité non négociable.** Jamais de texte fin clair sur fond clair, ni de texte sur dégradé sans calque de contraste. Teste à la lumière du jour sur écran réel.
6. **Animations interruptibles.** Le scroll ne doit jamais être « volé ». Pas de scroll-jacking qui bloque. Lenis lisse, il ne séquestre pas.
7. **Performance = crédibilité.** Un portfolio de dev lent se sabote lui-même. Surveille le poids JS de GSAP, code-split, n'anime que le `transform`/`opacity`.
8. **Cohérence du leitmotiv.** Le fil rouge textuel (chercher→apprendre→construire) doit revenir à intervalles réguliers.
9. **Preuve concrète au Ch.6.** Chaque projet doit montrer un résultat **mesurable ou tangible** (impact, métrique, ou capture du produit en prod).
10. **CTA unique et clair.** Une seule action finale forte : « Construisons quelque chose » → e-mail. Évite les CTA multiples qui diluent.

---

## 14. Risques à éviter

| Risque | Conséquence | Parade |
|---|---|---|
| **Sur-animation** | Le récit est noyé, effet « démo technique » | Respecter 80/15/5, supprimer toute animation sans rôle narratif |
| **Scroll-jacking** | Frustration, perte de contrôle, abandon | Lenis lisse mais libre ; pas de pin qui bloque longtemps |
| **Perf dégradée** | Contredit le message « bon dev », mauvais SEO | Budget JS, transform/opacity only, lazy, Lighthouse ≥ 95 |
| **Texte illisible sur dégradés** | Exclusion, perte de message | Calques de contraste, tests AAA, paliers de fond contrôlés |
| **Pas de fallback no-JS / reduced-motion** | A11y cassée, contenu inaccessible | Contenu en SSR lisible sans JS ; `matchMedia` reduced-motion |
| **Mobile négligé** | La majorité du public a une mauvaise expérience | Mobile-first, simplification des animations lourdes |
| **Trop long sans repères** | Désorientation, fatigue | Indicateur de chapitre, raccourci vers contact, version /a-propos |
| **Style sans substance** | « Joli mais creux » | Projets avec Problème/Réflexion/Solution/Résultat + résultats concrets |
| **Effets bannis qui reviennent** (particules, glitch, néon) | Casse le parti pris premium | Revue de DA stricte avant chaque ajout visuel |
| **CLS / LCP médiocres** | Mauvaise première impression | Dimensions d'images fixées, fonts swap, hero léger |
| **Trop de polices / poids** | Lenteur, incohérence | 3 familles max, self-host, variable fonts |
| **CTA dilué** | Le recruteur ne contacte pas | Une seule action finale, e-mail copiable, liens essentiels |

---

## Annexe — Le ressenti cible, en une image
Le visiteur arrive dans le noir, intrigué. Il descend, le doute devient effort, l'effort devient bascule : **la lumière se lève au moment du stage**. Quand il atteint la fin, l'écran est clair, calme, et il a une seule envie : écrire un message. Mission accomplie.
