# Helix Pay — analyse Actifs, Menaces, Vulnérabilités (TAV)

Projet fil rouge du cours **« Ressources, Menaces et Vulnérabilités »** — MSc 2 Management de la cybersécurité, ECE.
Auteure : **Nissrine Jabal**.

> Helix Pay est une **entreprise fictive** (dossier de cas pédagogique). Toutes les adresses IP, comptes et systèmes cités sont fictifs.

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

## Références

- [NVD](https://nvd.nist.gov)
- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [MITRE ATT&CK](https://attack.mitre.org)
