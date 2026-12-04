# Rapport Helix Pay — analyse Actifs, Menaces, Vulnérabilités

2026-10-31 · Nissrine

## 1 · Résumé exécutif

Helix Pay possède 28 actifs, dont 10 absents de la CMDB ; trois portes d'administration sont ouvertes sur Internet et une attaque par force brute est déjà en cours. **Recommandation phare : fermer ces accès cette semaine et corriger Log4Shell sous 48 h.**

| # | Risque principal | Niveau |
|---|---|---|
| 1 | Rançongiciel via les accès exposés (RDP, Jenkins ci-old, SSH du bastion) | Critique |
| 2 | Log4Shell dans le service de paiement (CVSS 10, CISA KEV) | Critique |
| 3 | Prise de contrôle des identités (29 % sans MFA, 14 Domain Admins) | Élevée |

La version d'une page pour la CTO est le one-pager joint.

## 2 · Méthodologie

Nous sommes partis des 5 sources du dossier de cas, puis nous avons scoré chaque actif et vérifié chaque faille avec les ressources du cours.

1. **Inventaire** : la CMDB (source A) comparée au scan externe (B), au scan interne (C), au cloud et aux identités (D) et aux logs (E). Tout élément absent de la CMDB devient un actif caché (H01 à H10). Chaque actif reçoit une des 8 familles du cours.
2. **Criticité** : une note de 1 à 4 en Confidentialité, Intégrité et Disponibilité ; criticité = la plus haute des trois.
3. **Exposition** : 1 isolé (réseau admin), 2 interne, 3 externe indirect, 4 directement sur Internet.
4. **Priorité** = criticité × exposition. Bandes : 1-3 Faible, 4-6 Moyenne, 8-9 Élevée, 12-16 Critique. Les actifs Tier 0 (DC, synchro Entra, Entra ID) sont toujours au moins Élevés.
5. **Menaces** : profils d'acteurs (slides 17-18 S3) et techniques MITRE ATT&CK, chacune reliée à un actif et à une preuve du dossier.
6. **Vulnérabilités** : CVE, CWE et vecteur CVSS 3.1 vérifiés sur NVD, statut vérifié dans le catalogue CISA KEV ; priorité suggérée par l'IA comparée à notre priorité validée.
7. **Usage de l'IA** : assistant uniquement ; chaque proposition a été vérifiée et tracée dans le Journal de validation IA.

## 3 · Paysage des actifs

- **Helix Pay possède 28 actifs, mais la CMDB n'en connaissait que 18** : 10 actifs cachés trouvés dans les scans, le cloud et les logs (bastion, ci-old, staging-api, RDP 198.51.100.52, buckets S3, dev-sandbox-93…).
- **Les actifs de plus haute priorité sont exposés sur Internet** : API-GW, VPN-01, Entra ID, et les actifs cachés RDP, Jenkins ci-old et bastion SSH (exposition 4, bande Critique), car ce sont des portes d'entrée directes.
- **Les actifs Tier 0 contrôlent tout** : DC-01, DC-02, ENTRA-SYNC-01 et Entra ID gèrent toutes les identités ; une seule compromission donne le contrôle de l'AD et du cloud.

**Actifs de plus haute priorité (extrait de l'Inventaire) :**

| Actif | Famille | Criticité × Exposition | Priorité |
|---|---|---|---|
| D02 API-GW | APIs | 4 × 4 = 16 | Critique |
| D03 VPN-01 | Infrastructure | 4 × 4 = 16 | Critique |
| D15 Tenant Entra ID (Tier 0) | Identités | 4 × 4 = 16 | Critique |
| H02 ci-old (Jenkins) | Applications | 4 × 4 = 16 | Critique |
| H04 RDP 198.51.100.52 | Infrastructure | 4 × 4 = 16 | Critique |
| H01 Bastion SSH | Services | 4 × 4 = 16 | Critique |
| D14 Compte AWS prod (Tier 0) | Infrastructure | 4 × 3 = 12 | Critique |
| D08 DC-01 (Tier 0) | Identités | 4 × 2 = 8 | Élevée |

**Exposition (scan externe) :** 6 services attendus sur Internet (www, api, vpn, mail) et 4 inattendus : SSH du bastion, Jenkins ci-old (8080), staging-api et RDP (3389). Ces 4 « murs » ouverts sont aussi des actifs absents de la CMDB.

## 4 · Paysage des menaces

Deux acteurs sont les plus réalistes : un groupe cybercriminel qui entre vite par les portes exposées, et un APT qui passe par les tiers et les identités.

| ID | Acteur | Motivation | Cibles | Techniques ATT&CK | Preuve |
|---|---|---|---|---|---|
| TA-1 | Groupe cybercriminel (ex. LockBit) | Argent : rançon, fraude | H04, H02, H01, D04, D17, D12, D13 | T1566 Phishing, T1190, T1110 Force brute, T1486 Données chiffrées | RDP et Jenkins exposés (B), force brute dans auth.log (E), slide 18 S3 |
| TA-2 | APT (ex. APT28/APT29) | Espionnage, accès long terme | D16, D18, H10, D14, D08 | T1199 Relation de confiance, T1190 (log4j), T1098 Manipulation de compte | log4j 2.14.1, 14 Domain Admins, tiers (D), brief fintech slide 20 S3 |
| TA-3 | Interne / compte détourné | Variable | H06, D07, D11, D05 | T1078 Comptes valides, T1070 Suppression d'indicateurs, T1068 | svc-backup depuis 10.10.20.77 (E) |
| TA-4 | Hacktiviste | Idéologie | D01, D02 | T1190 (défacement), DDoS sur l'API | slide 18 S3 |

**Comment ils bougeraient :** reconnaissance des sous-domaines oubliés (T1596) → entrée par RDP, Jenkins ou phishing → persistance par un compte admin de plus (T1098) → mouvement latéral en SMB/RDP (T1021) → effacement des logs (T1070) → chiffrement de FS-01, BKP-01 et ESX-01 (T1486).

## 5 · Surface d'attaque & dépendances

Quelques actifs partagés portent presque tout : si l'un tombe, beaucoup d'autres tombent avec lui.

**Chaîne de paiement :** marchand → API-GW → payments-svc → ledger-svc → RDS ledger. Une faille log4j dans payments-svc expose le ledger, les secrets des pods et permet un mouvement latéral dans le cluster.

| Actif | Rayon d'explosion si compromis |
|---|---|
| DC-01 / DC-02 | Contrôle de toutes les identités (Tier 0) |
| ENTRA-SYNC-01 | Compromission de l'AD sur site et du cloud |
| ESX-01 | Toutes les VM du datacenter arrêtées ou chiffrées d'un coup |
| BKP-01 | Plus de reprise possible après un rançongiciel |
| Tenant Entra ID | Accès à M365, AWS SSO, HRCloud |

**Faiblesses de design (STRIDE) :**

- **Spoofing** : 29 % de comptes sans MFA, force brute sur le SSH du bastion et le RDP.
- **Tampering** : un point d'appui log4j peut modifier les enregistrements du ledger ; sauvegardes modifiables.
- **Repudiation** : effacement possible des logs (événement 1102) sans copie protégée.
- **Information Disclosure** : bucket helix-statements-prod sans blocage d'accès public ; Jenkins exposé avec ses secrets.
- **Denial of Service** : panne d'ESX-01 ou du lien CardNet = arrêt des paiements.
- **Elevation of Privilege** : règles sudo vim/find sur APP-01, 14 Domain Admins, iDRAC.

## 6 · Risques priorisés (matrice TAV)

Score de risque = vraisemblance × impact (1 à 4 chacun) ; tri du plus grave au moins grave.

| Actif | Acteur | Vulnérabilité | V × I | Priorité |
|---|---|---|---|---|
| D14 | TA-2 / TA-1 | CVE-2021-44228 Log4Shell (CVSS 10, KEV) | 4 × 4 = 16 | Critique |
| H04 | TA-1 | RDP exposé (CWE-307) | 4 × 4 = 16 | Critique |
| H02 | TA-1 | Jenkins exposé (CWE-306) | 4 × 4 = 16 | Critique |
| H01 | TA-1 | Force brute SSH en cours (CWE-307) | 4 × 3 = 12 | Critique |
| D15 | TA-1 | MFA 71 % (CWE-308) | 3 × 4 = 12 | Critique |
| H06 | TA-3 | svc-backup depuis un hôte inconnu | 3 × 4 = 12 | Critique |
| D13 | TA-1 | CVE-2021-21974 ESXi (à retester, pas dans KEV) | 2 × 4 = 8 | Élevée |
| H08 | TA-1 | Bucket S3 sans blocage public (CWE-284) | 2 × 4 = 8 | Élevée |
| D05 | TA-3 | CVE-2021-4034 PwnKit (KEV, accès local requis) | 2 × 4 = 8 | Élevée |
| D16 | TA-2 | Tiers de confiance (T1199) | 2 × 3 = 6 | Moyenne |
| D01 | TA-4 | nginx 1.18.0 (CVE-2021-23017, à retester) | 2 × 2 = 4 | Moyenne |
| H01 | — | CVE-2024-6387 regreSSHion | faux positif | Faible |

regreSSHion est un faux positif : le bastion tourne en OpenSSH 8.2p1, hors de la plage vulnérable.

## 7 · Recommandations

Chaque action vise un actif précis et s'appuie sur une preuve du dossier ; responsables et échéances sont nos propositions.

| Rang | Actif | Action | Preuve | Responsable | Échéance |
|---|---|---|---|---|---|
| 1 | D14 | Mettre à jour log4j dans payments-svc et redéployer | SBOM : log4j-core 2.14.1 | Équipe Cloud / Paiements | 48 h |
| 2 | H04 | Fermer RDP 3389 sur Internet ; accès par VPN + MFA | Scan externe : 3389 ouvert | Équipe Réseau | 48 h |
| 3 | H02 | Retirer ci-old d'Internet, changer tous les secrets du pipeline | Scan externe : Jenkins 8080 | Équipe Dev | 1 semaine |
| 4 | H01 | Liste blanche d'IP + clés SSH + MFA ; bloquer 203.0.113.45 | auth.log : force brute | Équipe Réseau | 1 semaine |
| 5 | H06 | Enquêter sur 10.10.20.77, changer le mot de passe de svc-backup | Log 4624 à 02:40 | Équipe SOC | Immédiat |
| 6 | D15 | MFA à 100 %, d'abord les 6 Global Admins | Couverture MFA 71 % | Équipe IAM | 2 semaines |
| 7 | H08 | Activer le blocage d'accès public sur les 3 buckets S3 | NoSuchPublicAccessBlockConfiguration | Équipe Cloud | 1 semaine |
| 8 | D13 | Vérifier le build ESXi, patcher, interface sur VLAN admin | ESXi 7.0, build inconnu | Équipe Infra | 2 semaines |
| 9 | D05 | Patcher polkit, retirer vim et find des règles sudo | pkexec SUID, sudo -l | Équipe Paiements | 2 semaines |
| 10 | D08 | Réduire les 14 Domain Admins, comptes admin séparés | AD : 14 Domain Admins | Équipe IAM | 1 mois |
| 11 | H09 | Supprimer dev-sandbox-93 ; tags propriétaire et expiration obligatoires | ns dev-sandbox-93 (6 j) | Équipe Cloud | 1 semaine |

En continu : mettre à jour la CMDB avec les 10 actifs cachés.

## Sources

Classeur TAV (Inventaire, Exposition, Dépendances, Acteurs, Cartographie ATT&CK, STRIDE, Vulnérabilités, Plan de remédiation, Matrice TAV) · Dossier de cas Helix Pay (entreprise fictive) · [NVD](https://nvd.nist.gov) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [MITRE ATT&CK](https://attack.mitre.org)
