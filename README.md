# Zéro export - ECU APsystems Modbus – pilotage de la limite de puissance avec routeur et détection de gros consommateur

Automatisation Home Assistant qui module la **limite de puissance globale de l'ECU APsystems** (0–100 % de 2,2 kW) afin de :

1. donner la **priorité au PV-routeur** (chauffe-eau) tant que l'eau est froide ;
2. sinon, **ajuster la production à la consommation** (maintenir la puissance réseau dans une bande proche de 0 W) ;
3. **libérer toute la puissance (100 %)** dès qu'un gros consommateur est détecté (four, plaque, fer à repasser…).

**Sommaire**

1. [Intégration nécessaire : APsystems Modbus](#1-intégration-nécessaire--apsystems-modbus)
2. [Vue d'ensemble des entités](#2-vue-densemble-des-entités)
3. [Création des entités (interface ou YAML)](#3-création-des-entités-interface-ou-yaml)
4. [Fonctionnement détaillé de l'automatisation](#4-fonctionnement-détaillé-de-lautomatisation)
5. [Adapter l'automatisation à votre installation](#5-adapter-lautomatisation-à-votre-installation)
6. [Procédure de mise en service](#6-procédure-de-mise-en-service)
7. [Points d'attention](#7-points-dattention)

---

## 1. Intégration nécessaire : APsystems Modbus

L'automatisation pilote l'ECU via l'intégration communautaire **APsystems Modbus for Home Assistant** (HACS, 100 % locale, Modbus TCP) :

> https://github.com/christianvaes/homeassistant-apsystems_modbus

Elle fournit un appareil pour l'ECU (puissance solaire, énergie du jour, énergie cumulée, onduleurs en ligne…), un appareil par micro-onduleur, et surtout l'entité **« Power limit »** (`number`) qui limite la sortie de tous les onduleurs de 0 à 100 % (pourcentage entier). C'est cette entité que l'automatisation modifie.

### 1.1 Matériel compatible (d'après l'auteur de l'intégration)

| ECU | N° de série commence par | Modbus à partir du firmware | État |
|---|---|---|---|
| ECU-R | 2160 | 1.3.7 | Testé |
| **ECU-R Pro** | 2162 | 2.0.2 | Prévu pour fonctionner, **non testé** par l'auteur |
| ECU-C | 215 | C1.1.3 | Prévu pour fonctionner, non testé |
| ECU-B | 2163 | non supporté par APsystems | Non supporté |

### 1.2 Prérequis avant l'installation

1. **Câble Ethernet** sur l'ECU + **adresse IP fixe** (le Modbus ne fonctionne que sur le port filaire).(Personnelement j'ai relier l'ECU en filaire à un répéteur wifi avec connection filaire et le modbus fonctionne)
2. **Activer Modbus sur l'ECU** (désactivé par défaut) via l'application **EMA Manager** :
   - installer EMA Manager sur le téléphone ;
   - appuyer sur le **bouton AP** sur le côté de l'ECU et se connecter au Wi-Fi qu'il crée (`ECU_R_2160…`, mot de passe par défaut `88888888`) ;
   - dans EMA Manager : **Accès local** → *Espace de travail → Paramètres Modbus* : activer Modbus, attribuer une **adresse à chaque onduleur** (1, 2, 3…), enregistrer.
3. Modbus activé = les fonctions APsystems comme *Dynamic Tariff* ne sont plus disponibles.
4. **Aucun autre client Modbus** ne doit parler à l'ECU (une 2ᵉ connexion peut le rendre muet).
5. Home Assistant **2026.10.0 ou plus récent**.

### 1.3 Installation

1. **HACS** → menu ⋮ → *Dépôts personnalisés* → URL `https://github.com/christianvaes/homeassistant-apsystems_modbus`, type **Intégration** → *Télécharger*.
2. **Redémarrer** Home Assistant.
3. *Paramètres → Appareils et services* : accepter l'ECU découvert, ou *Ajouter une intégration → APsystems Modbus*.

| Champ | Valeur |
|---|---|
| Hôte | Adresse IP de l'ECU |
| Port | 502 |
| Adresses des onduleurs | Celles définies dans EMA Manager (`1-8` ou `1, 2, 5`), vide = détection automatique |
| Énergie cumulée (optionnel) | Total EMA en kWh, vide = démarre à 0 |

### 1.4 Comportement de la limite de puissance (à connaître)

- Les onduleurs appliquent une nouvelle limite entre 5 et 10 secondes.(Ce que je constate à la lecture instantanée du Shelly après le Linky)
- Rien ne se remet à 100 % tout seul : **si Home Assistant s'arrête, la dernière limite reste active**.
- Avant de supprimer l'intégration, remettre la limite à **100**.

---

## 2. Vue d'ensemble des entités

### 2.1 Entités fournies par des intégrations (à ne pas créer, mais à vérifier/adapter)

| Entité | Origine | Rôle dans l'automatisation | À adapter ? |
|---|---|---|---|
| `number.garage_apsystems_ecu_r_pro_power_limit` | **APsystems Modbus** (appareil ECU → « Power limit ») | **Sortie** : limite de puissance globale en % (5–100) | **Oui** : l'ID dépend du nom de l'appareil ECU dans votre HA |
| `sensor.pvrouter_1370_power_1370` | Intégration du PV-routeur | Puissance **réseau** : + = import, – = export | **Oui** (ID propre à votre routeur) ; **vérifier le signe** |
| `sensor.pvrouter_1370_routed` | Intégration du PV-routeur | Puissance **routée** vers le chauffe-eau (W) | **Oui** (ID) |
| `binary_sensor.dimmer_alarm_temp_d80a` | Intégration du PV-routeur (dimmer) | Alarme température du ballon : `off` = **eau froide** (priorité routeur), `on` = ballon chaud | **Oui** (ID) |
| `sensor.shelly_production_channel_1_power` | Intégration **Shelly** (native) | **Production PV réelle** mesurée (W, doit être positive) | **Oui** (ID, canal, signe) |
| `sun.sun` | Intégration **Soleil** (native, active par défaut) | Élévation du soleil et sens (montant/descendant) | Non (vérifier que la localisation de HA est correcte) |

> Retrouver un ID : *Outils de développement → États*, filtrer par mot-clé (`power_limit`, `pvrouter`, `shelly`).

### 2.2 Entités à créer

| Entité | Type | Rôle | Valeur / réglage | À adapter à chaque installation ? |
|---|---|---|---|---|
| `input_number.seuil_gros_conso` | Nombre | Seuil (W) au-dessus duquel la conso hors routeur est considérée comme un gros consommateur | min 100, max 5000, pas 50, **valeur 750 W** | **Oui** (selon votre consommation de base et vos appareils) |
| `input_number.pv_reference_baisse` | Nombre | Mémorise la **production maximale** observée (W) pour détecter une baisse l'après-midi | min 0, max 5000, pas 1, valeur 0 | Max : oui (≥ puissance crête) ; le reste non |
| `input_boolean.gros_consommateur_detecte` | Bascule | État « gros consommateur actif » → force 100 % | — | Non |
| `counter.cycles_gros_conso` | Compteur | Compte les dépassements de seuil (fronts montants) dans la fenêtre de 10 min | init 0, pas 1 | Non |
| `counter.commandes_onduleurs_jour` | Compteur | Nombre de commandes envoyées à l'ECU dans la journée (suivi/diagnostic) | init 0, pas 1 | Non |
| `timer.gros_consommateur` | Minuteur | Durée de **maintien** du mode 100 % après le dernier dépassement | défaut `00:03:15` (la durée réelle est fixée par l'automatisation : 3 min 15 s ou 5 min) | Non |
| `timer.fenetre_cycles` | Minuteur | **Fenêtre de comptage** des cycles | **`00:10:00` obligatoire** (démarré sans durée par l'automatisation) | Non |
| `sensor.conso_maison_hors_routeur` | Capteur template | Consommation de la maison **hors** puissance routée (W) | voir 3.4 | **Oui** (dépend de vos capteurs) |

Automatisation complémentaire (3.5) : remise à zéro quotidienne de `counter.commandes_onduleurs_jour` et `input_number.pv_reference_baisse`.

---

## 3. Création des entités (interface ou YAML)

Les entités **ID** doivent être **strictement identiques** à celles du tableau (elles sont écrites en dur dans l'automatisation). Deux méthodes équivalentes : l'**interface** (3.2) ou le **YAML** (3.3). Avec le YAML, l'ID vient de la clé, ce qui évite les erreurs de nommage.

### 3.1 Quelle méthode choisir ?

| | Interface | YAML |
|---|---|---|
| Avantages | Simple, aucun fichier à éditer | Reproductible, ID garantis, copier-coller |
| Inconvénient | L'ID est déduit du nom → à vérifier | Recharger/redémarrer après édition |
| Capteur template | Possible (assistant) | Possible |

### 3.2 Méthode interface

Menu : **Paramètres → Appareils et services → onglet Entrées → Créer une entrée**.

| # | Type à choisir | Nom à saisir | Réglages | Entité obtenue |
|---|---|---|---|---|
| 1 | **Nombre** | `Seuil gros conso` | Min **100**, Max **5000**, Pas **50**, Mode *Champ de saisie*, Unité **W** | `input_number.seuil_gros_conso` |
| 2 | **Nombre** | `pv reference baisse` | Min **0**, Max **5000**, Pas **1**, Mode *Champ de saisie*, Unité **W** | `input_number.pv_reference_baisse` |
| 3 | **Bascule** (Toggle) | `Gros consommateur detecte` | — | `input_boolean.gros_consommateur_detecte` |
| 4 | **Compteur** | `Cycles gros conso` | Valeur initiale **0**, Pas **1**, min/max vides | `counter.cycles_gros_conso` |
| 5 | **Compteur** | `Commandes onduleurs jour` | Valeur initiale **0**, Pas **1**, min/max vides | `counter.commandes_onduleurs_jour` |
| 6 | **Minuteur** | `Gros consommateur` | Durée **`00:03:15`** (cocher *Restaurer* si proposé) | `timer.gros_consommateur` |
| 7 | **Minuteur** | `Fenetre cycles` | Durée **`00:10:00`** (cocher *Restaurer* si proposé) | `timer.fenetre_cycles` |

Après création :

1. Ouvrir `Seuil gros conso` et saisir la valeur **750** (l'interface n'a pas de champ « valeur initiale » pour les nombres).
2. **Vérifier chaque ID** dans *Outils de développement → États*. Si un ID diffère : cliquer sur l'entrée → roue dentée → **ID de l'entité** → corriger.

> Piège classique : un nom comme « Seuil gros consommateur » donne `seuil_gros_consommateur` ≠ `seuil_gros_conso`. Utiliser les noms exacts du tableau, sans accents.

### 3.3 Méthode YAML

Ajouter dans `configuration.yaml` (ou dans des fichiers `!include` séparés). Si ces sections existent déjà, **fusionner** sans les dupliquer.

```yaml
input_number:
  seuil_gros_conso:
    name: Seuil gros consommateur
    min: 100
    max: 5000
    step: 50
    initial: 750          # à adapter (voir §5)
    unit_of_measurement: W
    mode: box

  pv_reference_baisse:
    name: Référence production (baisse)
    min: 0
    max: 5000             # ≥ puissance crête de l'installation
    step: 1
    initial: 0
    unit_of_measurement: W
    mode: box

input_boolean:
  gros_consommateur_detecte:
    name: Gros consommateur détecté

counter:
  cycles_gros_conso:
    name: Cycles gros consommateur
    initial: 0
    step: 1
    restore: true

  commandes_onduleurs_jour:
    name: Commandes onduleurs du jour
    initial: 0
    step: 1
    restore: true

timer:
  gros_consommateur:
    name: Maintien gros consommateur
    duration: "00:03:15"   # écrasé par l'automatisation (3:15 ou 5:00)
    restore: true

  fenetre_cycles:
    name: Fenêtre de comptage des cycles
    duration: "00:10:00"   # obligatoire : 10 minutes
    restore: true
```

Puis : *Outils de développement → YAML → Vérifier la configuration* → **Redémarrer** (ou recharger « Entrées nombre / bascule / compteurs / minuteurs »).

> `initial: 750` est réappliqué à **chaque redémarrage** de Home Assistant : si vous modifiez ensuite le seuil depuis l'interface, supprimez `initial` pour conserver votre valeur.

### 3.4 Capteur `sensor.conso_maison_hors_routeur`

Ce capteur n'est fourni par aucune intégration : il faut le **créer** et l'**adapter à votre installation**. Il doit représenter la consommation de la maison **sans** la puissance envoyée au chauffe-eau par le routeur :

```
conso hors routeur = P_réseau (import +) + production PV − puissance routée
```

**Interface** : *Paramètres → Appareils et services → Entrées → Créer une entrée → Modèle → Capteur*

| Champ | Valeur |
|---|---|
| Nom | `conso maison hors routeur` |
| Modèle d'état | voir ci-dessous |
| Unité de mesure | `W` |
| Classe d'appareil | Puissance |
| Classe d'état | Mesure |

**YAML** (équivalent, dans `configuration.yaml`) :

```yaml
template:
  - sensor:
      - name: "Conso maison hors routeur"
        unique_id: conso_maison_hors_routeur
        unit_of_measurement: W
        device_class: power
        state_class: measurement
        state: >
          {% set grid = states('sensor.pvrouter_1370_power_1370') | float(0) %}
          {% set prod = states('sensor.shelly_production_channel_1_power') | float(0) %}
          {% set routed = states('sensor.pvrouter_1370_routed') | float(0) %}
          {{ (grid + prod - routed) | round(0) }}
```

**À adapter** : les trois IDs, et le **signe** de chaque mesure. Contrôles à faire :

1. De nuit (production 0, routeur arrêté) : la valeur doit être égale à votre consommation réelle (comparer avec le compteur).
2. En journée, quand le routeur se met à chauffer : la valeur ne doit **pas** augmenter.
3. Allumer un appareil connu (bouilloire ≈ 2000 W) : la valeur doit augmenter d'environ 2000 W.

### 3.5 Remise à zéro quotidienne (recommandée)

Deux entités ne se réinitialisent pas seules :

- `counter.commandes_onduleurs_jour` : sinon elle augmente indéfiniment ;
- `input_number.pv_reference_baisse` : elle n'est mise à jour qu'**à la hausse** ; sans remise à zéro, le pic d'un jour très ensoleillé fausse la détection de « production en baisse » les jours suivants.

*Paramètres → Automatisations → Créer → Passer en YAML* :

```yaml
alias: Reset quotidien ECU APsystems
triggers:
  - trigger: time
    at: "00:00:00"
actions:
  - action: counter.reset
    target:
      entity_id: counter.commandes_onduleurs_jour
  - action: input_number.set_value
    target:
      entity_id: input_number.pv_reference_baisse
    data:
      value: 0
mode: single
```

---

## 4. Fonctionnement détaillé de l'automatisation

### 4.1 Vue d'ensemble

À chaque déclenchement, l'automatisation fait **deux choses dans l'ordre** :

```
[Déclencheur]
     │
     ▼
 ÉTAPE 1 : mise à jour de la détection « gros consommateur »
     │      (boolean, timers, compteur de cycles)
     ▼
 ÉTAPE 2 : régulation de la limite de puissance de l'ECU
            ├─ calcul d'une consigne cible (en %)
            ├─ limitation du pas de variation
            └─ envoi de la commande si les conditions sont réunies
```

Mode `restart` : un nouveau déclenchement interrompt l'exécution en cours. `max_exceeded: silent` : pas de message d'avertissement.

### 4.2 Déclencheurs

| ID | Déclencheur | Rôle |
|---|---|---|
| `verification_periodique` | Toutes les 30 s | Cycle de régulation + prolongation du maintien si le gros consommateur est toujours là |
| `gros_conso_continu` | `conso_maison_hors_routeur` > seuil pendant **30 s** | Détection d'un gros consommateur continu |
| `front_montant` | `conso_maison_hors_routeur` > seuil pendant **5 s** | Compte un front montant (détection cyclique) |
| `timer_expire` | Fin de `timer.gros_consommateur` | Fin du maintien → retour à la régulation normale |
| `fenetre_expire` | Fin de `timer.fenetre_cycles` | Fin de la fenêtre de comptage des cycles |

> Un déclencheur `numeric_state` ne part qu'au **franchissement** du seuil : tant que la conso reste au-dessus, il ne se redéclenche pas. Un front montant est donc compté une seule fois par dépassement.

### 4.3 Étape 1 – Détection de gros consommateur

Dans les deux cas, `input_boolean.gros_consommateur_detecte` passe à `on`, ce qui **force la limite à 100 %**.

**Cas 1 – Consommateur continu** (plaque, bouilloire, fer à repasser…)

1. La conso dépasse le seuil pendant 30 s → `gros_consommateur_detecte` = on.
2. `timer.gros_consommateur` démarre pour **3 min 15 s**.
3. Toutes les 30 s, si la conso est encore au-dessus du seuil, le timer est **relancé** → le maintien dure donc 3 min 15 s après le *dernier* dépassement.

**Cas 2 – Consommateur cyclique** (four, fer à repasser qui coupent et rallument par thermostat)

1. Chaque dépassement du seuil de 5 s incrémente `counter.cycles_gros_conso`.
2. Le premier front démarre `timer.fenetre_cycles` (**10 min**).
3. Au **3ᵉ front** dans la fenêtre : boolean = on, `timer.gros_consommateur` démarre pour **5 min**.
4. Tant que le compteur est ≥ 3, la durée de maintien utilisée est 5 min.

**Fins**

| Événement | Action |
|---|---|
| Fin de `timer.gros_consommateur` | boolean = off, compteur de cycles remis à 0, fenêtre annulée |
| Fin de `timer.fenetre_cycles`, gros consommateur encore actif | La fenêtre est **relancée** |
| Fin de `timer.fenetre_cycles`, pas de gros consommateur | Compteur de cycles remis à 0 |

**Exemple chronologique** (fer à repasser, conso hors routeur de 300 W → 1 500 W, seuil 750 W)

| Temps | Événement | Résultat |
|---|---|---|
| t = 0 | Le fer chauffe, la conso monte à 1 500 W | — |
| t + 5 s | `front_montant` | compteur = 1, fenêtre de 10 min démarrée |
| t + 30 s | `gros_conso_continu` | boolean **on**, timer 3 min 15 s, **limite → 100 %** |
| t + 4 min | Le thermostat coupe puis rallume (2ᵉ front) | compteur = 2 |
| t + 6 min | 3ᵉ front | compteur = 3 → maintien porté à **5 min** |
| fin d'utilisation + 5 min | Le timer expire | boolean **off**, compteur = 0, retour à la régulation normale |

### 4.4 Étape 2 – Calcul de la consigne

Trois modes, **par ordre de priorité** :

| Priorité | Mode | Condition | Comportement |
|---|---|---|---|
| 1 | **Gros consommateur** | boolean = on | Cible **100 %**, sans limitation de pas |
| 2 | **Eau froide (priorité routeur)** | `binary_sensor.dimmer_alarm_temp_d80a` ∈ {`off`, `normal`, `false`} | On pilote l'ECU pour que le routeur reçoive **760 W** (`target_routeur`) ± **100 W** (`bande_routeur`) |
| 3 | **Normal (eau chaude)** | sinon | On maintient la puissance réseau dans la bande **[−50 W ; +40 W]** |

**Mode eau froide** : écart = 760 − puissance routée.

- Écart dans la bande ±100 W → aucune correction.
- Écart > 0 (le routeur reçoit trop peu) → on **monte** la limite : correction = écart × **0,9**.
- Écart < 0 (le routeur reçoit trop) → on **baisse** la limite : correction = écart × **1,2**.
- Pas maximum par cycle : **5,5 %** (régulation volontairement douce).

*Exemple* : routé = 500 W → écart = +260 W → correction = +234 W ≈ +10,6 % de 2 200 W, **plafonnée à +5,5 %** par cycle.

**Mode normal** (convention : réseau > 0 = import, < 0 = export) :

- Réseau **> +40 W** (on importe) → on **monte** la limite : correction = (P_réseau − 40) × **0,45**.
- Réseau **< −50 W** (on exporte) → on **baisse** la limite : correction = (P_réseau + 50) × **0,75**.
- Entre les deux → aucune correction.

*Exemples* : import +200 W → (200 − 40) × 0,45 = +72 W ≈ **+3,3 %** ; export −300 W → (−300 + 50) × 0,75 = −187,5 W ≈ **−8,5 %**.

Dans tous les cas :

- les corrections inférieures à **5 W** (`seuil_global`) sont ignorées ;
- la consigne finale est `(limite actuelle en W + correction) / 2200 × 100`, **bornée entre 5 % et 100 %** ;
- la variation est limitée au **pas maximum** suivant :

| Situation | Pas max par cycle |
|---|---|
| Gros consommateur | 100 % |
| Eau froide | 5,5 % |
| Export (P_réseau < 0) | 41 % |
| Import > 150 W | 33 % |
| Autre | 18 % |

### 4.5 Étape 2 – Conditions d'envoi de la commande

La commande `number.set_value` n'est envoyée que si **les 4 entités critiques** (puissance réseau, production Shelly, puissance routée, entité de limite) sont disponibles, **et** selon ces règles, évaluées dans l'ordre :

| # | Règle | Effet |
|---|---|---|
| 1 | **Fin de journée** : après 17 h 30 (1050 min) **ou** soleil couché, production réelle < consigne en W, pas de gros consommateur | **Pas de commande** |
| 2 | **Irradiance insuffisante** : limite actuelle > production réelle + 30 W (c'est le soleil qui limite, pas l'ECU), réseau ≥ −50 W, pas de gros consommateur, pas de test périodique | **Pas de commande** |
| 3 | **Eau froide** | Commande si gros consommateur **ou** \|760 − routé\| > 100 W |
| 4 | **Production en baisse** (soleil descendant et production < référence − 20 W) | Commande si réseau hors bande, ou gros consommateur |
| 5 | **Cas normal** | Commande si production ≥ 30 W, ou gros consommateur, ou export (réseau < 0) |

- **Test périodique** : si la limite n'a pas bougé depuis ≥ **4 min**, la règle 2 est levée pour vérifier si le soleil permet de produire davantage.
- La nouvelle valeur est `limite actuelle + variation limitée au pas max`, arrondie à l'entier et bornée à [5 ; 100] %.
- Elle n'est envoyée **que si elle diffère** de la limite actuelle ; `counter.commandes_onduleurs_jour` est alors incrémenté.

### 4.6 Référence de production

À chaque cycle, si la production réelle dépasse `input_number.pv_reference_baisse`, la référence est mise à jour. Elle représente le **maximum de la journée** et sert à détecter, l'après-midi, que la production baisse (règle 4 ci-dessus).

---

## 5. Adapter l'automatisation à votre installation

Les valeurs ci-dessous sont dans le bloc `variables:` de l'automatisation, sauf le seuil (entité `input_number`).

### 5.1 Obligatoire

| Paramètre | Valeur actuelle | Comment l'adapter |
|---|---|---|
| `limit_entity` | `number.garage_apsystems_ecu_r_pro_power_limit` | ID de l'entité « Power limit » de **votre** ECU |
| IDs des capteurs | `pvrouter_1370_*`, `shelly_production_channel_1_power`, `dimmer_alarm_temp_d80a` | Remplacer **partout** dans l'automatisation (variables, templates, conditions de disponibilité) |
| `p_total_max` | 2200 W | Puissance AC nominale **cumulée** de vos micro-onduleurs. La limite de l'ECU est un % de ce total |
| Signes des mesures | réseau : + import ; production : positive | Vérifier ; sinon inverser dans les templates |

### 5.2 À régler selon votre usage

| Paramètre | Valeur actuelle | Conseil |
|---|---|---|
| `input_number.seuil_gros_conso` | 750 W | Placer le seuil **au-dessus** de la consommation de fond (frigo, veilles, TV… : regarder l'historique de `conso_maison_hors_routeur` sur quelques jours) et **en dessous** de la puissance du plus petit appareil à détecter |
| `nb_cycles_requis` | 3 | Nombre de fronts dans la fenêtre avant de conclure à un consommateur cyclique |
| `maintien_continu` / `maintien_cyclique` | 3 min 15 s / 5 min | Durée de maintien du 100 % après le dernier dépassement |
| `target_routeur` | 760 W | Puissance que vous voulez voir routée vers le chauffe-eau quand l'eau est froide (≤ puissance de la résistance) |
| `bande_routeur` | 100 W | Tolérance autour de la cible ; trop faible = commandes très fréquentes |
| `bande_grid_basse` / `bande_grid_haute` | −50 W / +40 W | Bande d'équilibre réseau ; à élargir si votre mesure est bruitée |
| `minutes_du_jour >= 1050` | 17 h 30 | Heure après laquelle on cesse de relancer la consigne ; à ajuster selon la saison et l'orientation des panneaux |
| `marge_baisse` / `marge_irradiance` | 20 W / 30 W | Marges de détection de baisse de production / d'irradiance insuffisante |
| `seuil_test_periodique` | 4 min | Délai sans changement avant un test de remontée |
| Gains (0,9 ; 1,2 ; 0,45 ; 0,75) et pas max | voir §4.4 | Réglés pour cette installation : à modifier **progressivement** |

---

## 6. Procédure de mise en service

1. **ECU** : Ethernet, IP fixe, Modbus activé, adresses des onduleurs attribuées (§1.2).
2. **Intégration** : installer *APsystems Modbus* via HACS, redémarrer, ajouter l'ECU (§1.3).
3. **Test manuel de la limite** : régler « Power limit » à 50 %, attendre quelques minutes (jusqu'à ~15 min), constater la baisse de la production sur le Shelly, puis remettre **100 %**.
4. **Vérifier** que toutes les entités externes (§2.1) existent et ont le bon signe.
5. **Créer** les helpers (§3.2 ou §3.3) et le capteur `conso_maison_hors_routeur` (§3.4).
6. **Adapter** `limit_entity`, les IDs et `p_total_max` dans l'automatisation (§5.1).
7. **Créer** l'automatisation (*Paramètres → Automatisations → Créer → Passer en YAML*, coller le YAML) et l'automatisation de reset (§3.5).
8. **Tester la détection continue** : allumer un appareil > seuil (ex. bouilloire 2000 W). Après ~30 s, `gros_consommateur_detecte` doit passer à `on`, `timer.gros_consommateur` démarrer, la limite monter à 100 %. Après l'arrêt, le boolean repasse à `off` ≈ 3 min 15 s plus tard.
9. **Tester la détection cyclique** : dépasser le seuil **3 fois** (≥ 5 s chaque fois) en moins de 10 min → le maintien passe à 5 min.
10. **Surveiller** quelques jours `counter.commandes_onduleurs_jour` et l'historique de la limite ; affiner les gains et bandes si la limite oscille.

---

## 7. Points d'attention

- **Latence du système** : l'automatisation s'exécute toutes les 30 s, mais les onduleurs mettent quelques minutes à appliquer une limite. La régulation est donc volontairement prudente (pas max réduits, zone morte, test périodique). Ne pas la rendre trop agressive.
- **Production mesurée par le Shelly** (et non par l'ECU) : c'est ce qui permet une réaction rapide, l'ECU ne rafraîchissant ses valeurs que toutes les ~5 min.
- **Signe de la puissance réseau** : l'automatisation suppose + = import, − = export. Une convention inverse fait réguler à l'envers.
- **Capteur d'alarme indisponible** : l'automatisation retombe en mode « normal » (réseau).
- **Entité critique `unknown` / `unavailable`** : aucune commande n'est envoyée.
- **Arrêt de Home Assistant** : la dernière limite reste appliquée par l'ECU. Surveiller, ou prévoir une automatisation qui remet 100 % au démarrage de HA.
- **ECU-R Pro** : l'auteur de l'intégration indique ce modèle comme « attendu fonctionnel, non testé » ; en cas de souci, ouvrir une *issue* sur le dépôt GitHub avec les diagnostics.
- **Aucun autre client Modbus** ne doit interroger l'ECU en parallèle.