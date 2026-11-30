# Manifeste de lot — bronze, exécution du 2026-11-27 16:38:22

> D'où viennent ces lignes et peut-on refaire l'ingestion ?

- Notebook : `notebook_bronze_ingestion.ipynb`
- Révision git : e261bf6 (modifications non commitées)
- Lots de cette exécution : 4

## Lots de cette exécution

| batch_id | table bronze | source | format | début (UTC) | fin (UTC) | lues | insérées | rejetées | statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4eb290ac-c503-4c92-9d7b-d45d90f09ace | bronze.raw_telemetry | telemetry.csv | csv | 2026-11-27 15:38:17 | 2026-11-27 15:38:18 | 135626 | 135626 | 0 | SUCCESS |
| c1444d11-9b3a-434a-9275-02f79ff8b5ce | bronze.raw_incidents | releves_incidents.csv | csv | 2026-11-27 15:38:18 | 2026-11-27 15:38:19 | 1245 | 1245 | 0 | SUCCESS |
| 6cb6ac5c-dfcc-4000-bf76-6cf287bd9af0 | bronze.raw_machines | machine.sql.txt:machine | sql | 2026-11-27 15:38:19 | 2026-11-27 15:38:19 | 15 | 15 | 0 | SUCCESS |
| 2d23ec65-db39-4703-9c3c-4c1e6d2270aa | bronze.raw_maintenances | machine.sql.txt:maintenance | sql | 2026-11-27 15:38:19 | 2026-11-27 15:38:19 | 115 | 115 | 0 | SUCCESS |

## Fichiers sources

Le SHA-256 du fichier permet de vérifier, avant de rejouer l'ingestion, que la source n'a pas changé.

| fichier | taille (octets) | SHA-256 du fichier | modifié le | tables bronze | fiche d'identité | types (YAML) |
| --- | --- | --- | --- | --- | --- | --- |
| [datas/telemetry.csv](../../../../datas/telemetry.csv) | 8 323 471 | 68ec8dd09b691e6810d26626d17191414482552112e31cac04f110f3bb58fb6c | 2026-11-20 14:26:10 | bronze.raw_telemetry | [artifacts/ingestion/identities/20261126/telemetry_163131.md](../../identities/20261126/telemetry_163131.md) | [config/column_types/telemetry.yaml](../../../../config/column_types/telemetry.yaml) |
| [datas/releves_incidents.csv](../../../../datas/releves_incidents.csv) | 137 869 | be7204b3320a39fa2c58f4be10bc5013fd74ab63aa4a5a5399fb0d151846110a | 2026-11-20 14:26:10 | bronze.raw_incidents | [artifacts/ingestion/identities/20261126/releves_incidents_163131.md](../../identities/20261126/releves_incidents_163131.md) | [config/column_types/releves_incidents.yaml](../../../../config/column_types/releves_incidents.yaml) |
| [datas/machine.sql.txt](../../../../datas/machine.sql.txt) | 22 947 | 9eb877ae806515e852df46dd9f97f31aabfa8420a8f07dc50a5be4cefced8fcb | 2026-11-20 14:26:10 | bronze.raw_machines, bronze.raw_maintenances | [artifacts/ingestion/identities/20261126/machine_163131.md](../../identities/20261126/machine_163131.md) | [config/column_types/machine.yaml](../../../../config/column_types/machine.yaml) |

## Lignes par fichier et par lot (historique en base)

| source | table bronze | batch_id | ingéré le (UTC) | lignes | lot de cette exécution |
| --- | --- | --- | --- | --- | --- |
| telemetry.csv | bronze.raw_telemetry | f3eb5e14-7b8c-4b1e-b31b-bc2561714481 | 2026-11-27 15:11:42 | 135626 |  |
| telemetry.csv | bronze.raw_telemetry | 1a8d8b5b-7430-470d-bf3d-bf1ba7f04808 | 2026-11-27 15:12:24 | 135626 |  |
| telemetry.csv | bronze.raw_telemetry | 5ef3fd47-19f6-4d4b-9e10-60fe57589305 | 2026-11-27 15:12:32 | 135626 |  |
| telemetry.csv | bronze.raw_telemetry | b9b24418-31b5-4d65-b97c-68dc70dcaa30 | 2026-11-27 15:12:45 | 135626 |  |
| telemetry.csv | bronze.raw_telemetry | af9b3c1a-3b19-410e-8100-75cee21968c9 | 2026-11-27 15:13:10 | 135626 |  |
| telemetry.csv | bronze.raw_telemetry | e3b0fb25-e98a-4495-8576-5be02f0483a0 | 2026-11-27 15:24:12 | 135626 |  |
| telemetry.csv | bronze.raw_telemetry | 4eb290ac-c503-4c92-9d7b-d45d90f09ace | 2026-11-27 15:38:17 | 135626 | oui |
| releves_incidents.csv | bronze.raw_incidents | d7a196a9-1b95-41b1-9019-cf4bd2686e32 | 2026-11-27 15:11:43 | 1245 |  |
| releves_incidents.csv | bronze.raw_incidents | 7fa35641-275b-4d29-a153-02a2afd24d82 | 2026-11-27 15:12:26 | 1245 |  |
| releves_incidents.csv | bronze.raw_incidents | ba5a1067-253b-4be6-ae8b-4cd1d3c336ee | 2026-11-27 15:12:33 | 1245 |  |
| releves_incidents.csv | bronze.raw_incidents | 994e23f9-13fb-491a-8117-3f261e7d60d2 | 2026-11-27 15:12:47 | 1245 |  |
| releves_incidents.csv | bronze.raw_incidents | 2c61cec8-e07f-4721-884d-0df4a1524305 | 2026-11-27 15:13:12 | 1245 |  |
| releves_incidents.csv | bronze.raw_incidents | 183340c1-6ec8-47c0-a1bd-26fdd0cb4d35 | 2026-11-27 15:24:14 | 1245 |  |
| releves_incidents.csv | bronze.raw_incidents | c1444d11-9b3a-434a-9275-02f79ff8b5ce | 2026-11-27 15:38:18 | 1245 | oui |
| machine.sql.txt:machine | bronze.raw_machines | 611243f2-0a3f-4fec-a978-d3c74cd81f02 | 2026-11-27 15:11:44 | 15 |  |
| machine.sql.txt:machine | bronze.raw_machines | 320cb395-c3ba-4d2f-8da1-706a7ff9f400 | 2026-11-27 15:12:26 | 15 |  |
| machine.sql.txt:machine | bronze.raw_machines | 6f081bf7-1a79-4b35-9689-611d5b160c4f | 2026-11-27 15:12:33 | 15 |  |
| machine.sql.txt:machine | bronze.raw_machines | 63b7dadb-0943-4db8-9a9b-9ee11fe2d5ed | 2026-11-27 15:12:47 | 15 |  |
| machine.sql.txt:machine | bronze.raw_machines | 191e8d2e-581c-48fd-a5f2-176f284a63d4 | 2026-11-27 15:13:12 | 15 |  |
| machine.sql.txt:machine | bronze.raw_machines | caba823b-baab-436f-916e-d520fb60eb35 | 2026-11-27 15:24:14 | 15 |  |
| machine.sql.txt:machine | bronze.raw_machines | 6cb6ac5c-dfcc-4000-bf76-6cf287bd9af0 | 2026-11-27 15:38:19 | 15 | oui |
| machine.sql.txt:maintenance | bronze.raw_maintenances | 59fa81d8-6906-4b03-afbf-fe3fbd0673b0 | 2026-11-27 15:11:44 | 115 |  |
| machine.sql.txt:maintenance | bronze.raw_maintenances | 122965ca-4ea6-4da5-99b4-7e583160a894 | 2026-11-27 15:12:26 | 115 |  |
| machine.sql.txt:maintenance | bronze.raw_maintenances | a0b40262-d336-426f-bc44-d297622cf202 | 2026-11-27 15:12:33 | 115 |  |
| machine.sql.txt:maintenance | bronze.raw_maintenances | 6a7abd26-6a73-468a-900e-59e091b58bdf | 2026-11-27 15:12:47 | 115 |  |
| machine.sql.txt:maintenance | bronze.raw_maintenances | e0d0f854-e3d3-452a-9355-aaab72f29818 | 2026-11-27 15:13:12 | 115 |  |
| machine.sql.txt:maintenance | bronze.raw_maintenances | 1b607590-652b-41f9-8a9b-999e6c174e75 | 2026-11-27 15:24:14 | 115 |  |
| machine.sql.txt:maintenance | bronze.raw_maintenances | 2d23ec65-db39-4703-9c3c-4c1e6d2270aa | 2026-11-27 15:38:19 | 115 | oui |

## Colonnes reçues

Chaque colonne source `<col>` est stockée en `TEXT`, suivie de `<col>_type` (type retenu). Une colonne déclarée mais absente du fichier est chargée à `NULL`.

### bronze.raw_telemetry — telemetry.csv

| colonne | type | hash | reçue dans le fichier |
| --- | --- | --- | --- |
| machine_id | IDENTITY | non | oui |
| timestamp | DATETIME | non | oui |
| temperature_c | FLOAT | non | oui |
| pressure_bar | FLOAT | non | oui |
| voltage_mean_v | FLOAT | non | oui |
| rotation_mean_rpm | FLOAT | non | oui |
| pieces_produced | INTEGER | non | oui |

### bronze.raw_incidents — releves_incidents.csv

| colonne | type | hash | reçue dans le fichier |
| --- | --- | --- | --- |
| incident_id | IDENTITY | non | oui |
| date | DATE | non | oui |
| time | TIME | non | oui |
| operator_name | CATEGORY | oui | oui |
| machine_id | IDENTITY | non | oui |
| severity | INTEGER | non | oui |
| operator_badge | IDENTITY | oui | oui |
| comment | TEXT | non | oui |
| shift | CATEGORY | non | oui |
| type_surchauffe | BOOLEAN | non | oui |
| type_baisse_pression | BOOLEAN | non | oui |
| type_vibration | BOOLEAN | non | oui |
| type_bruit_mecanique | BOOLEAN | non | oui |
| type_surconsommation | BOOLEAN | non | oui |
| type_blocage_mecanique | BOOLEAN | non | oui |
| type_alarme_capteur | BOOLEAN | non | oui |
| type_arret_urgence | BOOLEAN | non | oui |
| type_defaut_qualite | BOOLEAN | non | oui |

### bronze.raw_machines — machine.sql.txt (table `machine`)

| colonne | type | hash | reçue dans le fichier |
| --- | --- | --- | --- |
| machine_code | IDENTITY | non | oui |
| commissioning_date | DATE | non | oui |
| max_daily_capacity | INTEGER | non | oui |
| max_hourly_capacity_pieces | INTEGER | non | oui |
| model | CATEGORY | non | oui |
| production_line | CATEGORY | non | oui |
| location | CATEGORY | non | oui |
| criticality | CATEGORY | non | oui |
| is_active | BOOLEAN | non | non (NULL) |
| created_at | DATETIME | non | non (NULL) |
| updated_at | DATETIME | non | non (NULL) |

### bronze.raw_maintenances — machine.sql.txt (table `maintenance`)

| colonne | type | hash | reçue dans le fichier |
| --- | --- | --- | --- |
| maintenance_id | IDENTITY | non | oui |
| machine_code | IDENTITY | non | oui |
| maintenance_at | DATETIME | non | oui |
| maintenance_type | CATEGORY | non | oui |
| action_type | CATEGORY | non | oui |
| component | CATEGORY | non | oui |
| description | TEXT | non | oui |
| related_incident_id | IDENTITY | non | oui |
| duration_hours | FLOAT | non | oui |
| created_at | DATETIME | non | non (NULL) |
| updated_at | DATETIME | non | non (NULL) |

## Règle de checksum (`_row_checksum`)

- Version : `v1`
- Algorithme : SHA-256 (hexadécimal, 64 caractères) de la **ligne brute de la source**, avant toute conversion ni pseudonymisation.
- Périmètre : **champs sources uniquement** ; aucun champ technique (`_batch_id`, `_ingested_at`…) n'entre dans le calcul, le checksum est donc comparable **entre lots**.
- CSV : ligne physique du fichier, sans fin de ligne, décodée en UTF-8 (BOM retiré).
- SQL : tuple de l'`INSERT` re-sérialisé par `sqlglot` 30.33.0 (dialecte postgres) : le checksum dépend de la version de sqlglot.

## Pseudonymisation (champs hachés)

- Règle : `SHA256(valeur + ANONYMISATION_SALT)` en hexadécimal ; valeur vide laissée vide.
- Sel : variable `ANONYMISATION_SALT` de `docker/.env` (non reproduite ici). Le même sel est nécessaire pour rejouer l'ingestion à l'identique.
- Périmètre : colonnes déclarées `hash: true` dans `config/column_types/<source>.yaml`, quel que soit leur type.

| table bronze | colonnes hachées |
| --- | --- |
| bronze.raw_telemetry | aucune |
| bronze.raw_incidents | operator_badge, operator_name |
| bronze.raw_machines | aucune |
| bronze.raw_maintenances | aucune |

## Indice de confiance (`_confidence`)

Part des colonnes **fournies par le fichier** qui sont renseignées sur la ligne (0 à 1, 3 décimales). Est considérée comme manquante une valeur NULL, vide ou égale (casse ignorée) à : `-`, `n/a`, `na`, `nan`, `none`, `null`. Il mesure la **complétude**, pas la qualité de la mesure.

## Rejouer l'ingestion

1. Vérifier que chaque fichier source a le même SHA-256 que ci-dessus.
2. Conserver les mêmes fiches d'identité et YAML de types (liens ci-dessus) et le même `ANONYMISATION_SALT`.
3. Exécuter `notebook_bronze_ingestion.ipynb` : un nouveau `batch_id` est créé ; les `_row_checksum` doivent être identiques à ceux du lot d'origine.

Environnement :

- Python 3.15.2 ; psycopg 3.3.9 ; sqlglot 30.33.0 ; pandas 3.1.1 ; PostgreSQL 15.1 (Debian 15.1-1.pgdg110+1)

