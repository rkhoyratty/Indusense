# Contrat de dictionnaire — `gold.raw_telemetry`

| Version | Date | Statut | Valide le contrat |
| --- | --- | --- | --- |
| v0.1 | 2026-11-30 | **Brouillon** : règles gold non encore validées par le métier | Client |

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

## 4. Contrôles (notebook gold)

1. Autant de lignes en gold qu'en silver.
2. Colonnes, ordre et types conformes au plan ; chaque `*_moy6` suit sa colonne typée.
3. Colonnes copiées identiques à silver, ligne pour ligne (`EXCEPT ALL` dans les deux sens).
4. `machine_id_typed` + `timestamp_typed` unique.
5. Moyennes recalculées en Python (`rolling(6, min_periods=1).mean()` par machine) : écart ≤ 1e-9.

## 5. Questions ouvertes

Suivies dans le registre des questions au métier (notebook bronze) : F-01 (unités et nature des mesures), F-02 et C-05 (horodatage de la télémétrie), Q-6f9b75 (doublons de clé, règle silver), Q-01d8fc, Q-8f3ea6, Q-c88669 et C-06 (valeurs manquantes imputées en silver).
<!-- /corps -->

## 6. Historique des versions

| Version | Date | Auteur | Modifications |
| --- | --- | --- | --- |
| v0.1 | 2026-11-30 | notebook_gold_ingestion | Première version : copie des colonnes typées et techniques de silver, règle `*_moy6`. |
