# Bilan de réception — exécution du 2026-11-27 16:38:22

> L'entrée est-elle suffisamment documentée pour commencer silver ?

Décision par source :
- **À recharger** : fichier absent, ingestion en échec, lignes rejetées ou volume différent de la fiche d'identité ;
- **À étudier** : chargement complet mais erreurs de cast ou questions au métier encore ouvertes ;
- **Prêt pour silver** : rien de bloquant ni de question ouverte.

## Décision

**Partiellement** : les données sont complètes et tracées, mais 27 question(s) au métier restent ouvertes (4 source(s) à étudier). Silver peut démarrer sur les traitements qui n'en dépendent pas ; les autres attendent les réponses du client (registre des questions).

## Quantités attendues et reçues

Attendu = `Rows Number` de la fiche d'identité de la source.

| source | table bronze | lot | attendues | reçues | insérées | rejetées | écart | statut ingestion | décision | motif |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| telemetry.csv | bronze.raw_telemetry | 4eb290ac | 135626 | 135626 | 135626 | 0 | 0 | SUCCESS | À étudier | 12 question(s) ouverte(s) (4 auto, 8 fixes / contrat) |
| releves_incidents.csv | bronze.raw_incidents | c1444d11 | 1245 | 1245 | 1245 | 0 | 0 | SUCCESS | À étudier | 6 question(s) ouverte(s) (0 auto, 6 fixes / contrat) |
| machine.sql.txt:machine | bronze.raw_machines | 6cb6ac5c | 15 | 15 | 15 | 0 | 0 | SUCCESS | À étudier | 3 question(s) ouverte(s) (3 auto, 0 fixes / contrat) |
| machine.sql.txt:maintenance | bronze.raw_maintenances | 2d23ec65 | 115 | 115 | 115 | 0 | 0 | SUCCESS | À étudier | 6 question(s) ouverte(s) (3 auto, 3 fixes / contrat) |

## Fichiers

| constat | fichiers |
| --- | --- |
| absents (déclarés dans SOURCES, non trouvés dans datas/) | aucun |
| inattendus (présents dans datas/, non déclarés) | aucun |

## Colonnes

Une colonne du fichier absente de la fiche d'identité bloque l'ingestion (contrôle de lecture) : si ce bilan existe, il n'y en a pas eu.

| table | déclarées mais non reçues (NULL) | dans le YAML mais pas dans la fiche (ignorées) | type YAML ≠ fiche (fiche périmée) |
| --- | --- | --- | --- |
| bronze.raw_telemetry | - | - | - |
| bronze.raw_incidents | - | - | operator_name (IDENTITY → CATEGORY) |
| bronze.raw_machines | is_active, created_at, updated_at | - | - |
| bronze.raw_maintenances | created_at, updated_at | - | - |

## Erreurs d'ingestion et vérifications

| table | statut | lignes mal formées | erreurs de cast | checksums déjà chargés | vérifications du notebook |
| --- | --- | --- | --- | --- | --- |
| bronze.raw_telemetry | SUCCESS | 0 | 0 | 135626 | OK |
| bronze.raw_incidents | SUCCESS | 0 | 0 | 1245 | OK |
| bronze.raw_machines | SUCCESS | 0 | 0 | 15 | OK |
| bronze.raw_maintenances | SUCCESS | 0 | 0 | 115 | OK |

⚠️ Des fiches d'identité sont périmées (types modifiés dans le YAML depuis leur génération) : relancer `notebook_identities.ipynb` pour que les volumes et min / max de référence soient à jour.

## Artefacts associés

- manifeste : [artifacts/ingestion/bronze/20261127/manifeste_lot_163822.md](manifeste_lot_163822.md)
- portrait : [artifacts/ingestion/bronze/20261127/portrait_bronze_163822.md](portrait_bronze_163822.md)
- registre : [artifacts/ingestion/bronze/20261127/registre_questions_metier_163822.md](registre_questions_metier_163822.md)

