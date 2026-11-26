
[README.md](https://github.com/user-attachments/files/35472641/README.md)


# Operation Shadow Merchant — Cyber Financial Crime Lab

![Status](https://img.shields.io/badge/Status-Completed%20Lab%20%2F%20Portfolio-2ea44f)
![Focus](https://img.shields.io/badge/Focus-AML%20%7C%20Fraud%20%7C%20Cyber--Correlation-b60205)
![Stack](https://img.shields.io/badge/Stack-ezrules%20%7C%20Wazuh%20%7C%20SQL%20%7C%20Python-0969da)
![Platform](https://img.shields.io/badge/Platform-Hyper--V-5c2d91)
![AI Governance](https://img.shields.io/badge/AI-Human--in--the--Loop-f59e0b)

<img width="2400" height="3000" alt="Operation_Shadow_Merchant_Visuel" src="https://github.com/user-attachments/assets/facdcbca-c48c-4164-be4c-38d4e13c9f84" />

> **De 3 alertes isolées à 1 réseau démantelé : l'IA propose, l'analyste décide.**

Projet pratique de **Cyber Financial Crime Investigation** simulant la détection d'un réseau de blanchiment d'argent (*Mule Network*) par la **corrélation entre alertes transactionnelles (AML / Fraude) et traces techniques d'authentification** (adresse IP, empreinte d'appareil, journaux d'événements).

![Vue d'ensemble du projet](docs/Operation_Shadow_Merchant_Visuel.png)

---

## 📑 Sommaire

1. [Contexte et problématique](#-contexte-et-problématique)
2. [Objectifs du projet](#-objectifs-du-projet)
3. [Architecture du laboratoire](#️-architecture-du-laboratoire)
4. [Scénario : Operation Shadow Merchant](#-scénario--operation-shadow-merchant)
5. [Jeu de données](#-jeu-de-données)
6. [Méthodologie détaillée](#️-méthodologie-détaillée)
7. [Résultats clés](#-résultats-clés)
8. [Gouvernance de l'IA](#-gouvernance-de-lia-human-in-the-loop)
9. [Indicateurs de performance](#-indicateurs-de-performance-opérationnels)
10. [Cadres de référence](#-cadres-de-référence)
11. [Structure du repository](#-structure-du-repository)
12. [Reproduire le laboratoire](#-reproduire-le-laboratoire)
13. [Compétences démontrées](#-compétences-démontrées)
14. [Limites et perspectives](#-limites-et-perspectives)
15. [Avertissement](#️-avertissement)
16. [Auteur](#-auteur)

---

## 🧭 Contexte et problématique

Les réseaux de blanchiment modernes exploitent la fragmentation des outils de surveillance. Vues séparément, trois alertes peuvent sembler sans lien :

| Vue « silo » | Ce que voit l'analyste | Risque |
| :--- | :--- | :--- |
| Surveillance des portefeuilles électroniques | Des opérations légèrement sous le seuil de vigilance | Classées comme faible risque |
| Surveillance des commerçants | Un pic d'encaissements nocturne | Traité comme anomalie commerciale |
| Surveillance des virements internationaux | Un virement SWIFT important vers une destination sensible | Traité comme dossier isolé |

**Problématique :** comment démontrer qu'il s'agit d'**un seul réseau piloté par un seul opérateur** ? La réponse tient dans la **corrélation entre la logique financière et la trace numérique**.

---

## 🎯 Objectifs du projet

Montrer comment une enquête financière moderne gagne en précision lorsqu'elle croise :

- **La logique transactionnelle (AML / Fraude)** : détection du fractionnement (*Structuring*), des flux atypiques et des corridors à risque.
- **La trace numérique (Cyber Telemetry)** : vérification des adresses IP, identifiants d'appareil et événements de connexion associés aux comptes impliqués.
- **L'analyse structurée et la gouvernance IA** : requêtes SQL, tableaux croisés dans Excel, assistance IA encadrée par validation humaine (*Human-in-the-Loop*) et préparation d'un rapport de déclaration d'opération suspecte (**SAR**).

---

## 🏗️ Architecture du laboratoire

Environnement virtualisé sous **Hyper-V** simulant un périmètre de surveillance financière et de corrélation technique.

| Composant | Rôle dans le projet | Adresse IP |
| :--- | :--- | :--- |
| **Ubuntu Server** | Moteur de règles transactionnelles (`ezrules`) et génération / traitement des données | `192.168.56.59` |
| **Rocky Linux** | Collecte et analyse des journaux techniques (`Wazuh`) pour la corrélation IP / authentification | `192.168.56.10` |
| **Windows 10** | Poste d'analyse (`SQLite`, `Excel`, navigation et documentation des preuves) | `192.168.56.61` |

```mermaid
flowchart LR
    A[Données simulées<br/>500 transactions] --> B[Ubuntu Server<br/>ezrules]
    B -->|Alertes A / B / C| D[Windows 10<br/>SQLite + Excel]
    C[Rocky Linux<br/>Wazuh<br/>Event ID 4624] -->|IP + Device| D
    D --> E[Triage IA<br/>Human-in-the-Loop]
    E --> F[Validation analyste]
    F --> G[Rapport SAR]
```

### Rôle de chaque couche

| Couche | Outil | Fonction dans une logique de cellule de renseignement financier |
| :--- | :--- | :--- |
| **1. Transaction Monitoring** | `ezrules` | Détection par règles : fractionnement, activité commerçant atypique, corridors internationaux à risque |
| **2. Digital Footprint & Telemetry** | `Wazuh` | Trace numérique des sessions : IP, appareil, événements d'authentification |
| **3. Quantitative & Link Analysis** | `SQLite` + `Excel` | Agrégations, détection d'infrastructure partagée, tableaux croisés |
| **4. AI Triage Co-Pilot** | `Python` + assistant IA | Première synthèse des signaux faibles, toujours soumise à validation humaine |
| **5. Case Management & SAR** | `GitHub` (Issues, documentation) | Suivi du dossier, chaîne de preuves, rapport de déclaration d'opération suspecte |

---

## 🚨 Scénario : *Operation Shadow Merchant*

Le scénario modélise un réseau coordonné, articulé autour de **trois signaux d'alerte** qui suivent les phases classiques du blanchiment (placement, empilement, intégration).

### Alerte A — Fractionnement (*Structuring*) · Placement
Plusieurs comptes de type *Wallet* réalisent des opérations répétées **juste sous le seuil de vigilance** (`8 500 – 9 999 MAD`). Le seuil simulé de 10 000 MAD est une hypothèse du laboratoire.

### Alerte B — Activité commerçant atypique · Empilement
Un commerçant (`M-8841`) enregistre des opérations `CASH-IN` élevées (`50 000 MAD`) en **plage horaire nocturne** (`02:00 – 04:00`), hors de toute activité commerciale normale.

### Alerte C — Flux international sensible · Intégration
Une entité professionnelle (`C-9012`) initie des virements `SWIFT` importants (`145 000 MAD`) avec un **score de risque KYC élevé** et une **destination sensible**.

### 🔍 Élément de corrélation clé (*Smoking Gun*)

Le croisement des transactions avec les journaux techniques met en évidence :

| Indicateur | Valeur |
| :--- | :--- |
| Adresse IP commune | `185.220.101.45` |
| Identifiant d'appareil commun | `FP-992A` |
| Comptes distincts liés | **7** |
| Conclusion | Pilotage centralisé du périmètre suspect |

> Pris isolément, chaque dossier paraît banal. Corrélés, ils révèlent **un seul opérateur** qui contrôle des comptes *Wallet*, un compte commerçant et un compte société.

---

## 🗃️ Jeu de données

Jeu de données simulé de **500 transactions** :

- **485 transactions normales** : comportement courant, horaires habituels, IP locales.
- **15 transactions liées au scénario suspect** : réparties entre les alertes A, B et C, associées à une IP et un appareil communs.

**Colonnes principales :**

| Colonne | Description |
| :--- | :--- |
| `tx_id` | Identifiant unique de la transaction |
| `timestamp` | Horodatage |
| `account_id` | Compte initiateur |
| `account_type` | Type de compte (`WALLET`, `MERCHANT`, `CORPORATE`…) |
| `counterparty_id` | Contrepartie |
| `merchant_id` | Identifiant commerçant |
| `amount_mad` | Montant en MAD |
| `currency` | Devise |
| `channel` | Canal (`WALLET`, `CASH-IN`, `SWIFT`…) |
| `country_code` | Pays de destination ou d'origine |
| `ip_address` | Adresse IP de la session |
| `device_id` | Empreinte de l'appareil |
| `kyc_risk_score` | Score de risque KYC |

---

## 🛠️ Méthodologie détaillée

### Étape 1 — Génération des données (`Python`)
Création du jeu de 500 transactions avec horodatage, comptes, montants, canaux, pays, IP, `device_id` et score KYC. Les 15 transactions suspectes sont construites pour représenter les trois alertes et partager la même infrastructure.

### Étape 2 — Détection par règles (`ezrules`)
Trois règles ciblent les typologies du scénario :

| Règle | Logique | Typologie |
| :--- | :--- | :--- |
| `RULE_AML_01_STRUCTURING` | Montant entre 8 500 et 9 999 MAD sur le canal `WALLET` | Fractionnement |
| `RULE_AML_02_DORMANT_MERCHANT_BURST` | Compte `MERCHANT` avec dépôt supérieur à 40 000 MAD entre 00:00 et 05:00 | Activité commerçant atypique |
| `RULE_AML_03_HIGH_RISK_CORRIDOR` | Canal `SWIFT` vers un pays à risque, ou montant supérieur à 100 000 MAD avec `kyc_risk_score` > 70 | Flux international sensible |

### Étape 3 — Analyse quantitative (`SQLite` et `Excel`)
Les données sont importées dans SQLite. Des requêtes d'agrégation (`GROUP BY`, `HAVING`) isolent les comportements répétés et les infrastructures partagées.

**Détection du fractionnement cumulé :**

```sql
SELECT
    account_id,
    DATE(timestamp)      AS tx_date,
    COUNT(tx_id)         AS tx_count,
    SUM(amount_mad)      AS total_structured_mad,
    AVG(amount_mad)      AS avg_tx_mad
FROM transactions
WHERE amount_mad BETWEEN 8500 AND 9999
  AND channel = 'WALLET'
GROUP BY account_id, DATE(timestamp)
HAVING COUNT(tx_id) >= 3
ORDER BY total_structured_mad DESC;
```

**Détection de l'infrastructure partagée (cœur de la corrélation) :**

```sql
SELECT
    ip_address,
    device_id,
    COUNT(DISTINCT account_id)          AS linked_accounts,
    GROUP_CONCAT(DISTINCT account_type) AS involved_roles,
    SUM(amount_mad)                     AS total_ring_volume_mad
FROM transactions
GROUP BY ip_address, device_id
HAVING COUNT(DISTINCT account_id) > 2;
```

**Pic nocturne sur commerçant :**

```sql
SELECT account_id, timestamp, amount_mad
FROM transactions
WHERE account_type = 'MERCHANT'
  AND amount_mad > 40000
  AND strftime('%H', timestamp) < '05'
ORDER BY timestamp;
```

**Synthèse Excel :** tableau croisé dynamique de la répartition du risque par canal (Wallet, Merchant, SWIFT) et par tranche horaire pour repérer les heures suspectes.

### Étape 4 — Corrélation technique (`Wazuh`)
Les journaux d'authentification (`Event ID 4624` et journaux associés) sont analysés pour établir la **chronologie** entre l'activité technique et l'activité financière : connexions réussies depuis `185.220.101.45` quelques minutes avant les opérations suspectes.

### Étape 5 — Triage assisté par IA (`Human-in-the-Loop`)
Un script Python (`ai_fiu_copilot.py`) transmet les alertes à un assistant IA avec un prompt structuré pour produire une première synthèse des signaux faibles (*Red Flags*) et un niveau de confiance. **Aucune conclusion n'est retenue sans validation manuelle** par l'analyste (voir section dédiée).

### Étape 6 — Documentation et SAR
Consolidation des preuves, chronologie des faits et rédaction d'un *Suspicious Activity Report* (**SAR**) structuré :
parties impliquées, chronologie, typologies observées, éléments de corrélation, base réglementaire.

---

## 📊 Résultats clés

| Élément | Résultat |
| :--- | :--- |
| Transactions analysées | **500** (485 normales, 15 suspectes) |
| Alertes déclenchées | **3** (A, B, C) |
| Comptes liés par la corrélation | **7** |
| Adresse IP commune | **1** (`185.220.101.45`) |
| Empreinte d'appareil commune | **1** (`FP-992A`) |
| Conclusion d'enquête | Réseau de mules piloté par **un seul opérateur** |

---

## 🤖 Gouvernance de l'IA (Human-in-the-Loop)

L'IA est utilisée comme **assistant de triage**, jamais comme décideur.

| Principe | Mise en œuvre |
| :--- | :--- |
| Périmètre limité | L'IA synthétise les alertes et propose des signaux faibles |
| Validation obligatoire | Chaque affirmation est vérifiée par l'analyste (requêtes SQL, journaux Wazuh) |
| Traçabilité | Les vérifications sont documentées avant toute conclusion |
| Contrôle des hallucinations | Toute information non retrouvée dans les données est écartée |
| Responsabilité | La décision finale et la rédaction du SAR restent humaines |

---

## 📈 Indicateurs de performance opérationnels

Indicateurs de suivi d'une cellule de surveillance, utilisables dans la synthèse Excel :

| Indicateur | Définition |
| :--- | :--- |
| **Alert-to-SAR Conversion Rate** | Alertes ayant abouti à un SAR ÷ alertes traitées |
| **False Positive Rate** | Alertes jugées non pertinentes ÷ alertes générées |
| **MTTD** (*Mean Time to Detect*) | Délai moyen entre l'événement et sa détection |
| **MTTR** (*Mean Time to Respond*) | Délai moyen entre la détection et la réponse (blocage, escalade) |

---

## 📚 Cadres de référence

| Domaine | Référentiel | Usage dans le projet |
| :--- | :--- | :--- |
| Lutte anti-blanchiment | **GAFI / FATF** (Recommandations 10, 11, 20) | Vigilance, conservation des données, déclaration d'opérations suspectes |
| Détection et surveillance | **NIST CSF** (DE.AE, DE.CM) | Analyse des événements anormaux et surveillance continue |
| Preuves numériques | **ISO/IEC 27037** | Bonnes pratiques d'identification et de préservation des preuves |
| Gouvernance IA | Principes de supervision humaine et de gestion du risque modèle | Cadre du triage assisté par IA |

---

## 📂 Structure du repository

```text
Operation-Shadow-Merchant/
├── data/          # Jeu de données CSV (500 transactions simulées)
├── scripts/       # Scripts Python (génération de données, triage IA)
├── rules/         # Règles de détection (ezrules / Wazuh)
├── sql_queries/   # Requêtes SQL d'analyse et de corrélation
├── reports/       # Synthèse exécutive et modèle de rapport SAR
├── evidence/      # Captures d'écran des résultats et preuves
├── docs/          # Visuels du projet
└── README.md
```

---

## 🚀 Reproduire le laboratoire

### Prérequis

- Hyper-V avec 3 machines virtuelles (Ubuntu Server, Rocky Linux, Windows 10) sur un réseau interne `192.168.56.0/24`
- Python 3.x avec `pandas`
- SQLite et Excel sur le poste d'analyse
- `ezrules` installé sur Ubuntu, agent / manager `Wazuh` sur Rocky Linux

### Étapes

```bash
# 1. Cloner le dépôt
git clone https://github.com/youssefghraba-eng/Operation-Shadow-Merchant.git
cd Operation-Shadow-Merchant

# 2. Générer le jeu de données (Ubuntu Server)
python3 scripts/generate_transactions.py

# 3. Importer dans SQLite (poste d'analyse)
sqlite3 shadow_merchant.db
.mode csv
.import data/hyper_sens_transactions_500.csv transactions

# 4. Exécuter les requêtes d'analyse
.read sql_queries/shared_infrastructure.sql

# 5. Lancer le triage IA assisté
python3 scripts/ai_fiu_copilot.py
```

Puis : charger les règles dans `ezrules`, injecter les journaux d'authentification dans `Wazuh`, et suivre la chronologie des connexions liées à l'IP suspecte.

---

## 🧠 Compétences démontrées

- **AML / Fraude** : typologies de fractionnement, activité commerçant atypique, corridors internationaux, scoring KYC
- **Investigation** : corrélation multi-sources, analyse de liens, chronologie des faits
- **Cybersécurité** : analyse de journaux d'authentification, Wazuh, Event ID 4624, indicateurs IP / appareil
- **Analyse de données** : Python, SQL (agrégations, `HAVING`), Excel (tableaux croisés)
- **Gouvernance IA** : triage assisté avec validation humaine systématique
- **Reporting** : synthèse exécutive et structuration d'un SAR

---

## 🔭 Limites et perspectives

**Limites**
- Données entièrement simulées : volumes et comportements restent simplifiés.
- Seuils de détection fixes, sans calibrage sur des données réelles.

**Perspectives**
- Ajout de règles de vélocité et de scoring comportemental.
- Enrichissement OSINT des IP (réputation, ASN, nœuds de sortie VPN / Tor).
- Visualisation du réseau de comptes sous forme de graphe de liens.
- Automatisation de l'alimentation Wazuh et du suivi des dossiers.

---

## ⚠️ Avertissement

Ce projet est un **laboratoire pédagogique et de portfolio**. Toutes les données (transactions, comptes, identifiants, adresses IP, empreintes d'appareil) sont **fictives**, générées pour la simulation. Aucune donnée réelle, aucune information client et aucun système d'un employeur ne sont utilisés ou reproduits.

---

## 👤 Auteur

**Youssef Ghraba** — Fraud Monitoring · Analyse de risques · AML / KYC · Cybersécurité

- GitHub : [github.com/youssefghraba-eng](https://github.com/youssefghraba-eng)
- LinkedIn : [linkedin.com/in/youssef-g-74b6b4213](https://www.linkedin.com/in/youssef-g-74b6b4213)
