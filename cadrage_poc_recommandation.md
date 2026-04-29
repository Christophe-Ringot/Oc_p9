# Cadrage du Proof of Concept - Outil de recommandation Fashion-Insta

## 1. Contexte du projet

Fashion-Insta réalise un chiffre d'affaires de 10,4 millions d'euros, réparti équitablement entre 11 magasins physiques et son site e-commerce. L'entreprise propose environ 875 références uniques couvrant différentes catégories de vêtements et styles, allant de l'essentiel urbain au bohème féminin.

Le site e-commerce enregistre 950 000 visiteurs uniques par an. Selon une étude de marché, l'application mobile de recommandation devrait augmenter le CA Web de 14% et le CA en magasin de 4% sur 24 mois, avec une cible estimée de 400 000 utilisateurs annuels.

## 2. Objectif du PoC

L'objectif de ce PoC est de valider la faisabilité technique de la fonctionnalité centrale de recommandation de vêtements basée sur les photos des utilisateurs. Cette brique technique d'IA/ML conditionne la viabilité de l'ensemble du projet.

Le PoC se concentre sur la capacité à analyser les photos de vêtements portés par les utilisateurs pour leur proposer des articles correspondant à leurs goûts, sans développer l'application complète.

## 3. Périmètre du PoC

### Fonctionnalité centrale retenue

Recommandation de vêtements à partir des photos de la garde-robe de l'utilisateur :

- Analyse des photos uploadées par l'utilisateur
- Extraction des caractéristiques vestimentaires (style, couleurs, coupes)
- Proposition de produits du catalogue Fashion-Insta correspondant aux préférences détectées

### Hors périmètre du PoC

Les éléments suivants ne seront pas traités pendant le PoC :

- Gestion des comptes utilisateurs et authentification
- Interface utilisateur complète
- Recommandations basées sur les tendances et influenceurs
- Changement de couleur ou modification virtuelle des vêtements
- Système d'avis et de feedback
- Fonctionnalités RGPD
- Intégration avec le système e-commerce

## 4. Approches techniques envisagées

### Approche 1 : Vision Transformer + Recherche par similarité

**Principe**

- Utilisation d'un modèle de vision pré-entraîné pour encoder les images en embeddings
- Création d'une base vectorielle des 875 références produits Fashion-Insta
- Recherche des produits les plus similaires aux vêtements de l'utilisateur par calcul de distance cosinus

**Données d'entrée**

- Photos des vêtements portés par l'utilisateur
- Images des produits du catalogue (plusieurs angles disponibles)
- Tags de style et descriptions des produits

**Pipeline d'entraînement et déploiement**

1. **Préparation des données** (3 jours)
   - Extraction et centralisation des 875 références produits
   - Création d'un dataset d'entraînement : 10 000 images issues de DeepFashion2 et Street2Shop
   - Augmentation des données (rotations, recadrages, variations de luminosité)
   - Création d'un set de validation (15% des données) et test (15%)

2. **Entraînement du modèle** (5 jours)
   - Fine-tuning de CLIP (OpenAI) sur le domaine fashion
   - Architecture : ViT-B/32 (88M paramètres) ou ViT-L/14 (307M paramètres)
   - Batch size : 32 images, Learning rate : 1e-5 avec scheduler
   - 10 epochs avec early stopping si pas d'amélioration après 3 epochs
   - Utilisation de GPU cloud (Azure NC6s_v3 : 1x V100 16GB)

3. **Indexation vectorielle** (2 jours)
   - Génération des embeddings pour les 875 produits (dimension 512)
   - Stockage dans une base vectorielle (FAISS ou Azure Cognitive Search)
   - Indexation optimisée pour recherche k-NN rapide (< 100ms)

**Algorithme**

- Modèle : CLIP (Contrastive Language-Image Pre-training) ou ViT (Vision Transformer)
- Encodage des images en vecteurs de dimension 512 ou 768
- Recherche des k plus proches voisins dans l'espace d'embeddings
- Post-processing : filtrage par catégorie si applicable, diversification des résultats

**Métriques d'évaluation**

Métriques quantitatives (mesurées sur set de test) :

- **Précision** : proportion de produits pertinents dans les 5 premières recommandations (cible : ≥70%)
- **Recall** : proportion d'articles pertinents retrouvés (cible : ≥60%)
- **mAP (mean Average Precision)** : qualité globale du ranking (cible : ≥0.65)

Métriques qualitatives (panel utilisateurs) :

- Taux d'acceptation : validation manuelle par 20 testeurs internes (cible : 70%)
- Score de pertinence moyen sur échelle 1-5 (cible : ≥3.5/5)
- Diversité des recommandations : distance cosinus moyenne entre les 5 produits recommandés (cible : ≥0.3)

**Volumes de données estimés**

Dataset d'entraînement :

- 10 000 images de vêtements portés (DeepFashion2, Street2Shop)
- 875 références produits × 3-5 angles = ~3 500 images produits
- Espace de stockage requis : ~50 GB (images brutes + embeddings)

Dataset de validation/test :

- 1 500 images validation
- 1 500 images test
- 100 scénarios utilisateur simulés (garde-robe de 5-10 photos)

**Avantages**

- Rapidité de mise en œuvre avec des modèles pré-entraînés
- Bonne généralisation grâce au pré-entraînement sur des millions d'images
- Pas besoin d'un grand volume de données d'entraînement spécifiques
- Performance de recherche rapide avec indexation vectorielle

**Inconvénients**

- Recommandations parfois trop littérales (propose des articles très similaires)
- Difficulté à capturer des préférences de style subtiles
- Nécessite une indexation vectorielle efficace pour passer à l'échelle

### Approche 2 : Modèle multimodal avec fine-tuning

**Principe**

- Fine-tuning d'un modèle multimodal (GPT) sur des données de préférences vestimentaires
- Le modèle analyse plusieurs photos de la garde-robe pour comprendre le style global
- Génération de recommandations textuelles puis matching avec le catalogue

**Données d'entrée**

- Ensemble de photos de la garde-robe utilisateur (3 à 10 images)
- Catalogue produits avec images et métadonnées
- Dataset synthétique de préférences (à créer ou trouver)

**Pipeline d'entraînement et déploiement**

1. **Préparation des données** (5 jours)
   - Création d'un dataset de garde-robes utilisateur : 500 profils simulés avec 5-10 photos chacun
   - Annotations de style : mapping manuel vers préférences (minimaliste, bohème, urbain, etc.)
   - Génération de paires : garde-robe, recommandations idéales
   - Utilisation de FACAD (Fashion Compatibility) pour cohérence stylistique

2. **Fine-tuning du modèle** (7 jours)
   - Option A : LLaVA-13B hébergé (nécessite GPU A100 40GB, coût environ $2/h)
   - Option B : GPT-4 Vision via API (coût environ $0.01/image, budget estimé : $500 pour tests)
   - Entraînement sur 2 500 exemples : garde-robe, critères de style, produits pertinents
   - Validation sur 500 exemples

3. **Système de matching** (3 jours)
   - Génération de requêtes structurées (JSON avec critères : style, couleurs, matières, coupes)
   - Recherche sémantique dans le catalogue avec embeddings textuels
   - Fusion des scores (similarité visuelle + cohérence stylistique)

**Algorithme**

- Modèle : LLaVA-13B ou GPT-4 Vision via API
- Analyse du style global à partir de plusieurs images
- Génération de critères de recherche structurés
- Matching avec le catalogue par requête sémantique

**Métriques d'évaluation détaillées**

Métriques quantitatives :

- **Cohérence stylistique** : mesurée via modèle pré-entraîné FACAD (cible : score ≥0.75/1)
- **Diversité** : distance moyenne entre produits recommandés (cible : ≥0.35)
- **Temps d'inférence** : latence totale pour générer 5 recommandations (cible : <5s)

Métriques qualitatives :

- Taux de satisfaction utilisateur (notation 1-5, cible : >3.5/5)
- Pertinence des explications générées (évaluation qualitative sur 50 cas)
- Créativité des associations (évaluation par panel d'experts mode : 2 stylistes)

**Volumes de données estimés**

Dataset d'entraînement :

- 500 garde-robes simulées × 7 photos = 3 500 images
- 2 500 exemples de recommandations annotées manuellement
- Si GPT-4 Vision : ~5 000 appels API pour fine-tuning et validation
- Espace de stockage : ~80 GB (images + logs d'inférence + embeddings textuels)

**Avantages**

- Meilleure compréhension du contexte et du style global
- Capacité à gérer des demandes complexes
- Recommandations plus variées et créatives
- Possibilité d'expliquer les choix en langage naturel

**Inconvénients**

- Coût plus élevé si utilisation d'API externes
- Temps de réponse potentiellement plus long
- Nécessite des données de fine-tuning de qualité
- Moins prévisible dans les résultats

### Approche recommandée

**Approche 1 (Vision Transformer + Recherche par similarité)** pour le PoC initial.

Cette approche offre le meilleur compromis entre rapidité de mise en œuvre, coûts maîtrisés et résultats mesurables. Elle permettra de valider rapidement la faisabilité technique et l'appétence des utilisateurs. L'approche 2 pourra être explorée dans une phase ultérieure si le PoC est concluant.

## 5. Données nécessaires

### Données internes disponibles

- 875 références produits avec images multiples
- Descriptions et tags de style
- Prix de vente
- Actuellement non centralisées (3 jours-homme de Data Engineering nécessaires pour extraction)

### Datasets externes à identifier

Pour entraîner et tester l'algorithme, nous rechercherons des datasets publics comprenant :

- Images de vêtements portés (street fashion, lookbooks)
- Annotations de style vestimentaire
- Paires image-utilisateur / préférences-produits

Datasets candidats :

- DeepFashion2 (images de vêtements avec annotations détaillées)
- FACAD (Fashion Compatibility And Diagnosis)
- Street2Shop (matching entre photos street et produits)

## 6. Critère de succès du PoC

Le PoC sera considéré comme réussi si :

**Critère métier principal**
Au moins 70% des recommandations sont jugées pertinentes par un panel de 20 testeurs internes représentatifs de la cible client Fashion-Insta. La pertinence est définie comme : "Je porterais volontiers cet article avec les vêtements de ma garde-robe".

**Critères techniques complémentaires**

- Temps de traitement inférieur à 3 secondes par recommandation
- Capacité à traiter 875 références produits avec architecture extensible à 5000 références
- Taux d'erreur d'analyse d'image inférieur à 5%

## 7. Durée estimée du PoC

**6 semaines** décomposées ainsi :

- Semaine 1 : Collecte et préparation des données (extraction catalogue, recherche datasets)
- Semaines 2-3 : Développement et entraînement du modèle de recommandation
- Semaine 4 : Tests techniques et ajustements
- Semaine 5 : Tests utilisateurs avec panel interne
- Semaine 6 : Analyse des résultats et préparation de la restitution

Cette durée permet d'expérimenter avec plusieurs configurations du modèle tout en restant suffisamment courte pour rassurer le COMEX sur la capacité de l'équipe à livrer rapidement.

## 8. Ressources et profils nécessaires

### Équipe PoC (3 personnes à temps partiel)

**Data Scientist / ML Engineer (50% pendant 6 semaines)**

- Coût : 15 jours-homme × 600€/jour = **9 000€**
- Missions :
  - Sélection et adaptation du modèle de vision
  - Configuration du pipeline d'entraînement
  - Fine-tuning et optimisation des hyperparamètres
  - Évaluation des performances (métriques quantitatives)
  - Documentation technique du modèle

**Data Engineer (40% pendant 6 semaines)**

- Coût : 12 jours-homme × 550€/jour = **6 600€**
- Missions :
  - Extraction et centralisation des 875 références produits (3 jours)
  - Préparation et nettoyage des datasets externes (DeepFashion2, Street2Shop)
  - Mise en place de l'infrastructure de stockage vectoriel (FAISS/Pinecone)
  - Pipeline d'ingestion des images (normalisation, augmentation)
  - Monitoring des performances système

**UX Researcher / Product Owner (30% pendant 6 semaines)**

- Coût : 9 jours-homme × 500€/jour = **4 500€**
- Missions :
  - Définition du protocole de test utilisateur
  - Recrutement et animation du panel de 20 testeurs internes
  - Analyse des retours qualitatifs et calcul des métriques métier
  - Traduction des résultats en recommandations métier
  - Préparation de la restitution au COMEX

**Total coût équipe : 20 100€**

### Infrastructure technique détaillée

**Environnement cloud (Azure)**

- GPU pour entraînement :
  - VM NC6s_v3 (1× V100 16GB) : 2,75€/h × 80h = **220€**
  - Ou NC24s_v3 (4× V100 64GB) pour l'approche 2 : 11,00€/h × 100h = **1 100€**
- Stockage Azure Blob pour datasets : 50 GB × 0,020€/GB/mois × 2 mois = **2€**
- Transfert de données : ~100 GB × 0,075€/GB = **7,50€**

**Bases de données et indexation vectorielle**

- Option A : FAISS (open-source, auto-hébergé sur Azure VM) : **0€**
- Option B : Azure Cognitive Search avec index vectoriel : plan gratuit jusqu'à 50 MB : **0€**
- Option C : Pinecone (managed, multi-cloud) : plan Starter gratuit jusqu'à 1M vecteurs : **0€**

**Outils de ML et monitoring**

- MLflow (open-source) pour versioning des modèles : **0€**
- Weights & Biases (plan gratuit) pour tracking des expériences : **0€**
- Stockage des artifacts de modèles : 10 GB × 0,023€/GB/mois = **0,50€**

**Coûts supplémentaires éventuels (Approche 2)**

- API GPT-4 Vision : ~5 000 appels × 0,01€ = **500€**

**Total infrastructure (Approche 1) : ~230€**
**Total infrastructure (Approche 2) : ~1 610€**

### Chiffrage global du PoC

| Poste de dépense             | Approche 1 (Vision Transformer) | Approche 2 (Multimodal) |
| ---------------------------- | ------------------------------- | ----------------------- |
| Ressources humaines          | 20 100€                         | 20 100€                 |
| Infrastructure cloud (Azure) | 230€                            | 1 610€                  |
| Licences logicielles         | 0€                              | 0€                      |
| Contingence (10%)            | 2 033€                          | 2 171€                  |
| **TOTAL**                    | **22 363€**                     | **23 881€**             |

## 9. Architecture technique cible

### Schéma d'architecture du système de recommandation

![alt text](graphique.png)

### Composants détaillés

**1. Frontend (hors scope PoC)**

- Interface de test minimaliste (Streamlit ou React simple)
- Upload de 1 à 10 images de garde-robe
- Affichage des 5 produits recommandés avec images et métadonnées

**2. Backend API**

- Framework : FastAPI (Python) pour performances et documentation auto-générée
- Endpoints :
  - `POST /recommend` : upload d'images + retour des recommandations
  - `GET /products/{id}` : récupération des détails produit
- Hébergement : Azure VM (Standard B2s pour phase PoC) ou Azure App Service

**3. Service ML Inference**

- Modèle servi via TorchServe ou ONNX Runtime
- GPU pour inférence : NVIDIA T4 (16 GB VRAM, coût ~0,40€/h)
- Batch processing possible si volume élevé (non nécessaire pour PoC)

**4. Stockage vectoriel**

- FAISS : recherche k-NN en mémoire, performances excellentes (<50ms pour 875 vecteurs)
- Alternative Azure Cognitive Search : index vectoriel natif avec recherche hybride
- Alternative Pinecone : si besoin de scaling futur (millions de produits)

**5. Base de données produits**

- Azure Database for PostgreSQL pour métadonnées structurées
- Azure Blob Storage pour stockage des images produits
- Synchronisation quotidienne avec système e-commerce (futur)

### Flux de recommandation (cas nominal)

1. Utilisateur upload 3 photos de sa garde-robe → API Gateway
2. Service preprocessing : redimensionnement 224×224, normalisation
3. Modèle CLIP génère 3 embeddings (512-dim chacun)
4. Calcul d'un embedding moyen (ou sélection du plus représentatif)
5. Recherche k-NN dans FAISS : récupération des 10 produits les plus proches
6. Filtrage et ranking :
   - Exclusion des doublons de catégorie
   - Boost de diversité (pénalisation des articles trop similaires entre eux)
   - Application de filtres métier (stock disponible, prix)
7. Retour des 5 meilleures recommandations avec :
   - Image produit
   - Nom, prix, description
   - Score de similarité (0-100%)

### Scalabilité et performance

| Métrique                 | PoC (875 produits)  | Production (5 000 produits) |
| ------------------------ | ------------------- | --------------------------- |
| Latence totale           | <3s                 | <3s                         |
| Recherche vectorielle    | <50ms               | <100ms                      |
| Inférence ML (par image) | ~500ms              | ~500ms                      |
| Requêtes/seconde         | 10                  | 100                         |
| Infrastructure           | 1× T4 GPU, 8 GB RAM | 2× T4 GPU, load balancer    |

## 10. Prochaines étapes

Si le PoC est concluant, les étapes suivantes consisteront à :

1. **Industrialiser la solution de recommandation retenue** (8 semaines)
   - Migration vers infrastructure de production (Kubernetes, auto-scaling)
   - Monitoring avancé (Prometheus, Grafana)
   - A/B testing framework

2. **Développer l'application mobile avec gestion des utilisateurs** (12 semaines)
   - Design UI/UX complet
   - Authentification et gestion des profils
   - Intégration des recommandations via API

3. **Implémenter les fonctionnalités complémentaires** (10 semaines)
   - Recommandations basées sur tendances et influenceurs
   - Système de feedback utilisateur (like/dislike)
   - Conformité RGPD (consentement, portabilité, suppression)

4. **Intégrer avec le système e-commerce existant** (6 semaines)
   - Synchronisation catalogue en temps réel
   - Gestion des stocks et disponibilités
   - Tunnel d'achat depuis l'application

5. **Déployer progressivement auprès des utilisateurs** (8 semaines)
   - Phase beta : 500 testeurs externes
   - Analyse des métriques d'engagement (taux de conversion, panier moyen)
   - Déploiement général après validation

**Budget estimé post-PoC : 150 000€ - 200 000€** (développement complet sur 9-12 mois)

Le présent PoC se concentre exclusivement sur la validation de la brique technique centrale, condition nécessaire avant d'engager le développement complet de l'application.
