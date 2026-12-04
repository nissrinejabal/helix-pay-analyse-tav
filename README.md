> **TL;DR** — Asset–threat–vulnerability assessment of a fictitious payment company: 28 assets (10 missing from the CMDB), threat actors mapped to MITRE ATT&CK, CVEs checked against NVD and CISA KEV, and a prioritised remediation plan.

# Helix Pay — analyse Actifs, Menaces, Vulnérabilités (TAV)

Projet fil rouge du cours **« Ressources, Menaces et Vulnérabilités »** — MSc 2 Management de la cybersécurité, ECE.
Auteure : **Nissrine Jabal**.

> Helix Pay est une **entreprise fictive** (dossier de cas pédagogique). Toutes les adresses IP, comptes et systèmes cités sont fictifs.

## Contexte

Helix Pay est une fintech fictive de paiement (dossier de cas du cours RMV).

## Objectif

Recenser les actifs, les menaces et les vulnérabilités, puis prioriser les risques et les actions de correction.

## Contenu

| Fichier | Description |
|---|---|
| [`RAPPORT.md`](RAPPORT.md) | Rapport complet : résumé exécutif, méthodologie, actifs, menaces, surface d'attaque, matrice TAV et recommandations |

## En bref

- **28 actifs**, dont **10 absents de la CMDB** (actifs cachés H01 à H10).
- **3 portes d'administration ouvertes sur Internet** (RDP, Jenkins ci-old, SSH du bastion) et une force brute déjà en cours.
- **Recommandation phare : fermer ces accès cette semaine et corriger Log4Shell sous 48 h.**

## Méthode

1. Inventaire croisé (CMDB, scans externe et interne, cloud et identités, logs)
2. Criticité CIA (1 à 4) × exposition (1 à 4) → priorité
3. Profils d'acteurs et techniques MITRE ATT&CK
4. Analyse STRIDE et dépendances (rayon d'explosion)
5. Vulnérabilités vérifiées sur NVD et CISA KEV
6. Plan de remédiation priorisé (responsable, échéance)

L'IA a été utilisée comme assistant uniquement ; chaque proposition a été vérifiée.

## Livrables

- [Rapport complet](RAPPORT.md)
- [One-pager pour la CTO (PDF)](onepager-HelixPay.pdf)
- [Classeur TAV (Excel)](TAV_Workbook.xlsx)

## Ce que j'ai appris

- Un inventaire d'actifs fiable est la base de toute analyse de risque (10 actifs absents de la CMDB).
- Relier les acteurs de la menace à MITRE ATT&CK et vérifier les CVE dans NVD et CISA KEV.
- Prioriser les corrections selon l'exploitabilité réelle, et pas seulement selon le score CVSS.

## Références

- [NVD](https://nvd.nist.gov)
- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [MITRE ATT&CK](https://attack.mitre.org)
