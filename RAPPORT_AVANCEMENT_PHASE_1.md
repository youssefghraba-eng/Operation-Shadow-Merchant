
# 📋 Rapport d'avancement — Phase 1

## Operation Shadow Merchant · Infrastructure, données et règles de détection ezrules

![Phase](https://img.shields.io/badge/Phase-1%20%2F%20Moteur%20de%20r%C3%A8gles-0969da)
![Statut](https://img.shields.io/badge/Statut-En%20cours-f59e0b)
![Moteur](https://img.shields.io/badge/Moteur-ezrules%20(Docker)-2ea44f)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-b60205)

| | |
| :--- | :--- |
| **Projet** | Operation Shadow Merchant — Cyber Financial Crime Lab |
| **Auteur** | Youssef Ghraba |
| **Période** | Fin novembre 2026 |
| **Statut** | 🔄 En cours — moteur de règles prêt, envoi des 500 transactions à venir |
| **Prochaine étape** | Passer les 500 transactions du fichier CSV dans ezrules |

---

## 📑 Sommaire

1. [Résumé](#1--résumé)
2. [Tableau d'avancement](#2--tableau-davancement)
3. [Infrastructure du laboratoire](#3--infrastructure-du-laboratoire)
4. [Structure du projet et environnement](#4--structure-du-projet-et-environnement)
5. [Jeu de données](#5--jeu-de-données)
6. [La plateforme ezrules](#6--la-plateforme-ezrules)
7. [Les règles de détection](#7--les-règles-de-détection)
8. [Ce que j'ai appris](#8--ce-que-jai-appris)
9. [Points d'attention](#9--points-dattention)
10. [Prochaines étapes](#10--prochaines-étapes)

---

## 1 · Résumé

L'objectif du projet est de détecter un réseau de mules en croisant des **alertes transactionnelles** (AML / Fraude) et des **traces techniques** (IP, appareil, journaux d'authentification).

Dans cette première phase, j'ai :

- ✅ préparé l'**infrastructure** du laboratoire (réseau, serveurs, SIEM) ;
- ✅ organisé le **projet** et généré un jeu de **500 transactions simulées** ;
- ✅ déployé **ezrules**, un moteur open source de surveillance des transactions, avec Docker ;
- ✅ créé et activé des **règles de détection**, d'abord par l'API (terminal), puis en les recréant par l'**interface web** pour maîtriser les deux méthodes.

Je m'arrête ici à l'étape suivante : **envoyer les 500 transactions à ezrules** pour observer quelles règles se déclenchent.

---

## 2 · Tableau d'avancement

| # | Étape | Statut |
| :-: | :--- | :-: |
| 1 | Mise en place de l'infrastructure (OPNsense, Wazuh, Ubuntu) | ✅ Terminé |
| 2 | Structure du projet et environnement Python / SQLite | ✅ Terminé |
| 3 | Génération du jeu de données (500 transactions) | ✅ Terminé |
| 4 | Déploiement d'ezrules avec Docker | ✅ Terminé |
| 5 | Création et activation des règles (API) | ✅ Terminé |
| 6 | Recréation des règles par l'interface web | ✅ Terminé |
| 7 | **Envoi des 500 transactions à ezrules** | 🔄 **Prochaine étape** |
| 8 | Analyse des alertes (SQL, Excel) | ⏳ À venir |
| 9 | Corrélation technique dans Wazuh (IP / appareil) | ⏳ À venir |
| 10 | Triage assisté par IA (Human-in-the-Loop) | ⏳ À venir |
| 11 | Rapport SAR et synthèse exécutive | ⏳ À venir |

---

## 3 · Infrastructure du laboratoire

Le laboratoire tourne sous **Hyper-V** sur le réseau interne `192.168.56.0/24`.

| Machine | Adresse IP | Rôle | État actuel |
| :--- | :--- | :--- | :--- |
| **OPNsense** | `192.168.56.1` | Pare-feu et passerelle du réseau interne (LAN), connexion externe (WAN) active | ✅ En service |
| **Rocky Linux** | `192.168.56.10` | **Wazuh Manager** : collecte des journaux et des alertes, API prête | ✅ `active (running)` |
| **Ubuntu Server** | `192.168.56.59` | Moteur ezrules (Docker), génération et traitement des données | ✅ En service (mode CLI) |
| **Windows 10** | `192.168.56.61` | Poste d'analyse (SQLite, Excel, preuves) | ⏸️ Arrêté temporairement |

> 💡 **Gestion des ressources :** Windows 10 est éteint le temps de faire tourner les conteneurs Docker sur Ubuntu, afin de préserver la mémoire. Il sera relancé pour la phase d'analyse.

```mermaid
flowchart LR
    WAN((Internet)) --- FW[OPNsense<br/>192.168.56.1]
    FW --- U[Ubuntu Server<br/>ezrules + Docker<br/>192.168.56.59]
    FW --- R[Rocky Linux<br/>Wazuh Manager<br/>192.168.56.10]
    FW --- W[Windows 10<br/>Analyse<br/>192.168.56.61]
```

---

## 4 · Structure du projet et environnement

### Arborescence créée sur Ubuntu

```text
~/Operation-Shadow-Merchant/
├── data/          # Jeu de données CSV
├── scripts/       # Scripts Python
├── rules/         # Règles de détection
├── sql_queries/   # Requêtes SQL d'analyse
├── reports/       # Rapports (dont ce document)
├── evidence/      # Captures d'écran et preuves
└── ezrules/       # Plateforme ezrules (Docker)
```

### Outils installés

| Outil | Usage |
| :--- | :--- |
| **Python 3.14.4** | Génération des données et scripts d'automatisation |
| **SQLite 3** | Analyse des transactions par requêtes SQL |
| **Docker / Docker Compose** | Exécution d'ezrules et de ses services |

---

## 5 · Jeu de données

Fichier : `data/hyper_sens_transactions_500.csv`, entièrement **simulé** (aucune donnée réelle).

| Catégorie | Nombre | Description |
| :--- | :-: | :--- |
| Transactions normales | **481** | Comportement courant, horaires habituels |
| Transactions suspectes | **19** | Liées au scénario Operation Shadow Merchant |
| **Total** | **500** | |

> 📝 Le README initial annonçait 485 normales et 15 suspectes. Les chiffres ci-dessus correspondent au fichier réellement généré.

Les 19 transactions suspectes sont réparties entre les trois alertes du scénario :

| Alerte | Typologie | Éléments clés |
| :--- | :--- | :--- |
| **A** | Fractionnement (*Structuring*) par un réseau de mules | Comptes Wallet, montants juste sous le seuil de vigilance |
| **B** | Activité commerçant atypique | Commerçant `M-8841`, opérations nocturnes |
| **C** | Flux international à risque | Société `C-9012`, virements SWIFT élevés |

---

## 6 · La plateforme ezrules

### Qu'est-ce que ezrules ?

**ezrules** est un moteur open source de **surveillance des transactions** (*Transaction Monitoring*). Il reçoit des transactions au format JSON, les évalue en temps réel face à des règles, et renvoie une **décision** (par exemple `HOLD` pour retenir une opération).

C'est un bon outil d'apprentissage, car il reproduit les principes des systèmes utilisés en entreprise :

- des règles **modifiables et testables** avant leur mise en production ;
- des **règles de l'ombre** (*Shadow Rules*) qui observent sans bloquer ;
- une mesure de la **qualité des règles** à partir des résultats confirmés.

> Des solutions professionnelles jouent le même rôle, par exemple FICO Falcon, SAS Fraud Management, NICE Actimize, Featurespace, Feedzai, ainsi que PowerCARD (HPS) pour la gestion des cartes.

### Les services Docker

Au lancement, ezrules démarre plusieurs services qui travaillent ensemble :

| Service | Rôle |
| :--- | :--- |
| **frontend** | Affiche l'interface web |
| **api** | Reçoit les demandes (règles, transactions) |
| **postgres** | Stocke les données |
| **redis** | Accélère et transmet les tâches |
| **worker** | Exécute les tâches |
| **beat** | Planifie les tâches périodiques |
| **mailpit** | Capture les e-mails de test |

### Lancement

```bash
cd ~/Operation-Shadow-Merchant/ezrules
docker compose down
docker compose -f docker-compose.demo.yml up -d
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

### Les sections de l'interface

| Section | Utilité |
| :--- | :--- |
| **Dashboard** | Vue d'ensemble : règles actives, règles les plus et les moins déclenchées |
| **Rules** | Créer, modifier, activer ou désactiver les règles |
| **Shadow Rules** | Tester une règle en arrière-plan, sans effet sur les décisions |
| **Rule Rollouts** | Déployer une règle progressivement |
| **Labels** | Marquer les transactions après enquête (`FRAUD`, `NORMAL`, `CHARGEBACK`) |
| **Outcomes** | Définir les décisions possibles (retenir, revoir, autoriser) |
| **Tested Events** | Historique des transactions évaluées et de leur résultat |
| **Event Tester** | Tester une transaction à la main pour voir quelles règles se déclenchent |
| **User Lists** | Listes de surveillance (comptes, appareils, adresses) |
| **Features** | Champs de la transaction utilisables dans les règles |
| **Analytics** | Statistiques sur les alertes |
| **Rule Quality** | Mesure de l'efficacité de chaque règle et des faux positifs |

---

## 7 · Les règles de détection

### 7.1 Comment fonctionne une règle

Une règle est un court programme composé de trois éléments :

| Champ | Rôle | Exemple |
| :--- | :--- | :--- |
| `rid` | Nom unique de la règle | `shadow_merchant_high_amount` |
| `description` | Explication en une phrase | `Flag transactions above 20000 MAD` |
| `logic` | Condition et décision | voir ci-dessous |

```python
if $amount_mad > 20000:
	return !HOLD
```

- `$amount_mad` : le signe `$` désigne un **champ de la transaction**.
- `return !HOLD` : le signe `!` désigne une **décision** (*outcome*).
- La ligne qui suit le `if` commence par une **tabulation** (obligatoire pour ezrules).

  <img width="1535" height="1002" alt="Capture d&#39;écran 2026-11-27 223516" src="https://github.com/user-attachments/assets/7e99c4f9-204b-4511-8029-62b211122efe" />

### 7.2 Le cycle de vie d'une règle

Une règle ne s'applique pas dès sa création. Elle passe par plusieurs états :

```mermaid
flowchart LR
    D[Draft<br/>brouillon] -->|promote| A[Active<br/>appliquée]
    D -->|shadow| S[Shadow<br/>observation]
    D -->|rollout| R[Rollout<br/>déploiement progressif]
    S -->|promote| A
    R -->|promote| A
    A -->|pause| P[Pause]
    P -->|resume| A
```

| État | Signification |
| :--- | :--- |
| **Draft** | Enregistrée mais **non appliquée** aux transactions |
| **Shadow** | Observe et journalise sans influencer la décision |
| **Rollout** | Déploiement progressif |
| **Active** | Appliquée aux transactions, après **approbation** (`approved_by`, `approved_at`) |

> ⚠️ Tant qu'une règle est en **Draft**, elle ne s'applique pas aux 500 transactions.

### 7.3 Partie A — Création par l'API (terminal Ubuntu)

**Méthode en trois étapes :**

1. **S'authentifier** auprès de l'API pour obtenir un jeton d'accès (`TOKEN`).
2. **Créer la règle** avec une requête `POST` vers `/api/v2/rules`.
3. **Promouvoir la règle** avec `POST /api/v2/rules/{id}/promote` pour la passer en `active`.

```bash
# 1. Obtenir le jeton (identifiants de démonstration du lab, non publiés ici)
TOKEN=$(curl -s -X POST http://127.0.0.1:8888/api/v2/auth/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=<utilisateur>&password=<mot_de_passe>" \
  | python3 -c "import sys, json; print(json.load(sys.stdin).get('access_token', ''))")

# 2. Créer la règle
curl -s -X POST http://127.0.0.1:8888/api/v2/rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "rid": "shadow_merchant_high_amount",
    "description": "Flag transactions above 20000 MAD",
    "logic": "if $amount_mad > 20000:\n\treturn !HOLD"
  }'

# 3. Promouvoir la règle 11 en active
curl -s -X POST http://127.0.0.1:8888/api/v2/rules/11/promote \
  -H "Authorization: Bearer $TOKEN"
```

**Lecture de la réponse du système :**

| Champ | Signification |
| :--- | :--- |
| `"success": true` | L'opération a réussi |
| `"message": "Rule created in draft status"` | Règle créée en brouillon |
| `"r_id": 11` | Numéro interne de la règle |
| `"status": "draft"` | État actuel |
| `"execution_order": 2` | Ordre d'exécution dans le flux principal |
| `"error": null` | Aucune erreur |

**Résultat obtenu :**

| ID | Règle | Condition | Décision | Statut final |
| :-: | :--- | :--- | :-: | :-: |
| 11 | `shadow_merchant_high_amount` | `amount_mad > 20000` | `HOLD` | ✅ **active** |
| 12 | `shadow_merchant_high_kyc` | `kyc_risk_score > 80` | `HOLD` | ✅ **active** |

<img width="1498" height="147" alt="Capture d&#39;écran 2026-11-27 223954" src="https://github.com/user-attachments/assets/69cf175c-fab9-4a29-a2d2-b7ed61509f1d" />



> Les règles **1 à 10** sont des règles de démonstration fournies avec ezrules (déjà `active`). Elles restent en place et seront prises en compte lors des tests.

### 7.4 Partie B — Recréation par l'interface web

Pour comprendre les deux approches, j'ai refait les mêmes opérations **depuis l'interface web** : section **Rules** → création d'une nouvelle règle → saisie du `rid`, de la description et de la logique.

#### Règle 1 · Montant élevé

| Champ | Valeur |
| :--- | :--- |
| **Rule ID** | `shadow_merchant_high_amount` |
| **Description** | Flag transactions above 20000 MAD |

```python
if $amount_mad > 20000:
	return !HOLD
```

![Règle 1 — saisie dans l'interface](../evidence/01_regle_high_amount_formulaire.png)

Après enregistrement, la règle apparaît en statut **DRAFT** : elle est sauvegardée, mais pas encore appliquée.

![Règle 1 — statut DRAFT](../evidence/02_regle_high_amount_draft.png)

#### Règle 2 · Score de risque KYC élevé

| Champ | Valeur |
| :--- | :--- |
| **Rule ID** | `shadow_merchant_high_kyc` |
| **Description** | Flag transactions with high KYC risk score above 80 |

```python
if $kyc_risk_score > 80:
	return !HOLD
```

![Règle 2 — saisie dans l'interface](../evidence/03_regle_high_kyc_formulaire.png)

#### Règle 3 · Virement international SWIFT hors Maroc

| Champ | Valeur |
| :--- | :--- |
| **Rule ID** | `shadow_merchant_cross_border_swift` |
| **Description** | Flag high-value cross-border SWIFT transactions outside MA |

**Pourquoi cette règle ?** Dans le scénario, des comptes et un commerçant suspects servent à faire passer des fonds hors du cadre habituel. Un virement **international** de montant élevé comporte plus de risque de blanchiment qu'une opération locale, c'est pourquoi on le surveille de plus près.

```python
if $channel == "SWIFT" and $country_code != "MA" and $amount_mad > 15000:
	return !HOLD
```

**Lecture ligne par ligne :**

| Élément | Signification |
| :--- | :--- |
| `$channel == "SWIFT"` | Le canal est un virement SWIFT |
| `and $country_code != "MA"` | **et** le pays est différent du Maroc |
| `and $amount_mad > 15000` | **et** le montant dépasse 15 000 MAD |
| `return !HOLD` | Si les trois conditions sont vraies, l'opération est retenue pour revue |

![Règle 3 — saisie dans l'interface](../evidence/04_regle_cross_border_swift_formulaire.png)

### 7.5 Synthèse des règles

| Règle | Typologie visée | Alerte du scénario |
| :--- | :--- | :-: |
| `shadow_merchant_high_amount` | Montant anormalement élevé | B (commerçant) |
| `shadow_merchant_high_kyc` | Client à risque KYC élevé | C (société) |
| `shadow_merchant_cross_border_swift` | Flux international sensible | C (société) |


<img width="1488" height="220" alt="Capture d&#39;écran 2026-11-27 224420" src="https://github.com/user-attachments/assets/c418ee42-6166-42fd-9212-b7be02f495e0" />


> 📌 Ces trois règles forment une **base de départ**. Les règles ciblant précisément le fractionnement (montants entre 8 500 et 9 999 MAD sur le canal Wallet) et le pic nocturne du commerçant seront ajoutées dans la phase suivante, après la première série de tests.

---

## 8 · Ce que j'ai appris

| Compétence | Détail |
| :--- | :--- |
| **Comprendre un moteur de règles** | Rôle de chaque service, de chaque section de l'interface |
| **Utiliser une API sécurisée** | Authentification par jeton, requêtes `POST` et `GET` avec `curl` |
| **Lire une réponse JSON** | Interpréter `success`, `status`, `r_id`, `error` |
| **Gérer le cycle de vie des règles** | Brouillon, ombre, déploiement, promotion, pause |
| **Écrire une règle** | Champs `$`, décisions `!`, opérateurs `and`, indentation |
| **Passer du terminal à l'interface** | Réaliser la même tâche de deux façons |
| **Adapter une commande** | Modifier un identifiant, relire un message d'erreur |

---

## 9 · Points d'attention

| Point | Constat | Action |
| :--- | :--- | :--- |
| **Règles en Draft** | Elles ne s'appliquent pas aux transactions | Vérifier que les trois règles sont `active` avant l'envoi des 500 transactions |
| **Indentation** | ezrules exige une tabulation avant `return` | Respecter la tabulation dans chaque règle |
| **Mémoire** | Docker et plusieurs machines virtuelles saturent la RAM | Windows 10 arrêté, relancé pour l'analyse |
| **Sécurité** | Identifiants et jetons ne doivent jamais apparaître dans un dépôt public | Utiliser des variables et masquer les valeurs |
| **Seuils simulés** | Les seuils (20 000, 80, 15 000) sont des hypothèses de laboratoire | À calibrer après les premiers résultats |

---

## 10 · Prochaines étapes

### Étape immédiate : envoyer les 500 transactions à ezrules

1. **Vérifier** que les trois règles sont bien en statut `active`.
2. **Transmettre** les 500 transactions du fichier CSV à ezrules, au format JSON.
3. **Consulter** les résultats dans **Tested Events** et le **Dashboard**.
4. **Comparer** les transactions retenues (`HOLD`) avec les 19 transactions suspectes connues.

### Évaluation prévue

| Mesure | Question |
| :--- | :--- |
| Transactions détectées | Combien des 19 suspectes ont été retenues ? |
| Faux positifs | Combien de transactions normales ont été retenues à tort ? |
| Transactions manquées | Quelles suspectes n'ont déclenché aucune règle ? |
| Qualité des règles | Quelles règles sont utiles, lesquelles sont à ajuster ? |

### Suite du projet

1. Ajouter des règles pour le fractionnement et le pic nocturne, tester en mode **Shadow**.
2. Analyser les alertes par SQL et Excel.
3. Corréler avec les journaux Wazuh (IP `185.220.101.45`, appareil `FP-992A`).
4. Triage assisté par IA avec validation humaine.
5. Rédiger le rapport SAR et la synthèse exécutive.

---

## ⚠️ Avertissement

Ce projet est un **laboratoire pédagogique**. Toutes les données sont fictives et l'environnement est isolé. Aucune donnée réelle, aucune information client et aucun système d'un employeur ne sont utilisés.

---

**Auteur :** Youssef Ghraba — Fraud Monitoring · Analyse de risques · AML / KYC · Cybersécurité
[GitHub](https://github.com/youssefghraba-eng) · [LinkedIn](https://www.linkedin.com/in/youssef-g-74b6b4213)
