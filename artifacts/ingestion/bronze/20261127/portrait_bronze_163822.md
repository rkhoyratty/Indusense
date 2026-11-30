# Portrait du bronze — exécution du 2026-11-27 16:38:22

> Où sont les zones d'incertitude ?

Sauf mention contraire, les mesures portent sur le **lot de cette exécution** de chaque table (voir le manifeste pour les `batch_id`). Les valeurs des colonnes `hash: true` sont montrées tronquées (empreintes).

## 1. Volumétrie

| table | source | lignes (tous lots) | lots | lignes du lot | colonnes déclarées | colonnes reçues |
| --- | --- | --- | --- | --- | --- | --- |
| bronze.raw_telemetry | telemetry.csv | 949382 | 7 | 135626 | 7 | 7 |
| bronze.raw_incidents | releves_incidents.csv | 8715 | 7 | 1245 | 18 | 18 |
| bronze.raw_machines | machine.sql.txt | 105 | 7 | 15 | 11 | 8 |
| bronze.raw_maintenances | machine.sql.txt | 805 | 7 | 115 | 11 | 9 |

## 2. Exemples de textes bruts et types inférés

Les 3 valeurs les plus fréquentes de chaque colonne, telles que stockées (texte brut). « type fiche » n'est rempli que si le YAML a modifié le type de la fiche d'identité.

### bronze.raw_telemetry

| colonne | type retenu | type fiche | hash | fournie | valeurs distinctes | exemples (occurrences) | erreurs de cast |
| --- | --- | --- | --- | --- | --- | --- | --- |
| machine_id | IDENTITY |  | non | oui | 15 | `MACH-03` (9054) ; `MACH-08` (9053) ; `MACH-06` (9049) | 0 |
| timestamp | DATETIME |  | non | oui | 8952 | `2025-09-22 18:00:00` (18) ; `2025-11-27 04:00:00` (18) ; `2025-12-08 22:00:00` (18) | 0 |
| temperature_c | FLOAT |  | non | oui | 18313 | `""` (894) ; `45.015` (45) ; `44.745` (43) | 0 |
| pressure_bar | FLOAT |  | non | oui | 10709 | `""` (995) ; `199.881` (48) ; `199.653` (42) | 0 |
| voltage_mean_v | FLOAT |  | non | oui | 4392 | `226.52` (284) ; `227.35` (280) ; `226.48` (276) | 0 |
| rotation_mean_rpm | FLOAT |  | non | oui | 27475 | `""` (958) ; `1900.0` (93) ; `1100.0` (27) | 0 |
| pieces_produced | INTEGER |  | non | oui | 115 | `48` (2867) ; `49` (2836) ; `50` (2781) | 0 |

### bronze.raw_incidents

| colonne | type retenu | type fiche | hash | fournie | valeurs distinctes | exemples (occurrences) | erreurs de cast |
| --- | --- | --- | --- | --- | --- | --- | --- |
| incident_id | IDENTITY |  | non | oui | 1245 | `INC-000001` (1) ; `INC-000002` (1) ; `INC-000003` (1) | 0 |
| date | DATE |  | non | oui | 353 | `2025-06-14` (10) ; `2025-10-04` (10) ; `2025-07-09` (9) | 0 |
| time | TIME |  | non | oui | 620 | `16:03` (13) ; `01:51` (9) ; `12:46` (9) | 0 |
| operator_name | CATEGORY | IDENTITY | oui | oui | 15 | `2a093c3e92a4…` (155) ; `c58c55d0aee1…` (139) ; `ae1fee685587…` (136) | 0 |
| machine_id | IDENTITY |  | non | oui | 15 | `MACH-03` (200) ; `MACH-13` (194) ; `MACH-01` (130) | 0 |
| severity | INTEGER |  | non | oui | 4 | `3` (704) ; `2` (336) ; `4` (167) | 0 |
| operator_badge | IDENTITY |  | oui | oui | 10 | `de65aeb14832…` (155) ; `1b49a10e69a6…` (145) ; `259edf77ac15…` (142) | 0 |
| comment | TEXT |  | non | oui | 46 | `bruit mécanique anormal` (129) ; `alarme capteur` (106) ; `vibration excessive` (88) | 0 |
| shift | CATEGORY |  | non | oui | 3 | `matin` (427) ; `apres-midi` (410) ; `nuit` (408) | 0 |
| type_surchauffe | BOOLEAN |  | non | oui | 2 | `0` (1111) ; `1` (134) | 0 |
| type_baisse_pression | BOOLEAN |  | non | oui | 2 | `0` (1077) ; `1` (168) | 0 |
| type_vibration | BOOLEAN |  | non | oui | 2 | `0` (1066) ; `1` (179) | 0 |
| type_bruit_mecanique | BOOLEAN |  | non | oui | 2 | `0` (1038) ; `1` (207) | 0 |
| type_surconsommation | BOOLEAN |  | non | oui | 2 | `0` (1096) ; `1` (149) | 0 |
| type_blocage_mecanique | BOOLEAN |  | non | oui | 2 | `0` (1237) ; `1` (8) | 0 |
| type_alarme_capteur | BOOLEAN |  | non | oui | 2 | `0` (1030) ; `1` (215) | 0 |
| type_arret_urgence | BOOLEAN |  | non | oui | 2 | `0` (1226) ; `1` (19) | 0 |
| type_defaut_qualite | BOOLEAN |  | non | oui | 2 | `0` (1064) ; `1` (181) | 0 |

### bronze.raw_machines

| colonne | type retenu | type fiche | hash | fournie | valeurs distinctes | exemples (occurrences) | erreurs de cast |
| --- | --- | --- | --- | --- | --- | --- | --- |
| machine_code | IDENTITY |  | non | oui | 15 | `MACH-01` (1) ; `MACH-02` (1) ; `MACH-03` (1) | 0 |
| commissioning_date | DATE |  | non | oui | 15 | `2019-07-23` (1) ; `2019-12-30` (1) ; `2021-04-16` (1) | 0 |
| max_daily_capacity | INTEGER |  | non | oui | 15 | `1027` (1) ; `1056` (1) ; `1158` (1) | 0 |
| max_hourly_capacity_pieces | INTEGER |  | non | oui | 15 | `47` (1) ; `48` (1) ; `49` (1) | 0 |
| model | CATEGORY |  | non | oui | 4 | `InduPress-X2` (7) ; `InduPress-X3` (3) ; `InduPress-Z1` (3) | 0 |
| production_line | CATEGORY |  | non | oui | 3 | `Ligne-A` (7) ; `Ligne-B` (5) ; `Ligne-C` (3) | 0 |
| location | CATEGORY |  | non | oui | 3 | `Atelier-3` (7) ; `Atelier-1` (5) ; `Atelier-2` (3) | 0 |
| criticality | CATEGORY |  | non | oui | 3 | `MEDIUM` (7) ; `LOW` (5) ; `HIGH` (3) | 0 |
| is_active | BOOLEAN |  | non | non | 0 | `NULL` (15) | 0 |
| created_at | DATETIME |  | non | non | 0 | `NULL` (15) | 0 |
| updated_at | DATETIME |  | non | non | 0 | `NULL` (15) | 0 |

### bronze.raw_maintenances

| colonne | type retenu | type fiche | hash | fournie | valeurs distinctes | exemples (occurrences) | erreurs de cast |
| --- | --- | --- | --- | --- | --- | --- | --- |
| maintenance_id | IDENTITY |  | non | oui | 115 | `1` (1) ; `10` (1) ; `100` (1) | 0 |
| machine_code | IDENTITY |  | non | oui | 15 | `MACH-05` (9) ; `MACH-09` (9) ; `MACH-15` (9) | 0 |
| maintenance_at | DATETIME |  | non | oui | 49 | `2025-12-12 14:00:00+00` (10) ; `2026-04-11 10:00:00+00` (7) ; `2025-10-13 08:00:00+00` (6) | 0 |
| maintenance_type | CATEGORY |  | non | oui | 2 | `proactive` (90) ; `reactive` (25) | 0 |
| action_type | CATEGORY |  | non | oui | 2 | `changement_programme` (90) ; `changement_suite_panne` (25) | 0 |
| component | CATEGORY |  | non | oui | 10 | `capteur pression` (24) ; `filtre hydraulique` (18) ; `capteur température` (16) | 0 |
| description | TEXT |  | non | oui | 33 | `Remplacement programmé capteur pression` (18) ; `Remplacement programmé filtre hydrauliqu…` (18) ; `Remplacement programmé roulement axe pri…` (12) | 0 |
| related_incident_id | IDENTITY |  | non | oui | 25 | `NULL` (90) ; `INC-000037` (1) ; `INC-000042` (1) | 0 |
| duration_hours | FLOAT |  | non | oui | 101 | `3.22` (3) ; `1.2` (2) ; `1.43` (2) | 0 |
| created_at | DATETIME |  | non | non | 0 | `NULL` (115) | 0 |
| updated_at | DATETIME |  | non | non | 0 | `NULL` (115) | 0 |

## 3. Valeurs manquantes par colonne, fichier et lot

Manquant = NULL, vide ou marqueur d'absence (`NA`, `null`…). Seules les colonnes avec au moins un manquant sont listées ; « fournie = non » : colonne absente du fichier (chargée à NULL).

| table | fichier | lot | colonne | fournie | manquants | lignes | % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| bronze.raw_telemetry | telemetry.csv | f3eb5e14 | temperature_c | oui | 894 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | f3eb5e14 | pressure_bar | oui | 995 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | f3eb5e14 | rotation_mean_rpm | oui | 958 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | 1a8d8b5b | temperature_c | oui | 894 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | 1a8d8b5b | pressure_bar | oui | 995 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | 1a8d8b5b | rotation_mean_rpm | oui | 958 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | 5ef3fd47 | temperature_c | oui | 894 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | 5ef3fd47 | pressure_bar | oui | 995 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | 5ef3fd47 | rotation_mean_rpm | oui | 958 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | b9b24418 | temperature_c | oui | 894 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | b9b24418 | pressure_bar | oui | 995 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | b9b24418 | rotation_mean_rpm | oui | 958 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | af9b3c1a | temperature_c | oui | 894 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | af9b3c1a | pressure_bar | oui | 995 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | af9b3c1a | rotation_mean_rpm | oui | 958 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | e3b0fb25 | temperature_c | oui | 894 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | e3b0fb25 | pressure_bar | oui | 995 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | e3b0fb25 | rotation_mean_rpm | oui | 958 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | 4eb290ac (courant) | temperature_c | oui | 894 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | 4eb290ac (courant) | pressure_bar | oui | 995 | 135626 | 0.7 % |
| bronze.raw_telemetry | telemetry.csv | 4eb290ac (courant) | rotation_mean_rpm | oui | 958 | 135626 | 0.7 % |
| bronze.raw_machines | machine.sql.txt | 611243f2 | is_active | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 611243f2 | created_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 611243f2 | updated_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 320cb395 | is_active | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 320cb395 | created_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 320cb395 | updated_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 6f081bf7 | is_active | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 6f081bf7 | created_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 6f081bf7 | updated_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 63b7dadb | is_active | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 63b7dadb | created_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 63b7dadb | updated_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 191e8d2e | is_active | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 191e8d2e | created_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 191e8d2e | updated_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | caba823b | is_active | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | caba823b | created_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | caba823b | updated_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 6cb6ac5c (courant) | is_active | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 6cb6ac5c (courant) | created_at | non | 15 | 15 | 100.0 % |
| bronze.raw_machines | machine.sql.txt | 6cb6ac5c (courant) | updated_at | non | 15 | 15 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | 59fa81d8 | related_incident_id | oui | 90 | 115 | 78.3 % |
| bronze.raw_maintenances | machine.sql.txt | 59fa81d8 | created_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | 59fa81d8 | updated_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | 122965ca | related_incident_id | oui | 90 | 115 | 78.3 % |
| bronze.raw_maintenances | machine.sql.txt | 122965ca | created_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | 122965ca | updated_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | a0b40262 | related_incident_id | oui | 90 | 115 | 78.3 % |
| bronze.raw_maintenances | machine.sql.txt | a0b40262 | created_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | a0b40262 | updated_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | 6a7abd26 | related_incident_id | oui | 90 | 115 | 78.3 % |
| bronze.raw_maintenances | machine.sql.txt | 6a7abd26 | created_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | 6a7abd26 | updated_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | e0d0f854 | related_incident_id | oui | 90 | 115 | 78.3 % |
| bronze.raw_maintenances | machine.sql.txt | e0d0f854 | created_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | e0d0f854 | updated_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | 1b607590 | related_incident_id | oui | 90 | 115 | 78.3 % |
| bronze.raw_maintenances | machine.sql.txt | 1b607590 | created_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | 1b607590 | updated_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | 2d23ec65 (courant) | related_incident_id | oui | 90 | 115 | 78.3 % |
| bronze.raw_maintenances | machine.sql.txt | 2d23ec65 (courant) | created_at | non | 115 | 115 | 100.0 % |
| bronze.raw_maintenances | machine.sql.txt | 2d23ec65 (courant) | updated_at | non | 115 | 115 | 100.0 % |

### Manquants par machine (lot courant)

Un manque concentré sur une machine oriente vers une cause locale (capteur, arrêt) plutôt que globale.

#### bronze.raw_telemetry (par `machine_id`)

| machine_id | lignes | temperature_c | pressure_bar | rotation_mean_rpm |
| --- | --- | --- | --- | --- |
| MACH-01 | 9033 | 44 (0.5 %) | 66 (0.7 %) | 77 (0.9 %) |
| MACH-02 | 9042 | 75 (0.8 %) | 43 (0.5 %) | 53 (0.6 %) |
| MACH-03 | 9054 | 55 (0.6 %) | 52 (0.6 %) | 80 (0.9 %) |
| MACH-04 | 9042 | 49 (0.5 %) | 53 (0.6 %) | 105 (1.2 %) |
| MACH-05 | 9033 | 62 (0.7 %) | 56 (0.6 %) | 54 (0.6 %) |
| MACH-06 | 9049 | 43 (0.5 %) | 72 (0.8 %) | 71 (0.8 %) |
| MACH-07 | 9034 | 51 (0.6 %) | 92 (1.0 %) | 63 (0.7 %) |
| MACH-08 | 9053 | 76 (0.8 %) | 29 (0.3 %) | 69 (0.8 %) |
| MACH-09 | 9048 | 65 (0.7 %) | 114 (1.3 %) | 39 (0.4 %) |
| MACH-10 | 9043 | 25 (0.3 %) | 85 (0.9 %) | 99 (1.1 %) |
| MACH-11 | 9040 | 110 (1.2 %) | 56 (0.6 %) | 39 (0.4 %) |
| MACH-12 | 9031 | 58 (0.6 %) | 58 (0.6 %) | 34 (0.4 %) |
| MACH-13 | 9043 | 61 (0.7 %) | 109 (1.2 %) | 37 (0.4 %) |
| MACH-14 | 9044 | 57 (0.6 %) | 53 (0.6 %) | 53 (0.6 %) |
| MACH-15 | 9037 | 63 (0.7 %) | 57 (0.6 %) | 85 (0.9 %) |

#### bronze.raw_maintenances (par `machine_code`)

| machine_code | lignes | related_incident_id |
| --- | --- | --- |
| MACH-01 | 8 | 6 (75.0 %) |
| MACH-02 | 7 | 6 (85.7 %) |
| MACH-03 | 7 | 6 (85.7 %) |
| MACH-04 | 8 | 6 (75.0 %) |
| MACH-05 | 9 | 6 (66.7 %) |
| MACH-06 | 7 | 6 (85.7 %) |
| MACH-07 | 7 | 6 (85.7 %) |
| MACH-08 | 8 | 6 (75.0 %) |
| MACH-09 | 9 | 6 (66.7 %) |
| MACH-10 | 8 | 6 (75.0 %) |
| MACH-11 | 8 | 6 (75.0 %) |
| MACH-12 | 8 | 6 (75.0 %) |
| MACH-13 | 6 | 6 (100.0 %) |
| MACH-14 | 6 | 6 (100.0 %) |
| MACH-15 | 9 | 6 (66.7 %) |

## 4. Distribution de l'indice de confiance (`_confidence`)

Part des colonnes fournies par le fichier qui sont renseignées sur la ligne (1 = ligne complète).

| table | lot | lignes | moyenne | min | = 1 | [0,9 ; 1[ | [0,75 ; 0,9[ | [0,5 ; 0,75[ | < 0,5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| bronze.raw_telemetry | f3eb5e14 | 135626 | 0.997 | 0.714 | 132798 (97.9 %) | 0 (0.0 %) | 2809 (2.1 %) | 19 (0.0 %) | 0 (0.0 %) |
| bronze.raw_telemetry | 1a8d8b5b | 135626 | 0.997 | 0.714 | 132798 (97.9 %) | 0 (0.0 %) | 2809 (2.1 %) | 19 (0.0 %) | 0 (0.0 %) |
| bronze.raw_telemetry | 5ef3fd47 | 135626 | 0.997 | 0.714 | 132798 (97.9 %) | 0 (0.0 %) | 2809 (2.1 %) | 19 (0.0 %) | 0 (0.0 %) |
| bronze.raw_telemetry | b9b24418 | 135626 | 0.997 | 0.714 | 132798 (97.9 %) | 0 (0.0 %) | 2809 (2.1 %) | 19 (0.0 %) | 0 (0.0 %) |
| bronze.raw_telemetry | af9b3c1a | 135626 | 0.997 | 0.714 | 132798 (97.9 %) | 0 (0.0 %) | 2809 (2.1 %) | 19 (0.0 %) | 0 (0.0 %) |
| bronze.raw_telemetry | e3b0fb25 | 135626 | 0.997 | 0.714 | 132798 (97.9 %) | 0 (0.0 %) | 2809 (2.1 %) | 19 (0.0 %) | 0 (0.0 %) |
| bronze.raw_telemetry | 4eb290ac (courant) | 135626 | 0.997 | 0.714 | 132798 (97.9 %) | 0 (0.0 %) | 2809 (2.1 %) | 19 (0.0 %) | 0 (0.0 %) |
| bronze.raw_incidents | d7a196a9 | 1245 | 1.000 | 1.000 | 1245 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_incidents | 7fa35641 | 1245 | 1.000 | 1.000 | 1245 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_incidents | ba5a1067 | 1245 | 1.000 | 1.000 | 1245 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_incidents | 994e23f9 | 1245 | 1.000 | 1.000 | 1245 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_incidents | 2c61cec8 | 1245 | 1.000 | 1.000 | 1245 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_incidents | 183340c1 | 1245 | 1.000 | 1.000 | 1245 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_incidents | c1444d11 (courant) | 1245 | 1.000 | 1.000 | 1245 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_machines | 611243f2 | 15 | 1.000 | 1.000 | 15 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_machines | 320cb395 | 15 | 1.000 | 1.000 | 15 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_machines | 6f081bf7 | 15 | 1.000 | 1.000 | 15 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_machines | 63b7dadb | 15 | 1.000 | 1.000 | 15 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_machines | 191e8d2e | 15 | 1.000 | 1.000 | 15 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_machines | caba823b | 15 | 1.000 | 1.000 | 15 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_machines | 6cb6ac5c (courant) | 15 | 1.000 | 1.000 | 15 (100.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_maintenances | 59fa81d8 | 115 | 0.913 | 0.889 | 25 (21.7 %) | 0 (0.0 %) | 90 (78.3 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_maintenances | 122965ca | 115 | 0.913 | 0.889 | 25 (21.7 %) | 0 (0.0 %) | 90 (78.3 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_maintenances | a0b40262 | 115 | 0.913 | 0.889 | 25 (21.7 %) | 0 (0.0 %) | 90 (78.3 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_maintenances | 6a7abd26 | 115 | 0.913 | 0.889 | 25 (21.7 %) | 0 (0.0 %) | 90 (78.3 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_maintenances | e0d0f854 | 115 | 0.913 | 0.889 | 25 (21.7 %) | 0 (0.0 %) | 90 (78.3 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_maintenances | 1b607590 | 115 | 0.913 | 0.889 | 25 (21.7 %) | 0 (0.0 %) | 90 (78.3 %) | 0 (0.0 %) | 0 (0.0 %) |
| bronze.raw_maintenances | 2d23ec65 (courant) | 115 | 0.913 | 0.889 | 25 (21.7 %) | 0 (0.0 %) | 90 (78.3 %) | 0 (0.0 %) | 0 (0.0 %) |

## 5. Checksums répétés dans et entre les lots

Un checksum répété **dans un lot** = ligne strictement identique présente plusieurs fois dans le fichier. Un checksum présent **dans plusieurs lots** = même ligne rechargée (attendu en mode ajout, à dédoublonner en silver).

| table | répétés dans un lot, tous lots (groupes / lignes) | répétés dans le lot courant (groupes / lignes) | checksums présents dans plusieurs lots | lignes du lot courant déjà chargées |
| --- | --- | --- | --- | --- |
| bronze.raw_telemetry | 0 / 0 | 0 / 0 | 135626 | 135626 |
| bronze.raw_incidents | 0 / 0 | 0 / 0 | 1245 | 1245 |
| bronze.raw_machines | 0 / 0 | 0 / 0 | 15 | 15 |
| bronze.raw_maintenances | 0 / 0 | 0 / 0 | 115 | 115 |

### Clés métier en double (lignes différentes, même clé)

| table | clé métier | clés en double | lignes concernées | lignes max par clé |
| --- | --- | --- | --- | --- |
| bronze.raw_telemetry | machine_id, timestamp | 1340 | 2686 | 3 |
| bronze.raw_incidents | incident_id | 0 | 0 | 0 |
| bronze.raw_machines | machine_code | 0 | 0 | 0 |
| bronze.raw_maintenances | maintenance_id | 0 | 0 | 0 |

## 6. Dates inhabituelles

Plage jugée plausible : 2000-01-01 → 2026-11-27 (date d'exécution). « non ISO » : valeur ne commençant pas par AAAA-MM-JJ.

| table | colonne | type | min | max | non ISO | avant 2000-01-01 | après 2026-11-27 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| bronze.raw_telemetry | timestamp | DATETIME | 2025-06-01 00:00:00 | 2026-06-08 23:00:00 | 0 | 0 | 0 |
| bronze.raw_incidents | date | DATE | 2025-06-01 | 2026-06-08 | 0 | 0 | 0 |
| bronze.raw_machines | commissioning_date | DATE | 2019-07-23 | 2025-05-25 | 0 | 0 | 0 |
| bronze.raw_maintenances | maintenance_at | DATETIME | 2025-06-15 06:00:00+00 | 2026-05-30 22:00:00+00 | 0 | 0 | 0 |

### Continuité de bronze.raw_telemetry (`timestamp` par `machine_id`)

Pas le plus fréquent entre deux horodatages distincts : **1:00:00**. Un trou = écart supérieur à ce pas.

| machine_id | premier | dernier | horodatages distincts | trous | plus grand écart |
| --- | --- | --- | --- | --- | --- |
| MACH-01 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-02 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-03 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-04 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-05 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-06 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-07 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-08 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-09 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-10 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-11 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-12 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-13 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-14 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |
| MACH-15 | 2025-06-01 00:00 | 2026-06-08 23:00 | 8952 | 0 | 1:00:00 |

## 7. Identifiants inhabituels

Format = valeur où chaque chiffre devient `9` et chaque lettre `A`. Un identifiant hors du format dominant est suspect. Les colonnes hachées ne peuvent pas être contrôlées sur leur format.

| table | colonne | formats observés (lignes) | valeurs distinctes | format dominant | hors format |
| --- | --- | --- | --- | --- | --- |
| bronze.raw_telemetry | machine_id | `AAAA-99` (135626) | 15 | AAAA-99 | 0 |
| bronze.raw_incidents | incident_id | `AAA-999999` (1245) | 1245 | AAA-999999 | 0 |
| bronze.raw_incidents | operator_name | empreinte SHA-256 (hash: true) | 15 | - | - |
| bronze.raw_incidents | machine_id | `AAAA-99` (1245) | 15 | AAAA-99 | 0 |
| bronze.raw_incidents | operator_badge | empreinte SHA-256 (hash: true) | 10 | - | - |
| bronze.raw_machines | machine_code | `AAAA-99` (15) | 15 | AAAA-99 | 0 |
| bronze.raw_maintenances | maintenance_id | `entier` (115) | 115 | entier | 0 |
| bronze.raw_maintenances | machine_code | `AAAA-99` (115) | 15 | AAAA-99 | 0 |
| bronze.raw_maintenances | related_incident_id | `AAA-999999` (25) | 25 | AAA-999999 | 0 |

### Références entre sources (lot courant)

| valeurs de | doivent exister dans | valeurs absentes (distinctes) | lignes concernées | exemples |
| --- | --- | --- | --- | --- |
| raw_telemetry.machine_id | raw_machines.machine_code | 0 | 0 |  |
| raw_machines.machine_code | raw_telemetry.machine_id | 0 | - |  |
| raw_incidents.machine_id | raw_machines.machine_code | 0 | 0 |  |
| raw_maintenances.machine_code | raw_machines.machine_code | 0 | 0 |  |
| raw_maintenances.related_incident_id | raw_incidents.incident_id | 0 | 0 |  |

## 8. Anomalies détectées

10 anomalie(s) transformée(s) en questions dans le registre des questions au métier.

| id | table | colonne | lignes | question |
| --- | --- | --- | --- | --- |
| Q-01d8fc | bronze.raw_telemetry | temperature_c | 894 | `temperature_c` : 894 valeur(s) manquante(s) (0.7 %). Quelle en est la cause (capteur muet, arrêt machine, perte de transmission, champ facultatif) ? Une absence est-elle normale dans certains cas ? Machine la plus touchée : MACH-11 (1.2 %). |
| Q-8f3ea6 | bronze.raw_telemetry | pressure_bar | 995 | `pressure_bar` : 995 valeur(s) manquante(s) (0.7 %). Quelle en est la cause (capteur muet, arrêt machine, perte de transmission, champ facultatif) ? Une absence est-elle normale dans certains cas ? Machine la plus touchée : MACH-09 (1.3 %). |
| Q-c88669 | bronze.raw_telemetry | rotation_mean_rpm | 958 | `rotation_mean_rpm` : 958 valeur(s) manquante(s) (0.7 %). Quelle en est la cause (capteur muet, arrêt machine, perte de transmission, champ facultatif) ? Une absence est-elle normale dans certains cas ? Machine la plus touchée : MACH-04 (1.2 %). |
| Q-03a50d | bronze.raw_machines | is_active | 15 | `is_active` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? |
| Q-77becf | bronze.raw_machines | created_at | 15 | `created_at` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? |
| Q-e3c702 | bronze.raw_machines | updated_at | 15 | `updated_at` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? |
| Q-7e659f | bronze.raw_maintenances | related_incident_id | 90 | `related_incident_id` : 90 valeur(s) manquante(s) (78.3 %). Quelle en est la cause (capteur muet, arrêt machine, perte de transmission, champ facultatif) ? Une absence est-elle normale dans certains cas ? Machine la plus touchée : MACH-13 (100.0 %). |
| Q-f6951e | bronze.raw_maintenances | created_at | 115 | `created_at` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? |
| Q-019a26 | bronze.raw_maintenances | updated_at | 115 | `updated_at` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? |
| Q-6f9b75 | bronze.raw_telemetry | machine_id, timestamp | 2686 | 1340 clé(s) (machine_id, timestamp) portent plusieurs lignes aux valeurs différentes (jusqu'à 3) : quelle ligne fait foi (correction, renvoi, double capteur) ? |

