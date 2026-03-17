# KRONOS - DIRECTION ARTISTIQUE

## TABLE DES MATIÈRES
1. Vision Visuelle
2. Palette Couleurs
3. Architecture & Environnements
4. Character Design
5. VFX & Lighting
6. Audio & Musique

---

## 1. VISION VISUELLE

### 1.1 Piliers Artistiques

**Contraste Oppression/Espoir** :
- Monde Ares : Froid, clinique, géométrique
- Simulations WW2 : Chaud, organique, humain
- Zone Noire : Décrépit mais refuge

**Références Visuelles** :
- **Ares** : Blade Runner 2049 (brutalisme futuriste)
- **WW2** : Documentaires colorisés (réalisme)
- **Zone Noire** : Alien Isolation (industriel décrépit)

### 1.2 Mood Board
[Insérer images références : Architectures, couleurs, lighting]

---

## 2. PALETTE COULEURS

### 2.1 Monde Ares (Présent 2273)

**Dominantes** :
- Gris métallique (#3D4849)
- Bleu froid (#1C2E3D)
- Blanc clinique (#E8EDF0)

**Accents** :
- Rouge alerte (#C0392B) : Heat, danger
- Orange (#E67E22) : Zones interdites
- Cyan (#3498DB) : Technologie, interfaces

**Atmosphère** : Aseptisé, impersonnel, oppressant

### 2.2 Simulations WW2 (Passé 1940s)

**Dominantes** :
- Bruns terreux (#8B4513, #D2691E)
- Verts forêt (#228B22, #556B2F)
- Gris béton (#708090)

**Accents** :
- Rouges sang (#8B0000) : Violence, camps
- Jaunes étoile (#FFD700) : Marquages juifs
- Bleus ciel (#87CEEB) : Espoir (rares moments)

**Atmosphère** : Réaliste, palpable, émotionnel

### 2.3 Zone Noire (Refuge)

**Dominantes** :
- Rouilles (#B7410E)
- Vert-de-gris (#2C5530)
- Noir profond (#0D0D0D)

**Accents** :
- Cyan machine (#00FFFF) : Technologie active
- Jaune faible (#FFE5B4) : Éclairage secours

**Atmosphère** : Précaire, intime, dernier bastion

---

## 3. ARCHITECTURE & ENVIRONNEMENTS

### 3.1 Station Rhéa (Ares)

**Style** : Brutalisme spatial
- Formes géométriques pures (cubes, cylindres)
- Matériaux : Métal brossé, verre, composites
- Éclairage : Néons froids, strips LED

**Zones** :
- **Zone Verte** : Résidences modules uniformes (2x3m)
- **Zone Jaune** : Labos aseptisés, couloirs larges
- **Zone Rouge** : Bunker, portes blindées, sécurité visible
- **Zone Noire** : Tuyaux apparents, graffitis oubliés, rouille

**Références** : 
- Intérieurs : Nostromo (Alien), Sevastopol Station
- Extérieurs : Concept art Elysium, Mass Effect Citadel

### 3.2 Simulations WW2

**Paris 1942** :
- Architecture Haussmannienne (précision historique)
- Drapeaux nazis, affiches propagande
- Rues semi-désertes (couvre-feu)

**Auschwitz 1944** :
- Baraquements bois, barbelés, miradors
- Pas édulcoré : Cadavres, fours (respectueux mais réaliste)
- Lighting : Aube/crépuscule (mélancolie)

**Normandie 1944** :
- Plages Omaha, bunkers béton
- Chaos bataille (fumées, cratères, débris)
- Contraste : Beauté paysage vs horreur guerre

[Continue autres lieux...]

---

## 4. CHARACTER DESIGN

### 4.1 Protagonistes

**ANAÏS DELACROIX**

**Apparence** :
- Âge : 45 (traits tirés, yeux fatigués)
- Cheveux : Bruns courts, pratiques
- Vêtements : Combinaison scientifique Ares (grise), badge ID
- **Détail signature** : Cicatrice tempe gauche (évacuation Vénus)

**Évolution visuelle** :
- Acte I : Posture fermée, évite regards
- Acte II : Redresse épaules, regard déterminé
- Acte III : Tension visible (cernes, tremblements), mais résolu

**Références** : Emily Blunt (Sicario), Sigourney Weaver (Alien)

**ELIOTT CHEN**

**Apparence** :
- Âge : 50 (cheveux grisonnants, lunettes)
- Vêtements : Pull col roulé, pantalon cargo (poches outils)
- **Détail signature** : Toujours un câble/gadget en main

**Évolution visuelle** :
- Acte I : Décontracté, sourire facile
- Acte II : Nerveux, vérifie écrans constamment
- Acte III : Épuisé mais concentré (déterminé)

**Références** : Daniel Henney, John Cho

[Continue antagonistes, NPCs secondaires...]

---

## 5. VFX & LIGHTING

### 5.1 Mémoire Atomique (VFX Signature)

**Activation Machine** :
- Particules quantiques (cyan, violet) convergent vers cabine
- Distorsion espace (fisheye effect)
- Son : Harmonique profond (basse fréquence)

**Transition Passé** :
- Dissolve Anaïs (pixels → atomes)
- Tunnel temporel (wormhole stylisé)
- Reconstruction dans passé (reverse dissolve)

**Instabilité** :
- Glitches : Scan lines, chromatic aberration
- NPCs flicker (low opacity rapid)
- Géométrie : Vertex displacement aléatoire

**Tools UE5** : Niagara (particules), Post-Process (glitches)

### 5.2 Lighting

**Monde Ares** :
- GI (Global Illumination) Lumen : Bounces froids
- Néons : Cyan, blanc froid (6500K)
- Ombres dures (sun lamp distant, pas atmosphère)

**WW2** :
- Lighting naturel : Sun/Sky système UE5
- Temps variable : Aube (Auschwitz), midi (Normandie)
- Fires, explosions : Dynamic lights (flickering)

**Zone Noire** :
- Éclairage practicals : Lampes secours (jaune faible)
- Machine active : Cyan glow (volumetric)
- Shadows profondes (mystère, intimité)

---

## 6. AUDIO & MUSIQUE

### 6.1 Design Sonore

**Ambiances** :
- **Station Ares** : Hum constant machines, pas métalliques échos, bips interfaces
- **WW2** : Sons historiques (avions, explosions, voix allemandes), wind naturel
- **Zone Noire** : Drips eau, craquements métal, machine (pulse électrique)

**UI Sons** :
- Heat montante : Pulse accélérant (stressant)
- Détection : Sonar ping (alerte subtile)
- Hack réussi : Clic satisfaisant (dopamine)

### 6.2 Musique

**Compositeur inspirations** : 
- Hans Zimmer (Interstellar) : Émotionnel, orgue
- Gustavo Santaolalla (TLOU) : Minimaliste, guitare
- Lena Raine (Celeste) : Électro mélancolique

**Thèmes** :

**"Main Theme - Kronos"** :
- Instruments : Piano solo, cordes (cellos), synthés subtils
- Mood : Mélancolie, détermination latente
- Usage : Menu principal, crédits

**"Infiltration"** :
- Instruments : Synthés pulsants, percussion minimaliste
- Mood : Tension, urgence contenue
- Adaptive : Intensifie si Heat monte

**"Memories of War"** :
- Instruments : Violon solo, chœur lointain
- Mood : Deuil, horreur respectueuse
- Usage : Simulations WW2 (Auschwitz, convoi)

**"Hope's Ember"** :
- Instruments : Guitare acoustique, piano, cordes swelling
- Mood : Espoir fragile
- Usage : Moments victoires (petites), Fin A

**Système Adaptatif** :
- Stems séparés (percussion, mélodie, basse)
- Layer/unlayer selon contexte (stealth vs combat dialogue)
- Transitions seamless (crossfade 2sec)

[Exemples waveforms, references tracks...]