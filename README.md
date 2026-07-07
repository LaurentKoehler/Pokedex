# Pokédex React

> Projet personnel en cours de développement.

Application web permettant de parcourir les Pokémon, de les rechercher, de les filtrer et de consulter leurs caractéristiques détaillées.

Ce projet est réalisé dans le cadre de ma formation en développement web. Il me permet de pratiquer React, TypeScript, la consommation d’une API externe, la gestion d’état avec React Context, l’accessibilité et les tests automatisés.

Projet non officiel, sans affiliation avec The Pokémon Company, Nintendo, Game Freak ou Creatures Inc.

## Démonstration

La démonstration en ligne sera ajoutée une fois la V1 terminée.

**Lien :** à venir

## Aperçu

Les captures d’écran seront ajoutées au fur et à mesure du développement.

### Liste principale

<!-- Remplacer par une véritable capture -->
![Liste principale du Pokédex](./docs/screenshots/pokedex-list.png)

### Fiche détaillée

<!-- Remplacer par une véritable capture -->
![Fiche détaillée d’un Pokémon](./docs/screenshots/pokemon-details.png)

### Comparateur

<!-- Remplacer par une véritable capture -->
![Comparateur de Pokémon](./docs/screenshots/pokemon-comparison.png)

## Fonctionnalités prévues pour la V1

- [ ] Liste des Pokémon avec chargement progressif
- [ ] Noms français et recherche en français ou en anglais
- [ ] Recherche par numéro du Pokédex national
- [ ] Filtre par génération
- [ ] Filtre par type principal ou secondaire
- [ ] Tri par numéro, nom, type, taille, poids et statistiques
- [ ] Cartes colorées selon le ou les types
- [ ] Fiche détaillée pour chaque Pokémon
- [ ] Formes régionales et variantes exploitables
- [ ] Affichage normal et shiny
- [ ] Statistiques sous forme de barres horizontales
- [ ] Faiblesses, résistances et immunités
- [ ] Chaîne et conditions d’évolution
- [ ] Favoris conservés dans le navigateur
- [ ] Comparaison de deux Pokémon
- [ ] Interface responsive et accessible
- [ ] Tests automatisés ciblés

## Stack

- React
- TypeScript
- Tailwind CSS
- DaisyUI
- React Context
- Fetch API
- PokéAPI
- React Router
- Vitest
- React Testing Library

## Objectifs pédagogiques

Ce projet me permet de travailler :

- la création de composants React réutilisables ;
- les hooks React et les hooks personnalisés ;
- le typage des données avec TypeScript ;
- la consommation et la transformation de données REST ;
- la gestion des états de chargement et d’erreur ;
- la gestion d’un état global avec React Context ;
- le stockage local avec `localStorage` ;
- le routage côté client ;
- l’accessibilité ;
- le responsive design ;
- l’écriture de tests ciblés ;
- l’organisation d’un projet destiné à être présenté sur GitHub.

---

# Documentation technique

## Prérequis

- Node.js
- npm

## Installation

Cloner le dépôt :

```bash
git clone <URL_DU_DEPOT>
```

Accéder au dossier :

```bash
cd <NOM_DU_PROJET>
```

Installer les dépendances :

```bash
npm install
```

## Lancer le projet en local

```bash
npm run dev
```

L’adresse locale est indiquée dans le terminal.

## Compiler le projet

```bash
npm run build
```

## Prévisualiser la version compilée

```bash
npm run preview
```

## Lancer les tests

```bash
npm run test
```

## Vérifier le code

```bash
npm run lint
```

## Structure prévue

```text
src/
├── app/          # Routes, providers et assemblage global
├── assets/       # Images et icônes locales
├── components/   # Composants partagés
├── constants/    # Routes, couleurs et libellés stables
├── contexts/     # États globaux React Context
├── features/     # Fonctionnalités organisées par domaine
├── hooks/        # Hooks réutilisables
├── pages/        # Pages liées aux routes
├── services/     # Appels à la PokéAPI
├── tests/        # Tests automatisés
├── types/        # Types API et modèles internes
└── utils/        # Fonctions utilitaires
```

La structure pourra évoluer si les besoins réels du projet le justifient.

## Langues

L’interface de la V1 est en français.

Les noms techniques du code sont écrits en anglais : composants, variables, fonctions, fichiers, hooks, contexts et types.

Une interface anglaise pourra être ajoutée dans une version ultérieure.

## Gestion des données

Les données sont récupérées depuis la PokéAPI avec la fonction native `fetch`.

Les appels réseau sont regroupés dans le dossier `services`. Les composants ne construisent pas directement les URL de l’API.

Les réponses brutes utiles sont typées, puis transformées en modèles plus simples adaptés aux besoins de l’interface.

## Gestion de l’état

React Context est utilisé pour les états réellement partagés.

Le contexte des filtres peut gérer :

- la recherche ;
- la génération ;
- le type ;
- le tri ;
- le nombre de résultats à charger ;
- le filtre des favoris.

Un contexte séparé gère les favoris et leur persistance dans `localStorage`.

Les états propres à un seul composant restent locaux.

## Liste et chargement progressif

La liste affiche uniquement la variété par défaut de chaque espèce.

Vingt Pokémon sont affichés initialement. L’utilisateur peut choisir un palier de 20, 50 ou 100, puis utiliser un bouton `Charger plus`.

Un compteur indique le nombre de Pokémon visibles par rapport au nombre total de résultats filtrés.

## Recherche

La recherche doit accepter :

- le nom français ;
- le nom anglais ;
- le numéro national ;
- un nom partiel.

La stratégie d’indexation des noms français devra éviter de charger individuellement toutes les espèces au démarrage.

## Filtres et tri par type

Un Pokémon à deux types est inclus lorsqu’un filtre correspond à son type principal ou secondaire.

Lorsqu’un type est filtré :

1. les Pokémon dont il est le type principal apparaissent d’abord ;
2. ceux dont il est le type secondaire apparaissent ensuite ;
3. le tri sélectionné s’applique à l’intérieur de chaque groupe.

## Formes alternatives et shiny

La liste principale affiche uniquement la forme par défaut.

La fiche détaillée permet de choisir une variante exploitable possédant une image, puis de basculer indépendamment entre son apparence normale et shiny.

Le changement de forme peut mettre à jour l’image, les types, les statistiques, la taille, le poids, les talents et les relations de types.

## Faiblesses et résistances

Les relations défensives sont calculées à partir des types du Pokémon :

- `×4` : double faiblesse ;
- `×2` : faiblesse ;
- `×0,5` : résistance ;
- `×0,25` : double résistance ;
- `×0` : immunité.

Les valeurs neutres `×1` ne sont pas affichées.

Le calcul ne prend pas en compte les talents, les objets ou les règles spécifiques à une version du jeu.

## Évolutions

La chaîne d’évolution présente chaque Pokémon sous forme de minicard cliquable.

Les conditions disponibles dans la PokéAPI sont affichées entre les étapes : niveau, objet, échange, bonheur, moment de la journée, lieu ou autres conditions disponibles.

## Favoris

Les favoris sont enregistrés dans `localStorage`.

Aucun compte utilisateur et aucun backend ne sont nécessaires pour la V1.

## Accessibilité

Une attention particulière est portée à :

- la navigation au clavier ;
- la visibilité du focus ;
- la présence de labels ;
- les textes alternatifs ;
- les contrastes ;
- la taille des zones interactives ;
- les messages de chargement et d’erreur ;
- la transmission d’une information autrement que par la couleur seule.

## Tests

Les tests ciblent en priorité :

- les fonctions de transformation ;
- les filtres ;
- la recherche ;
- la priorité du type principal ;
- les favoris ;
- le calcul des faiblesses ;
- les états de chargement et d’erreur ;
- le bouton `Charger plus`.

Les appels à la PokéAPI sont simulés pendant les tests.

## Sources

- PokéAPI : https://pokeapi.co/
- Documentation PokéAPI V2 : https://pokeapi.co/docs/v2
- Documentation GraphQL PokéAPI : https://pokeapi.co/docs/graphql
- Palette de types documentée : https://www.pokemonaaah.net/art/colordex/

## Roadmap ultérieure

- interface anglaise ;
- synchronisation des favoris avec un compte ;
- backend ;
- filtres avancés ;
- thème sombre ;
- Progressive Web App ;
- éventuelles fonctionnalités de constitution d’équipe.

## Auteur

Projet réalisé par Laurent Koehler dans le cadre de sa formation en développement web.
