# KRONOS - DESIGN GAMEPLAY

## TABLE DES MATIÈRES
1. Boucles Core
2. Mécanique Infiltration
3. Système Mémoire Atomique
4. Progression & Upgrades
5. UI/UX
6. Équilibrage

---

## 1. BOUCLES CORE

### 1.1 Macro-Loop (Acte)
```
Objectif narratif
  ↓
Identifier coordonnées nécessaires
  ↓
Récupérer composants/ressources (infiltration)
  ↓
Lancer simulation (exploration passé)
  ↓
Récupérer documents/indices
  ↓
Analyser (tableau enquête)
  ↓
Débloquer nouvelles coordonnées
  ↓
[Répète jusqu'à seuil progression]
  ↓
Scène narrative majeure (choix)
```

### 1.2 Micro-Loop (Mission Infiltration)
```
Choisir cible (composant/archive)
  ↓
Planifier approche (stealth/social/hack)
  ↓
Infiltrer zone
  ↓
  ├─ Détecté ? → Eliott intervient → Conséquences
  └─ Non détecté → Continue
  ↓
Récupérer objectif
  ↓
Exfiltrer
  ↓
Débriefing (Heat, ressources)
```

---

## 2. MÉCANIQUE INFILTRATION

### 2.1 Zones Station Rhéa

**Zone Verte** (Libre) :
- Sécurité : Minimale
- Patrouilles : Rares (1 toutes les 5min)
- Ressources : Communes (rations, câbles)

**Zone Jaune** (Restreinte) :
- Sécurité : Caméras, patrouilles régulières (1 toutes les 2min)
- Accès : Carte standard (Anaïs a)
- Ressources : Composants machine (résonateurs, condensateurs)

**Zone Rouge** (Interdite) :
- Sécurité : Intense (caméras + gardes armés + capteurs mouvement)
- Accès : Carte spéciale (Eliott hacke temporaire)
- Ressources : Archives Ares, intel critique

**Zone Noire** (Désaffectée) :
- Sécurité : Aucune (oubliée)
- Accès : Sas rouillé (forcer 1 fois)
- Rôle : Hub, machine, refuge

### 2.2 Détection & Heat

**Système Vision** :
- Gardes : Cône 90°, portée 15m
- Caméras : Cône 120°, portée 20m, rotation 180° (30sec cycle)

**États Alerte** :
1. **Neutre** (Blanc) : Routine
2. **Suspicion** (Jaune) : Bruit/mouvement détecté, enquête 10sec
3. **Alerte** (Orange) : Anaïs vue, poursuite 30sec
4. **Alarme** (Rouge) : Confirmation menace, lockdown zone

**Heat Global** (0-100%) :
- +15% par détection visuelle
- +5% par hack détecté
- +10% par accès zone non-autorisée
- -10% par 24h in-game sans incident
- **100% → Investigation active → Acte III trigger**

### 2.3 Outils Infiltration

**EMP Portable** :
- Désactive caméra/capteur 30sec
- 3 charges par mission
- Recharge : Eliott fabrique (coût ressources)

**Faux Ordres** :
- Eliott génère autorisation temporaire
- Durée : 5min
- Cooldown : 1h in-game

**Distraction** :
- Eliott déclenche alarme incendie ailleurs
- Gardes évacuent zone 2min
- Usage : 1/mission (trop suspect si répété)

**Dialogue Persuasion** :
- Si garde confronte, tentative convaincre
- Skill check basé choix dialogue + relation PNJ
- Succès : Laissé tranquille
- Échec : Alerte, Heat +20%

---

## 3. SYSTÈME MÉMOIRE ATOMIQUE

### 3.1 Fonctionnement Joueur

**Interface Machine** :
1. **Input Coordonnées** :
   - Date : JJ/MM/AAAA, HH:MM (précision ±6h initial)
   - Lieu : Ville/Région OU Coordonnées GPS (précision ±5km initial)
   
2. **Validation** :
   - Système check données vs base mémoire atomique
   - Si insuffisant : Warning "Simulation instable"
   - Joueur décide : Lancer quand même (risque) ou chercher plus

3. **Immersion** :
   - Anaïs entre cabine (cinématique)
   - Chargement simulation (VFX particules quantiques)
   - Spawn aléatoire dans rayon

4. **Exploration** (60-180sec) :
   - Liberté mouvement zone
   - Interaction objets (documents, observations)
   - Timer visible (urgence)
   - Warnings Eliott ("Heat monte, accélère !")

5. **Extraction** :
   - Retour point spawn ou manuel (bouton)
   - Si temps dépassé : Force-eject (Heat +20%, pertes données)

### 3.2 Instabilité Simulation

**Cas déclencheurs** :
- Coordonnées imprécises
- Temps session >limite
- Événement "chaotique" (bataille, explosion)

**Manifestations visuelles** :
- Glitches (NPCs flicker, textures corrompues)
- Désynchronisation audio (voix décalées)
- Géométrie instable (murs ondulent)

**Conséquences** :
- Si mineur : Esthétique, jouable
- Si majeur : Crash simulation (perte session, restart)

### 3.3 Upgrades Machine

**Niveau 1** (Début) :
- Durée : 90sec
- Précision : ±6h, ±5km
- Crash si données <60% fiables

**Niveau 2** (Mid) :
- Durée : 120sec
- Précision : ±4h, ±3km
- Crash si <40%

**Niveau 3** (End) :
- Durée : 180sec
- Précision : ±2h, ±2km
- Crash si <20%
- **Bonus** : Archivage auto (documents sauvés sans scan manuel)

**Coût upgrades** : Composants rares (missions Zone Rouge risquées)

---

## 4. PROGRESSION & UPGRADES

### 4.1 Arbre Progression

**Branche A : Machine** (3 niveaux, cf. 3.3)

**Branche B : Infiltration**
- **Niveau 1** : EMP +1 charge (total 4)
- **Niveau 2** : Hack speed +50% (mini-jeu plus facile)
- **Niveau 3** : Invisibilité partielle 10sec (cooldown 5min)

**Branche C : Analyse**
- **Niveau 1** : Tableau enquête suggestions améliorées
- **Niveau 2** : Déverrouille "Mode Hypothèse" (test coordonnées)
- **Niveau 3** : IA Eliott déduit coordonnées auto (si indices suffisants)

**Ressources Upgrade** :
- Composants Alpha (Zone Rouge, rares)
- Crédits (missions annexes, vente surplus)
- Intel (dossiers Ares, unlocks via choix)

### 4.2 Missions Annexes

**Types** :
- **Collecte** : Récupérer X ressources (exploration)
- **Intel** : Voler dossier spécifique (infiltration)
- **Social** : Aider PNJ (dialogue, récompense relation)

**Exemples** :
- "Rations Noires" : Marché noir veut 10 rations volées (récompense : Crédits)
- "Fantôme du Passé" : PNJ cherche info parent disparu guerre (récompense : Coordonnées bonus)

---

## 5. UI/UX

### 5.1 HUD (Head-Up Display)

**Minimal** (immersion) :
- **Top-gauche** : Heat jauge (cercle, couleur change)
- **Top-droit** : Timer (si simulation active)
- **Bottom-center** : Prompts interaction ("E : Examiner")

**Désactivable** : Option menu (hardcore mode)

### 5.2 Menus

**Menu Principal** :
- Nouvelle Partie
- Continuer
- Charger
- Options
- Crédits

**Menu Pause** (in-game) :
- Reprendre
- Journal (logs, documents)
- Tableau Enquête
- Carte Station
- Upgrades
- Sauvegarder
- Options
- Menu Principal

### 5.3 Tableau Enquête (UI Centrale)

**Layout** :
- **Timeline horizontale** (haut) : 1940-1945 (WW2), extensible
- **Carte verticale** (gauche) : Europe, markers cliquables
- **Documents** (droite) : Liste scrollable, filtres
- **Zone centrale** : Fils rouges, connexions visuelles

**Interactions** :
- Drag & drop documents sur timeline/carte
- Clic droit document : "Lier à..." (autre document)
- Connexions auto-suggérées (IA) : Apparaissent dotted, joueur valide (solid)

**Objectif UI** : Joueur se sent détective, reconstruit puzzle

---

## 6. ÉQUILIBRAGE

### 6.1 Difficulté Infiltration

**Facile** :
- Cônes vision réduits (-20%)
- Heat augmente lentement (-30%)
- Cooldowns outils réduits (-50%)

**Normal** (recommandé) :
- Valeurs par défaut (cf. sections précédentes)

**Difficile** :
- Cônes vision élargis (+20%)
- Heat augmente rapidement (+50%)
- Cooldowns outils prolongés (+100%)
- **Bonus** : Achievement "Ombre Parfaite"

### 6.2 Économie Ressources

**Taux Drop Composants** (Zone Jaune) :
- Communs : 60% chance
- Rares : 15% chance
- Légendaires : 5% chance

**Coût Upgrades** :
- Niveau 2 : 5 Rares + 20 Communs + 1000 Crédits
- Niveau 3 : 3 Légendaires + 10 Rares + 5000 Crédits

**Gain Crédits** :
- Mission annexe : 200-500
- Vente surplus : 50/commun, 200/rare
- Découverte cache : 1000 (rare)

[Balancing iterations via playtests...]