# Registre des questions au métier — exécution du 2026-11-29 16:50:27

> Que ne pouvons-nous pas décider seuls ?

- **auto** : question issue d'une anomalie du portrait du bronze (ID stable d'une exécution à l'autre) ;
- **fixe** : question métier rédigée à la main dans le notebook (`FIXED_QUESTIONS`, IDs `F-…`) ;
- **contrat** : question ouverte du contrat de données silver (`FIXED_QUESTIONS`, IDs `C-…`).
- Statuts : À poser, Posée, Répondue, Sans objet. Les colonnes **statut**, **personne à solliciter** et **réponse** se complètent dans ce fichier : elles sont reprises (par ID) à la prochaine génération.
- Registre précédent repris : [artifacts/ingestion/bronze/20261127/registre_questions_metier_163822.md](../20261127/registre_questions_metier_163822.md)

## Synthèse

| statut | questions |
| --- | --- |
| À poser | 27 |
| Posée | 0 |
| Répondue | 0 |
| Sans objet | 0 |

## Questions

| ID | origine | table / colonne | lignes concernées | exemple source | batch_id | question | impact possible | personne à solliciter | statut | réponse |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Q-01d8fc | auto | bronze.raw_telemetry.temperature_c | 894 | machine_id=`MACH-01`, timestamp=`2025-06-07 17:00:00`, temperature_c=`""` (checksum 1b6bf4abb20c…) | cc96436f-9d0c-433e-b3ab-bef3106091b5 | `temperature_c` : 894 valeur(s) manquante(s) (0.7 %). Quelle en est la cause (capteur muet, arrêt machine, perte de transmission, champ facultatif) ? Une absence est-elle normale dans certains cas ? Machine la plus touchée : MACH-11 (1.2 %). | imputation, exclusion ou valeur par défaut à décider en silver | Client | À poser |  |
| Q-8f3ea6 | auto | bronze.raw_telemetry.pressure_bar | 995 | machine_id=`MACH-01`, timestamp=`2025-06-19 22:00:00`, pressure_bar=`""` (checksum 42432459ba09…) | cc96436f-9d0c-433e-b3ab-bef3106091b5 | `pressure_bar` : 995 valeur(s) manquante(s) (0.7 %). Quelle en est la cause (capteur muet, arrêt machine, perte de transmission, champ facultatif) ? Une absence est-elle normale dans certains cas ? Machine la plus touchée : MACH-09 (1.3 %). | imputation, exclusion ou valeur par défaut à décider en silver | Client | À poser |  |
| Q-c88669 | auto | bronze.raw_telemetry.rotation_mean_rpm | 958 | machine_id=`MACH-01`, timestamp=`2025-06-05 11:00:00`, rotation_mean_rpm=`""` (checksum 87412bd36263…) | cc96436f-9d0c-433e-b3ab-bef3106091b5 | `rotation_mean_rpm` : 958 valeur(s) manquante(s) (0.7 %). Quelle en est la cause (capteur muet, arrêt machine, perte de transmission, champ facultatif) ? Une absence est-elle normale dans certains cas ? Machine la plus touchée : MACH-04 (1.2 %). | imputation, exclusion ou valeur par défaut à décider en silver | Client | À poser |  |
| Q-03a50d | auto | bronze.raw_machines.is_active | 15 | colonne absente du fichier | beb69721-298a-4a2d-955e-ce8c238bf239 | `is_active` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? | colonne inutilisable en silver, ou valeur supposée sans preuve | Client | À poser |  |
| Q-77becf | auto | bronze.raw_machines.created_at | 15 | colonne absente du fichier | beb69721-298a-4a2d-955e-ce8c238bf239 | `created_at` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? | colonne inutilisable en silver, ou valeur supposée sans preuve | Client | À poser |  |
| Q-e3c702 | auto | bronze.raw_machines.updated_at | 15 | colonne absente du fichier | beb69721-298a-4a2d-955e-ce8c238bf239 | `updated_at` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? | colonne inutilisable en silver, ou valeur supposée sans preuve | Client | À poser |  |
| Q-7e659f | auto | bronze.raw_maintenances.related_incident_id | 90 | maintenance_id=`1`, related_incident_id=`NULL` (checksum ac6044cd7ade…) | 2ed4bcf8-c1d4-4c36-8e63-78d1a2e7b12a | `related_incident_id` : 90 valeur(s) manquante(s) (78.3 %). Quelle en est la cause (capteur muet, arrêt machine, perte de transmission, champ facultatif) ? Une absence est-elle normale dans certains cas ? Machine la plus touchée : MACH-13 (100.0 %). | imputation, exclusion ou valeur par défaut à décider en silver | Client | À poser |  |
| Q-f6951e | auto | bronze.raw_maintenances.created_at | 115 | colonne absente du fichier | 2ed4bcf8-c1d4-4c36-8e63-78d1a2e7b12a | `created_at` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? | colonne inutilisable en silver, ou valeur supposée sans preuve | Client | À poser |  |
| Q-019a26 | auto | bronze.raw_maintenances.updated_at | 115 | colonne absente du fichier | 2ed4bcf8-c1d4-4c36-8e63-78d1a2e7b12a | `updated_at` est déclarée (DDL / fiche d'identité) mais n'est pas fournie par `machine.sql.txt` : le client peut-il la fournir, ou faut-il appliquer une valeur par défaut (DEFAULT du DDL) ? | colonne inutilisable en silver, ou valeur supposée sans preuve | Client | À poser |  |
| Q-6f9b75 | auto | bronze.raw_telemetry.machine_id, timestamp | 2686 | machine_id=`MACH-02`, timestamp=`2025-09-22 18:00:00` : 3 lignes | cc96436f-9d0c-433e-b3ab-bef3106091b5 | 1340 clé(s) (machine_id, timestamp) portent plusieurs lignes aux valeurs différentes (jusqu'à 3) : quelle ligne fait foi (correction, renvoi, double capteur) ? | dédoublonnage silver et agrégations faussés ; risque de garder la mauvaise mesure | Client | À poser |  |
| F-01 | fixe | bronze.raw_telemetry.temperature_c, pressure_bar, voltage_mean_v, rotation_mean_rpm | toutes |  | cc96436f-9d0c-433e-b3ab-bef3106091b5 | Les unités sont-elles celles suggérées par les noms (°C, bar, V, tr/min), pour toutes les machines et toute la période ? Les valeurs sont-elles des moyennes sur l'intervalle ou des mesures instantanées ? | seuils d'alerte et comparaisons entre machines faux si une unité diffère | Client | À poser |  |
| F-02 | fixe | bronze.raw_telemetry.timestamp | toutes |  | cc96436f-9d0c-433e-b3ab-bef3106091b5 | Dans quel fuseau horaire sont les horodatages de la télémétrie (sans fuseau dans le fichier) ? Le passage heure d'été / heure d'hiver est-il appliqué ? Le pas de mesure attendu est-il d'une heure ? | décalage des jointures avec les incidents et les maintenances (horodatées en UTC +00) | Client | À poser |  |
| F-03 | fixe | bronze.raw_telemetry.pieces_produced | toutes |  | cc96436f-9d0c-433e-b3ab-bef3106091b5 | `pieces_produced` est-il un compteur sur l'intervalle de mesure ou un cumul ? Peut-il être remis à zéro ? | production agrégée fausse (double comptage ou sous-comptage) | Client | À poser |  |
| F-04 | fixe | bronze.raw_incidents.date, time | toutes |  | 6874f1d3-1786-43fb-bd20-ce52a79be364 | Dans quel fuseau sont la date et l'heure des incidents ? L'heure est-elle celle de l'incident ou celle de la saisie ? | mauvais alignement des incidents avec la télémétrie précédant la panne | Client | À poser |  |
| F-05 | fixe | bronze.raw_incidents.severity | toutes |  | 6874f1d3-1786-43fb-bd20-ce52a79be364 | Quelle est l'échelle de `severity` (valeurs observées de 2 à 5) : la valeur 1 existe-t-elle, 5 est-il le plus grave, qui la fixe ? | classement des incidents et pondération des alertes erronés | Client | À poser |  |
| F-06 | fixe | bronze.raw_incidents.shift | toutes |  | 6874f1d3-1786-43fb-bd20-ce52a79be364 | Quelles sont les heures de début et de fin des équipes `matin`, `apres-midi`, `nuit` ? | impossible de contrôler la cohérence heure / équipe | Client | À poser |  |
| F-07 | fixe | bronze.raw_incidents.type_* | toutes |  | 6874f1d3-1786-43fb-bd20-ce52a79be364 | Un incident peut-il avoir plusieurs drapeaux `type_*` à 1 ? Un incident sans aucun type est-il valide ? | définition de l'étiquette (label) utilisée pour l'apprentissage | Client | À poser |  |
| F-08 | fixe | bronze.raw_incidents.comment | toutes |  | 6874f1d3-1786-43fb-bd20-ce52a79be364 | Le commentaire libre peut-il contenir des noms, badges ou autres données personnelles ? (RGPD : seuls `operator_name` et `operator_badge` sont pseudonymisés) | donnée personnelle conservée en clair en bronze | Client | À poser |  |
| F-09 | fixe | bronze.raw_maintenances.related_incident_id, maintenance_type | toutes |  | 2ed4bcf8-c1d4-4c36-8e63-78d1a2e7b12a | Une maintenance `reactive` doit-elle toujours référencer un incident (`related_incident_id`) et une `proactive` jamais ? | règle de cohérence silver et lien maintenance ↔ incident | Client | À poser |  |
| F-10 | fixe | bronze.raw_maintenances.maintenance_at, duration_hours | toutes |  | 2ed4bcf8-c1d4-4c36-8e63-78d1a2e7b12a | `maintenance_at` est-il le début ou la fin de l'intervention ? La machine est-elle arrêtée pendant `duration_hours` ? | interprétation des trous de télémétrie pendant les maintenances | Client | À poser |  |
| C-01 | contrat | bronze.raw_telemetry.pieces_produced, raw_machines.max_hourly_capacity_pieces | toutes |  | cc96436f-9d0c-433e-b3ab-bef3106091b5 | Environ 27 % des relevés dépassent `max_hourly_capacity_pieces` de leur machine (jusqu'à 114 pièces pour une capacité de 47 à 89) : la capacité est-elle nominale et dépassable ? `pieces_produced` couvre-t-il plus d'une heure ? Une des deux valeurs est-elle fausse ? | contrôle de plausibilité de la production impossible | Client | À poser |  |
| C-02 | contrat | bronze.raw_telemetry.temperature_c, rotation_mean_rpm | toutes |  | cc96436f-9d0c-433e-b3ab-bef3106091b5 | Des valeurs s'accumulent exactement à 80.0 / 32.0 °C et 1900.0 / 1100.0 tr/min : sont-ce les limites de mesure des capteurs (valeur réelle au-delà inconnue) ? | valeurs extrêmes faussées pour les alertes et l'apprentissage | Client | À poser |  |
| C-03 | contrat | bronze.raw_telemetry.pieces_produced | toutes |  | cc96436f-9d0c-433e-b3ab-bef3106091b5 | Les relevés à `pieces_produced = 0` signifient-ils une production nulle réelle (machine arrêtée) ou une convention d'absence ? | taux de production et détection d'arrêts faussés | Client | À poser |  |
| C-04 | contrat | bronze.raw_incidents.operator_badge, operator_name | toutes |  | 6874f1d3-1786-43fb-bd20-ce52a79be364 | Il y a moins de badges distincts que de noms d'opérateurs : un badge peut-il être partagé ou réattribué ? Quelle colonne identifie l'opérateur ? | analyses par opérateur erronées | Client | À poser |  |
| C-05 | contrat | bronze.raw_telemetry.timestamp | toutes |  | cc96436f-9d0c-433e-b3ab-bef3106091b5 | `timestamp` est-il le début ou la fin de l'heure agrégée ? Est-il exprimé en UTC ? | décalage d'une heure possible dans les jointures temporelles | Client | À poser |  |
| C-06 | contrat | bronze.raw_telemetry.toutes les colonnes | toutes |  | cc96436f-9d0c-433e-b3ab-bef3106091b5 | Les sources peuvent-elles contenir `NA`, `null`, `-`, `0` ou un autre texte pour dire « absent » ? Lesquels, et pour quelles colonnes ? | absences prises pour des valeurs réelles (ou l'inverse) | Client | À poser |  |
| C-07 | contrat | bronze.raw_maintenances.action_type, maintenance_type | toutes |  | 2ed4bcf8-c1d4-4c36-8e63-78d1a2e7b12a | `action_type` est-il toujours déduit de `maintenance_type` (changement_programme ↔ proactive, changement_suite_panne ↔ reactive) ? | redondance ou incohérence non détectée entre les deux colonnes | Client | À poser |  |

## Questions du registre précédent non redétectées

Anomalies qui n'apparaissent plus dans ce lot (corrigées à la source ou règle de détection modifiée).

_(aucun)_

## Graphiques de télémétrie par machine

Une image par machine, lot télémétrie `cc96436f` du 2025-06-01 au 2026-06-08, incidents du lot `6874f1d3`.

- **Trait bleu** : moyenne journalière ; **bande** : minimum et maximum de la journée ; jours sans relevé : courbe interrompue.
- **Traits rouges** : un par incident de la machine, placé à sa `date` + `time` telles que saisies (fuseau non confirmé, voir F-02 et F-04). Survoler un trait dans le SVG ouvert seul affiche l'incident.
- Valeurs converties depuis le texte bronze ; une valeur absente ou non numérique n'est pas tracée.
- Questions que ces graphiques aident à poser : F-01, F-02, F-04, C-02 (unités, fuseaux, plafonds de mesure à 80 / 32 °C et 1 900 / 1 100 tr/min).

| machine | relevés | jours | incidents | valeurs non tracées | fichier |
| --- | --- | --- | --- | --- | --- |
| [MACH-01](#mach-01) | 9033 | 373 | 130 | Température 44, Rotation 77, Pression 66 | [SVG](graphiques_165027/telemetrie_MACH-01.svg) |
| [MACH-02](#mach-02) | 9042 | 373 | 31 | Température 75, Rotation 53, Pression 43 | [SVG](graphiques_165027/telemetrie_MACH-02.svg) |
| [MACH-03](#mach-03) | 9054 | 373 | 200 | Température 55, Rotation 80, Pression 52 | [SVG](graphiques_165027/telemetrie_MACH-03.svg) |
| [MACH-04](#mach-04) | 9042 | 373 | 41 | Température 49, Rotation 105, Pression 53 | [SVG](graphiques_165027/telemetrie_MACH-04.svg) |
| [MACH-05](#mach-05) | 9033 | 373 | 70 | Température 62, Rotation 54, Pression 56 | [SVG](graphiques_165027/telemetrie_MACH-05.svg) |
| [MACH-06](#mach-06) | 9049 | 373 | 69 | Température 43, Rotation 71, Pression 72 | [SVG](graphiques_165027/telemetrie_MACH-06.svg) |
| [MACH-07](#mach-07) | 9034 | 373 | 35 | Température 51, Rotation 63, Pression 92 | [SVG](graphiques_165027/telemetrie_MACH-07.svg) |
| [MACH-08](#mach-08) | 9053 | 373 | 74 | Température 76, Rotation 69, Pression 29 | [SVG](graphiques_165027/telemetrie_MACH-08.svg) |
| [MACH-09](#mach-09) | 9048 | 373 | 78 | Température 65, Rotation 39, Pression 114 | [SVG](graphiques_165027/telemetrie_MACH-09.svg) |
| [MACH-10](#mach-10) | 9043 | 373 | 78 | Température 25, Rotation 99, Pression 85 | [SVG](graphiques_165027/telemetrie_MACH-10.svg) |
| [MACH-11](#mach-11) | 9040 | 373 | 51 | Température 110, Rotation 39, Pression 56 | [SVG](graphiques_165027/telemetrie_MACH-11.svg) |
| [MACH-12](#mach-12) | 9031 | 373 | 57 | Température 58, Rotation 34, Pression 58 | [SVG](graphiques_165027/telemetrie_MACH-12.svg) |
| [MACH-13](#mach-13) | 9043 | 373 | 194 | Température 61, Rotation 37, Pression 109 | [SVG](graphiques_165027/telemetrie_MACH-13.svg) |
| [MACH-14](#mach-14) | 9044 | 373 | 74 | Température 57, Rotation 53, Pression 53 | [SVG](graphiques_165027/telemetrie_MACH-14.svg) |
| [MACH-15](#mach-15) | 9037 | 373 | 63 | Température 63, Rotation 85, Pression 57 | [SVG](graphiques_165027/telemetrie_MACH-15.svg) |

### MACH-01

![Télémétrie MACH-01](graphiques_165027/telemetrie_MACH-01.svg)

### MACH-02

![Télémétrie MACH-02](graphiques_165027/telemetrie_MACH-02.svg)

### MACH-03

![Télémétrie MACH-03](graphiques_165027/telemetrie_MACH-03.svg)

### MACH-04

![Télémétrie MACH-04](graphiques_165027/telemetrie_MACH-04.svg)

### MACH-05

![Télémétrie MACH-05](graphiques_165027/telemetrie_MACH-05.svg)

### MACH-06

![Télémétrie MACH-06](graphiques_165027/telemetrie_MACH-06.svg)

### MACH-07

![Télémétrie MACH-07](graphiques_165027/telemetrie_MACH-07.svg)

### MACH-08

![Télémétrie MACH-08](graphiques_165027/telemetrie_MACH-08.svg)

### MACH-09

![Télémétrie MACH-09](graphiques_165027/telemetrie_MACH-09.svg)

### MACH-10

![Télémétrie MACH-10](graphiques_165027/telemetrie_MACH-10.svg)

### MACH-11

![Télémétrie MACH-11](graphiques_165027/telemetrie_MACH-11.svg)

### MACH-12

![Télémétrie MACH-12](graphiques_165027/telemetrie_MACH-12.svg)

### MACH-13

![Télémétrie MACH-13](graphiques_165027/telemetrie_MACH-13.svg)

### MACH-14

![Télémétrie MACH-14](graphiques_165027/telemetrie_MACH-14.svg)

### MACH-15

![Télémétrie MACH-15](graphiques_165027/telemetrie_MACH-15.svg)

