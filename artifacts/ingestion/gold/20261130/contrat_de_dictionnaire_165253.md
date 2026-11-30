# Contrat de dictionnaire — `gold.raw_telemetry`

| Version | Date | Statut | Valide le contrat |
| --- | --- | --- | --- |
| v0.2 | 2026-11-30 | **Brouillon** : règles gold non encore validées par le métier | Client |

**Source** : `silver.raw_telemetry`, construite par `notebook_silver_ingestion.ipynb` selon le contrat de données [artifacts/ingestion/silver/20261130/contrat_de_donnees_155651.md](../../silver/20261130/contrat_de_donnees_155651.md).

<!-- corps -->
## 1. Qu'est-ce qu'une ligne ?

Un relevé horaire d'une machine, identifié par `machine_id_typed` + `timestamp_typed` (**unique**, contrôlé à chaque construction). La table reprend toutes les lignes de `silver.raw_telemetry`, donc après le dédoublonnage et l'imputation silver.

| Constat sur ce chargement | Valeur |
| --- | --- |
| lignes | 134 280 |
| machines | 15 |
| période | 2025-06-01 00:00:00 → 2026-06-08 23:00:00 |
| lots bronze d'origine (`_batch_id`) | `0396c587-5511-43b8-a3d4-46e440f30b38` |

## 2. Dictionnaire des colonnes

Colonnes typées (`*_typed`) et techniques (`_*`) de silver, dans le même ordre ; chaque `*_moy6` est placée juste après sa colonne. Les valeurs brutes texte restent en silver.

| Colonne | Type | Origine | Définition | Unité |
| --- | --- | --- | --- | --- |
| `machine_id_typed` | `text` | copie de `silver.raw_telemetry.machine_id_typed` | Machine qui a produit le relevé (code `MACH-99`) | – |
| `timestamp_typed` | `timestamp without time zone` | copie de `silver.raw_telemetry.timestamp_typed` | Instant du relevé, horloge source sans fuseau (fuseau et début / fin d'heure à confirmer : F-02, C-05) | – |
| `temperature_c_typed` | `double precision` | copie de `silver.raw_telemetry.temperature_c_typed` | Température machine | °C |
| `temperature_c_moy6` | `double precision` | **calculée** (§ 3) | Moyenne de `temperature_c_typed` sur la ligne courante et les 5 relevés précédents de la même machine | °C |
| `pressure_bar_typed` | `double precision` | copie de `silver.raw_telemetry.pressure_bar_typed` | Pression hydraulique | bar |
| `pressure_bar_moy6` | `double precision` | **calculée** (§ 3) | Moyenne de `pressure_bar_typed` sur la ligne courante et les 5 relevés précédents de la même machine | bar |
| `voltage_mean_v_typed` | `double precision` | copie de `silver.raw_telemetry.voltage_mean_v_typed` | Tension moyenne sur l'intervalle | V |
| `voltage_mean_v_moy6` | `double precision` | **calculée** (§ 3) | Moyenne de `voltage_mean_v_typed` sur la ligne courante et les 5 relevés précédents de la même machine | V |
| `rotation_mean_rpm_typed` | `double precision` | copie de `silver.raw_telemetry.rotation_mean_rpm_typed` | Vitesse de rotation moyenne sur l'intervalle | tr/min |
| `rotation_mean_rpm_moy6` | `double precision` | **calculée** (§ 3) | Moyenne de `rotation_mean_rpm_typed` sur la ligne courante et les 5 relevés précédents de la même machine | tr/min |
| `pieces_produced_typed` | `bigint` | copie de `silver.raw_telemetry.pieces_produced_typed` | Pièces produites sur l'intervalle (compteur ou cumul à confirmer : F-03) | pièces |
| `type_surchauffe_typed` | `boolean` | **calculée** depuis `silver.raw_incidents.type_surchauffe_typed` (§ 4) | Vrai si un incident de type « surchauffe » survient sur la machine après le relevé et à moins de 24 h ; faux sinon | – |
| `type_baisse_pression_typed` | `boolean` | **calculée** depuis `silver.raw_incidents.type_baisse_pression_typed` (§ 4) | Vrai si un incident de type « baisse pression » survient sur la machine après le relevé et à moins de 24 h ; faux sinon | – |
| `type_vibration_typed` | `boolean` | **calculée** depuis `silver.raw_incidents.type_vibration_typed` (§ 4) | Vrai si un incident de type « vibration » survient sur la machine après le relevé et à moins de 24 h ; faux sinon | – |
| `type_bruit_mecanique_typed` | `boolean` | **calculée** depuis `silver.raw_incidents.type_bruit_mecanique_typed` (§ 4) | Vrai si un incident de type « bruit mecanique » survient sur la machine après le relevé et à moins de 24 h ; faux sinon | – |
| `type_surconsommation_typed` | `boolean` | **calculée** depuis `silver.raw_incidents.type_surconsommation_typed` (§ 4) | Vrai si un incident de type « surconsommation » survient sur la machine après le relevé et à moins de 24 h ; faux sinon | – |
| `type_blocage_mecanique_typed` | `boolean` | **calculée** depuis `silver.raw_incidents.type_blocage_mecanique_typed` (§ 4) | Vrai si un incident de type « blocage mecanique » survient sur la machine après le relevé et à moins de 24 h ; faux sinon | – |
| `type_alarme_capteur_typed` | `boolean` | **calculée** depuis `silver.raw_incidents.type_alarme_capteur_typed` (§ 4) | Vrai si un incident de type « alarme capteur » survient sur la machine après le relevé et à moins de 24 h ; faux sinon | – |
| `type_arret_urgence_typed` | `boolean` | **calculée** depuis `silver.raw_incidents.type_arret_urgence_typed` (§ 4) | Vrai si un incident de type « arret urgence » survient sur la machine après le relevé et à moins de 24 h ; faux sinon | – |
| `type_defaut_qualite_typed` | `boolean` | **calculée** depuis `silver.raw_incidents.type_defaut_qualite_typed` (§ 4) | Vrai si un incident de type « defaut qualite » survient sur la machine après le relevé et à moins de 24 h ; faux sinon | – |
| `_ingested_at` | `timestamp with time zone` | copie de `silver.raw_telemetry._ingested_at` | Date de chargement du lot en bronze (UTC), jamais une date de mesure | – |
| `_source_file` | `character varying(255)` | copie de `silver.raw_telemetry._source_file` | Fichier source du lot bronze | – |
| `_batch_id` | `uuid` | copie de `silver.raw_telemetry._batch_id` | Identifiant du lot bronze | – |
| `_row_checksum` | `character varying(64)` | copie de `silver.raw_telemetry._row_checksum` | SHA-256 de la ligne source (règle de checksum v1 du bronze) | – |
| `_confidence` | `numeric(4,3)` | copie de `silver.raw_telemetry._confidence` | Part des colonnes renseignées dans la ligne source (indice bronze) | 0 à 1 |
| `_cast_errors` | `text[]` | copie de `silver.raw_telemetry._cast_errors` | Colonnes renseignées mais non convertibles dans leur type (silver) | – |
| `_silver_loaded_at` | `timestamp with time zone` | copie de `silver.raw_telemetry._silver_loaded_at` | Date de construction de la table silver (UTC) | – |
| `_imputed` | `text[]` | copie de `silver.raw_telemetry._imputed` | Colonnes typées dont la valeur a été remplacée par la médiane de la machine (silver) | – |

## 3. Règle de calcul des colonnes `*_moy6`

| Élément | Règle |
| --- | --- |
| Colonnes | `temperature_c_typed` → `temperature_c_moy6`, `pressure_bar_typed` → `pressure_bar_moy6`, `voltage_mean_v_typed` → `voltage_mean_v_moy6`, `rotation_mean_rpm_typed` → `rotation_mean_rpm_moy6` |
| Définition | moyenne arithmétique des **6 lignes** : la ligne courante et les 5 relevés précédents |
| Groupe | `machine_id_typed` : jamais de mélange entre machines |
| Ordre | `timestamp_typed` croissant |
| Fenêtre | en **lignes**, pas en durée : `ROWS BETWEEN 5 PRECEDING AND CURRENT ROW`. Avec le pas horaire constaté, cela couvre 6 h |
| Début de série | les 5 premières lignes d'une machine font la moyenne des lignes disponibles (1 à 5) |
| Valeur `NULL` | ignorée ; la moyenne n'est `NULL` que si toutes les valeurs de la fenêtre sont `NULL` |
| Valeurs imputées | incluses : une valeur remplacée en silver par la médiane de la machine (`_imputed`) compte comme une mesure |
| Type | `double precision`, non arrondi |
| Statut | Appliqué en gold (décision de l'équipe data). Dépend de l'ordre des horodatages : à revoir selon F-02 et C-05 (fuseau, début ou fin d'heure) |
| Valide | Client |

Formule, pour une machine *m* et sa *i*-ème ligne dans l'ordre de `timestamp_typed` :

> `x_moy6(m, i) = moyenne( x(m, j) pour j de max(1, i − 5) à i, valeurs NULL exclues )`

Expression SQL exécutée :

```sql
avg(temperature_c_typed) OVER w AS temperature_c_moy6,
avg(pressure_bar_typed) OVER w AS pressure_bar_moy6,
avg(voltage_mean_v_typed) OVER w AS voltage_mean_v_moy6,
avg(rotation_mean_rpm_typed) OVER w AS rotation_mean_rpm_moy6,
...
WINDOW w AS (PARTITION BY machine_id_typed ORDER BY timestamp_typed ROWS BETWEEN 5 PRECEDING AND CURRENT ROW)
```

Exemple (MACH-01, `temperature_c_typed`, 6e relevé de la machine, fenêtre complète) :

| timestamp_typed | temperature_c_typed | temperature_c_moy6 |
| --- | --- | --- |
| 2025-06-01 00:00:00 | 46.348 | 46.348 |
| 2025-06-01 01:00:00 | 48.762 | 47.555 |
| 2025-06-01 02:00:00 | 51.352 | 48.821 |
| 2025-06-01 03:00:00 | 49.512 | 48.993 |
| 2025-06-01 04:00:00 | 51.982 | 49.591 |
| 2025-06-01 05:00:00 | 50.402 | 49.726 |

`temperature_c_moy6` au 2025-06-01 05:00:00 = (46.348 + 48.762 + 51.352 + 49.512 + 51.982 + 50.402) / 6 = **49.726** °C. Les lignes précédentes montrent le début de série (moyenne des 1 à 5 lignes disponibles).

Constat sur ce chargement :

- 75 lignes en début de série (moins de 6 lignes dans la fenêtre) ;
- 0 fenêtres complètes couvrent plus de 5 h entre le premier et le dernier relevé (trou dans la série) ;

| Colonne | Plage | `NULL` | Lignes dont la fenêtre contient une valeur imputée |
| --- | --- | --- | --- |
| `temperature_c_moy6` | 33.778 à 80 °C | 0 | 1 457 |
| `pressure_bar_moy6` | 160.464 à 210.867 bar | 0 | 1 610 |
| `voltage_mean_v_moy6` | 221.45 à 241.781 V | 0 | 0 |
| `rotation_mean_rpm_moy6` | 1 159.176 à 1 900 tr/min | 0 | 1 560 |

## 4. Règle de calcul des colonnes `type_*_typed` (incident dans les 24 h)

| Élément | Règle |
| --- | --- |
| Colonnes | `type_surchauffe_typed`, `type_baisse_pression_typed`, `type_vibration_typed`, `type_bruit_mecanique_typed`, `type_surconsommation_typed`, `type_blocage_mecanique_typed`, `type_alarme_capteur_typed`, `type_arret_urgence_typed`, `type_defaut_qualite_typed` (reprises de `silver.raw_incidents`, même nom) |
| Définition | pour un relevé de la machine *m* à l'instant *t* : **vrai** s'il existe un incident de *m*, de ce type, **postérieur à *t* et à moins de 24 h** ; **faux** sinon |
| Lien | `raw_incidents.machine_id_typed` = `raw_telemetry.machine_id_typed` |
| Fenêtre | `t < raw_incidents.timestamp_typed < t + 24 h` : bornes **exclues** (un incident à l'instant exact du relevé, ou exactement 24 h après, ne compte pas) |
| Plusieurs incidents | « ou » logique (`bool_or`) : vrai dès qu'un incident de la fenêtre a ce type |
| Aucun incident | `false` (jamais `NULL`) |
| Drapeau source `NULL` | ignoré par `bool_or` ; si tous les incidents de la fenêtre ont ce drapeau `NULL`, la valeur est `NULL` (aucun cas sur ce chargement) |
| Horloges | `raw_telemetry.timestamp_typed` et `raw_incidents.timestamp_typed` (= `date_typed + time_typed`) sont sans fuseau et comparés tels quels |
| Usage | étiquette « un incident de ce type va survenir dans les 24 h » pour l'apprentissage ; la ligne de télémétrie ne contient aucune information postérieure au relevé, sauf ces drapeaux |
| Statut | Appliqué en gold (décision de l'équipe data). À confirmer : F-02 et F-04 (fuseaux : un décalage d'horloge déplace la fenêtre), C-05 (début ou fin de l'heure agrégée), F-07 (plusieurs types par incident) |
| Valide | Client |

Formule, pour un relevé (*m*, *t*) et un type *x* :

> `type_x_typed(m, t) = OU( i.type_x_typed pour tout incident i tel que i.machine = m et t < i.timestamp_typed < t + 24 h )`, `false` si aucun incident

Expression SQL exécutée :

```sql
WITH lab AS (
  SELECT t.machine_id_typed, t.timestamp_typed, count(*) AS _n_incidents,
         bool_or(i.type_surchauffe_typed) AS type_surchauffe_typed,
         bool_or(i.type_baisse_pression_typed) AS type_baisse_pression_typed,
         bool_or(i.type_vibration_typed) AS type_vibration_typed,
         bool_or(i.type_bruit_mecanique_typed) AS type_bruit_mecanique_typed,
         bool_or(i.type_surconsommation_typed) AS type_surconsommation_typed,
         bool_or(i.type_blocage_mecanique_typed) AS type_blocage_mecanique_typed,
         bool_or(i.type_alarme_capteur_typed) AS type_alarme_capteur_typed,
         bool_or(i.type_arret_urgence_typed) AS type_arret_urgence_typed,
         bool_or(i.type_defaut_qualite_typed) AS type_defaut_qualite_typed
  FROM silver.raw_telemetry t
  JOIN silver.raw_incidents i
    ON i.machine_id_typed = t.machine_id_typed
   AND i.timestamp_typed > t.timestamp_typed
   AND i.timestamp_typed < t.timestamp_typed + interval '24 hours'
  GROUP BY t.machine_id_typed, t.timestamp_typed)
SELECT ..., CASE WHEN lab._n_incidents IS NULL THEN false ELSE lab.type_surchauffe_typed END AS type_surchauffe_typed, ...
FROM silver.raw_telemetry s
LEFT JOIN lab ON lab.machine_id_typed = s.machine_id_typed AND lab.timestamp_typed = s.timestamp_typed
```

Exemple : l'incident `INC-000003` (MACH-10, 2025-06-02 05:43:00, type(s) : type_alarme_capteur_typed) marque à vrai ces drapeaux sur les **24 relevés** de MACH-10 du 2025-06-01 06:00:00 au 2025-06-02 05:00:00 (tous les relevés des 24 h qui le précèdent).

Constat sur ce chargement :

- 22 548 relevés sur 134 280 ont au moins un incident de leur machine dans les 24 h suivantes ; 22 548 ont au moins un drapeau vrai ;
- 1 245 incidents sur 1 245 sont rattachés à au moins un relevé (0 sans relevé de leur machine dans les 24 h précédentes).

| Colonne | Incidents de ce type | Relevés marqués vrai | Part des relevés |
| --- | --- | --- | --- |
| `type_surchauffe_typed` | 134 | 2 651 | 1.97 % |
| `type_baisse_pression_typed` | 168 | 3 210 | 2.39 % |
| `type_vibration_typed` | 179 | 3 593 | 2.68 % |
| `type_bruit_mecanique_typed` | 207 | 4 051 | 3.02 % |
| `type_surconsommation_typed` | 149 | 3 015 | 2.25 % |
| `type_blocage_mecanique_typed` | 8 | 168 | 0.13 % |
| `type_alarme_capteur_typed` | 215 | 4 336 | 3.23 % |
| `type_arret_urgence_typed` | 19 | 408 | 0.3 % |
| `type_defaut_qualite_typed` | 181 | 3 576 | 2.66 % |

## 5. Contrôles (notebook gold)

1. Autant de lignes en gold qu'en silver.
2. Colonnes, ordre et types conformes au plan ; chaque `*_moy6` suit sa colonne typée.
3. Colonnes copiées identiques à silver, ligne pour ligne (`EXCEPT ALL` dans les deux sens).
4. `machine_id_typed` + `timestamp_typed` unique.
5. Moyennes recalculées en Python (`rolling(6, min_periods=1).mean()` par machine) : écart ≤ 1e-9.
6. Drapeaux d'incident recalculés en Python (incidents de la machine dans `]t ; t + 24 h[`) : aucune différence, aucune valeur `NULL`.

## 6. Questions ouvertes

Suivies dans le registre des questions au métier (notebook bronze) : F-01 (unités et nature des mesures), F-02 et C-05 (horodatage de la télémétrie), Q-6f9b75 (doublons de clé, règle silver), Q-01d8fc, Q-8f3ea6, Q-c88669 et C-06 (valeurs manquantes imputées en silver), F-04 (fuseau des incidents) et F-07 (plusieurs types par incident).
<!-- /corps -->

## 7. Historique des versions

| Version | Date | Auteur | Modifications |
| --- | --- | --- | --- |
| v0.1 | 2026-11-30 | notebook_gold_ingestion | Première version : copie des colonnes typées et techniques de silver, règle `*_moy6`. |
| v0.2 | 2026-11-30 | notebook_gold_ingestion | Ajout : Règle de calcul des colonnes `type_*_typed` (incident dans les 24 h). Repris de `contrat_de_dictionnaire_163334.md`. |
