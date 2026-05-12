---
marp: true
title: Cadrage du Proof of Concept - Outil de recommandation Fashion-Insta
theme: utopios
paginate: true
author: Christophe Ringot
header: "![h:60px](https://utopios-marp-assets.s3.eu-west-3.amazonaws.com)"
footer: "Christophe Ringot"
---

<!-- _class: lead -->
<!-- _paginate: false -->

# Cadrage du Proof of Concept - Outil de recommandation Fashion-Insta

---

### Sommaire

1. **Contexte** : Entreprise, marché, enjeux stratégiques, objectif du PoC
2. **Valeur métier** : Impact business, bénéfices fonctionnels, KPIs
3. **Approche technique** : Périmètre, approches envisagées, architecture, RGPD
4. **Critères de succès** : Critères métier et techniques
5. **Planning détaillé** : PoC / MVP / RUN
6. **Coûts** : Chiffrage détaillé par phase avec justifications
7. **Synthèse et recommandations** : Tableau récapitulatif, risques, ROI

---

<!-- _class: lead -->
<!-- _paginate: false -->

## CONTEXTE

---

### Entreprise et marché

<br>

**Fashion-Insta** réalise un chiffre d'affaires de **10,4 millions d'euros**, réparti équitablement entre **11 magasins** physiques et son site e-commerce. L'entreprise propose environ **875 références uniques** couvrant différentes catégories de vêtements et styles, allant de l'essentiel urbain au bohème féminin.

<br>

Le site e-commerce enregistre **950 000 visiteurs uniques** par an.

---

## Enjeux stratégiques

<br>

Selon une étude de marché, l'application mobile de recommandation devrait augmenter le **CA Web de 14%** et le **CA en magasin de 4% sur 24 mois**, avec une cible estimée de **400 000 utilisateurs annuels**.

---

## Objectif du PoC

<br>

L'objectif de ce PoC est de **valider la faisabilité technique** de la fonctionnalité centrale de recommandation de vêtements basée sur les **photos des utilisateurs**. Cette brique technique d'IA/ML conditionne la **viabilité de l'ensemble du projet.**

<br>

Le PoC se concentre sur la capacité à **analyser les photos** de vêtements portés par les utilisateurs pour leur proposer des articles correspondant à leurs **goûts**, sans développer l'application complète.

---

<!-- _class: lead -->
<!-- _paginate: false -->

## VALEUR MÉTIER

---

### Impact business attendu

<br>

**Gains financiers**

- Augmentation CA Web : +14% sur 24 mois = **+728 000€**
- Augmentation CA Magasin : +4% sur 24 mois = **+208 000€**
- **Gain total sur 24 mois : 936 000€**

**ROI**

- ROI = **333%** sur 24 mois
- Délai de retour sur investissement : **5,5 mois** après lancement du MVP

---

### Bénéfices fonctionnels

<br>

- **Augmentation** du taux de conversion via des recommandations **personnalisées pertinentes**
- Amélioration de **l'engagement utilisateur** et du temps passé sur la plateforme
- **Réduction** du taux de rebond grâce à une expérience de **découverte produits optimisée**

---

### Indicateurs de performance clés (KPI)

**Métriques business**

- Taux de conversion : cible ≥ 8%
- Panier moyen : +15% vs. site web
- Taux de rétention à 3 mois : ≥ 40%

<br>

**Métriques produit**

- Utilisateurs actifs mensuels : 400 000 à 24 mois
- Recommandations consultées/utilisateur/mois : ≥ 10
- Taux de clic sur recommandations : ≥ 35%

---

<!-- _class: lead -->
<!-- _paginate: false -->

## APPROCHE TECHNIQUE

---

### Périmètre du PoC

<br>

**Fonctionnalité centrale retenue** :

Recommandation de vêtements à partir des photos de la garde-robe de l'utilisateur :

- Analyse des photos uploadées par l'utilisateur
- Extraction des caractéristiques vestimentaires (style, couleurs, coupes)
- Proposition de produits du catalogue Fashion-Insta correspondant aux préférences détectées

---

### Hors périmètre du PoC

<br>

- Gestion des comptes utilisateurs et authentification
- Interface utilisateur complète
- Recommandations basées sur les tendances et influenceurs
- Changement de couleur ou modification virtuelle des vêtements
- Système d'avis et de feedback
- Fonctionnalités RGPD
- Intégration avec le système e-commerce

---

<!-- _class: lead -->
<!-- _paginate: false -->

## Approches techniques envisagées

---

### Approche 1 : Vision Transformer + Recherche par similarité

<br>

**Principe**

- Utilisation d'un modèle de vision **pré-entraîné** pour encoder les images en embeddings
- Création d'une base vectorielle des **875 références** produits Fashion-Insta
- Recherche des **produits les plus similaires** aux vêtements de l'utilisateur par **calcul de distance cosinus**

---

### Approche 1 : Vision Transformer + Recherche par similarité

<br>

**Données d'entrée**

- Photos des vêtements portés par l'utilisateur
- Images des produits du catalogue (plusieurs angles disponibles)
- Tags de style et descriptions des produits

---

### Approche 1 : Vision Transformer + Recherche par similarité

**Pipeline d'entraînement et déploiement**

1. **Préparation des données** (3 jours)
   - **Extraction et centralisation** des 875 références produits
   - Création d'un **dataset d'entraînement** : **10 000** images issues de **DeepFashion2** et **Street2Shop**
   - Augmentation des données (rotations, recadrages, variations de luminosité)
   - Création d'un set de validation (15% des données) et test (15%)

---

#### Approche 1 : Vision Transformer + Recherche par similarité

2. **Entraînement du modèle** (5 jours)
   - Fine-tuning de **CLIP** (OpenAI) sur le domaine fashion
   - **Architecture** : **ViT-B/32** (88M paramètres) ou **ViT-L/14** (307M paramètres)
   - Batch size : **32 images**, **Learning rate : 1e-5 avec scheduler**
   - **10 epochs** avec early stopping si pas d'amélioration après **3 epochs**
   - Utilisation de **GPU cloud** (**Azure NC6s_v3** : 1x V100 16GB)

---

### Approche 1 : Vision Transformer + Recherche par similarité

3. **Indexation vectorielle** (2 jours)
   - Génération des embeddings pour les **875** produits (dimension 512)
   - Stockage dans une base **vectorielle** (**FAISS ou Azure Cognitive Search**)
   - Indexation optimisée pour recherche **k-NN rapide** (< 100ms)

---

### Approche 1 : Vision Transformer + Recherche par similarité

**Algorithme**

- Modèle : **CLIP** (Contrastive Language-Image Pre-training) ou **ViT** (Vision Transformer)
- Encodage des images en vecteurs de dimension **512 ou 768**
- Recherche des **k plus proches voisins** dans l'espace d'embeddings
- **Post-processing** : filtrage par catégorie si applicable, diversification des résultats

---

### Approche 1 : Vision Transformer + Recherche par similarité

<br>

**Métriques d'évaluation - Quantitatives**

- **Précision** : proportion de produits pertinents dans les **5 premières recommandations** (cible : **≥70%**)
- **Recall** : proportion d'**articles pertinents** retrouvés (cible : **≥60%**)
- **mAP** : qualité globale du **ranking** (cible : **≥0.65**)

---

### Approche 1 : Vision Transformer + Recherche par similarité

<br>

**Métriques d'évaluation - Qualitatives**

- **Taux d'acceptation** : validation manuelle par **20 testeurs** internes (cible : **70%**)
- **Score de pertinence** moyen sur échelle **1-5** (cible : **≥3.5/5**)
- **Diversité** des recommandations : distance cosinus moyenne entre les **5 produits** recommandés (cible : **≥0.3**)

---

### Approche 1 : Vision Transformer + Recherche par similarité

<br>

**Volumes de données estimés**

**Dataset d'entraînement :**

- **10 000** images de vêtements portés (**DeepFashion2, Street2Shop**)
- **875** références produits × **3-5** angles = **~3 500** images produits
- Espace de stockage requis : **~50 GB** (images brutes + embeddings)

---

### Approche 1 : Vision Transformer + Recherche par similarité

<br>

**Dataset de validation/test :**

- **1 500** images validation
- **1 500** images test
- **100** scénarios utilisateur simulés (garde-robe de **5-10** photos)

---

### Approche 1 : Avantages & Inconvénients

<br>

**Avantages**

- **Rapidité** de mise en œuvre avec des modèles **pré-entraînés**
- Bonne **généralisation** grâce au pré-entraînement sur des **millions d'images**
- **Pas besoin** d'un grand volume de données d'entraînement spécifiques
- Performance de recherche **rapide** avec indexation vectorielle

---

### Approche 1 : Avantages & Inconvénients

<br>

**Inconvénients**

- Recommandations parfois **trop littérales** (propose des articles très similaires)
- Difficulté à capturer des **préférences de style subtiles**
- Nécessite une **indexation vectorielle efficace** pour passer à l'échelle

---

### Approche 2 : Modèle multimodal avec fine-tuning

<br>

**Principe**

- **Fine-tuning** d'un modèle **multimodal (GPT)** sur des données de préférences vestimentaires
- Le modèle analyse **plusieurs photos** de la garde-robe pour comprendre le **style global**
- Génération de recommandations **textuelles** puis **matching** avec le catalogue

---

### Approche 2 : Modèle multimodal avec fine-tuning

<br>

**Pipeline d'entraînement - Préparation (5 jours)**

- Création d'un dataset de **garde-robes utilisateur** : **500 profils** simulés avec **5-10 photos** chacun
- **Annotations** de style : mapping manuel vers préférences (minimaliste, bohème, urbain, etc.)
- Génération de paires : **garde-robe, recommandations idéales**
- Utilisation de **FACAD** pour cohérence stylistique

---

### Approche 2 : Modèle multimodal avec fine-tuning

<br>

**Pipeline - Fine-tuning (7 jours)**

- **Option A** : **LLaVA-13B** hébergé (nécessite **GPU A100 40GB**, coût **~$2/h**)
- **Option B** : **GPT-4 Vision** via API (coût **~$0.01/image**, budget estimé : **$500**)
- Entraînement sur **2 500** exemples
- Validation sur **500** exemples

---

### Approche 2 : Modèle multimodal avec fine-tuning

<br>

**Métriques d'évaluation**

**Quantitatives :**

- **Cohérence stylistique** : via modèle **FACAD** (cible : **≥0.75/1**)
- **Diversité** : distance moyenne entre produits (cible : **≥0.35**)
- **Temps d'inférence** : latence pour **5 recommandations** (cible : **<5s**)

---

### Approche 2 : Avantages & Inconvénients

<br>

**Avantages**

- **Meilleure compréhension** du contexte et du **style global**
- Capacité à gérer des **demandes complexes**
- Recommandations plus **variées et créatives**
- Possibilité d'**expliquer les choix** en langage naturel

---

### Approche 2 : Avantages & Inconvénients

<br>

**Inconvénients**

- **Coût plus élevé** si utilisation d'API externes
- **Temps de réponse** potentiellement plus long
- Nécessite des **données de fine-tuning de qualité**
- **Moins prévisible** dans les résultats

---

<!-- _class: lead -->
<!-- _paginate: false -->

## Approche recommandée

---

## **Approche 1 : Vision Transformer + Recherche par similarité**

<br>

Cette approche offre le **meilleur compromis** entre :

- **Rapidité** de mise en œuvre
- **Coûts maîtrisés**
- **Résultats mesurables**

L'approche 2 pourra être explorée dans une **phase ultérieure** si le PoC est concluant.

---

## Données nécessaires

<br>

**Données internes disponibles**

- **875** références produits avec **images multiples**
- **Descriptions** et **tags de style**
- Prix de vente
- Actuellement **non centralisées** (**3 jours-homme** de Data Engineering nécessaires)

---

## Datasets externes à identifier

Pour entraîner et tester l'algorithme, nous rechercherons des **datasets publics** :

- Images de vêtements portés (**street fashion, lookbooks**)
- **Annotations** de style vestimentaire
- Paires **image-utilisateur / préférences-produits**

**Datasets candidats :**

- **DeepFashion2** (images avec annotations détaillées)
- **FACAD** (Fashion Compatibility And Diagnosis)
- **Street2Shop** (matching photos street et produits)

---

### Architecture technique

<br>

**Composants principaux**

1. **Frontend** (hors scope PoC) : Interface de test minimaliste
2. **Backend API** : **FastAPI** (Python)
3. **Service ML Inference** : **TorchServe** ou **ONNX Runtime**
4. **Stockage vectoriel** : **FAISS**
5. **Base de données** produits : **Azure PostgreSQL** + **Blob Storage**

---

### Architecture technique

<br>

**Infrastructure**

- **GPU** pour entraînement : VM **NC6s_v3** (1× **V100 16GB**)
- **Hébergement** : **Azure** (région **EU**)
- **Latence** cible : **<3s**
- **Scalabilité** : **875** produits (PoC) => **5000** produits (production)

---

### Conformité RGPD - Vue d'ensemble

<br>

Le projet Fashion-Insta traite des **données personnelles sensibles** (photos des utilisateurs, historique de navigation et d'achat). La conformité RGPD est donc **critique** pour éviter des sanctions financières (jusqu'à 4% du CA mondial ou 20M€) et préserver la confiance des utilisateurs.

---

### RGPD - Données collectées et bases légales

| Donnée collectée                          | Finalité                                  | Base légale            | Durée de conservation |
| ----------------------------------------- | ----------------------------------------- | ---------------------- | --------------------- |
| Photos de vêtements uploadées             | Génération de recommandations             | Consentement explicite | 30 jours              |
| Historique de clics/vues produits         | Amélioration des recommandations          | Intérêt légitime       | 24 mois               |
| Historique d'achat                        | Personnalisation                          | Exécution du contrat   | Durée de la relation  |
| Email, nom, prénom                        | Gestion du compte utilisateur             | Exécution du contrat   | Durée de la relation  |
| Données techniques (IP, user-agent, etc.) | Sécurité, prévention fraude, statistiques | Intérêt légitime       | 12 mois               |

---

#### RGPD - Analyse des risques

| Risque identifié                                  | Niveau | Impact potentiel                                           | Probabilité |
| ------------------------------------------------- | ------ | ---------------------------------------------------------- | ----------- |
| Fuite de photos utilisateurs (breach de sécurité) | Élevé  | Atteinte à la vie privée, perte de confiance, amendes CNIL | Faible      |
| Utilisation des photos à des fins non consenties  | Élevé  | Non-conformité RGPD, sanctions, atteinte réputationnelle   | Moyenne     |
| Conservation excessive des données                | Moyen  | Non-conformité RGPD, sanctions                             | Moyenne     |
| Absence de mécanisme de suppression des données   | Élevé  | Non-respect du droit à l'effacement, sanctions             | Faible      |
| Transfert de données hors UE                      | Élevé  | Non-conformité RGPD, invalidation des transferts           | Faible      |
| Ré-identification d'utilisateurs via leurs photos | Moyen  | Atteinte à la vie privée                                   | Faible      |

---

### RGPD - Mesures de mitigation pour le PoC

**Risque : Fuite de photos utilisateurs**

- **Mitigation** : Pas de collecte de photos réelles lors du PoC. Utilisation exclusive de datasets publics anonymisés (DeepFashion2, Street2Shop).
- **Impact résiduel** : Nul (aucune donnée personnelle traitée)

**Risque : Transfert de données hors UE**

- **Mitigation** : Hébergement exclusif sur Azure EU (région France Central ou West Europe). Aucun transfert hors UE.
- **Impact résiduel** : Nul

**Conformité PoC** : Le PoC ne traite aucune donnée personnelle réelle.

---

### RGPD - Mesures de mitigation pour le MVP/Production

<br>

**Risque : Fuite de photos utilisateurs (breach de sécurité)**

- **Mitigation 1** : Chiffrement AES-256 des photos au repos (Azure Blob Storage avec encryption at rest activée)
- **Mitigation 2** : Chiffrement TLS 1.3 en transit (HTTPS obligatoire sur toutes les communications)
- **Mitigation 3** : Contrôle d'accès strict (IAM Azure, principe du moindre privilège, MFA obligatoire)

---

### RGPD - Mesures de mitigation pour le MVP/Production

<br>

- **Mitigation 4** : Audit logs activés (Azure Monitor) avec alertes sur accès anormaux
- **Mitigation 5** : Tests d'intrusion annuels par un prestataire externe
- **Impact résiduel** : Faible (risque réduit à un niveau acceptable)

---

### RGPD - Mesures de mitigation pour le MVP/Production (suite)

<br>

**Risque : Utilisation des photos à des fins non consenties**

- **Mitigation 1** : Consentement explicite collecté lors de l'upload de photos (checkbox + texte clair)
  - Texte proposé : "J'accepte que Fashion-Insta analyse mes photos de vêtements pour me proposer des recommandations personnalisées. Mes photos seront supprimées automatiquement après 30 jours."

---

### RGPD - Mesures de mitigation pour le MVP/Production (suite)

<br>

- **Mitigation 2** : Finalité strictement limitée à la recommandation (pas de revente, pas de partage avec tiers, pas de publicité ciblée basée sur les photos)
- **Mitigation 3** : Possibilité de retirer son consentement à tout moment via l'application (bouton "Supprimer mes photos")
- **Impact résiduel** : Faible

---

### RGPD - Mesures de mitigation pour le MVP/Production (suite)

**Risque : Conservation excessive des données**

- **Mitigation 1** : Suppression automatique des photos après **30 jours** (job automatisé quotidien)
  - Justification des 30 jours : Permet à l'utilisateur de revenir sur l'application sans devoir re-uploader ses photos, tout en limitant la durée de conservation.

---

### RGPD - Mesures de mitigation pour le MVP/Production (suite)

- **Mitigation 2** : Conservation des embeddings (vecteurs numériques) au-delà de 30 jours, mais suppression des photos originales
  - Justification : Les embeddings ne permettent pas de reconstruire les photos originales et sont nécessaires pour personnaliser les recommandations.

---

### RGPD - Mesures de mitigation pour le MVP/Production (suite)

<br>

- **Mitigation 3** : Revue annuelle des durées de conservation avec le DPO (Data Protection Officer)
- **Impact résiduel** : Faible

---

### RGPD - Mesures de mitigation pour le MVP/Production (suite)

**Risque : Absence de mécanisme de suppression des données (droit à l'effacement)**

- **Mitigation 1** : Implémentation d'un endpoint API `/delete-my-data` accessible depuis l'application
- **Mitigation 2** : Suppression complète sous 48h (photos, embeddings, historique de clics, compte utilisateur)

---

### RGPD - Mesures de mitigation pour le MVP/Production (suite)

<br>

- **Mitigation 3** : Email de confirmation envoyé après suppression
- **Mitigation 4** : Procédure documentée pour traiter les demandes RGPD (accès, rectification, portabilité, opposition)
- **Impact résiduel** : Faible

---

### RGPD - Mesures de mitigation pour le MVP/Production (suite)

**Risque : Ré-identification d'utilisateurs via leurs photos**

- **Mitigation 1** : Anonymisation systématique des visages détectés sur les photos (floutage automatique via OpenCV/Face Detection avant stockage)
  - Justification : Réduit significativement le risque de ré-identification tout en préservant les informations vestimentaires nécessaires aux recommandations.

---

### RGPD - Mesures de mitigation pour le MVP/Production (suite)

<br>

- **Mitigation 2** : Séparation des données d'identité (email, nom) et des photos (stockées avec identifiants pseudonymisés)
- **Impact résiduel** : Faible

---

### RGPD - Obligations documentaires

**Documents à produire pour le MVP (responsabilité : Juriste 4 j/h)**

1. **Politique de confidentialité** (Privacy Policy)
   - Description des données collectées, finalités, bases légales, durées de conservation, droits des utilisateurs
2. **Conditions générales d'utilisation** (CGU)
3. **Registre des traitements** (obligation RGPD pour toute entreprise)
   - Recense tous les traitements de données personnelles réalisés par Fashion-Insta

---

### RGPD - Obligations documentaires

4. **Analyse d'Impact relative à la Protection des Données** (AIPD / DPIA)
   - Obligatoire si traitement à risque élevé (collecte de photos = risque élevé selon CNIL)
   - Document de 15-20 pages analysant les risques et les mesures de mitigation

---

### RGPD - Gouvernance et rôles

| Rôle                          | Responsabilité                                                 | Qui ?                              |
| ----------------------------- | -------------------------------------------------------------- | ---------------------------------- |
| Responsable de traitement     | Détermine les finalités et moyens du traitement                | Fashion-Insta (direction)          |
| DPO (Data Protection Officer) | Conseille et contrôle la conformité RGPD                       | À nommer (interne ou externe)      |
| Sous-traitant                 | Traite les données pour le compte du responsable de traitement | Microsoft Azure (contrat en place) |
| Équipe tech                   | Implémente les mesures techniques de protection des données    | Équipe MVP                         |

**Action requise** : Nomination d'un DPO (obligatoire si traitement à grande échelle de données sensibles). Peut être externalisé (budget : ~5 000€/an).

---

### RGPD - Conformité : synthèse par phase

<br>

| Phase   | Statut RGPD                                 | Actions requises                                                                       |
| ------- | ------------------------------------------- | -------------------------------------------------------------------------------------- |
| **PoC** | Conforme (aucune donnée personnelle réelle) | Aucune action spécifique                                                               |
| **MVP** | À sécuriser avant lancement                 | Rédaction documents (4 j/h juriste), implémentation mesures techniques, nomination DPO |
| **RUN** | Conforme si mesures MVP appliquées          | Revue annuelle conformité, formation équipes, traitement demandes RGPD                 |

---

<!-- _class: lead -->
<!-- _paginate: false -->

## CRITÈRES DE SUCCÈS

---

### Critère métier principal

<br>

Au moins **70%** des recommandations sont jugées **pertinentes** par un panel de **20 testeurs** internes représentatifs de la cible client Fashion-Insta.

<br>

La pertinence est définie comme :

**"Je porterais volontiers cet article avec les vêtements de ma garde-robe".**

---

### Critères business complémentaires

<br>

- **Taux de clic** sur les recommandations proposées **≥ 40%** (proxy d'engagement)
- **Intention d'achat** exprimée par au moins **25%** des testeurs
- **Score de satisfaction** global **≥ 3.5/5**

---

### Critères techniques

<br>

- **Temps de traitement** inférieur à **3 secondes** par recommandation
- Capacité à traiter **875** références produits avec architecture **extensible à 5000** références
- **Taux d'erreur** d'analyse d'image inférieur à **5%**

---

<!-- _class: lead -->
<!-- _paginate: false -->

## PLANNING

---

### Vue d'ensemble : PoC / MVP / RUN

<br>

Le projet se découpe en **3 phases distinctes** avec des objectifs et livrables différents :

| Phase   | Durée      | Objectif principal                                                          | Livrable clé                                  |
| ------- | ---------- | --------------------------------------------------------------------------- | --------------------------------------------- |
| **PoC** | 6 semaines | Valider la faisabilité technique du moteur de recommandation                | Prototype fonctionnel + rapport de validation |
| **MVP** | 6 mois     | Développer une application mobile complète et la tester avec 500 beta-users | Application en production (version minimale)  |
| **RUN** | 24 mois    | Exploiter et améliorer en continu le service en production                  | Service stabilisé + nouvelles fonctionnalités |

---

### Différences clés entre les phases

**PoC (Proof of Concept) : Focus technique**

- Objectif : **"Est-ce que ça marche ?"**
- Périmètre : Uniquement le moteur de recommandation (algorithme ML)
- Pas d'interface utilisateur complète, pas d'intégration e-commerce, pas de gestion de comptes
- Équipe réduite (4 personnes à temps partiel)
- Investissement limité (~26 000€)
- **Décision clé** : Go/No-Go pour le MVP

---

### Différences clés entre les phases (suite)

**MVP (Minimum Viable Product) : Focus produit**

- Objectif : **"Est-ce que les utilisateurs l'adoptent ?"**
- Périmètre : Application mobile complète avec toutes les fonctionnalités essentielles
- Intégration e-commerce, authentification, conformité RGPD, monitoring
- Équipe complète (6-8 personnes selon les mois)
- Investissement moyen (~150 000€)
- **Décision clé** : Lancement public ou pivot/arrêt selon résultats beta

---

### Différences clés entre les phases (suite)

**RUN (Exploitation) : Focus ROI et amélioration continue**

- Objectif : **"Comment maximiser la valeur créée ?"**
- Périmètre : Maintien en conditions opérationnelles + évolutions fonctionnelles
- Monitoring, optimisation coûts, amélioration du modèle, nouvelles features
- Équipe réduite (0.7 ETP)
- Investissement récurrent (~20 000€/an)
- **KPIs clés** : MAU, taux de conversion, CA additionnel, satisfaction

---

### Phase 1 : PoC (6 semaines)

<br>

**Objectif de la phase PoC**

Le PoC vise à **valider la faisabilité technique** du moteur de recommandation avant tout investissement dans le développement d'une application complète. Il s'agit de prouver que l'algorithme peut analyser des photos de vêtements et proposer des recommandations pertinentes, avec un niveau de précision suffisant pour justifier la suite du projet.

---

#### Phase 1 : PoC - Planning détaillé

| Semaine | Tâches principales                           | Responsable(s)      | Charge (j/h) | Livrables                      |
| ------- | -------------------------------------------- | ------------------- | ------------ | ------------------------------ |
| S1      | Extraction catalogue + recherche datasets    | Data Engineer + DS  | 3 + 2 = 5    | Dataset prêt à l'emploi        |
| S2-S3   | Entraînement modèle + indexation vectorielle | ML Engineer + MLOps | 7 + 2 = 9    | Modèle v1 déployé              |
| S4      | Tests techniques + ajustements               | ML Engineer + DS    | 3 + 2 = 5    | Rapport de performance         |
| S5      | Tests utilisateurs (panel 20 personnes)      | PO + UX Researcher  | 3 + 2 = 5    | Feedback qualitatif            |
| S6      | Analyse résultats + restitution COMEX        | PO + DS             | 2 + 2 = 4    | Rapport final + recommandation |

**Total charge PoC : 28 jours/homme**

---

### Phase 1 : PoC - Détail des tâches et justifications

**Semaine 1 : Préparation des données (5 j/h)**

- Extraction et centralisation des 875 références produits (3 j/h Data Engineer)
  - Justification : Les données produits sont actuellement dispersées entre plusieurs systèmes (ERP, e-commerce, PIM). Une consolidation est indispensable pour garantir la cohérence et la qualité du catalogue utilisé par l'algorithme.

---

### Phase 1 : PoC - Détail des tâches et justifications

- Identification et téléchargement des datasets publics (DeepFashion2, Street2Shop) (2 j/h Data Scientist)
  - Justification : Le modèle nécessite des images de vêtements portés pour apprendre à faire le lien entre garde-robe utilisateur et catalogue. Les datasets publics permettent d'éviter une collecte coûteuse et longue.

---

### Phase 1 : PoC - Détail des tâches et justifications (suite)

**Semaines 2-3 : Développement du modèle (9 j/h)**

- Fine-tuning du modèle CLIP sur le domaine fashion (5 j/h ML Engineer)
  - Justification : CLIP a été retenu pour sa capacité à encoder efficacement des images et sa performance sur des tâches de similarité visuelle. Le fine-tuning permet d'adapter le modèle au style spécifique de Fashion-Insta.

---

### Phase 1 : PoC - Détail des tâches et justifications (suite)

- Création de l'index vectoriel FAISS pour recherche rapide (2 j/h ML Engineer)
  - Justification : La recherche dans 875 références doit être quasi-instantanée (<100ms) pour garantir une expérience utilisateur fluide.
- Déploiement de l'environnement d'inférence (2 j/h MLOps)
  - Justification : Mise en place d'une infrastructure reproductible et scalable dès le PoC pour faciliter la transition vers le MVP.

---

##### Phase 1 : PoC - Détail des tâches et justifications (suite)

**Semaine 4 : Validation technique (5 j/h)**

- Tests de performance (temps de traitement, précision, recall) (3 j/h ML Engineer)
  - Justification : Mesures quantitatives nécessaires pour évaluer si le modèle atteint les seuils définis (≥70% de précision, <3s de latence).
- Ajustements des hyperparamètres si nécessaire (2 j/h Data Scientist)
  - Justification : Optimisation finale du modèle basée sur les résultats des tests.

---

#### Phase 1 : PoC - Détail des tâches et justifications (suite)

**Semaine 5 : Tests utilisateurs (5 j/h)**

- Recrutement et briefing du panel de 20 testeurs internes (1 j/h PO)
- Organisation et animation des sessions de test (2 j/h UX Researcher)
- Collecte et synthèse des retours qualitatifs (2 j/h PO + UX Researcher)
  - Justification : Les métriques techniques ne suffisent pas. Il faut valider que les recommandations sont jugées pertinentes par des utilisateurs réels, représentatifs de la cible Fashion-Insta.

---

### Phase 1 : PoC - Détail des tâches et justifications (suite)

**Semaine 6 : Restitution et décision (4 j/h)**

- Rédaction du rapport final (métriques, insights, recommandations) (2 j/h Data Scientist)
- Préparation et présentation COMEX (2 j/h PO)
  - Justification : Le COMEX doit disposer de tous les éléments pour décider du passage au MVP : résultats techniques, retours utilisateurs, estimation des coûts et du ROI.

---

### Phase 1 : PoC - Gouvernance

<br>

**Instances de gouvernance**

- Point **hebdomadaire** avec Product Owner (30 min) : suivi de l'avancement, levée des blocages
- **Restitution finale** au COMEX (fin S6, 1h) : présentation des résultats et recommandation Go/No-Go

---

### Phase 2 : MVP (6 mois) - si PoC validé

<br>

**Objectif de la phase MVP**

Le MVP transforme le prototype technique validé lors du PoC en une **application mobile complète et fonctionnelle**. Il intègre toutes les briques nécessaires au lancement : interface utilisateur, authentification, gestion des données, intégration e-commerce, conformité RGPD, et monitoring. L'objectif est de mettre en production une version minimale mais suffisamment aboutie pour être testée par un groupe beta de 500 utilisateurs réels.

---

### Phase 2 : MVP - Planning détaillé (1/2)

| Mois  | Tâches principales                                  | Responsable(s)                       | Charge (j/h) | Livrables                       |
| ----- | --------------------------------------------------- | ------------------------------------ | ------------ | ------------------------------- |
| M1-M2 | Développement application mobile (iOS/Android)      | 2 dev mobile (100%)                  | 80           | App fonctionnelle iOS + Android |
| M2-M3 | Industrialisation modèle ML + API de recommandation | 1 MLOps (50%) + 1 backend dev (100%) | 50           | API production + pipeline CI/CD |
| M3-M4 | Intégration e-commerce + gestion utilisateurs       | 1 backend dev (100%)                 | 40           | Connexion e-commerce + auth     |

---

### Phase 2 : MVP - Planning détaillé (2/2)

| Mois  | Tâches principales                        | Responsable(s)                | Charge (j/h) | Livrables                       |
| ----- | ----------------------------------------- | ----------------------------- | ------------ | ------------------------------- |
| M4-M5 | Tests fonctionnels + implémentation RGPD  | 1 QA (100%) + 1 juriste (20%) | 44           | Plan de tests + conformité RGPD |
| M5-M6 | Phase beta (500 testateurs) + ajustements | Équipe complète (50%)         | 50           | App stabilisée + feedback beta  |
| M6    | Lancement production                      | Support (on-call)             | 10           | App en production               |

<br>

**Total charge MVP : 274 jours/homme**

---

### Phase 2 : MVP - Détail des tâches par mois

**Mois 1-2 : Développement application mobile (80 j/h)**

- Développement interface utilisateur iOS (35 j/h Dev mobile iOS)
  - Écrans : onboarding, upload photos garde-robe, affichage recommandations, détail produit
  - Justification : L'application mobile est le point d'entrée principal pour les utilisateurs. Une interface intuitive et fluide est essentielle pour garantir l'adoption.

---

### Phase 2 : MVP - Détail des tâches par mois

- Développement interface utilisateur Android (35 j/h Dev mobile Android)
  - Parité fonctionnelle avec iOS
  - Justification : Fashion-Insta cible une audience large. Couvrir iOS et Android maximise la portée.
- Intégration SDK ML pour inférence locale (10 j/h)
  - Justification : Permet de réduire la latence et d'offrir une expérience fluide, même en cas de connexion limitée.

---

### Phase 2 : MVP - Détail des tâches par mois (suite)

**Mois 2-3 : Industrialisation du modèle ML (50 j/h)**

- Migration du modèle vers infrastructure de production (15 j/h MLOps)
  - Conteneurisation (Docker), orchestration (Kubernetes), scaling automatique
  - Justification : Le PoC repose sur une infrastructure simplifiée. La production nécessite résilience, scalabilité et monitoring.

---

### Phase 2 : MVP - Détail des tâches par mois (suite)

- Développement API REST de recommandation (20 j/h Backend dev)
  - Endpoints : /upload-image, /get-recommendations, /log-feedback
  - Justification : Interface standard entre l'app mobile et le moteur ML. Facilite les évolutions futures.
- Mise en place pipeline CI/CD et monitoring (15 j/h MLOps)
  - Justification : Permet des déploiements rapides et sécurisés, et détecte les dégradations de performance en production.

---

### Phase 2 : MVP - Détail des tâches par mois (suite)

**Mois 3-4 : Intégration e-commerce et gestion utilisateurs (40 j/h)**

- Développement système d'authentification (OAuth2, SSO avec compte Fashion-Insta) (10 j/h Backend dev)
  - Justification : Nécessaire pour personnaliser l'expérience et lier les recommandations à l'historique d'achat.

---

### Phase 2 : MVP - Détail des tâches par mois (suite)

- Intégration avec le système e-commerce existant (15 j/h Backend dev)
  - API produits, disponibilité stock, ajout au panier, suivi des conversions
  - Justification : L'objectif final est de générer du CA. L'intégration e-commerce est donc critique.

---

### Phase 2 : MVP - Détail des tâches par mois (suite)

- Développement du système de feedback utilisateur (10 j/h Backend dev)
  - Collecte des "like/dislike", tracking des clics et achats
  - Justification : Données essentielles pour améliorer le modèle en continu.
- Documentation technique et tests d'intégration (5 j/h Backend dev)

---

### Phase 2 : MVP - Détail des tâches par mois (suite)

**Mois 4-5 : Tests et conformité RGPD (44 j/h)**

- Rédaction du plan de tests fonctionnels et non-fonctionnels (5 j/h QA)
- Exécution des tests manuels et automatisés (25 j/h QA)
  - Tests de régression, tests de performance, tests de sécurité
  - Justification : Garantir la qualité et la stabilité avant le lancement beta.
- Identification et correction des bugs critiques (10 j/h QA)

---

### Phase 2 : MVP - Détail des tâches par mois (suite)

- Implémentation conformité RGPD (4 j/h Juriste)
  - Rédaction politique de confidentialité, écrans de consentement, mécanismes de suppression des données
  - Justification : Obligation légale. Le non-respect du RGPD expose Fashion-Insta à des amendes importantes (cf. section RGPD détaillée).

---

### Phase 2 : MVP - Détail des tâches par mois (suite)

**Mois 5-6 : Phase beta et ajustements (50 j/h)**

- Recrutement de 500 beta-testeurs (5 j/h PO)
  - Justification : Validation à grande échelle avant le lancement public. Permet de détecter des bugs ou problèmes d'UX non identifiés en interne.

---

### Phase 2 : MVP - Détail des tâches par mois (suite)

- Monitoring quotidien des KPIs et remontées utilisateurs (15 j/h PO + Data Scientist)
- Corrections et ajustements basés sur les retours (20 j/h Dev mobile + Backend dev)
- Préparation du lancement production (stratégie communication, support client) (10 j/h PO + Marketing)

---

### Phase 2 : MVP - Détail des tâches par mois (suite)

**Mois 6 : Lancement production (10 j/h)**

- Déploiement final en production (3 j/h MLOps)
- Formation équipe support client (2 j/h PO)
- Communication et campagne de lancement (5 j/h Marketing)
  - Justification : Le succès du MVP dépend de l'adoption utilisateur. Une communication efficace est essentielle pour atteindre les 400 000 utilisateurs cibles.

---

### Phase 2 : MVP - Hypothèses de chiffrage

**Hypothèses de charge**

- 1 jour/homme = 400€ (TJM moyen)
- Coûts infrastructure inclus dans le budget total (estimés à 10 000€ sur 6 mois)
- 20% de marge de sécurité incluse pour absorber les imprévus

---

### Phase 2 : MVP - Hypothèses de chiffrage

**Justifications des durées**

- Développement mobile : 2 mois pour 2 développeurs full-time, basé sur des benchmarks de projets similaires (apps de recommandation e-commerce)
- Industrialisation ML : 2 mois pour passer d'un prototype à une infrastructure production-ready, incluant tests de charge et monitoring
- Tests QA : 2 mois pour garantir une qualité suffisante avant beta, avec focus sur la sécurité et la performance

---

### Phase 2 : MVP - Gouvernance

<br>

**Instances de gouvernance**

- **Sprint review** bi-hebdomadaire (1h) : démo des fonctionnalités développées, ajustement du backlog
- **Comité de pilotage** mensuel (2h, COMEX + équipe projet) : suivi de l'avancement, validation des décisions stratégiques, levée des blocages
- **Go/No-Go** avant lancement production (fin M6, 2h) : décision finale basée sur les résultats de la phase beta et le niveau de qualité atteint

---

### Phase 3 : Run & Amélioration continue (24 mois)

<br>

**Objectif de la phase RUN**

La phase RUN correspond à l'**exploitation opérationnelle** de l'application en production. Elle vise à garantir la **disponibilité, la performance et l'évolution continue** du service, tout en maximisant le ROI par l'amélioration progressive du modèle de recommandation et l'ajout de nouvelles fonctionnalités basées sur les retours utilisateurs.

---

#### Phase 3 : Run - Équipe et responsabilités

| Rôle           | Charge | Missions principales                                                                 | Justification                                                                                            |
| -------------- | ------ | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| Data Scientist | 20%    | Amélioration continue du modèle, analyse des KPIs, réentraînement trimestriel        | Le modèle doit évoluer avec les nouvelles collections et les changements de tendances fashion            |
| MLOps Engineer | 20%    | Monitoring infrastructure, optimisation coûts cloud, scaling, gestion des incidents  | Garantir la disponibilité (SLA 99.5%) et maîtriser les coûts d'infrastructure                            |
| Product Owner  | 30%    | Roadmap fonctionnelle, analyse des retours utilisateurs, priorisation des évolutions | Piloter l'évolution produit en fonction des besoins métier et des opportunités d'amélioration du ROI     |
| Support N2     | -      | Prise en charge des incidents techniques escaladés par le support N1                 | Équipe IT existante, pas de ressource dédiée supplémentaire (capacité d'absorption estimée à 2h/semaine) |

---

### Phase 3 : Run - Activités récurrentes

**Monitoring et exploitation (MLOps - 20%)**

- Surveillance quotidienne des métriques techniques (latence, taux d'erreur, disponibilité)
- Gestion des alertes et résolution des incidents
- Optimisation des coûts cloud (scaling, instances réservées)
- Maintenance de l'infrastructure (mises à jour de sécurité, patches)
  - Justification : Une dégradation de la performance ou une indisponibilité impacte directement l'expérience utilisateur et le CA

---

### Phase 3 : Run - Activités récurrentes (suite)

**Amélioration du modèle (Data Scientist - 20%)**

- Analyse des données de feedback utilisateur (clics, achats, likes/dislikes)
- Réentraînement du modèle tous les 3 mois avec nouvelles données
  - Justification : Les nouvelles collections Fashion-Insta (4 par an) nécessitent une mise à jour du catalogue indexé. Les données de comportement utilisateur permettent d'affiner les recommandations.

---

### Phase 3 : Run - Activités récurrentes (suite)

- A/B testing systématique avant déploiement d'une nouvelle version du modèle
  - Justification : Garantit que les évolutions améliorent effectivement les KPIs (taux de clic, conversion) sans dégrader l'expérience

---

### Phase 3 : Run - Activités récurrentes (suite)

**Gestion produit et roadmap (Product Owner - 30%)**

- Analyse hebdomadaire des KPIs business (MAU, taux de conversion, panier moyen)
- Collecte et priorisation des retours utilisateurs (stores iOS/Android, NPS, support client)
- Définition et suivi de la roadmap fonctionnelle (nouvelles features, optimisations UX)

---

### Phase 3 : Run - Activités récurrentes (suite)

- Coordination avec l'équipe e-commerce pour les campagnes marketing et promotions
  - Justification : Le succès à long terme dépend de l'amélioration continue de l'expérience utilisateur et de l'alignement avec les objectifs business

---

### Phase 3 : Run - Fréquence de mise à jour du modèle

<br>

**Cycle de réentraînement trimestriel**

- **Collecte des nouvelles données** : photos utilisateurs, produits ajoutés au catalogue, historique de clics et achats
- **Réentraînement** sur GPU cloud (même infrastructure que PoC, budget : ~200€/trimestre)

---

### Phase 3 : Run - Fréquence de mise à jour du modèle

- **A/B testing** : 80% trafic sur ancien modèle, 20% sur nouveau modèle pendant 2 semaines
  - Critère de validation : +5% de taux de clic ou +3% de conversion vs. modèle actuel
- **Déploiement** progressif si validation réussie (rollout sur 100% du trafic en 3 jours)
  - Justification : Approche prudente pour minimiser les risques de régression

---

### Phase 3 : Run - Évolutions fonctionnelles envisagées

**Roadmap indicative 24 mois (à ajuster selon retours utilisateurs)**

| Trimestre | Fonctionnalité envisagée                                | Charge estimée | Bénéfice attendu                      |
| --------- | ------------------------------------------------------- | -------------- | ------------------------------------- |
| T1        | Recommandations basées sur les tendances (influenceurs) | 30 j/h         | +10% engagement                       |
| T2        | Personnalisation par historique d'achat                 | 25 j/h         | +8% taux de conversion                |
| T3        | Filtres avancés (budget, style, occasion)               | 20 j/h         | Amélioration satisfaction utilisateur |
| T4        | Système de wishlist et partage social                   | 25 j/h         | Viralité et fidélisation              |

---

### Phase 3 : Run - Évolutions fonctionnelles envisagées

<br>

**Justification** : Ces évolutions sont basées sur les benchmarks du secteur (apps concurrentes comme Vinted, Zalando) et sur les retours utilisateurs collectés lors des phases PoC et MVP beta.

---

### Phase 3 : Run - Budget et hypothèses

**Budget annuel estimé (RUN année 1)**

- Salaires (0.7 ETP) : 0.7 × 60 000€ = 42 000€
- Infrastructure cloud (hébergement, stockage, GPU réentraînement) : 8 000€
- Licences et outils (monitoring, analytics) : 2 000€
- **Total année 1 : 52 000€**

---

### Phase 3 : Run - Budget et hypothèses

**Hypothèses**

- Salaire moyen chargé : 60 000€/an pour profils tech seniors
- Coûts cloud : basés sur 400 000 utilisateurs actifs/an, 10 recommandations/utilisateur/mois, latence <3s
- Pas de coût supplémentaire pour support N1 (équipe service client existante formée pendant MVP)

**Justification des coûts**

Les coûts RUN représentent moins de 5% du CA additionnel généré (936 000€ sur 24 mois), ce qui est conforme aux standards du secteur pour des services digitaux à forte valeur ajoutée.

---

<!-- _class: lead -->
<!-- _paginate: false -->

## COÛTS

---

### Coûts PoC : Équipe (4 personnes à temps partiel)

| Profil                        | Charge      | TJM  | Coût        |
| ----------------------------- | ----------- | ---- | ----------- |
| Data Scientist / ML Engineer  | 50% (6 sem) | 600€ | **9 000€**  |
| Data Engineer                 | 40% (6 sem) | 550€ | **6 600€**  |
| MLOps Engineer                | 20% (6 sem) | 550€ | **3 300€**  |
| Product Owner / UX Researcher | 30% (6 sem) | 500€ | **4 500€**  |
| **TOTAL ÉQUIPE**              |             |      | **23 400€** |

**Hypothèses de chiffrage**

- 1 semaine = 5 jours ouvrés
- TJM basés sur les tarifs marché 2025 pour profils seniors (expérience 5+ ans)
- Charge exprimée en % d'allocation sur la période (ex: 50% = 15 jours sur 6 semaines)

---

### Infrastructure technique

**Environnement cloud (Azure)**

- **GPU** pour entraînement : VM **NC6s_v3** (1× V100 16GB) : **220€**
- **Stockage** Azure Blob : **2€**
- **Transfert** de données : **7,50€**

**Bases de données et indexation vectorielle**

- **FAISS** (open-source) : **0€**

**Outils de ML et monitoring**

- **MLflow** + **Weights & Biases** (plans gratuits) : **0,50€**

**Total infrastructure (Approche 1) : ~230€**

---

### Chiffrage global du PoC

<br>

| Poste de dépense             | Approche 1 (Recommandée) | Approche 2  |
| ---------------------------- | ------------------------ | ----------- |
| Ressources humaines          | 23 400€                  | 23 400€     |
| Infrastructure cloud (Azure) | 230€                     | 1 610€      |
| Licences logicielles         | 0€                       | 0€          |
| Contingence (10%)            | 2 363€                   | 2 501€      |
| **TOTAL**                    | **25 993€**              | **27 511€** |

---

### Coûts projet total (PoC + MVP + Run 24 mois)

<br>

| Phase                 | Durée       | Détail                              | Coût         |
| --------------------- | ----------- | ----------------------------------- | ------------ |
| PoC                   | 6 semaines  | Équipe (28 j/h) + infra             | **26 000€**  |
| MVP (développement)   | 6 mois      | Équipe (274 j/h) + infra + licences | **150 000€** |
| Run (infra + support) | 24 mois     | Équipe 0.7 ETP/an + infra cloud     | **40 000€**  |
| **TOTAL**             | **30 mois** |                                     | **216 000€** |

---

### Justification du chiffrage MVP (150 000€)

**Décomposition détaillée**

- **Ressources humaines** : 274 j/h × 400€ (TJM moyen) = **109 600€**
  - 2 dev mobile (80 j/h), 1 backend dev (60 j/h), 1 MLOps (30 j/h), 1 QA (40 j/h), 1 PO (40 j/h), 1 Data Scientist (20 j/h), 1 Juriste (4 j/h)
- **Infrastructure cloud** : hébergement production, stockage, GPU réentraînement = **10 000€**
- **Licences et outils** : App Store, Google Play, outils de monitoring = **5 000€**

---

### Justification du chiffrage MVP (150 000€)

- **Marketing et communication** : campagne de lancement = **10 000€**
- **Contingence (15%)** : buffer pour absorber les imprévus = **15 400€**
- **TOTAL MVP** : **150 000€**

**Hypothèses clés**

- TJM moyen pondéré : 400€ (profils juniors à seniors, prestataires ou internes)
- Durée : 6 mois calendaires (répartition des charges sur la période)
- Infrastructure : basée sur 500 utilisateurs beta puis montée en charge progressive

---

### Projection pluriannuelle

<br>

| Année | CA supplémentaire | Coûts cumulés | Bénéfice net cumulé |
| ----- | ----------------- | ------------- | ------------------- |
| An 1  | **468 000€**      | 176 000€      | **+292 000€**       |
| An 2  | **468 000€**      | 216 000€      | **+720 000€**       |
| An 3  | **500 000€**      | 240 000€      | **+980 000€**       |

<br>

**ROI = 333%** sur 24 mois
**Payback : 5,5 mois** après lancement du MVP

---

<!-- _class: lead -->
<!-- _paginate: false -->

## SYNTHÈSE ET RECOMMANDATIONS

---

### Tableau récapitulatif : PoC vs MVP vs RUN (1/2)

| Critère           | **PoC**                             | **MVP**                                | **RUN**                               |
| ----------------- | ----------------------------------- | -------------------------------------- | ------------------------------------- |
| **Durée**         | 6 semaines                          | 6 mois                                 | 24 mois (puis continu)                |
| **Équipe**        | 4 personnes (temps partiel)         | 6-8 personnes (temps plein ou partiel) | 0.7 ETP (3 personnes à temps partiel) |
| **Charge totale** | 28 jours/homme                      | 274 jours/homme                        | ~50 j/h par an                        |
| **Budget**        | 26 000€                             | 150 000€                               | 20 000€/an                            |
| **Périmètre**     | Moteur de recommandation uniquement | Application mobile complète            | Exploitation + évolutions continues   |

---

### Tableau récapitulatif : PoC vs MVP vs RUN (2/2)

| Critère          | **PoC**                                 | **MVP**                             | **RUN**                            |
| ---------------- | --------------------------------------- | ----------------------------------- | ---------------------------------- |
| **Livrables**    | Prototype + rapport de validation       | App iOS/Android en production       | Nouvelles features + optimisations |
| **Données**      | Datasets publics anonymisés             | Données réelles de 500 beta-users   | Données de 400 000 utilisateurs/an |
| **RGPD**         | Non applicable (pas de données réelles) | Conformité complète requise         | Maintien de la conformité          |
| **Décision clé** | Go/No-Go pour MVP                       | Lancement public ou pivot           | Roadmap d'évolutions               |
| **KPIs**         | Précision (≥70%), latence (<3s)         | Taux de conversion, engagement, NPS | MAU, CA additionnel, ROI           |

---

### Recommandations stratégiques

**1. Approche privilégiée : Vision Transformer + Recherche par similarité**

- Meilleur compromis coût/rapidité/résultats pour le PoC
- Technologie mature et éprouvée (CLIP, FAISS)
- Possible évolution vers l'Approche 2 (multimodal) si besoin identifié après analyse des résultats PoC

---

### Recommandations stratégiques

**2. Criticité de la phase PoC**

- Le PoC est un investissement limité (26 000€, 6 semaines) qui permet de valider la faisabilité avant d'engager 150 000€ dans le MVP
- Risque principal : précision insuffisante du modèle (<70%) → arrêt du projet ou nécessité d'explorer l'Approche 2
- Recommandation : impliquer le COMEX dès la restitution S6 pour décision rapide

---

### Recommandations stratégiques (suite)

**3. Facteurs clés de succès du MVP**

- **UX/UI irréprochable** : l'adoption dépend de la fluidité de l'expérience utilisateur
- **Conformité RGPD stricte** : risque réputationnel et légal élevé si non-respect
- **Monitoring en temps réel** : capacité à détecter et corriger rapidement les problèmes en production
- **Communication efficace** : campagne de lancement bien orchestrée pour atteindre les 400 000 utilisateurs cibles

---

### Recommandations stratégiques (suite)

**4. Anticipation de la phase RUN**

- Prévoir dès le MVP la collecte des données de feedback nécessaires au réentraînement (clics, achats, likes/dislikes)
- Documenter le code et l'architecture pour faciliter la passation à l'équipe RUN (turnover possible)
- Négocier des instances réservées Azure pour optimiser les coûts cloud sur 24 mois (~15-20% d'économies)

---

### Risques identifiés et mitigation (1/2)

<br>

| Risque                                  | Impact | Probabilité | Mitigation proposée                                            |
| --------------------------------------- | ------ | ----------- | -------------------------------------------------------------- |
| Précision du modèle insuffisante (<70%) | Élevé  | Moyenne     | Exploration Approche 2, augmentation du dataset d'entraînement |
| Dépassement budgétaire MVP              | Moyen  | Moyenne     | Contingence 15% incluse, suivi hebdomadaire des dépenses       |
| Adoption utilisateur faible (<100k MAU) | Élevé  | Faible      | Campagne marketing renforcée, A/B testing UX, parrainage       |

---

### Risques identifiés et mitigation (2/2)

<br>

| Risque                                      | Impact | Probabilité | Mitigation proposée                                                        |
| ------------------------------------------- | ------ | ----------- | -------------------------------------------------------------------------- |
| Non-conformité RGPD                         | Élevé  | Faible      | Audit juridique avant lancement, nomination DPO, tests d'intrusion annuels |
| Turnover équipe technique                   | Moyen  | Moyenne     | Documentation exhaustive, pair programming, code reviews systématiques     |
| Dégradation de la performance en production | Moyen  | Faible      | Monitoring 24/7, alertes automatiques, procédure de rollback documentée    |

---

### ROI et recommandation finale

**Projection financière**

- **Investissement total** : 216 000€ sur 30 mois
- **CA additionnel attendu** : 936 000€ sur 24 mois (après lancement MVP)
- **ROI** : **333%** sur 24 mois
- **Payback période** : **5,5 mois** après lancement MVP

---

### ROI et recommandation finale

**Recommandation**

**Lancement du PoC recommandé**

Le projet présente un **ROI très attractif** (333%) avec un **risque maîtrisé** grâce à l'approche par étapes (PoC → MVP → RUN). L'investissement initial du PoC (26 000€) est justifié au regard du potentiel business (+936 000€ CA sur 24 mois) et des retours d'expérience positifs du secteur (Zalando, ASOS, Vinted).

Le principal risque (précision du modèle insuffisante) sera évalué dès la fin du PoC, permettant une décision éclairée avant d'engager le budget MVP.

---

<!-- _class: lead -->
<!-- _paginate: false -->

## ANNEXES

---

#### Schéma d'architecture du système de recommandation

<style scoped>
img {
  display: block;
  margin: 0 auto;
}
</style>

![w:500px h:500px](graphique.png)

---

## Prochaines étapes post-PoC

1. **Validation COMEX et allocation budget MVP** (1 semaine)
2. **Industrialiser la solution de recommandation retenue** (8 semaines)
3. **Développer l'application mobile avec gestion des utilisateurs** (12 semaines)
4. **Implémenter les fonctionnalités complémentaires** (10 semaines)
5. **Intégrer avec le système e-commerce existant** (6 semaines)
6. **Déployer progressivement auprès des utilisateurs** (8 semaines)
