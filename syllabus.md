# Syllabus du module Angular 22 : Toolbox

## 1. Fiche signalétique

| Champ | Valeur |
|---|---|
| Intitulé | Angular 22 : Toolbox |
| Titres RNCP visés | RNCP37873 : TP - Concepteur développeur d'applications (niveau 6, Ministère du Travail et des Solidarités) ; RNCP37674 : TP - Développeur web et web mobile (niveau 5, Ministère du Travail et des Solidarités) |
| Blocs optionnels visés | Aucun |
| Durée | 0,5 jour, soit 3 h 30 |
| Langue | Français |
| Mode de déroulement | Mixte : présentiel, distanciel ou combinaison des deux |
| Encadrement | Formateur ou formatrice |
| Support | 12 fiches notions et 1 mémo sur les commandes de la CLI Angular, en Markdown |
| Version du cours | v1.3.4 |
| Mise à jour | 7 décembre 2026 |

## 2. Public visé

Apprenantes et apprenants engagés dans un parcours préparant l'un des deux titres déclarés : RNCP37873, TP - Concepteur développeur d'applications (niveau 6), ou RNCP37674, TP - Développeur web et web mobile (niveau 5), tous deux délivrés par le Ministère du Travail et des Solidarités. Le module est une référence rapide pour ces apprenantes et apprenants, qui construisent une application Angular 22 et souhaitent retrouver l'essentiel d'une notion, ses pièges courants et les commandes utiles. Aucun bloc optionnel n'est visé.

## 3. Prérequis

- Bases du développement web : HTML, CSS, JavaScript et TypeScript.
- Pratique de la ligne de commande et de npm.
- Node.js 22 ou 24 LTS ; les fiches s'appuient sur Angular 22, TypeScript 6, Vitest 4 et RxJS 7.8.
- Une première pratique d'Angular : les fiches supposent une connaissance du cycle de vie d'une application et renvoient au cours Angular pour la construction du projet Pokedev.

## 4. Objectifs pédagogiques et contribution aux blocs

### Objectifs pédagogiques

À l'issue du module, l'apprenant ou l'apprenante est capable de :

1. identifier le point d'entrée, le composant racine et les providers d'une application Angular 22, et expliquer le fonctionnement sans zone.js ;
2. écrire un composant de page : template, liaisons, control flow, entrées et sorties ;
3. configurer le routeur : routes, paramètres, chargement différé et gardes ;
4. créer, lire et modifier un signal en produisant de nouvelles références ;
5. dériver des valeurs avec `computed()` et suivre leurs dépendances ;
6. écrire un service injectable, en partager l'état et fournir une valeur par `InjectionToken` ;
7. écrire une directive d'attribut et un pipe, et distinguer pipe pur et pipe impur ;
8. charger et modifier des données avec `httpResource`, `HttpClient` et des intercepteurs, en validant les réponses à la frontière ;
9. mettre en place une session authentifiée : service de session, garde et intercepteur de jeton ;
10. ouvrir un WebSocket, afficher les messages en temps réel et gérer la reconnexion ;
11. tester fonctions, services et composants avec Vitest et `TestBed` ;
12. créer composants, directives, pipes, services, gardes, resolvers et intercepteurs avec la CLI Angular.

### Contribution aux blocs

Le module travaille les compétences suivantes. Les autres compétences des titres ne sont pas couvertes.

#### RNCP37873 : TP - Concepteur développeur d'applications (niveau 6, Ministère du Travail et des Solidarités)

**RNCP37873BC01 : Développer une application sécurisée**

- Installer et configurer son environnement de travail
- Développer des interfaces utilisateur
- Développer des composants métier

**RNCP37873BC03 : Préparer le déploiement d'une application sécurisée**

- Préparer et exécuter les plans de tests

#### RNCP37674 : TP - Développeur web et web mobile (niveau 5, Ministère du Travail et des Solidarités)

**RNCP37674BC01 : Développer la partie front-end d'une application web ou web mobile sécurisée**

- Installer et configurer son environnement de travail web
- Réaliser des interfaces utilisateur statiques
- Développer la partie dynamique des interfaces utilisateur

## 5. Programme

Demi-journée, de 9h00 à 12h30, soit 3 h 30. Pause déjeuner de 12h30 à 13h30.

| Début | Fin | Durée | Séquence | Contenu |
|---|---|---|---|---|
| 9h00 | 9h10 | 10 min | Accueil et cadrage | Objectifs, place du module dans le cours Angular, vérification de l'environnement |
| 9h10 | 9h25 | 15 min | 01 · L'application | Bootstrap, composant racine, providers, structure du projet, fonctionnement sans zone.js |
| 9h25 | 9h45 | 20 min | 02 · Le composant de page | Template, liaisons, control flow, entrées et sorties, page |
| 9h45 | 10h05 | 20 min | 03 · Le routeur | Routes, paramètres, chargement différé, gardes |
| 10h05 | 10h15 | 10 min | 04 · `signal()` | Création, lecture, modification, nouvelles références |
| 10h15 | 10h25 | 10 min | 05 · `computed()` | Valeurs dérivées, mémoïsation, dépendances suivies |
| 10h25 | 10h40 | 15 min | 06 · Les services | `@Service()`, `inject()`, portée des instances, `InjectionToken` |
| 10h40 | 10h50 | 10 min | 07 · Les directives | Directive d'attribut, `host`, `hostDirectives` |
| 10h50 | 11h00 | 10 min | 08 · Les pipes | Pipes intégrés, pipe personnalisé, pur ou impur, locale |
| 11h00 | 11h20 | 20 min | 09 · Les appels HTTP | `httpResource`, validation, `HttpClient`, intercepteurs |
| 11h20 | 11h35 | 15 min | 10 · La gestion de session | Service de session, garde d'authentification, intercepteur de jeton, réponse 401 |
| 11h35 | 11h50 | 15 min | 11 · WebSocket | `webSocket` de RxJS, signaux, reconnexion, fermeture propre |
| 11h50 | 12h10 | 20 min | 12 · Les tests avec Vitest | Fichiers `*.spec.ts`, `TestBed`, doublures, couverture |
| 12h10 | 12h20 | 10 min | 13 · Générer du code | `ng generate`, options utiles, snippets par type |
| 12h20 | 12h30 | 10 min | Synthèse | Récapitulatif, questions, renvois au cours Angular |

## 6. Méthodes pédagogiques

- Lecture guidée des fiches, de l'introduction aux pièges courants, avec démonstration des extraits de code par le formateur ou la formatrice.
- Mise en pratique dans le projet Pokedev du cours Angular, puis prolongement dans le projet Time To en autonomie.
- Alternance de présentations courtes et de manipulation, adaptée à une demi-journée.
- Fiches conçues pour être relues seules après la session : chacune rappelle l'essentiel, les pièges et les liens pour approfondir.
- Selon le mode retenu, la session se déroule en présentiel, à distance ou en combiné ; le formateur ou la formatrice accompagne les manipulations dans tous les cas.

## 7. Moyens

- Support : 12 fiches notions et 1 mémo sur les commandes de la CLI Angular, en Markdown, dans le dépôt du cours.
- Environnement technique : Node.js 22 ou 24 LTS, Angular 22, TypeScript 6, Vitest 4 et RxJS 7.8.
- Poste de travail avec éditeur de code, terminal et navigateur ; accès réseau pour les appels HTTP et les WebSockets.
- Encadrement par un formateur ou une formatrice.
- Mode mixte : présentiel avec poste équipé, ou distanciel avec connexion vidéo et partage d'écran.

## 8. Modalités d'évaluation

Ce module de référence ne comporte pas d'épreuve propre. Les compétences qu'il travaille sont évaluées dans le cadre des titres visés, selon les modalités France Compétences : présentation d'un projet réalisé en amont, entretien technique et questionnaire professionnel. Les durées et le détail de ces épreuves sont ceux des fiches France Compétences de chaque titre.

## 9. Accessibilité

Les supports sont fournis en Markdown : texte structuré, lisible par les lecteurs d'écran et compatible avec les outils d'agrandissement. Le mode mixte permet de suivre la formation en présentiel ou à distance ; à distance, une connexion stable et un poste adapté sont nécessaires. Les besoins d'aménagement sont examinés avec l'organisme de formation.

## 10. Ressources

Chaque fiche est résumée ci-dessous, avec les objectifs pédagogiques qu'elle sert.

**01 · L'application.** Le point d'entrée `main.ts`, le composant racine, les providers de `app.config.ts`, la structure du projet et le fonctionnement sans zone.js. Portée : objectif 1, savoir où démarre l'application et où déclarer les providers ; prépare l'objectif 2 en situant le composant racine et le `router-outlet`.

**02 · Le composant de page.** Anatomie d'un composant standalone, liaisons de template, control flow `@if` et `@for`, entrées et sorties, définition d'une page. Portée : objectif 2, écrire une page complète et faire descendre les données par les entrées et remonter les événements par les sorties.

**03 · Le routeur.** Table des routes, paramètres d'URL, chargement différé, `routerLink` et gardes `CanActivate`, `CanDeactivate` et `Resolve`. Portée : objectif 3, associer une URL à une page, transmettre un paramètre et protéger une route.

**04 · `signal()`.** Création, lecture, `set`, `update`, et règle des nouvelles références pour les tableaux et les objets. Portée : objectif 4, poser un état réactif local et comprendre pourquoi une mutation en place ne déclenche aucun rendu.

**05 · `computed()`.** Valeurs dérivées, mémoïsation, dépendances suivies automatiquement, lecture seule et cas de `linkedSignal()`. Portée : objectif 5, calculer un état à partir d'autres signaux sans le synchroniser à la main.

**06 · Les services.** `@Service()`, `inject()`, portée des instances selon le lieu de fourniture, `InjectionToken` pour les valeurs simples. Portée : objectif 6, sortir l'état partagé des composants et le fournir par injection de dépendances.

**07 · Les directives.** Directive d'attribut, sélecteur entre crochets, liaisons `host`, `hostDirectives`, et remplacement des directives structurelles par le control flow. Portée : objectif 7, modifier l'apparence ou le comportement d'un élément existant sans créer de composant.

**08 · Les pipes.** Pipes intégrés, pipe personnalisé qui délègue au domaine, pipe pur ou impur, gestion de la locale. Portée : objectif 7, formater une valeur à l'affichage et choisir le bon moment de recalcul.

**09 · Les appels HTTP.** `httpResource`, validation de la réponse par `parse`, `HttpClient` pour les mutations, intercepteurs et transport Fetch. Portée : objectif 8, charger et modifier des données, valider à la frontière et centraliser le traitement des requêtes.

**10 · La gestion de session.** Service de session et jeton, garde d'authentification, intercepteur `Authorization`, traitement d'une réponse 401 et limites de la protection côté client. Portée : objectif 9, assembler les briques d'une session authentifiée et distinguer l'expérience utilisateur de la sécurité serveur.

**11 · WebSocket.** Différence entre HTTP et WebSocket, service fondé sur `webSocket` de RxJS, affichage par signaux, reconnexion à délai croissant et fermeture propre. Portée : objectif 10, recevoir des messages en temps réel et garder la connexion sous contrôle.

**12 · Les tests avec Vitest.** Fichiers `*.spec.ts`, commandes `ng test`, `TestBed` pour les services et les composants, doublures, couverture et pyramide des tests. Portée : objectif 11, vérifier un comportement automatiquement et choisir le niveau de test adapté.

**13 · Générer du code.** Commandes `ng generate`, options utiles et snippets pour chaque type de brique. Portée : objectif 12, créer le squelette d'un composant, d'une directive, d'un pipe, d'un service, d'une garde, d'un resolver ou d'un intercepteur avec les conventions du framework.

Pour aller plus loin :

- Documentation Angular : https://angular.dev
- Référence RxJS `webSocket` : https://rxjs.dev/api/webSocket/webSocket
- WebSocket, MDN : https://developer.mozilla.org/fr/docs/Web/API/WebSocket
- Fiches France Compétences : https://www.francecompetences.fr/recherche/rncp/37873/ et https://www.francecompetences.fr/recherche/rncp/37674/

## 11. Mise à jour

- Dernière mise à jour du syllabus : 7 décembre 2026.
- Version du cours : v1.3.4.
- Référentiel RNCP consulté le 7 décembre 2026 : RNCP37873 (https://www.francecompetences.fr/recherche/rncp/37873/) et RNCP37674 (https://www.francecompetences.fr/recherche/rncp/37674/).
