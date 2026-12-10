# Zero export - # 1a_ECU APsystems Modbus – pilotage de la limite de puissance avec routeur et détection de gros consommateur

Automatisation Home Assistant qui module la **limite de puissance globale de l'ECU APsystems** (0–100 % de 2,2 kW) afin de :

1. donner la **priorité au PV-routeur** (chauffe-eau) tant que l'eau est froide ;
2. sinon, **ajuster la production au plus près de la consommation** (maintenir la puissance réseau dans une bande cible, proche de 0 W) ;
3. **libérer toute la puissance (100 %)** dès qu'un gros consommateur est détecté (four, plaque, fer à repasser, etc.).

---

## 1. Principe de fonctionnement

### 1.1 Déclencheurs

| ID | Déclencheur | Rôle |
|---|---|---|
| `verification_periodique` | Toutes les 30 s (`seconds: /30`) | Cycle de régulation principal + prolongation du timer si le gros consommateur est toujours là |
| `gros_conso_continu` | `sensor.conso_maison_hors_routeur` > seuil pendant **30 s** | Détection d'un gros consommateur continu |
| `front_montant` | `sensor.conso_maison_hors_routeur` > seuil pendant **5 s** | Compte un « front montant » pour la détection d'un consommateur cyclique |
| `timer_expire` | Fin de `timer.gros_consommateur` | Fin du maintien : on repasse en régulation normale |
| `fenetre_expire` | Fin de `timer.fenetre_cycles` | Fin de la fenêtre de comptage des cycles |

Mode : `restart` (chaque nouveau déclenchement interrompt l'exécution en cours), `max_exceeded: silent`.

### 1.2 Détection de gros consommateur

Deux mécanismes, qui activent tous deux `input_boolean.gros_consommateur_detecte` :

**(1) Consommateur continu**
- La conso hors routeur dépasse le seuil (`input_number.seuil_gros_conso`, 750 W par défaut) pendant 30 s.
- Le booléen passe à `on` et `timer.gros_consommateur` démarre pour **3 min 15 s** (`maintien_continu`).
- Tant que la conso reste au-dessus du seuil, le cycle de 30 s **relance le timer** : le maintien court donc jusqu'à 3 min 15 s après le dernier dépassement.

**(2) Consommateur cyclique** (four, fer à repasser… qui coupent/rallument par thermostat)
- Chaque dépassement du seuil de 5 s consécutives (front montant) incrémente `counter.cycles_gros_conso`.
- Le premier front démarre `timer.fenetre_cycles` (fenêtre de **10 min**).
- Quand le compteur atteint **3** (`nb_cycles_requis`) dans la fenêtre : le booléen passe à `on` et le timer de maintien démarre pour **5 min** (`maintien_cyclique`).
- Tant que le compteur est ≥ 3, la durée de maintien utilisée est la durée cyclique (5 min).

**Fins de cycle**
- Fin de `timer.gros_consommateur` : booléen `off`, compteur remis à 0, fenêtre annulée.
- Fin de `timer.fenetre_cycles` : si un gros consommateur est encore détecté, la fenêtre est relancée ; sinon le compteur est remis à 0.

### 1.3 Calcul de la consigne

Après la détection, l'automatisation calcule une **consigne cible en %** (`cible_pct`), bornée entre `pmin_pct` (5 %) et `pmax_pct` (100 %). Trois cas, par ordre de priorité :

| Mode | Condition | Correction appliquée |
|---|---|---|
| **Gros consommateur** | `gros_consommateur_detecte` = on | Consigne forcée à **100 %**, sans limitation de pas |
| **Eau froide (priorité routeur)** | `binary_sensor.dimmer_alarm_temp_d80a` ∈ {`off`, `normal`, `false`} | Asservissement sur la puissance routée : cible **760 W** ± bande de **100 W**. Gain 0,9 si le routeur reçoit trop peu (on monte), 1,2 s'il reçoit trop (on baisse). Pas max **5,5 %** par cycle |
| **Eau chaude / normal** | Sinon | Asservissement de la puissance réseau dans la bande **[-50 W ; +40 W]** (convention : + = import, – = export). Au-dessus de +40 W : correction = (P_réseau − 40) × 0,45 (on produit plus). En dessous de −50 W : correction = (P_réseau + 50) × 0,75 (on produit moins) |

Les corrections inférieures à `seuil_global` (5 W) sont ignorées (zone morte).

**Pas maximal par cycle (`pas_max_adapt`)**

| Situation | Pas max |
|---|---|
| Gros consommateur | 100 % |
| Eau froide | 5,5 % |
| Export (P_réseau < 0) | 41 % |
| Import > 150 W | 33 % |
| Autre | 18 % |

### 1.4 Conditions d'envoi de la commande

La commande `number.set_value` n'est envoyée que si **les 4 entités critiques sont disponibles** (`pvrouter power`, `shelly production`, `pvrouter routed`, entité de limite) **et** si l'une des situations suivantes est vérifiée :

- **Fin de journée** (après 17 h 30 ou soleil couché) **et** production réelle < consigne en W **et** pas de gros consommateur → **aucune commande** (la limite n'est plus le facteur limitant).
- **Irradiance insuffisante** : limite actuelle > production réelle + 30 W (la limite ne bride pas réellement les onduleurs), pas de force max, réseau ≥ −50 W et pas de test périodique → **aucune commande**.
- **Test périodique** : si la limite n'a pas bougé depuis ≥ **4 min**, le blocage « irradiance insuffisante » est levé pour permettre de tester si le soleil permet de monter à nouveau.
- Sinon, selon le mode :
  - **Eau froide** : commande si gros consommateur ou si |760 − puissance routée| > 100 W ;
  - **Production en baisse** (soleil descendant et production < référence − 20 W) : commande si réseau hors bande ou gros consommateur ;
  - **Cas normal** : commande si production ≥ 30 W, ou gros consommateur, ou export (P_réseau < 0).

La nouvelle valeur est `limite actuelle + delta limité au pas max`, arrondie et bornée à [5 ; 100] %. Elle n'est envoyée que si elle diffère de la valeur actuelle, puis `counter.commandes_onduleurs_jour` est incrémenté.

### 1.5 Référence de production

`input_number.pv_reference_baisse` mémorise la **production maximale observée** ; elle est mise à jour à chaque fois que la production dépasse la valeur stockée. Elle sert à détecter, l'après-midi, une baisse de production (`production_en_baisse`).

---

## 2. Entités à créer (helpers)

### 2.1 Résumé

| Entité | Type | Rôle |
|---|---|---|
| `input_number.seuil_gros_conso` | Nombre (input_number) | Seuil de détection d'un gros consommateur (W) |
| `input_number.pv_reference_baisse` | Nombre (input_number) | Production max observée (W) |
| `input_boolean.gros_consommateur_detecte` | Interrupteur (input_boolean) | État « gros consommateur actif » |
| `counter.cycles_gros_conso` | Compteur | Nombre de fronts montants dans la fenêtre |
| `counter.commandes_onduleurs_jour` | Compteur | Nombre de commandes envoyées à l'ECU dans la journée |
| `timer.gros_consommateur` | Minuteur | Durée de maintien du mode gros consommateur |
| `timer.fenetre_cycles` | Minuteur | Fenêtre de comptage des cycles (10 min) |
| `sensor.conso_maison_hors_routeur` | Capteur template | Consommation de la maison hors routeur (W) |

> Les noms doivent être **strictement identiques** (les `entity_id` sont écrits en dur dans l'automatisation).

### 2.2 Configuration YAML des helpers

À placer dans `configuration.yaml` (ou créer les mêmes helpers via **Paramètres → Appareils et services → Entrées**).

```yaml
input_number:
  seuil_gros_conso:
    name: Seuil gros consommateur
    min: 100
    max: 5000
    step: 50
    initial: 750
    unit_of_measurement: W
    mode: box

  pv_reference_baisse:
    name: Référence production (baisse)
    min: 0
    max: 5000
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
    duration: "00:10:00"   # 10 min : fenêtre de détection du consommateur cyclique
    restore: true
```

> **Important** : `timer.fenetre_cycles` doit être réglé à **10 minutes**, car l'automatisation le démarre sans préciser de durée.

### 2.3 Capteur `sensor.conso_maison_hors_routeur`

Ce capteur n'est pas fourni par une intégration : il doit être créé (template). Exemple à **adapter à votre installation** (convention : `P_réseau` positif = import) :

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

---

## 3. Entités externes requises (déjà existantes)

| Entité | Origine | Rôle |
|---|---|---|
| `number.garage_apsystems_ecu_r_pro_power_limit` | Intégration APsystems ECU-R Pro (Modbus) | Limite de puissance globale en % (piloté par l'automatisation) |
| `sensor.pvrouter_1370_power_1370` | PV-routeur | Puissance réseau (+ import / – export) |
| `sensor.pvrouter_1370_routed` | PV-routeur | Puissance routée vers le chauffe-eau (W) |
| `binary_sensor.dimmer_alarm_temp_d80a` | PV-routeur (dimmer) | Alarme température : `off` = eau froide |
| `sensor.shelly_production_channel_1_power` | Shelly | Production PV réelle (W) |
| `sun.sun` | Intégration Soleil (native) | Élévation et sens (montant/descendant) du soleil |

---

## 4. Automatisations complémentaires recommandées

Deux entités ne se réinitialisent pas toutes seules. Il est conseillé de créer une petite automatisation de remise à zéro quotidienne :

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

- **`counter.commandes_onduleurs_jour`** : sinon le compteur augmente indéfiniment.
- **`input_number.pv_reference_baisse`** : cette référence n'est mise à jour que **à la hausse**. Sans remise à zéro, la valeur d'un jour très ensoleillé fausse la détection de « production en baisse » les jours suivants.

---

## 5. Paramètres à ajuster

Ces valeurs sont définies dans le bloc `variables:` de l'automatisation :

| Variable | Valeur | Description |
|---|---|---|
| `limit_entity` | `number.garage_apsystems_ecu_r_pro_power_limit` | Entité de limite de l'ECU |
| `p_total_max` | 2200 | Puissance totale des onduleurs (W) |
| `pmin_pct` / `pmax_pct` | 5 / 100 | Bornes de la limite (%) |
| `seuil_global` | 5 | Zone morte de correction (W) |
| `nb_cycles_requis` | 3 | Fronts montants requis pour un consommateur cyclique |
| `maintien_continu` | 00:03:15 | Maintien après détection continue |
| `maintien_cyclique` | 00:05:00 | Maintien après détection cyclique |
| `target_routeur` | 760 | Puissance cible envoyée au routeur (W) |
| `bande_routeur` | 100 | Tolérance autour de la cible routeur (W) |
| `bande_grid_basse` / `bande_grid_haute` | -50 / 40 | Bande cible de puissance réseau (W) |
| `marge_baisse` | 20 | Marge de détection de baisse de production (W) |
| `marge_irradiance` | 30 | Marge de détection d'irradiance insuffisante (W) |
| `seuil_test_periodique` | 4 | Délai sans changement avant test périodique (min) |
| `minutes_du_jour >= 1050` | 17 h 30 | Heure à partir de laquelle on cesse de relancer la consigne |

Le seuil de gros consommateur se règle quant à lui depuis l'interface via `input_number.seuil_gros_conso`.

---

## 6. Points d'attention

- Le sens de la puissance réseau est supposé **positif = import, négatif = export**. Si votre PV-routeur utilise la convention inverse, la régulation ira dans le mauvais sens.
- `eau_froide` n'est vraie que si l'état du capteur d'alarme est `off`, `normal` ou `false`. Si le capteur est indisponible, l'automatisation retombe en régulation « normale » (mode réseau).
- Si l'une des quatre entités critiques est `unknown` / `unavailable`, **aucune commande** n'est envoyée.
- Le seuil de détection s'applique à la consommation **hors routeur** : la chauffe du ballon ne déclenche donc pas le mode gros consommateur.