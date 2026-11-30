# Manifeste de lot — bronze, exécution du 2026-11-30 15:15:20

> D'où viennent ces lignes et peut-on refaire l'ingestion ?

- Notebook : `notebook_bronze_ingestion.ipynb`
- Révision git : e261bf6 (modifications non commitées)
- Lots de cette exécution : 4

## Lots de cette exécution

| batch_id | table bronze | source | format | début (UTC) | fin (UTC) | lues | insérées | rejetées | statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0396c587-5511-43b8-a3d4-46e440f30b38 | bronze.raw_telemetry | telemetry.csv | csv | 2026-11-30 14:15:17 | 2026-11-30 14:15:18 | 135626 | 135626 | 0 | SUCCESS |
| c29c1097-fdce-49d6-8f75-2b20bfea8b0a | bronze.raw_incidents | releves_incidents.csv | csv | 2026-11-30 14:15:18 | 2026-11-30 14:15:18 | 1245 | 1245 | 0 | SUCCESS |
| e206f763-9da5-4a8b-b349-20f814d59196 | bronze.raw_machines | machine.sql.txt:machine | sql | 2026-11-30 14:15:18 | 2026-11-30 14:15:19 | 15 | 15 | 0 | SUCCESS |
| 1fb3cbd7-a190-45bf-a195-b386f783100e | bronze.raw_maintenances | machine.sql.txt:maintenance | sql | 2026-11-30 14:15:19 | 2026-11-30 14:15:19 | 115 | 115 | 0 | SUCCESS |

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
| telemetry.csv | bronze.raw_telemetry | f597f56d-73fb-44f2-82e3-8aac96edd4fc | 2026-11-30 14:11:58 | 135626 |  |
| telemetry.csv | bronze.raw_telemetry | 0396c587-5511-43b8-a3d4-46e440f30b38 | 2026-11-30 14:15:17 | 135626 | oui |
| releves_incidents.csv | bronze.raw_incidents | 960e708d-679c-429e-882c-375bdc12b078 | 2026-11-30 14:11:59 | 1245 |  |
| releves_incidents.csv | bronze.raw_incidents | c29c1097-fdce-49d6-8f75-2b20bfea8b0a | 2026-11-30 14:15:18 | 1245 | oui |
| machine.sql.txt:machine | bronze.raw_machines | 0f467ed7-35ae-4c1a-ae12-cea51ade68db | 2026-11-30 14:12:00 | 15 |  |
| machine.sql.txt:machine | bronze.raw_machines | e206f763-9da5-4a8b-b349-20f814d59196 | 2026-11-30 14:15:18 | 15 | oui |
| machine.sql.txt:maintenance | bronze.raw_maintenances | 9b15ad34-a8b2-43ed-b58f-a3673e991f10 | 2026-11-30 14:12:00 | 115 |  |
| machine.sql.txt:maintenance | bronze.raw_maintenances | 1fb3cbd7-a190-45bf-a195-b386f783100e | 2026-11-30 14:15:19 | 115 | oui |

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

