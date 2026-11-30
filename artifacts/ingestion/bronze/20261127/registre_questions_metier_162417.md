# Registre des questions au métier — exécution du 2026-11-27 16:24:17

> Que ne pouvons-nous pas décider seuls ?

- **auto** : question issue d'une anomalie du portrait du bronze (ID stable d'une exécution à l'autre) ;
- **fixe** : question métier rédigée à la main dans le notebook (`FIXED_QUESTIONS`).
- Statuts : À poser, Posée, Répondue, Sans objet. Les colonnes **statut**, **personne à solliciter** et **réponse** se complètent dans ce fichier : elles sont reprises (par ID) à la prochaine génération.
- Registre précédent repris : aucun

## Synthèse

| statut | questions |
| --- | --- |
| À poser | 20 |
| Posée | 0 |
| Répondue | 0 |
| Sans objet | 0 |

## Questions

| ID | origine | table / colonne | lignes concernées | exemple source | batch_id | question | impact possible | personne à solliciter | statut | réponse |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Q-01d8fc | auto | bronze.raw_telemetry.temperature_c | 894 | machine_id=`MACH-01`, timestamp=`2025-06-07 17:00:00`, temperature_c=`""` (checksum 1b6bf4abb20c…) | e3b0fb25-e98a-4495-8576-5be02f0483a0 | `temperature_c` : 894 valeur(s) manquante(s) (0.7 %). Quelle en est la cause (capteur muet, arrêt machine, perte de transmission, champ facultatif) ? Une absence est-elle normale dans certains cas ? Machine la plus touchée : MACH-11 (1.2 %). | imputation, exclusion ou valeur par défaut à décider en silver | Client | À poser |  |
| Q-8f3ea6 | auto | bronze.raw_telemetry.pressure_bar | 995 | machine_id=`MACH-01`, timestamp=`2025-06-19 22:00:00`, pressure_bar=`""` (checksum 42432459ba09…) | e3b0fb25-e98a-4495-8576-5be02f0483a0 | `pressure_bar` : 995 valeur(s) manquante(s) (0.7 %). Quelle en est la cause (capteur muet, arrêt machine, perte de transmission, champ facultatif) ? Une absence est-elle normale dans certains cas ? Machine la plus touchée : MACH-09 (1.3 %). | imputation, exclusion ou valeur par défaut à décider en silver | Client | À poser |  |
| Q-c88669 | auto | bronze.raw_telemetry.rotation_mean_rpm | 958 | machine_id=`MACH-01`, timestamp=`2025-09-03 14:00:00`, rotation_mean_rpm=`""` (checksum 9069e84e6b1c…) | e3b0fb25-e98a-4495-8576-5be02f0483a0 | `rotation_mean_rpm` : 958 valeur(s) manquante(s) (0.7 %). Quelle en est la cause (capteur muet, arrêt machine, perte de transmission, champ facultatif) ? Une absence est-elle normale dans certains cas ? Machine la plus touchée : MACH-04 (1.2 %). | imputation, exclusion ou valeur par défaut à décider en silver | Client | À poser |  |
| Q-03a50d | auto | bronze.raw_machines.is_active | 15 | colonne absente du fichier | caba823b-baab-436f-916e-d520fb60eb35 | `is_active` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? | colonne inutilisable en silver, ou valeur supposée sans preuve | Client | À poser |  |
| Q-77becf | auto | bronze.raw_machines.created_at | 15 | colonne absente du fichier | caba823b-baab-436f-916e-d520fb60eb35 | `created_at` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? | colonne inutilisable en silver, ou valeur supposée sans preuve | Client | À poser |  |
| Q-e3c702 | auto | bronze.raw_machines.updated_at | 15 | colonne absente du fichier | caba823b-baab-436f-916e-d520fb60eb35 | `updated_at` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? | colonne inutilisable en silver, ou valeur supposée sans preuve | Client | À poser |  |
| Q-7e659f | auto | bronze.raw_maintenances.related_incident_id | 90 | maintenance_id=`1`, related_incident_id=`NULL` (checksum ac6044cd7ade…) | 1b607590-652b-41f9-8a9b-999e6c174e75 | `related_incident_id` : 90 valeur(s) manquante(s) (78.3 %). Quelle en est la cause (capteur muet, arrêt machine, perte de transmission, champ facultatif) ? Une absence est-elle normale dans certains cas ? Machine la plus touchée : MACH-13 (100.0 %). | imputation, exclusion ou valeur par défaut à décider en silver | Client | À poser |  |
| Q-f6951e | auto | bronze.raw_maintenances.created_at | 115 | colonne absente du fichier | 1b607590-652b-41f9-8a9b-999e6c174e75 | `created_at` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? | colonne inutilisable en silver, ou valeur supposée sans preuve | Client | À poser |  |
| Q-019a26 | auto | bronze.raw_maintenances.updated_at | 115 | colonne absente du fichier | 1b607590-652b-41f9-8a9b-999e6c174e75 | `updated_at` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? | colonne inutilisable en silver, ou valeur supposée sans preuve | Client | À poser |  |
| Q-6f9b75 | auto | bronze.raw_telemetry.machine_id, timestamp | 2686 | machine_id=`MACH-02`, timestamp=`2025-09-22 18:00:00` : 3 lignes | e3b0fb25-e98a-4495-8576-5be02f0483a0 | 1340 clé(s) (machine_id, timestamp) portent plusieurs lignes aux valeurs différentes (jusqu'à 3) : quelle ligne fait foi (correction, renvoi, double capteur) ? | dédoublonnage silver et agrégations faussés ; risque de garder la mauvaise mesure | Client | À poser |  |
| F-01 | fixe | bronze.raw_telemetry.temperature_c, pressure_bar, voltage_mean_v, rotation_mean_rpm | toutes |  | e3b0fb25-e98a-4495-8576-5be02f0483a0 | Les unités sont-elles celles suggérées par les noms (°C, bar, V, tr/min), pour toutes les machines et toute la période ? Les valeurs sont-elles des moyennes sur l'intervalle ou des mesures instantanées ? | seuils d'alerte et comparaisons entre machines faux si une unité diffère | Client | À poser |  |
| F-02 | fixe | bronze.raw_telemetry.timestamp | toutes |  | e3b0fb25-e98a-4495-8576-5be02f0483a0 | Dans quel fuseau horaire sont les horodatages de la télémétrie (sans fuseau dans le fichier) ? Le passage heure d'été / heure d'hiver est-il appliqué ? Le pas de mesure attendu est-il d'une heure ? | décalage des jointures avec les incidents et les maintenances (horodatées en UTC +00) | Client | À poser |  |
| F-03 | fixe | bronze.raw_telemetry.pieces_produced | toutes |  | e3b0fb25-e98a-4495-8576-5be02f0483a0 | `pieces_produced` est-il un compteur sur l'intervalle de mesure ou un cumul ? Peut-il être remis à zéro ? | production agrégée fausse (double comptage ou sous-comptage) | Client | À poser |  |
| F-04 | fixe | bronze.raw_incidents.date, time | toutes |  | 183340c1-6ec8-47c0-a1bd-26fdd0cb4d35 | Dans quel fuseau sont la date et l'heure des incidents ? L'heure est-elle celle de l'incident ou celle de la saisie ? | mauvais alignement des incidents avec la télémétrie précédant la panne | Client | À poser |  |
| F-05 | fixe | bronze.raw_incidents.severity | toutes |  | 183340c1-6ec8-47c0-a1bd-26fdd0cb4d35 | Quelle est l'échelle de `severity` (valeurs observées de 2 à 5) : la valeur 1 existe-t-elle, 5 est-il le plus grave, qui la fixe ? | classement des incidents et pondération des alertes erronés | Client | À poser |  |
| F-06 | fixe | bronze.raw_incidents.shift | toutes |  | 183340c1-6ec8-47c0-a1bd-26fdd0cb4d35 | Quelles sont les heures de début et de fin des équipes `matin`, `apres-midi`, `nuit` ? | impossible de contrôler la cohérence heure / équipe | Client | À poser |  |
| F-07 | fixe | bronze.raw_incidents.type_* | toutes |  | 183340c1-6ec8-47c0-a1bd-26fdd0cb4d35 | Un incident peut-il avoir plusieurs drapeaux `type_*` à 1 ? Un incident sans aucun type est-il valide ? | définition de l'étiquette (label) utilisée pour l'apprentissage | Client | À poser |  |
| F-08 | fixe | bronze.raw_incidents.comment | toutes |  | 183340c1-6ec8-47c0-a1bd-26fdd0cb4d35 | Le commentaire libre peut-il contenir des noms, badges ou autres données personnelles ? (RGPD : seuls `operator_name` et `operator_badge` sont pseudonymisés) | donnée personnelle conservée en clair en bronze | Client | À poser |  |
| F-09 | fixe | bronze.raw_maintenances.related_incident_id, maintenance_type | toutes |  | 1b607590-652b-41f9-8a9b-999e6c174e75 | Une maintenance `reactive` doit-elle toujours référencer un incident (`related_incident_id`) et une `proactive` jamais ? | règle de cohérence silver et lien maintenance ↔ incident | Client | À poser |  |
| F-10 | fixe | bronze.raw_maintenances.maintenance_at, duration_hours | toutes |  | 1b607590-652b-41f9-8a9b-999e6c174e75 | `maintenance_at` est-il le début ou la fin de l'intervention ? La machine est-elle arrêtée pendant `duration_hours` ? | interprétation des trous de télémétrie pendant les maintenances | Client | À poser |  |

## Questions du registre précédent non redétectées

Anomalies qui n'apparaissent plus dans ce lot (corrigées à la source ou règle de détection modifiée).

_(aucun)_

