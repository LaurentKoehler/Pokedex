# Pokédex React — Cadrage fonctionnel et technique

> Document de référence du projet. Le `README.md` est maintenu séparément à la racine du dépôt.

## 1. Vision du projet

Développer un Pokédex en React et TypeScript afin de :

- pratiquer React, TypeScript, Tailwind CSS, DaisyUI et React Context ;
- apprendre à consommer et transformer les données de la PokéAPI ;
- construire une application suffisamment propre pour être présentée sur GitHub ;
- montrer à un recruteur une démarche structurée : conception, typage, accessibilité, tests et documentation.

Le projet est développé seul, sans cadence imposée et sans découpage en sprints.

## 2. Stack et contraintes

### Stack imposée

- React
- TypeScript
- Tailwind CSS
- DaisyUI
- React Context
- `fetch`
- PokéAPI

### Contraintes validées

- L’interface utilisateur est en français pour la V1.
- Tous les noms techniques du code sont en anglais : fichiers, composants, variables, fonctions, types, interfaces, hooks et contexts.
- Aucun backend n’est prévu pour la V1.
- Les favoris sont conservés dans `localStorage`.
- La liste principale affiche uniquement la variété par défaut de chaque espèce.
- Les variantes exploitables sont accessibles depuis la fiche détaillée.
- L’affichage normal et shiny est géré séparément.
- Le comparateur accepte deux Pokémon au maximum.
- Le choix de la plateforme de déploiement sera fait une fois l’application terminée.
- L’ajout de l’anglais est prévu pour une version ultérieure.

## 3. Règles fonctionnelles validées

### 3.1 Langue et noms

- L’interface est en français.
- Les noms français des Pokémon sont affichés.
- La recherche accepte le nom français, le nom anglais et le numéro du Pokédex national.
- La recherche accepte un nom complet ou partiel.
- Elle ignore la casse, les espaces inutiles et les accents lorsque cela est pertinent.

### 3.2 Liste principale

- Une seule carte est affichée par espèce.
- La carte utilise la variété par défaut.
- Chaque carte affiche au minimum le numéro national, le nom français, l’image, les types et le contrôle de favori.
- Le fond de la carte reprend les couleurs associées au type ou aux types.
- Un Pokémon à deux types reste visible lorsqu’un filtre correspond à son type secondaire.

### 3.3 Filtre par type et ordre des résultats

Exemple avec le filtre `Poison` :

- un Pokémon `Poison` est inclus ;
- un Pokémon `Poison / Sol` est inclus ;
- un Pokémon `Plante / Poison` est inclus ;
- les Pokémon dont `Poison` est le type principal apparaissent avant ceux dont `Poison` est le type secondaire ;
- le tri sélectionné est appliqué à l’intérieur de chacun de ces deux groupes.

Cette priorité est appelée **pertinence du type filtré**.

Sans filtre de type actif, le tri par type utilise :

1. le type principal ;
2. le type secondaire ;
3. le numéro national pour départager les résultats identiques.

### 3.4 Chargement progressif

- 20 Pokémon sont affichés par défaut.
- L’utilisateur peut choisir un palier de 20, 50 ou 100.
- Le bouton `Charger plus` ajoute le nombre de résultats correspondant au palier sélectionné.
- Un compteur indique par exemple : `40 Pokémon affichés sur 151 résultats`.
- Le bouton disparaît lorsqu’il n’existe plus de résultat à afficher.

### 3.5 Formes alternatives et shiny

Sur la liste principale :

- seule la variété par défaut est affichée ;
- l’image normale est affichée par défaut.

Sur la fiche détaillée :

- des boutons permettent de sélectionner les variantes exploitables de l’espèce ;
- seules les variantes possédant une image exploitable sont proposées ;
- la variété par défaut est sélectionnée initialement ;
- un contrôle indépendant permet de passer de `Normal` à `Shiny` ;
- le changement de variante met à jour l’image, les types, les statistiques, la taille, le poids, les talents et les relations de types lorsque ces données changent ;
- lorsqu’une image shiny n’existe pas, l’interface l’indique clairement au lieu d’afficher une image cassée.

### 3.6 Faiblesses et résistances

Les multiplicateurs défensifs sont calculés à partir des types du Pokémon sélectionné :

- `×4` : double faiblesse ;
- `×2` : faiblesse ;
- `×0,5` : résistance ;
- `×0,25` : double résistance ;
- `×0` : immunité.

Les relations `×1` ne sont pas affichées.

Pour un Pokémon à deux types, les multiplicateurs des deux types sont combinés. Une faiblesse `×2` combinée à une résistance `×0,5` donne `×1` et n’est donc pas affichée.

Le calcul porte uniquement sur les types. Les talents, objets et règles propres à certains jeux ne sont pas pris en compte. Cette limite doit être indiquée dans l’interface.

### 3.7 Évolutions

La fiche détaillée affiche la chaîne d’évolution complète.

Chaque Pokémon de la chaîne est présenté sous forme de minicard comprenant au minimum :

- son image ;
- son numéro national ;
- son nom français ;
- son ou ses types.

Chaque minicard mène à la fiche détaillée correspondante.

Les conditions disponibles sont affichées entre les étapes, par exemple :

- niveau minimum ;
- objet ;
- échange ;
- bonheur ;
- moment de la journée ;
- lieu ;
- statistique particulière ;
- autre condition fournie par l’API.

Les branches d’évolution doivent rester compréhensibles.

### 3.8 Favoris

- Un bouton permet d’ajouter ou retirer un Pokémon des favoris.
- Le contrôle est disponible sur la carte et sur la fiche détaillée.
- Les favoris sont conservés dans `localStorage`.
- Un filtre permet d’afficher uniquement les favoris.
- Aucune page `/favorites` distincte n’est nécessaire pour la V1.
- Une donnée locale invalide ne doit pas faire planter l’application.

### 3.9 Comparateur

Le comparateur porte sur deux Pokémon maximum.

Il compare :

- le ou les types ;
- les statistiques et leur total ;
- la taille ;
- le poids ;
- les faiblesses ;
- les résistances ;
- les immunités.

Les talents et les évolutions ne sont pas comparés dans la V1.

## 4. Palette des types

La palette suivante reprend les couleurs documentées comme ayant été utilisées sur le Pokédex officiel américain.

> The Pokémon Company ne publie pas, à ma connaissance, une charte technique officielle et immuable destinée aux développeurs. Ces valeurs sont documentées à partir du site officiel américain. La source doit être conservée dans le projet et les valeurs pourront être revérifiées avant l’implémentation finale.

|  Type API  | Libellé français | Couleur principale | Couleur secondaire éventuelle |
|------------|------------------|--------------------|-------------------------------|
| `normal`   |    Normal        |    `#A4ACAF`       | —                             |
| `fire`     |    Feu           |    `#FD7D24`       | —                             |
| `water`    |    Eau           |    `#4592C4`       | —                             |
| `electric` |    Électrik      |    `#EED535`       | —                             |
| `grass`    |    Plante        |    `#9BCC50`       | —                             |
| `ice`      |    Glace         |    `#51C4E7`       | —                             |
| `fighting` |    Combat        |    `#D56723`       | —                             |
| `poison`   |    Poison        |    `#B97FC9`       | —                             |
| `ground`   |    Sol           |    `#F7DE3F`       |    `#AB9842`                  |
| `flying`   |    Vol           |    `#3DC7EF`       |    `#BDB9B8`                  |
| `psychic`  |    Psy           |    `#F366B9`       | —                             |
| `bug`      |    Insecte       |    `#729F3F`       | —                             |
| `rock`     |    Roche         |    `#A38C21`       | —                             |
| `ghost`    |    Spectre       |    `#7B62A3`       | —                             |
| `dragon`   |    Dragon        |    `#53A4CF`       |    `#F16E57`                  |
| `dark`     |    Ténèbres      |    `#707070`       | —                             |
| `steel`    |    Acier         |    `#9EB7B8`       | —                             |
| `fairy`    |    Fée           |    `#FDB9E9`       | —                             |

### Règles d’utilisation

- Les couleurs sont centralisées dans un seul fichier de configuration.
- Elles ne sont jamais écrites directement dans plusieurs composants.
- Pour un Pokémon à un type, utiliser la palette de ce type.
- Pour un Pokémon à deux types, construire un dégradé entre la couleur principale du type 1 et celle du type 2.
- Le nom du type reste toujours affiché : la couleur ne doit jamais être l’unique information.
- Le contraste du texte doit être contrôlé pour chaque fond.

### Sources

- PokéAPI : https://pokeapi.co/
- Documentation PokéAPI V2 : https://pokeapi.co/docs/v2
- Palette documentée : https://www.pokemonaaah.net/art/colordex/

---

# 5. Backlog MoSCoW

## Must have

### US-M01 — Initialiser le projet

**En tant que développeur, je veux disposer d’un projet React et TypeScript configuré, afin de commencer le développement sur une base cohérente.**

#### Critères d’acceptation

- Le projet utilise React et TypeScript.
- Tailwind CSS et DaisyUI sont fonctionnels.
- Le projet démarre en local et peut être compilé sans erreur bloquante.
- ESLint est configuré.
- Les noms techniques du projet sont en anglais.
- L’interface visible est en français.

### US-M02 — Afficher la liste des Pokémon

**En tant que visiteur, je veux parcourir une liste de Pokémon, afin de consulter le Pokédex.**

#### Critères d’acceptation

- Les données proviennent de la PokéAPI.
- Une seule carte est affichée par espèce.
- La variété par défaut est utilisée dans la liste.
- Les Pokémon sont classés par numéro national croissant par défaut.
- Chaque carte affiche le numéro, le nom français, une image et les types.
- Aucun Pokémon n’est ajouté manuellement dans le composant.
- Une donnée absente ne provoque pas le plantage de la page.

### US-M03 — Afficher une carte Pokémon accessible

**En tant que visiteur, je veux identifier et ouvrir facilement un Pokémon, afin d’accéder à sa fiche détaillée.**

#### Critères d’acceptation

- Le numéro utilise un format homogène, par exemple `#0001`.
- Le nom français et les types sont clairement visibles.
- L’image possède un texte alternatif pertinent.
- La carte est accessible au clavier et son focus est visible.
- L’ouverture de la fiche utilise un élément interactif adapté.
- La carte reste lisible sur mobile.

### US-M04 — Appliquer les couleurs des types

**En tant que visiteur, je veux reconnaître visuellement les types d’un Pokémon, afin de parcourir plus rapidement la liste.**

#### Critères d’acceptation

- La palette est centralisée dans un fichier de configuration.
- Un Pokémon à un type utilise la palette de ce type.
- Un Pokémon à deux types utilise un dégradé entre ses deux types.
- Les badges reprennent les couleurs associées aux types.
- Les noms des types restent affichés.
- Le contraste du texte est suffisant.
- La source de la palette est documentée.

### US-M05 — Rechercher par nom ou numéro

**En tant que visiteur, je veux rechercher un Pokémon par son nom ou son numéro, afin de le trouver rapidement.**

#### Critères d’acceptation

- La recherche accepte un nom français ou anglais, complet ou partiel.
- Elle accepte un numéro national.
- Elle ignore la casse, les espaces inutiles et les accents pertinents.
- Elle se combine avec les filtres actifs.
- Une recherche vide rétablit les résultats correspondant aux autres filtres.
- Une recherche sans résultat affiche un message explicite.

### US-M06 — Filtrer par génération

**En tant que visiteur, je veux filtrer les Pokémon par génération, afin de consulter ceux introduits durant une génération donnée.**

#### Critères d’acceptation

- Les générations disponibles proviennent de la PokéAPI.
- Une option permet d’afficher toutes les générations.
- Une seule génération peut être sélectionnée à la fois en V1.
- Seules les espèces introduites dans la génération choisie sont affichées.
- Le filtre se combine avec la recherche et les autres filtres.
- Le filtre actif est visible.
- Le changement de génération replace la liste à son début.

### US-M07 — Filtrer par type principal ou secondaire

**En tant que visiteur, je veux filtrer les Pokémon par type, afin de trouver tous ceux qui possèdent ce type.**

#### Critères d’acceptation

- Les 18 types utilisés dans le Pokédex principal sont proposés.
- Les types techniques ou obsolètes ne sont pas proposés.
- Un Pokémon est inclus si le type sélectionné est son type principal ou secondaire.
- Une option permet de retirer le filtre.
- Le filtre se combine avec la génération, la recherche et les favoris.
- Le changement de type replace la liste à son début.

### US-M08 — Prioriser le type filtré

**En tant que visiteur, je veux voir d’abord les Pokémon dont le type filtré est principal, afin d’obtenir des résultats ordonnés de manière pertinente.**

#### Critères d’acceptation

- Lorsqu’un filtre de type est actif, les Pokémon dont ce type occupe le slot 1 apparaissent en premier.
- Les Pokémon dont ce type occupe le slot 2 apparaissent ensuite.
- Aucun Pokémon correspondant au type secondaire n’est exclu.
- Le tri sélectionné est appliqué à l’intérieur de chaque groupe.
- Le comportement est identique avec un Pokémon mono-type ou double-type.

### US-M09 — Combiner et réinitialiser les filtres

**En tant que visiteur, je veux combiner plusieurs critères, afin d’affiner ma recherche.**

#### Critères d’acceptation

- La recherche, la génération, le type et les favoris peuvent être combinés.
- Les résultats respectent tous les critères actifs.
- Les filtres actifs sont identifiables.
- Un bouton permet de réinitialiser tous les critères.
- La réinitialisation restaure la liste par défaut.
- Une combinaison sans résultat affiche un état vide et non une erreur réseau.

### US-M10 — Trier les résultats

**En tant que visiteur, je veux trier les Pokémon, afin de les organiser selon le critère qui m’intéresse.**

#### Critères d’acceptation

Les tris suivants sont disponibles :

- numéro croissant ou décroissant ;
- nom de A à Z ou de Z à A ;
- type de A à Z ou de Z à A ;
- taille croissante ou décroissante ;
- poids croissant ou décroissant ;
- total des statistiques croissant ou décroissant.

Règles complémentaires :

- le tri s’applique après la recherche et les filtres ;
- avec un filtre de type actif, la pertinence du type filtré reste prioritaire ;
- le tri choisi s’applique dans le groupe `type principal`, puis dans le groupe `type secondaire` ;
- sans filtre de type, le tri par type utilise le type principal, puis le secondaire, puis le numéro national ;
- le tri actif est visible.

### US-M11 — Charger progressivement les résultats

**En tant que visiteur, je veux charger la liste progressivement, afin de limiter le temps d’attente initial.**

#### Critères d’acceptation

- 20 résultats sont affichés par défaut.
- L’utilisateur peut choisir un palier de 20, 50 ou 100.
- Le bouton `Charger plus` ajoute le palier sélectionné.
- Les cartes déjà affichées restent visibles pendant le chargement suivant.
- Le bouton ne peut pas déclencher plusieurs chargements simultanés.
- Le bouton disparaît lorsque tous les résultats sont visibles.
- Le chargement respecte la recherche, les filtres et le tri.
- Un compteur affiche le nombre visible et le nombre total de résultats filtrés.

### US-M12 — Consulter une fiche détaillée

**En tant que visiteur, je veux ouvrir la fiche d’un Pokémon, afin de consulter ses informations détaillées.**

#### Critères d’acceptation

- Chaque Pokémon possède une URL dédiée.
- La fiche est accessible depuis sa carte.
- La fiche affiche au minimum le numéro, les noms français et anglais, une description française, l’image, les types, la taille, le poids, les talents, les statistiques, leur total, les relations de types, les formes alternatives et la chaîne d’évolution.
- Une URL invalide affiche une page adaptée.
- Un moyen clair permet de revenir à la liste.
- Les données manquantes sont gérées explicitement.

### US-M13 — Afficher les statistiques

**En tant que visiteur, je veux visualiser les statistiques d’un Pokémon, afin de comprendre rapidement ses points forts et faibles.**

#### Critères d’acceptation

- Les PV, l’Attaque, la Défense, l’Attaque Spéciale, la Défense Spéciale et la Vitesse sont affichés.
- Chaque statistique est représentée par une barre horizontale et une valeur numérique.
- Une échelle cohérente est utilisée pour tous les Pokémon.
- Le total des statistiques est affiché.
- L’affichage reste lisible sur mobile.
- La couleur n’est pas l’unique moyen de comparer les valeurs.

### US-M14 — Afficher les variantes disponibles

**En tant que visiteur, je veux sélectionner les différentes variantes d’une espèce, afin de consulter leurs différences.**

#### Critères d’acceptation

- Les variantes sont obtenues à partir des variétés associées à l’espèce.
- La variété par défaut est sélectionnée initialement.
- Seules les variantes possédant une image exploitable sont proposées.
- Chaque variante est accessible avec un bouton clairement nommé.
- Le changement de variante met à jour les données spécifiques à cette variante.
- Les variantes ne sont pas confondues avec les évolutions.
- Une espèce sans variante n’affiche pas de sélecteur inutile.
- Le contrôle reste utilisable au clavier.

### US-M15 — Basculer entre normal et shiny

**En tant que visiteur, je veux afficher la version normale ou shiny de la variante sélectionnée, afin de visualiser les deux apparences.**

#### Critères d’acceptation

- Un contrôle indépendant des variantes propose `Normal` et `Shiny`.
- `Normal` est sélectionné par défaut.
- Le changement d’état ne modifie pas la variante choisie.
- Le choix d’une nouvelle variante conserve le mode normal ou shiny lorsque l’image correspondante existe.
- Une image shiny absente est signalée clairement.
- Une image cassée n’est jamais affichée.
- Le contrôle possède un nom accessible.

### US-M16 — Afficher les faiblesses, résistances et immunités

**En tant que visiteur, je veux consulter l’efficacité défensive des types, afin de comprendre les forces et faiblesses du Pokémon.**

#### Critères d’acceptation

- Les relations de dégâts proviennent de la PokéAPI.
- Les types doubles sont calculés en multipliant leurs relations.
- Les groupes affichés sont `×4`, `×2`, `×0,5`, `×0,25` et `×0`.
- Les relations `×1` ne sont pas affichées.
- Le calcul est actualisé lorsqu’une variante change de type.
- L’interface précise que les talents et objets ne sont pas pris en compte.
- Chaque type est identifiable par son nom et pas uniquement sa couleur.

### US-M17 — Afficher la chaîne et les conditions d’évolution

**En tant que visiteur, je veux consulter la chaîne d’évolution et ses conditions, afin de comprendre comment l’espèce évolue.**

#### Critères d’acceptation

- Toute la chaîne d’évolution est affichée, branches comprises.
- Chaque membre est présenté sous forme de minicard avec image, numéro, nom français et types.
- Chaque minicard mène à la fiche correspondante.
- Les conditions disponibles sont traduites et affichées.
- Une condition inconnue n’est pas inventée.
- Un Pokémon sans évolution affiche un message clair.
- L’affichage reste compréhensible sur mobile.

### US-M18 — Ajouter et retirer des favoris

**En tant que visiteur, je veux enregistrer mes Pokémon favoris, afin de les retrouver facilement.**

#### Critères d’acceptation

- Un bouton favori est présent sur chaque carte et chaque fiche.
- L’état favori est immédiatement visible.
- Un Pokémon ne peut pas être ajouté plusieurs fois.
- Un Pokémon peut être retiré.
- Les identifiants favoris sont enregistrés dans `localStorage`.
- Une donnée invalide est ignorée ou réparée sans faire planter l’application.
- Le bouton possède un libellé accessible indiquant l’action.

### US-M19 — Filtrer les favoris

**En tant que visiteur, je veux afficher uniquement mes favoris, afin de retrouver ma sélection.**

#### Critères d’acceptation

- Un filtre `Favoris uniquement` est disponible.
- Il se combine avec la recherche, la génération et le type.
- Un état vide spécifique est affiché lorsqu’aucun favori ne correspond.
- Retirer le filtre réaffiche les autres résultats.
- Une page séparée de favoris n’est pas nécessaire en V1.

### US-M20 — Gérer les chargements, erreurs et absences de résultat

**En tant que visiteur, je veux comprendre l’état de l’application, afin de ne pas rester devant une interface vide ou bloquée.**

#### Critères d’acceptation

- Un état de chargement est affiché lors du premier affichage.
- Un état distinct peut être affiché lors d’un chargement supplémentaire.
- Une erreur réseau affiche un message compréhensible et une action de nouvelle tentative.
- Une absence de résultat affiche un message distinct d’une erreur.
- Une image absente utilise un fallback.
- Les détails techniques inutiles ne sont pas montrés à l’utilisateur.
- Les messages importants sont accessibles aux technologies d’assistance.

### US-M21 — Proposer une interface responsive

**En tant que visiteur, je veux utiliser le Pokédex sur mobile, tablette et ordinateur, afin de le consulter sur différents appareils.**

#### Critères d’acceptation

- La grille adapte son nombre de colonnes.
- Aucun défilement horizontal involontaire n’apparaît.
- Les filtres, la fiche détaillée et les minicards restent utilisables sur petit écran.
- Les zones interactives ont une taille suffisante.
- Les principales largeurs sont vérifiées manuellement.

### US-M22 — Respecter les bases de l’accessibilité

**En tant qu’utilisateur naviguant au clavier ou avec un lecteur d’écran, je veux accéder aux fonctions principales, afin d’utiliser l’application sans dépendre uniquement de la souris.**

#### Critères d’acceptation

- Tous les champs possèdent un label.
- Tous les boutons possèdent un nom accessible.
- Le focus est visible et l’ordre de tabulation est logique.
- Les images informatives possèdent un texte alternatif.
- Les images décoratives sont ignorées par les lecteurs d’écran.
- Les contrastes sont contrôlés.
- Les états actifs ne reposent pas uniquement sur la couleur.
- Les composants interactifs utilisent des éléments HTML adaptés.

### US-M23 — Centraliser uniquement les états globaux nécessaires

**En tant que développeur, je veux utiliser React Context pour les états partagés, afin d’éviter le prop drilling sans transformer tout le projet en état global.**

#### Critères d’acceptation

- Un Context gère les critères globaux de la liste.
- Un Context distinct gère les favoris.
- Chaque Context expose un hook personnalisé.
- Le hook produit une erreur explicite s’il est utilisé hors du Provider.
- Les états propres à un composant restent locaux.
- Les réponses brutes complètes de la PokéAPI ne sont pas toutes placées dans un Context.
- Les Providers sont regroupés à un niveau cohérent.

### US-M24 — Limiter les requêtes inutiles

**En tant que visiteur, je veux éviter le rechargement répété des mêmes données, afin de conserver une navigation fluide et respectueuse de la PokéAPI.**

#### Critères d’acceptation

- Une même ressource déjà récupérée peut être réutilisée pendant la session.
- Les requêtes simultanées identiques sont évitées.
- Les ressources nécessaires aux cartes sont chargées progressivement.
- L’application ne lance pas une requête de détail pour toutes les espèces au démarrage.
- Une erreur n’est pas conservée comme une donnée valide.
- Le mécanisme de cache reste compréhensible et documenté.
- Le retour depuis une fiche ne détruit pas inutilement l’état de la liste.

### US-M25 — Documenter le projet

**En tant que recruteur, je veux comprendre rapidement le projet et son organisation, afin d’évaluer la démarche et le code.**

#### Critères d’acceptation

- Un `README.md` séparé est présent à la racine.
- Le README commence par une partie vitrine.
- La stack et les fonctionnalités sont présentées honnêtement.
- Des emplacements sont prévus pour les captures d’écran.
- L’installation locale et les choix techniques sont documentés.
- Les sources des données et de la palette sont mentionnées.
- La structure principale du projet est documentée.

## Should have

### US-S01 — Comparer deux Pokémon

**En tant que visiteur, je veux comparer deux Pokémon, afin d’identifier rapidement leurs différences.**

#### Critères d’acceptation

- Deux Pokémon maximum peuvent être sélectionnés.
- Le comparateur refuse ou remplace clairement une troisième sélection.
- Les deux Pokémon peuvent être choisis par recherche.
- La comparaison affiche les types, les statistiques, leur total, la taille, le poids et les relations défensives.
- Les valeurs utilisent les mêmes unités et échelles.
- Un Pokémon peut être remplacé ou retiré.
- La comparaison reste lisible sur mobile.

### US-S02 — Synchroniser les critères avec l’URL

**En tant que visiteur, je veux retrouver ou partager une sélection filtrée, afin de conserver le contexte de navigation.**

#### Critères d’acceptation

- La recherche, la génération, le type et le tri peuvent être représentés dans l’URL.
- L’ouverture directe de l’URL restaure les critères valides.
- Les paramètres invalides sont ignorés proprement.
- La réinitialisation retire les paramètres concernés.
- Aucun rechargement complet n’est déclenché.

### US-S03 — Conserver la position et l’état de la liste

**En tant que visiteur, je veux retrouver ma liste après avoir consulté une fiche, afin de poursuivre ma navigation sans recommencer.**

#### Critères d’acceptation

- Les filtres, le tri et le nombre de résultats déjà chargés sont conservés.
- La position de défilement est restaurée lorsque cela reste fiable.
- Un accès direct à une fiche ne dépend pas d’un état précédent.

### US-S04 — Ajouter des tests automatisés ciblés

**En tant que développeur, je veux vérifier les comportements critiques, afin de limiter les régressions.**

#### Critères d’acceptation

- Une commande permet de lancer les tests.
- Les appels réseau sont simulés.
- Au minimum, sont testés : la recherche, le filtre par type principal et secondaire, la priorité du type filtré, les favoris, le calcul d’un double type, un état d’erreur et le bouton `Charger plus`.
- Les tests ne dépendent pas de la disponibilité réelle de la PokéAPI.
- Les tests portent sur le comportement visible plutôt que sur les détails internes.
- La commande est documentée.

### US-S05 — Ajouter des tests de fonctions pures

**En tant que développeur, je veux tester les transformations de données, afin de fiabiliser la logique métier la plus sensible.**

#### Critères d’acceptation

Les fonctions suivantes sont testées lorsqu’elles existent :

- normalisation d’une recherche ;
- calcul des multiplicateurs défensifs ;
- tri par pertinence du type ;
- formatage du numéro national ;
- extraction du nom français ;
- transformation d’une chaîne d’évolution ;
- calcul du total des statistiques.

### US-S06 — Optimiser les images

**En tant que visiteur, je veux que les images se chargent efficacement, afin de naviguer sans ralentissement inutile.**

#### Critères d’acceptation

- Les images hors écran utilisent le lazy loading lorsqu’il est pertinent.
- Une taille d’image adaptée et un fallback sont utilisés.
- Les dimensions sont réservées pour limiter les décalages de mise en page.
- La priorité de chargement est réservée aux éléments visibles en premier.

## Could have

### US-C01 — Ajouter un thème sombre

**En tant que visiteur, je veux choisir un thème clair ou sombre, afin d’adapter l’interface à mes préférences.**

#### Critères d’acceptation

- Au moins deux thèmes DaisyUI sont disponibles.
- Le choix est conservé localement.
- Les contrastes et les couleurs des types restent corrects.
- Le contrôle est accessible au clavier.

### US-C02 — Afficher un Pokémon aléatoire

**En tant que visiteur, je veux ouvrir une fiche aléatoire, afin de découvrir un Pokémon.**

#### Critères d’acceptation

- L’action sélectionne une espèce valide et ouvre sa fiche.
- L’action peut être répétée.
- Une erreur de chargement est gérée.

### US-C03 — Ajouter des graphiques dans le comparateur

**En tant que visiteur, je veux visualiser les différences sous forme graphique, afin de comparer plus rapidement les statistiques.**

#### Critères d’acceptation

- Le graphique conserve une alternative textuelle.
- Les valeurs numériques restent visibles.
- Une même échelle est utilisée pour les deux Pokémon.
- L’affichage reste lisible sur mobile.
- Aucune bibliothèque lourde n’est ajoutée sans justification.

### US-C04 — Ajouter des filtres avancés

**En tant que visiteur, je veux filtrer selon d’autres caractéristiques, afin d’explorer le Pokédex différemment.**

Filtres possibles : couleur, habitat, groupe d’œufs, forme, taille et poids.

#### Critères d’acceptation

- Chaque filtre provient d’une donnée fiable de la PokéAPI.
- Les filtres se combinent avec ceux déjà existants.
- L’interface ne devient pas illisible.
- Les filtres avancés peuvent être repliés dans une section distincte.

### US-C05 — Transformer l’application en PWA

**En tant que visiteur, je veux installer le Pokédex, afin de l’ouvrir comme une application.**

#### Critères d’acceptation

- Un manifeste valide est présent.
- L’application est installable sur un navigateur compatible.
- La stratégie de cache est documentée.
- Le mode hors ligne ne présente pas des données obsolètes comme actuelles.
- Cette fonctionnalité n’est commencée qu’après stabilisation de la V1.

## Won’t have dans la V1

### US-W01 — Ajouter un backend et des comptes

**En tant que visiteur, je veux créer un compte, afin de synchroniser mes favoris entre plusieurs appareils.**

Cette fonctionnalité est reportée. La V1 utilise `localStorage`.

### US-W02 — Ajouter l’interface anglaise

**En tant que visiteur anglophone, je veux utiliser l’application en anglais, afin de comprendre l’interface.**

L’internationalisation est prévue pour une version ultérieure. Le code est néanmoins écrit en anglais dès la V1.

### US-W03 — Construire une équipe compétitive

**En tant que joueur, je veux créer une équipe complète avec capacités et objets, afin de préparer des combats.**

Cette fonctionnalité dépasse le périmètre du Pokédex.

### US-W04 — Simuler des combats

**En tant que visiteur, je veux simuler un combat, afin de déterminer un vainqueur.**

La logique de combat n’est pas prévue.

### US-W05 — Utiliser Redux ou Zustand

**En tant que développeur, je veux utiliser une bibliothèque externe de gestion d’état, afin de centraliser les données.**

Le projet utilise React Context conformément à la contrainte de départ.

### US-W06 — Choisir dès maintenant une plateforme de déploiement

**En tant que développeur, je veux choisir une plateforme de déploiement, afin de publier l’application.**

La décision sera prise lorsque l’application sera stable.

---

# 6. Décisions techniques à prendre avant certaines fonctionnalités

## 6.1 Recherche française globale

La liste REST des espèces fournit leurs identifiants anglais, mais les noms localisés se trouvent dans la ressource détaillée de chaque espèce.

Une recherche française globale ne doit pas provoquer plus de mille requêtes au démarrage.

Solutions possibles à étudier au moment de l’implémentation :

1. construire un index local généré depuis la PokéAPI ;
2. utiliser un cache persistant construit progressivement ;
3. utiliser l’endpoint GraphQL officiel de la PokéAPI pour récupérer les noms localisés en une requête ;
4. choisir une autre stratégie démontrée comme respectueuse de la politique d’usage de l’API.

La solution devra rester compréhensible pour un projet d’apprentissage, éviter une dépendance inutile, être documentée et permettre la recherche française et anglaise sur l’ensemble du Pokédex.

## 6.2 Source des images

Ordre de préférence proposé :

1. illustration officielle disponible pour la variante ;
2. sprite principal disponible ;
3. autre sprite cohérent ;
4. image de remplacement contrôlée.

Le choix exact sera validé en observant la couverture réelle des images pour les variantes et les shiny.

## 6.3 Données historiques

La V1 affiche les types et statistiques actuels fournis pour la variante sélectionnée. Les anciens types ou anciennes statistiques propres à certaines générations ne sont pas prévus.

## 6.4 Conditions d’évolution

Les conditions de la PokéAPI peuvent être complexes et comporter plusieurs critères.

La transformation doit conserver les conditions significatives, éviter les phrases incohérentes, traduire uniquement les valeurs connues et fournir un fallback neutre lorsqu’une condition ne peut pas être formulée correctement.

---

# 7. Architecture proposée

## 7.1 Structure générale

```text
src/
├── app/
│   ├── App.tsx
│   ├── AppProviders.tsx
│   └── router.tsx
├── assets/
│   ├── icons/
│   └── images/
├── components/
│   ├── layout/
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   └── PageContainer.tsx
│   ├── feedback/
│   │   ├── EmptyState.tsx
│   │   ├── ErrorState.tsx
│   │   ├── LoadingState.tsx
│   │   └── SkeletonCard.tsx
│   └── ui/
│       ├── TypeBadge.tsx
│       ├── FavoriteButton.tsx
│       └── LoadMoreButton.tsx
├── features/
│   ├── pokedex/
│   │   ├── components/
│   │   │   ├── PokemonCard.tsx
│   │   │   ├── PokemonGrid.tsx
│   │   │   ├── PokedexToolbar.tsx
│   │   │   ├── SearchInput.tsx
│   │   │   ├── GenerationFilter.tsx
│   │   │   ├── TypeFilter.tsx
│   │   │   ├── FavoritesFilter.tsx
│   │   │   ├── SortSelect.tsx
│   │   │   ├── PageSizeSelect.tsx
│   │   │   └── ResultsCounter.tsx
│   │   ├── hooks/
│   │   │   └── usePokemonList.ts
│   │   └── utils/
│   │       ├── filterPokemon.ts
│   │       └── sortPokemon.ts
│   ├── pokemon-details/
│   │   ├── components/
│   │   │   ├── PokemonHeader.tsx
│   │   │   ├── PokemonArtwork.tsx
│   │   │   ├── FormSelector.tsx
│   │   │   ├── ShinyToggle.tsx
│   │   │   ├── PokemonMeasurements.tsx
│   │   │   ├── PokemonAbilities.tsx
│   │   │   ├── PokemonStats.tsx
│   │   │   ├── TypeEffectiveness.tsx
│   │   │   ├── EvolutionChain.tsx
│   │   │   └── EvolutionMiniCard.tsx
│   │   ├── hooks/
│   │   │   ├── usePokemonDetails.ts
│   │   │   └── useEvolutionChain.ts
│   │   └── utils/
│   │       ├── buildEvolutionChain.ts
│   │       └── calculateTypeEffectiveness.ts
│   ├── favorites/
│   │   └── hooks/
│   │       └── useFavorites.ts
│   └── comparison/
│       ├── components/
│       │   ├── ComparisonSelector.tsx
│       │   └── ComparisonTable.tsx
│       └── hooks/
│           └── useComparison.ts
├── contexts/
│   ├── PokedexFiltersContext.tsx
│   └── FavoritesContext.tsx
├── hooks/
│   ├── useLocalStorage.ts
│   └── useRequestCache.ts
├── pages/
│   ├── PokedexPage.tsx
│   ├── PokemonDetailsPage.tsx
│   ├── ComparisonPage.tsx
│   └── NotFoundPage.tsx
├── services/
│   └── pokeapi/
│       ├── pokeApiClient.ts
│       ├── pokemonService.ts
│       ├── speciesService.ts
│       ├── generationService.ts
│       ├── typeService.ts
│       └── evolutionService.ts
├── constants/
│   ├── routes.ts
│   ├── typeColors.ts
│   ├── typeLabels.ts
│   └── statLabels.ts
├── types/
│   ├── api/
│   │   ├── pokemonApi.types.ts
│   │   ├── speciesApi.types.ts
│   │   ├── evolutionApi.types.ts
│   │   └── typeApi.types.ts
│   ├── pokemon.types.ts
│   ├── filters.types.ts
│   └── comparison.types.ts
├── utils/
│   ├── formatPokemonId.ts
│   ├── normalizeSearch.ts
│   ├── getLocalizedName.ts
│   ├── getLocalizedText.ts
│   ├── getPokemonArtwork.ts
│   └── parseResourceId.ts
├── tests/
│   ├── components/
│   ├── contexts/
│   ├── hooks/
│   └── utils/
├── main.tsx
└── index.css
```

## 7.2 Principes d’organisation

### `app`

Contient les routes, les Providers et la structure principale de l’application.

### `pages`

Une page assemble les fonctionnalités nécessaires à une route. Elle ne contient pas toute la logique de transformation des données.

### `features`

Chaque fonctionnalité importante regroupe ses propres composants, hooks et fonctions utilitaires. Cette organisation évite un dossier `components` gigantesque.

### `components/ui`

Contient uniquement les éléments réellement réutilisés dans plusieurs fonctionnalités.

### `services/pokeapi`

Cette couche est la seule à connaître directement les endpoints. Elle construit les URL, appelle `fetch`, vérifie `response.ok`, retourne des données typées et ne contient aucun JSX.

### `types/api`

Contient les types correspondant aux parties utiles des réponses brutes. Il n’est pas nécessaire de typer les propriétés que l’application n’utilise pas.

### Modèles internes

Les modèles internes simplifiés évitent de transmettre d’énormes objets API aux composants. Une `PokemonCardData`, par exemple, ne contient que ce dont la carte a besoin.

### `contexts`

`PokedexFiltersContext` peut gérer la recherche, la génération, le type, le tri, le palier d’affichage, le filtre favoris et la réinitialisation.

`FavoritesContext` gère les identifiants favoris et leur persistance.

Les réponses détaillées complètes de la PokéAPI ne doivent pas être placées systématiquement dans un Context.

### `hooks`

Les hooks personnalisés coordonnent les services avec les états de chargement, d’erreur, de cache et de nouvelle tentative.

### `utils`

Contient les fonctions pures et réutilisables. Elles sont de bonnes candidates pour les premiers tests.

## 7.3 Routes proposées

```text
/                         Liste principale
/pokemon/:pokemonName     Fiche détaillée
/compare                  Comparateur
/*                        Page introuvable
```

Le paramètre peut utiliser l’identifiant anglais stable fourni par la PokéAPI, même si le nom affiché est français.

## 7.4 Impacts entre composants

### Ajouter un nouveau filtre

1. ajouter sa valeur au type des filtres ;
2. ajouter son état et ses actions au Context ;
3. créer le composant de contrôle ;
4. intégrer sa logique à la fonction de filtrage ;
5. l’ajouter à la barre d’outils ;
6. ajouter les tests correspondants ;
7. éventuellement le synchroniser avec l’URL.

### Ajouter une nouvelle donnée à la carte

1. vérifier l’endpoint source ;
2. compléter les types API utiles ;
3. compléter le modèle simplifié de carte ;
4. adapter le service ou le mapper ;
5. adapter `PokemonCard` ;
6. vérifier l’impact sur le nombre de requêtes.

### Ajouter une nouvelle variante de présentation

Vérifier l’impact sur le sélecteur de formes, le mode normal/shiny, les types, les statistiques, le calcul des faiblesses, le cache et les tests.

---

# 8. Stratégie de tests prévue

## Priorité 1 — Fonctions pures

Commencer par :

- `normalizeSearch` ;
- `formatPokemonId` ;
- `calculateTypeEffectiveness` ;
- `sortPokemon` ;
- `buildEvolutionChain`.

Ces tests sont les plus simples à comprendre car ils ne nécessitent pas de rendu React.

## Priorité 2 — Composants simples

Continuer avec :

- `TypeBadge` ;
- `FavoriteButton` ;
- `SearchInput` ;
- `LoadMoreButton`.

## Priorité 3 — Comportements intégrés

Tester ensuite :

- la combinaison des filtres ;
- le type principal avant le type secondaire ;
- l’ajout aux favoris ;
- l’affichage d’une erreur ;
- la sélection d’une variante ;
- la bascule shiny ;
- la navigation dans la chaîne d’évolution.

Les tests ne doivent pas contacter réellement la PokéAPI. Les réponses réseau sont simulées.

---

# 9. Conventions Git et commits

## 9.1 Format des messages de commit

Les messages suivent une convention inspirée de **Conventional Commits** :

```text
<type>(<scope>): <description>
```

Exemple :

```text
feat(us-m07): add type filter
```

Le scope correspond de préférence à l’identifiant de la user story concernée, écrit en minuscules.

Exemples :

```text
chore(us-m01): initialize React TypeScript project
feat(us-m02): display default pokemon list
feat(us-m07): add type filter
fix(us-m08): prioritize primary type results
test(us-m16): add type effectiveness tests
docs(us-m25): update project documentation
```

Une user story peut être réalisée avec plusieurs commits :

```text
feat(us-m12): add pokemon details route
feat(us-m12): display pokemon measurements
feat(us-m12): add localized description
fix(us-m12): handle missing pokemon data
```

## 9.2 Types autorisés

| Type | Utilisation |
|---|---|
| `feat` | ajout d’une fonctionnalité ou d’un comportement visible |
| `fix` | correction d’un bug |
| `refactor` | modification interne sans changement fonctionnel attendu |
| `style` | styles visuels, Tailwind, DaisyUI ou mise en page |
| `docs` | documentation, README ou spécifications |
| `test` | ajout ou modification de tests |
| `chore` | dépendances, configuration, outillage ou maintenance |

Le type `style` désigne ici les modifications visuelles. Le formatage automatique réalisé seul par Biome ne nécessite normalement pas un commit séparé.

## 9.3 Scopes techniques

Lorsqu’un commit ne correspond pas directement à une user story, un scope technique explicite peut être utilisé :

```text
chore(tooling): configure biome
style(theme): add custom daisyui theme
refactor(api): centralize fetch error handling
docs(project): add commit convention
```

Scopes techniques possibles, sans liste fermée :

- `tooling`
- `theme`
- `api`
- `routing`
- `types`
- `docs`
- `config`

Il ne faut pas rattacher artificiellement un changement à une user story qui ne le concerne pas.

## 9.4 Règles de rédaction

- Les messages sont écrits en anglais.
- Le type et le scope sont écrits en minuscules.
- La description commence par un verbe d’action.
- La description est courte et précise.
- Aucun point final n’est ajouté.
- Un commit représente un changement logique identifiable.
- Éviter les descriptions vagues comme `update`, `changes`, `work` ou `first commit`.
- Le premier commit du projet peut être nommé :

```text
chore(us-m01): initialize project
```

ou, s’il décrit précisément l’outillage installé :

```text
chore(us-m01): set up React TypeScript and styling tools
```

## 9.5 Commits partiels

Il n’est pas nécessaire d’attendre qu’une user story complète soit terminée pour créer un commit.

Un commit partiel doit toutefois :

- produire un état cohérent du projet ;
- ne pas casser volontairement le build ;
- décrire précisément ce qui a été ajouté ;
- rester limité à un changement logique.

Exemple :

```text
feat(us-m05): add search input component
feat(us-m05): normalize pokemon search query
feat(us-m05): connect search to pokemon list
```

---

# 10. Définition de terminé

Une user story est considérée comme terminée lorsque :

- tous ses critères d’acceptation sont respectés ;
- TypeScript ne signale pas d’erreur ;
- ESLint ne signale pas d’erreur bloquante ;
- le comportement a été vérifié sur mobile et ordinateur lorsque pertinent ;
- la navigation au clavier a été vérifiée lorsque pertinent ;
- les états de chargement, erreur et données absentes ont été considérés ;
- les tests concernés passent lorsqu’ils existent ;
- aucune erreur bloquante n’apparaît dans la console ;
- le README ou la documentation sont mis à jour si le comportement visible a changé.
