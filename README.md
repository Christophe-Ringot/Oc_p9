# Fashion-Insta : cadrage d'un projet IA de recommandation de vêtements

![Type](https://img.shields.io/badge/Type-cadrage_de_projet_IA-5E6AD2)
![Marp](https://img.shields.io/badge/Marp-présentation-0288D1)
![CLIP](https://img.shields.io/badge/Modèle_envisagé-CLIP-412991)
![FAISS](https://img.shields.io/badge/Recherche_envisagée-FAISS-0467DF)
![Azure](https://img.shields.io/badge/Cloud_envisagé-Azure-0078D4)
![RGPD](https://img.shields.io/badge/RGPD-analyse_des_risques-2E7D32)

Dossier de cadrage d'une application mobile qui **recommande des vêtements à partir
des photos de l'utilisateur**. Il traduit un besoin métier en projet IA chiffré :
approche technique, critères de succès, architecture, planning, budget, rentabilité et
protection des données personnelles.

> Projet 9 de la formation **AI Engineer** d'OpenClassrooms : « Réalisez le cadrage
> d'un projet IA ».
> Le scénario (enseigne de mode Fashion-Insta) est pédagogique.

> **À propos de ce dépôt** : il contient un document de cadrage, pas une application.
> Aucun modèle n'a été entraîné : les performances citées sont des **objectifs**, pas
> des résultats.

## Sommaire

- [Contexte](#contexte)
- [L'essentiel du cadrage](#lessentiel-du-cadrage)
- [Approche technique](#approche-technique)
- [Critères de succès](#critères-de-succès)
- [Planning et budget](#planning-et-budget)
- [Protection des données](#protection-des-données)
- [Contenu du dépôt](#contenu-du-dépôt)
- [Consulter le document](#consulter-le-document)
- [Limites](#limites)
- [Pistes d'amélioration](#pistes-damélioration)

## Contexte

Fashion-Insta réalise 10,4 millions d'euros de chiffre d'affaires, répartis à parts
égales entre 11 magasins et un site e-commerce. Son catalogue compte 875 références.

La direction produit veut lancer une application mobile : l'utilisateur photographie
ses vêtements et reçoit des propositions du même style. Avant d'investir, le comité de
direction (COMEX) attend des réponses à quatre questions :

1. **L'IA peut-elle le faire**, et comment le vérifier rapidement ?
2. **Combien cela coûte-t-il**, et avec quels profils ?
3. **Quand le projet devient-il rentable** ?
4. **Les photos des utilisateurs sont-elles protégées** ?

## L'essentiel du cadrage

| Sujet                | Proposition                                                            |
| -------------------- | ---------------------------------------------------------------------- |
| Première étape       | un PoC (preuve de concept) de 6 semaines, limité à la recommandation   |
| Budget du PoC        | environ 26 000 €                                                       |
| Approche retenue     | comparer les images avec CLIP et une recherche par similarité          |
| Objectif principal   | 70 % de recommandations jugées pertinentes par 20 testeurs             |
| Gain estimé          | 936 000 € de chiffre d'affaires en plus sur 24 mois                    |
| Décision attendue    | poursuivre ou arrêter à la fin de chaque étape                         |

Le gain repose sur l'étude marketing fournie : +14 % de ventes en ligne (728 000 €) et
+4 % en magasin (208 000 €).

**Recommandation : lancer le PoC.** Il permet de tester le principal risque, la qualité
des recommandations, avant d'engager le budget de l'application complète.

## Approche technique

Deux approches ont été comparées :

| Critère             | 1. Similarité d'images (retenue)               | 2. Modèle multimodal                         |
| ------------------- | ---------------------------------------------- | -------------------------------------------- |
| Principe            | CLIP transforme les images en vecteurs, puis on cherche les plus proches | un modèle analyse la garde-robe et décrit des recommandations |
| Points forts        | rapide à mettre en place, coût maîtrisé, résultats mesurables | comprend mieux le style global, peut expliquer ses choix |
| Points faibles      | propositions parfois trop semblables           | plus lent, moins prévisible                  |
| Coût estimé du PoC  | 25 993 €                                       | 27 511 €                                     |

L'approche 2 reste une option si la première n'atteint pas ses objectifs.

```mermaid
flowchart TB
    U[Application mobile<br/>ou interface web] -->|HTTPS| A[API FastAPI]
    A --> P[Préparation des images<br/>redimensionnement, validation]
    A --> R[Service de recommandation<br/>règles métier, filtres]
    P --> M[Modèle CLIP<br/>image vers vecteur]
    R --> M
    M --> V[(Base vectorielle<br/>FAISS)]
    D[(Catalogue<br/>PostgreSQL et Blob Storage)] --> V
    V --> T[Produits les plus proches]
```

Le PoC s'appuierait sur le catalogue interne et sur des jeux de données publics
(DeepFashion2, Street2Shop), sans aucune photo de client. L'hébergement est prévu sur
Azure, partenaire cloud de l'entreprise, en Union européenne.

## Critères de succès

Ces seuils, fixés avant le PoC, servent à décider de la suite :

| Type      | Critère                                         | Objectif         |
| --------- | ----------------------------------------------- | ---------------- |
| Métier    | recommandations jugées pertinentes              | 70 % ou plus     |
| Métier    | intention d'achat des testeurs                  | 25 % ou plus     |
| Métier    | satisfaction globale                            | 3,5 sur 5 ou plus |
| Technique | précision sur les 5 premières recommandations   | 70 % ou plus     |
| Technique | temps de traitement                             | moins de 3 s     |
| Technique | erreurs d'analyse d'image                       | moins de 5 %     |

Une recommandation est pertinente si le testeur peut dire : « Je porterais volontiers
cet article avec les vêtements de ma garde-robe ».

## Planning et budget

```mermaid
flowchart LR
    P[PoC<br/>6 semaines] --> D1{Faisable ?}
    D1 -->|oui| M[MVP<br/>6 mois]
    D1 -->|non| S1[Arrêt ou approche 2]
    M --> D2{Adopté ?}
    D2 -->|oui| R[Exploitation<br/>24 mois]
    D2 -->|non| S2[Pivot ou arrêt]
```

| Phase         | Objectif                                             | Budget prévu |
| ------------- | ---------------------------------------------------- | ------------ |
| PoC           | valider le moteur de recommandation                  | 26 000 €     |
| MVP           | application complète, testée par 500 utilisateurs    | 150 000 €    |
| Exploitation  | suivi, réentraînement trimestriel, évolutions        | 40 000 €     |
| **Total**     |                                                      | **216 000 €** |

Avec ces hypothèses, le document annonce un retour sur investissement de **333 % sur
24 mois** et un projet remboursé en 5,5 mois après le lancement. Ces chiffres sont à
lire avec les réserves indiquées dans les [limites](#limites).

## Protection des données

Le PoC n'utilise aucune donnée personnelle de client. Pour la suite, le document relie
chaque risque à des mesures concrètes :

| Risque                             | Mesures prévues                                                    |
| ---------------------------------- | ------------------------------------------------------------------ |
| Fuite de photos                    | chiffrement, accès restreints, tests d'intrusion annuels           |
| Usage non consenti                 | consentement explicite, finalité limitée, retrait à tout moment    |
| Conservation excessive             | suppression automatique des photos après 30 jours                  |
| Droit à l'effacement non respecté  | suppression complète sous 48 heures, avec confirmation             |
| Identification d'une personne      | floutage des visages, séparation des identités et des photos       |
| Transfert hors UE                  | hébergement exclusif en Union européenne                           |

Il liste aussi les bases légales, les rôles (dont la nomination d'un DPO) et les
documents à produire, notamment l'analyse d'impact (AIPD).

## Contenu du dépôt

| Fichier | Contenu |
| ------- | ------- |
| [`cadrage_poc_recommandation.md`](cadrage_poc_recommandation.md) | présentation complète, au format Marp |
| [`graphique.png`](graphique.png) | schéma d'architecture d'origine |
| [`P11_Expression_de_besoins_métiers.pdf`](P11_Expression_de_besoins_me%CC%81tiers.pdf) | besoins métiers et chiffres fournis au départ |

## Consulter le document

Le plus simple est de lire [le cadrage](cadrage_poc_recommandation.md) directement sur
GitHub.

Pour l'afficher sous forme de diapositives, cloner le dépôt, puis ouvrir le fichier dans
VS Code avec l'extension
[Marp](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode) :

```bash
git clone https://github.com/Christophe-Ringot/OC_P9_Cadrage_Recommandation_Mode.git
```

Le thème graphique d'origine n'est pas inclus : l'apparence sera celle par défaut de
Marp.

## Limites

- **Cadrage théorique** : aucune hypothèse technique n'a encore été testée.
- **Rentabilité optimiste** : le calcul compare les coûts au chiffre d'affaires
  supplémentaire, pas à la marge, qui serait plus faible.
- **Coût d'exploitation à clarifier** : le budget global retient 20 000 € par an, alors
  que le détail aboutit à 52 000 €. Avec ce second chiffre, le coût total passerait à
  280 000 € et le retour sur investissement à environ 234 %.
- **Charge du PoC à harmoniser** : le planning compte 28 jours de travail, mais le budget
  en finance 42.
- **Gain dépendant du marketing** : les hausses de 14 % et 4 % viennent d'une étude
  fournie, non vérifiée ici.
- **Vecteurs d'images** : le document prévoit de les garder après la suppression des
  photos. Reliés à un compte, ils doivent être traités comme des données personnelles,
  avec une durée de conservation définie.

## Pistes d'amélioration

- Recalculer la rentabilité sur la marge, avec un scénario prudent et un scénario
  favorable.
- Harmoniser les coûts et les charges entre les différentes parties du document.
- Ajouter un graphique des gains et des coûts cumulés dans le temps.
- Réaliser un premier test avec CLIP non réentraîné, pour situer le niveau de départ.
- Comparer plus finement FAISS et la recherche vectorielle d'Azure pour la production.

## Auteur

**Christophe Ringot** : [GitHub](https://github.com/Christophe-Ringot) ·
[Hugging Face](https://huggingface.co/christophe-ringot)
