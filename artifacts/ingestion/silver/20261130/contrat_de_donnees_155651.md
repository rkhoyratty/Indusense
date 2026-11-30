# Contrat de données — passage bronze → silver

| Version | Date | Statut | Valide le contrat |
| --- | --- | --- | --- |
| v0.4 | 2026-11-30 | **Brouillon** : aucune règle n'est encore validée par le métier | Client |

**Sources du contrat** (lot bronze du 2026-11-27, 16:38) :

- [Portrait du bronze](../../bronze/20261127/portrait_bronze_163822.md) et [registre des questions au métier](../../bronze/20261127/registre_questions_metier_163822.md) (identifiants `Q-…`, `F-…` et `C-…`) ;
- [manifeste de lot](../../bronze/20261127/manifeste_lot_163822.md) (`batch_id`, fichiers, checksums) ;
- DDL de `datas/machine.sql.txt` (contraintes `NOT NULL`, `CHECK`, `REFERENCES`) ;
- fiches d'identité [telemetry](../../identities/20261126/telemetry_163131.md), [releves_incidents](../../identities/20261126/releves_incidents_163131.md), [machine](../../identities/20261126/machine_163131.md).

## 0. Règles du contrat

1. **Aucune supposition silencieuse.** Une règle inconnue reste « À confirmer » et renvoie à une question ouverte (§ 5). Les lignes concernées sont **mises en attente** en silver : ni supprimées, ni corrigées.
2. **Statut de chaque règle** :
   - **Constaté** : observé sur le lot bronze, mais pas encore validé par le métier. Utilisable comme contrôle, pas comme vérité.
   - **À confirmer (ID)** : dépend d'une réponse du client.
   - **Validé (date, personne)** : confirmé par le métier. Aucune règle n'a ce statut en v0.1.
3. **Textes signifiant « absent ».** Seuls `NULL` et `""` (chaîne vide) ont été observés dans le lot. Les marqueurs `NA`, `n/a`, `nan`, `null`, `none` et `-` sont déjà comptés comme manquants par l'indice `_confidence` du bronze, mais leur sens d'absence n'est **pas validé** (question C-06). En attendant, une valeur absente reste absente en silver (`NULL`) : pas d'imputation tant que la cause n'est pas connue, **sauf** pour les mesures de la télémétrie, imputées par la médiane de la machine (règle d'imputation, § 2.1).
4. **Données personnelles.** `operator_name` et `operator_badge` arrivent pseudonymisés du bronze (`SHA256(valeur + sel)`). Silver les traite comme des identifiants opaques et ne cherche jamais à les ré-identifier.
5. **Toute modification** du contrat crée une nouvelle version datée (fichier `contrat_de_donnees_<HHMMSS>.md` dans un dossier `<AAAAMMJJ>`), et l'historique est mis à jour (§ 6).

## 1. Qu'est-ce qu'une ligne ?

| Table bronze | Une ligne représente | Clé candidate | Constat sur le lot | Statut |
| --- | --- | --- | --- | --- |
| `raw_telemetry` | Un relevé agrégé des capteurs d'une machine sur un pas de temps (pas observé : 1 h) | `machine_id` + `timestamp` | **Non unique** : 1 340 couples ont 2 ou 3 lignes (2 686 lignes). Ces lignes ont le même `pieces_produced`, mais des mesures légèrement différentes (ex. 46.348 et 46.332 °C). | Dédoublonné en silver : première ligne conservée (règle ci-dessous) ; à confirmer (Q-6f9b75) |
| `raw_incidents` | Un incident déclaré sur une machine par un opérateur | `incident_id` | Unique (1 245 / 1 245), format `INC-999999`. | Constaté |
| `raw_machines` | Une machine du parc (référentiel) | `machine_code` | Unique (15), format `MACH-99`. Clé primaire dans le DDL. | Constaté |
| `raw_maintenances` | Une intervention de maintenance sur une machine | `maintenance_id` | Unique (115), entier de 1 à 115. Clé primaire dans le DDL. | Constaté |

**Liens entre tables** (constatés : 0 orpheline dans le lot) :

- `raw_telemetry.machine_id`, `raw_incidents.machine_id` et `raw_maintenances.machine_code` doivent exister dans `raw_machines.machine_code` (clé étrangère dans le DDL pour les maintenances).
- `raw_maintenances.related_incident_id` doit exister dans `raw_incidents.incident_id` quand il est renseigné.

<!-- notebook_silver:dedoublonnage_raw_telemetry -->
### Règle de dédoublonnage — `raw_telemetry`

| Élément | Règle |
| --- | --- |
| Clé | `machine_id_typed` + `timestamp_typed` (valeurs typées silver) |
| Ligne conservée | la **première** : lot bronze le plus ancien (`_ingested_at`), puis ordre des lignes dans le fichier source |
| Lignes suivantes | retirées de `silver.raw_telemetry` et copiées dans `silver.raw_telemetry_duplicates`, avec `_duplicate_of` (checksum de la ligne conservée) et `_dedup_rule` (règle appliquée) |
| Clé incomplète | une ligne dont une colonne de la clé est `NULL` n'est jamais retirée |
| Contrôles (notebook silver) | lignes conservées + lignes retirées = lignes bronze ; plus aucune clé en double ; chaque ligne retirée pointe vers une ligne conservée de même clé, placée avant elle dans le fichier source |
| Constat sur ce chargement | 1 340 clés en double, 2 686 lignes concernées : 1 340 conservées, **1 346 retirées** ; 134 280 lignes dans `silver.raw_telemetry` |
| Statut | Appliqué en silver (décision de l'équipe data). À confirmer (Q-6f9b75) : si le client désigne une autre ligne comme référence, la règle change. |

Les lignes en double n'ont pas toujours les mêmes mesures : la règle garde les valeurs de la première ligne, sans moyenne ni choix selon la valeur. Exemple : MACH-01 / 2025-06-01 00:00:00 : `temperature_c` = 46.348 °C conservé, 46.332 °C retiré.
<!-- /notebook_silver:dedoublonnage_raw_telemetry -->

## 2. Que signifient les valeurs ? — dictionnaire par colonne

Colonnes communes :

- **Type attendu** : type silver après conversion depuis le texte bronze.
- **Valeurs acceptables** : contraintes du DDL quand elles existent, sinon plage observée (statut *Constaté*).
- **Absent** : texte reçu qui signifie une absence.
- **En attente si** : condition qui place la ligne en attente au lieu de la transformer.
- **Valide** : personne qui valide la règle.

### 2.1 `raw_telemetry` — `telemetry.csv`

| Colonne | Sens métier | Type attendu | Unité | Valeurs acceptables | Absent | En attente si | Valide | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `machine_id` | Machine qui a produit le relevé | texte (code) | – | format `MACH-99`, présent dans `raw_machines` | jamais (0 vide) | inconnu du référentiel | Client | Constaté |
| `timestamp` | Instant du relevé (début ou fin de l'heure ?) | horodatage | fuseau inconnu | `AAAA-MM-JJ HH:MM:SS`, observé du 2025-06-01 00:00 au 2026-06-08 23:00, pas de 1 h, aucun trou | jamais (0 vide) | format invalide ; date future | Client | À confirmer (F-02, C-05) |
| `temperature_c` | Température machine (quel point de mesure ?) | décimal | °C (degré Celsius) | observé 32.0 à 80.0 ; **24 valeurs exactement à 80.0 et 2 à 32.0** (bornes de capteur ?) | `""` (894 lignes, 0,7 %) → imputé en silver par la médiane de la machine | valeur égale à une borne tant que C-02 est ouverte | Client | À confirmer (F-01, C-02, Q-01d8fc) |
| `pressure_bar` | Pression hydraulique | décimal | bar | observé 159.98 à 215.81 | `""` (995 lignes, 0,7 %) → imputé en silver par la médiane de la machine | – | Client | À confirmer (F-01, Q-8f3ea6) |
| `voltage_mean_v` | Tension moyenne sur l'intervalle | décimal | V (volt) | observé 220.9 à 242.0 | jamais (0 vide) | – | Client | À confirmer (F-01) |
| `rotation_mean_rpm` | Vitesse de rotation moyenne sur l'intervalle | décimal | tr/min (tour par minute) | observé 1100.0 à 1900.0 ; **93 valeurs exactement à 1900.0 et 27 à 1100.0** (bornes de capteur ?) | `""` (958 lignes, 0,7 %) → imputé en silver par la médiane de la machine | valeur égale à une borne tant que C-02 est ouverte | Client | À confirmer (F-01, C-02, Q-c88669) |
| `pieces_produced` | Pièces produites sur l'intervalle (ou cumul ?) | entier ≥ 0 | pièces | observé 0 à 114 ; **271 valeurs à 0** ; **37 136 relevés (27 %) au-dessus de `max_hourly_capacity_pieces`** de leur machine | jamais (0 vide) | au-dessus de la capacité horaire tant que C-01 est ouverte | Client | À confirmer (F-03, C-01, C-03) |

Le séparateur décimal est le point dans tout le fichier (aucune virgule observée). La question « `"12,5"` = 12,5 ou code ? » ne se pose donc pas pour ce lot, mais une virgule dans un lot futur doit mettre la ligne en attente.

<!-- notebook_silver:unites -->
**Unités de la télémétrie** (fixées par le notebook silver, `TELEMETRY_UNITS`) :

| Grandeur | Colonne bronze | Colonne silver typée | Unité | Nom de l'unité | Plage observée en silver |
| --- | --- | --- | --- | --- | --- |
| Température | `temperature_c` | `temperature_c_typed` | **°C** | degré Celsius | 32 à 80 °C (133 398 valeurs mesurées, hors imputation) |
| Pression | `pressure_bar` | `pressure_bar_typed` | **bar** | bar | 159.982 à 215.814 bar (133 298 valeurs mesurées, hors imputation) |
| Tension | `voltage_mean_v` | `voltage_mean_v_typed` | **V** | volt | 220.9 à 242 V (134 280 valeurs mesurées, hors imputation) |
| Rotation | `rotation_mean_rpm` | `rotation_mean_rpm_typed` | **tr/min** | tour par minute | 1 100 à 1 900 tr/min (133 332 valeurs mesurées, hors imputation) |

Les valeurs ne sont pas converties : elles sont déjà exprimées dans ces unités. F-01 reste ouverte pour savoir si ce sont des moyennes sur l'intervalle ou des mesures instantanées.
<!-- /notebook_silver:unites -->

<!-- notebook_silver:imputation_raw_telemetry -->
### Règle d'imputation — `raw_telemetry`

| Élément | Règle |
| --- | --- |
| Colonnes | `temperature_c_typed`, `pressure_bar_typed`, `voltage_mean_v_typed`, `rotation_mean_rpm_typed` |
| Valeur remplacée | valeur typée `NULL` : absente (`NULL`, vide, marqueur `NA`…) ou non convertible |
| Valeur de remplacement | **médiane** des valeurs non manquantes de la **même machine** (`machine_id_typed`), sur toute la période du chargement (`percentile_cont(0.5)`) |
| Moment | après le dédoublonnage (les lignes retirées ne comptent pas) ; médianes calculées avant toute imputation |
| Traçabilité | la valeur brute `<col>` reste vide ; le nom de la colonne imputée est ajouté à `_imputed` ; une erreur de conversion reste listée dans `_cast_errors` |
| Groupe sans valeur | si une machine n'a aucune valeur pour la colonne, la valeur reste `NULL` |
| Contrôles (notebook silver) | valeur imputée = médiane des valeurs non imputées de la machine ; plus aucun `NULL` imputable |
| Constat sur ce chargement | 2 793 lignes sur 134 280 ont au moins une valeur imputée |
| Statut | Appliqué en silver (décision de l'équipe data). À confirmer (Q-01d8fc, Q-8f3ea6, Q-c88669, C-06) : si la cause des absences est connue (machine arrêtée, capteur en panne…), la règle peut changer. |

| Colonne | Valeurs imputées | Machines concernées | Médianes utilisées (min à max selon la machine) | `NULL` restants |
| --- | --- | --- | --- | --- |
| `temperature_c_typed` | 882 (0.66 %) | 15 | 44.963 à 53.88 °C | 0 |
| `pressure_bar_typed` | 982 (0.73 %) | 15 | 199.132 à 200.256 bar | 0 |
| `voltage_mean_v_typed` | 0 (0 %) | 0 | 224.51 à 231.43 V | 0 |
| `rotation_mean_rpm_typed` | 948 (0.71 %) | 15 | 1 564.909 à 1 623.398 tr/min | 0 |

La médiane est calculée sur toute la période : elle ignore les tendances et les variations saisonnières. Les analyses sensibles aux valeurs exactes doivent exclure les lignes dont `_imputed` n'est pas vide.
<!-- /notebook_silver:imputation_raw_telemetry -->

### 2.2 `raw_incidents` — `releves_incidents.csv`

| Colonne | Sens métier | Type attendu | Unité | Valeurs acceptables | Absent | En attente si | Valide | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `incident_id` | Identifiant de l'incident | texte (code) | – | format `INC-999999`, unique | jamais | doublon d'identifiant | Client | Constaté |
| `date` | Date de l'incident (ou de sa saisie ?) | date | fuseau inconnu | ISO, observé du 2025-06-01 au 2026-06-08 | jamais | date future | Client | À confirmer (F-04) |
| `time` | Heure de l'incident (ou de sa saisie ?) | heure | fuseau inconnu | format `HH:MM` (1 245 / 1 245, sans secondes) | jamais | format invalide | Client | À confirmer (F-04) |
| `timestamp_typed` | Date et heure de l'incident : fusion de `date` et `time` en un horodatage — **colonne calculée en silver** (§ 2.5) | horodatage (`TIMESTAMP`) | fuseau inconnu | `date_typed + time_typed` ; observé de 2025-06-01 05:42:00 à 2026-06-08 00:29:00 | `NULL` si `date`, `time` absente ou non convertible (0) | – | Client | À confirmer (F-04) |
| `operator_name` | Opérateur déclarant, **pseudonymisé** | empreinte SHA-256 | – | 64 caractères hexadécimaux ; 15 valeurs distinctes | `""` (aucun) | valeur non hachée (règle RGPD) | Client | Constaté |
| `machine_id` | Machine concernée | texte (code) | – | `MACH-99`, présent dans `raw_machines` | jamais | inconnu du référentiel | Client | Constaté |
| `severity` | Gravité de l'incident | entier | échelle inconnue | observé 2, 3, 4, 5 (aucun 1) | jamais | valeur hors échelle validée | Client | À confirmer (F-05) |
| `operator_badge` | Badge de l'opérateur, **pseudonymisé** | empreinte SHA-256 | – | 64 caractères hexadécimaux ; 10 valeurs distinctes pour 15 noms (un badge partagé ?) | `""` (aucun) | valeur non hachée | Client | À confirmer (C-04) |
| `comment` | Description libre de l'incident | texte | – | 46 libellés distincts, proches d'une liste fermée | `""` (aucun) | donnée personnelle détectée | Client | À confirmer (F-08) |
| `shift` | Équipe de travail | catégorie | – | `matin`, `apres-midi`, `nuit` (sans accent). Horaires observés : matin 06:00–14:00, après-midi 14:00–22:00, nuit 22:00–06:00 | jamais | heure incohérente avec l'équipe (une fois les horaires validés) | Client | À confirmer (F-06) |
| `type_surchauffe` … `type_defaut_qualite` (9 colonnes) | Catégories de l'incident (drapeaux) | booléen | – | `0` / `1`. Chaque incident a au moins un type ; **15 incidents en ont plusieurs** | jamais | aucun type à 1 | Client | À confirmer (F-07) |

### 2.3 `raw_machines` — `machine.sql.txt`, table `machine`

| Colonne | Sens métier | Type attendu | Unité | Valeurs acceptables | Absent | En attente si | Valide | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `machine_code` | Identifiant de la machine (référentiel) | texte (code) | – | `MACH-99`, unique, `VARCHAR(16)` (DDL) | interdit (PK) | doublon | Client | Constaté |
| `commissioning_date` | Date de mise en service | date | – | observé du 2019-07-23 au 2025-05-25, `NOT NULL` (DDL) | interdit | date future | Client | Constaté |
| `max_daily_capacity` | Capacité maximale par jour | entier > 0 (DDL `CHECK`) | pièces / jour ? | observé 750 à 1 428 | interdit | ≤ 0 | Client | À confirmer (C-01) |
| `max_hourly_capacity_pieces` | Capacité maximale par heure | entier > 0 (DDL `CHECK`) | pièces / heure | observé 47 à 89 | interdit | ≤ 0 | Client | À confirmer (C-01) |
| `model` | Modèle de machine | catégorie | – | `InduPress-X1`, `InduPress-X2`, `InduPress-X3`, `InduPress-Z1` | interdit | modèle inconnu | Client | Constaté |
| `production_line` | Ligne de production | catégorie | – | `Ligne-A`, `Ligne-B`, `Ligne-C` | interdit | – | Client | Constaté |
| `location` | Atelier | catégorie | – | `Atelier-1`, `Atelier-2`, `Atelier-3` | interdit | – | Client | Constaté |
| `criticality` | Criticité de la machine | catégorie | – | `LOW`, `MEDIUM`, `HIGH` (DDL `CHECK`) | interdit | autre valeur | Client | Constaté |
| `is_active` | Machine en service | booléen | – | `DEFAULT TRUE` dans le DDL | **non fournie dans le fichier** (15 / 15 NULL) | toujours, tant que Q-03a50d est ouverte | Client | À confirmer (Q-03a50d) |
| `created_at`, `updated_at` | Dates techniques de l'enregistrement source | horodatage | UTC ? | `DEFAULT NOW()` dans le DDL | **non fournies** | non utilisées en silver tant que Q-77becf / Q-e3c702 sont ouvertes | Client | À confirmer (Q-77becf, Q-e3c702) |

### 2.4 `raw_maintenances` — `machine.sql.txt`, table `maintenance`

| Colonne | Sens métier | Type attendu | Unité | Valeurs acceptables | Absent | En attente si | Valide | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `maintenance_id` | Identifiant de l'intervention | entier | – | 1 à 115, unique (PK) | interdit | doublon | Client | Constaté |
| `machine_code` | Machine entretenue | texte (code) | – | présent dans `raw_machines` (FK du DDL) | interdit | inconnu du référentiel | Client | Constaté |
| `maintenance_at` | Date de l'intervention (début ou fin ?) | horodatage avec fuseau | UTC (suffixe `+00` sur 115 / 115) | observé du 2025-06-15 06:00 au 2026-05-30 22:00 | interdit | – | Client | À confirmer (F-10) |
| `maintenance_type` | Nature de l'intervention | catégorie | – | `proactive` (90), `reactive` (25), DDL `CHECK` | interdit | autre valeur | Client | Constaté |
| `action_type` | Action réalisée | catégorie | – | `changement_programme` (90), `changement_suite_panne` (25) ; correspond 1 pour 1 à `maintenance_type` sur le lot | interdit | incohérent avec `maintenance_type` | Client | À confirmer (C-07) |
| `component` | Composant remplacé | catégorie | – | 10 valeurs (capteur pression, filtre hydraulique, capteur température…) | interdit | – | Client | Constaté |
| `description` | Libellé libre de l'intervention | texte | – | 33 libellés distincts | interdit | – | Client | Constaté |
| `related_incident_id` | Incident qui a déclenché l'intervention | texte (code) | – | `INC-999999`, présent dans `raw_incidents`. Renseigné pour les 25 `reactive`, NULL pour les 90 `proactive` | `NULL` (90, 78 %), cohérent avec le type | `reactive` sans incident ; `proactive` avec incident | Client | À confirmer (F-09, Q-7e659f) |
| `duration_hours` | Durée de l'intervention | décimal > 0 (DDL `CHECK`) | heures | observé 1.0 à 8.0 | interdit | ≤ 0 | Client | À confirmer (F-10) |
| `created_at`, `updated_at` | Dates techniques de l'enregistrement source | horodatage | UTC ? | `DEFAULT NOW()` dans le DDL | **non fournies** | non utilisées en silver | Client | À confirmer (Q-f6951e, Q-019a26) |

<!-- notebook_silver:colonnes_calculees -->
### 2.5 Colonnes calculées en silver

Colonnes qui n'existent pas dans la source : le notebook silver les calcule à partir des colonnes typées (`DERIVED_COLUMNS`). Elles sont recalculées à chaque reconstruction de silver.

#### `silver.raw_incidents.timestamp_typed`

- **Définition** : Date et heure de l'incident : fusion de `date` et `time` en un horodatage.
- **Type** : `TIMESTAMP` (type inféré `DATETIME`), placée après `time_typed`.
- **Colonnes sources** : `date`, `time` de `bronze.raw_incidents`.
- **Formule** : `timestamp_typed = date_typed + time_typed`, avec :

  - `date_typed` = `date` converti en `DATE` (`NULL` si absent ou non convertible) ;
  - `time_typed` = `time` converti en `TIME` (`NULL` si absent ou non convertible).

  Expression SQL exécutée (`INSERT … SELECT` du notebook silver) :

  ```sql
  date_typed + time_typed AS timestamp_typed
  -- date_typed = CASE WHEN ("date" IS NULL OR lower(btrim("date")) = ANY('{"",na,n/a,nan,"null",none,-}')) THEN NULL ELSE "silver"."try_date"(btrim("date")) END
  -- time_typed = CASE WHEN ("time" IS NULL OR lower(btrim("time")) = ANY('{"",na,n/a,nan,"null",none,-}')) THEN NULL ELSE "silver"."try_time"(btrim("time")) END
  ```

- **Absent** : `NULL` dès qu'une colonne source est absente ou non convertible (0 ligne(s) sur 1 245 dans ce chargement).
- **Valeurs observées** : 2025-06-01 05:42:00 à 2026-06-08 00:29:00.
- **Fuseau** : aucun (`TIMESTAMP` sans fuseau) : l'horloge est celle de la source, non convertie. Statut : À confirmer (F-04).

<!-- /notebook_silver:colonnes_calculees -->

## 3. Quand et où la mesure a-t-elle été produite ?

| Donnée | Date de l'événement | Fuseau | Différence avec l'ingestion | Statut |
| --- | --- | --- | --- | --- |
| Télémétrie | `timestamp` (début ou fin de l'heure agrégée ?) | **inconnu** : aucun fuseau dans le fichier | `_ingested_at` (bronze, UTC) est la date de chargement, jamais une date de mesure | À confirmer (F-02, C-05) |
| Incidents | `timestamp_typed` = `date_typed + time_typed` (§ 2.5) | **inconnu** | idem | À confirmer (F-04) |
| Maintenances | `maintenance_at` | UTC explicite (`+00`) | idem | À confirmer (F-10) : début ou fin d'intervention |
| Machines | `commissioning_date` (date seule) | sans objet | idem | Constaté |

Conséquences :

- Tant que F-02 et F-04 sont ouvertes, les jointures temporelles télémétrie ↔ incidents ↔ maintenances sont **provisoires**. Il faut les signaler comme telles et ne pas les utiliser pour étiqueter des données d'apprentissage.
- Le passage heure d'été / heure d'hiver n'est pas visible sur le lot : le pas reste 1 h toute l'année et il n'y a ni heure dupliquée ni heure manquante en mars / octobre. Cela suggère un horodatage en UTC ou sans changement d'heure, sans le prouver (C-05).
- L'unité d'une mesure peut varier selon la source ou la machine : à confirmer machine par machine (F-01).

## 4. Cas mis en attente en silver

Une ligne en attente est conservée dans une table d'exceptions, avec son `batch_id`, son `_row_checksum`, la règle déclenchée et l'ID de la question. Elle n'entre pas dans les tables silver « propres ».

| Règle | Tables | Lignes concernées (lot du 2026-11-27) | Levée quand |
| --- | --- | --- | --- |
| Clé `machine_id` + `timestamp` en double | telemetry | 2 686 : **1 346 retirées** vers `silver.raw_telemetry_duplicates`, plus en attente | levée par la règle de dédoublonnage (§ 1) ; à revoir selon la réponse à Q-6f9b75 |
| `pieces_produced` > capacité horaire de la machine | telemetry | 37 136 | réponse à C-01 |
| Mesure exactement à une borne observée (32 / 80 °C, 1100 / 1900 tr/min) | telemetry | 145 | réponse à C-02 |
| Valeur manquante (`""`) sur une mesure | telemetry | 2 793 lignes imputées en silver (médiane de la machine), plus en attente | levée par la règle d'imputation (§ 2.1) ; à revoir selon les réponses à Q-01d8fc, Q-8f3ea6, Q-c88669, C-06 |
| Valeur non convertible dans le type attendu | toutes | 0 | correction à la source |
| Identifiant absent du référentiel machines ou incidents | telemetry, incidents, maintenances | 0 | correction à la source |
| Incohérence `maintenance_type` / `related_incident_id` | maintenances | 0 | réponse à F-09 |

## 5. Questions ouvertes

Toutes ces questions sont suivies dans le [registre des questions au métier](../../bronze/20261127/registre_questions_metier_163822.md) : `Q-…` (anomalies détectées), `F-…` (questions fixes) et `C-…` (questions issues de ce contrat, origine « contrat »). Le statut et la réponse se mettent à jour dans le registre, puis sont reportés ici à la version suivante du contrat.

| ID | Objet | Question | Bloque | Statut |
| --- | --- | --- | --- | --- |
| C-01 | `pieces_produced` vs capacité | 27 % des relevés dépassent `max_hourly_capacity_pieces` (jusqu'à 114 pièces pour 47 à 89 de capacité). La capacité est-elle nominale et dépassable ? `pieces_produced` couvre-t-il plus d'une heure ? Une des deux valeurs est-elle fausse ? | contrôle de plausibilité de la production | À poser |
| C-02 | Bornes de capteurs | Des valeurs s'accumulent exactement à 80.0 °C, 32.0 °C, 1900.0 et 1100.0 tr/min. Sont-ce les limites de mesure (valeur réelle au-delà inconnue) ? | usage des valeurs extrêmes (alertes, ML) | À poser |
| C-03 | `pieces_produced = 0` | 271 relevés valent 0 : production nulle réelle (machine arrêtée) ou convention d'absence ? | calcul des taux de production | À poser |
| C-04 | Badge / opérateur | 10 badges pour 15 noms d'opérateurs : un badge peut-il être partagé ou réattribué ? Quelle colonne identifie l'opérateur ? | analyses par opérateur | À poser |
| C-05 | Horodatage télémétrie | `timestamp` est-il le début ou la fin de l'heure agrégée ? Est-il en UTC ? | jointures temporelles | À poser |
| C-06 | Textes d'absence | Les sources peuvent-elles contenir `NA`, `null`, `-`, `0` ou un autre texte pour dire « absent » ? Lesquels ? | règle d'absence du § 0 | À poser |
| C-07 | `action_type` | `action_type` est-il toujours déduit de `maintenance_type` (programme ↔ proactive, panne ↔ reactive) ? | redondance / contrôle de cohérence | À poser |
| Q-6f9b75 | Doublons de clé télémétrie | Quelle ligne fait foi quand une machine a plusieurs relevés pour la même heure ? | grain de la télémétrie | À poser |
| Q-01d8fc, Q-8f3ea6, Q-c88669 | Mesures manquantes | Cause des absences de température, pression et rotation | imputation ou exclusion | À poser |
| Q-03a50d, Q-77becf, Q-e3c702, Q-f6951e, Q-019a26 | Colonnes non fournies | `is_active`, `created_at` et `updated_at` peuvent-elles être fournies ? | référentiel machines | À poser |
| Q-7e659f, F-09 | Incident lié à une maintenance | `NULL` = maintenance sans incident ? | lien maintenance ↔ incident | À poser |
| F-01 | Unités des mesures | °C, bar, V, tr/min pour toutes les machines ? Moyennes ou instantanées ? | toutes les mesures | À poser |
| F-02, F-04 | Fuseaux | Fuseau de la télémétrie et des incidents | jointures temporelles | À poser |
| F-03 | `pieces_produced` | Compteur par intervalle ou cumul ? | production | À poser |
| F-05 | `severity` | Échelle et sens de la gravité | priorisation des incidents | À poser |
| F-06 | `shift` | Horaires des équipes | contrôle heure / équipe | À poser |
| F-07 | `type_*` | Plusieurs types possibles par incident ? | étiquette d'apprentissage | À poser |
| F-08 | `comment` | Données personnelles possibles ? | RGPD | À poser |
| F-10 | Maintenance | `maintenance_at` = début ou fin ? Machine arrêtée pendant `duration_hours` ? | lecture des trous de télémétrie | À poser |

## 6. Historique des versions

| Version | Date | Auteur | Modifications |
| --- | --- | --- | --- |
| v0.1 | 2026-11-27 | Équipe data | Première version établie à partir du lot bronze du 2026-11-27 ; aucune règle validée ; 7 nouvelles questions (C-01 à C-07), ajoutées au registre des questions au métier (`FIXED_QUESTIONS` du notebook bronze). |
| v0.2 | 2026-11-30 | notebook_silver_ingestion | Ajout : unités de la télémétrie (température en °C, pression en bar, tension en V, rotation en tr/min) ; définition et formule de `raw_incidents.timestamp_typed`. Repris de `contrat_de_donnees_163418.md`. |
| v0.3 | 2026-11-30 | notebook_silver_ingestion | Mise à jour : unités de la télémétrie (température en °C, pression en bar, tension en V, rotation en tr/min) ; règle de dédoublonnage de `raw_telemetry` (`machine_id_typed` + `timestamp_typed` : première ligne conservée, 1 346 lignes retirées). Repris de `contrat_de_donnees_152631.md`. |
| v0.4 | 2026-11-30 | notebook_silver_ingestion | Mise à jour : unités de la télémétrie (température en °C, pression en bar, tension en V, rotation en tr/min) ; règle d'imputation de `raw_telemetry` (médiane par `machine_id_typed` pour `temperature_c_typed`, `pressure_bar_typed`, `voltage_mean_v_typed`, `rotation_mean_rpm_typed` ; 2 793 lignes imputées). Repris de `contrat_de_donnees_153844.md`. |
