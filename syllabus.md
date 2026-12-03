# Syllabus — Angular 22 — Toolbox

## 1. Fiche signalétique

| Champ | Valeur |
|---|---|
| Intitulé | Angular 22 — Toolbox |
| Titres RNCP visés | RNCP37873 — TP Concepteur développeur d'applications ; RNCP37674 — TP Développeur web et web mobile |
| Blocs optionnels visés | Aucun |
| Durée | 0,5 jour, soit 3 h 30 |
| Langue | Français |
| Support | 12 fiches notions et 1 mémo de génération de code, en Markdown |
| Version du cours | v1.3.0 |
| Mise à jour | 3 décembre 2026 |

## 2. Public visé

Apprenant·e·s engagé·e·s dans un parcours préparant l'un des titres déclarés : RNCP37873 (TP Concepteur développeur d'applications) ou RNCP37674 (TP Développeur web et web mobile). Le module est une référence rapide pour ces apprenant·e·s, qui construisent une application Angular 22 et souhaitent retrouver l'essentiel d'une notion, ses pièges courants et les commandes utiles. Aucun bloc optionnel n'est visé.

## 3. Prérequis

- Bases du développement web : HTML, CSS, JavaScript et TypeScript.
- Pratique de la ligne de commande et de npm.
- Node.js 22 ou 24 LTS ; les fiches s'appuient sur Angular 22, TypeScript 6, Vitest 4 et RxJS 7.8.
- Une première pratique d'Angular : les fiches supposent une connaissance du cycle de vie d'une application et renvoient au cours Angular pour la construction du projet Pokedev.

## 4. Objectifs pédagogiques et contribution aux blocs

### Objectifs pédagogiques

À l'issue du module, l'apprenant·e est capable de :

- identifier le point d'entrée, le composant racine et les providers d'une application Angular 22, et expliquer le fonctionnement sans zone.js ;
- écrire un composant de page : template, liaisons, control flow, entrées et sorties ;
- configurer le routeur : routes, paramètres, chargement différé et gardes ;
- gérer l'état avec `signal()`, `computed()` et des services injectés ;
- écrire une directive d'attribut et un pipe, et distinguer pipe pur et pipe impur ;
- charger et modifier des données avec `httpResource`, `HttpClient` et des intercepteurs, en validant les réponses à la frontière ;
- mettre en place une session authentifiée : service de session, garde et intercepteur de jeton ;
- ouvrir un WebSocket, afficher les messages en temps réel et gérer la reconnexion ;
- tester fonctions, services et composants avec Vitest et `TestBed` ;
- générer composants, directives, pipes, services, gardes, resolvers et intercepteurs avec la CLI Angular.

### Contribution aux blocs

Le module travaille les compétences suivantes, reprises de `RNCP.yaml`. Les autres compétences des titres ne sont pas couvertes.

#### RNCP37873 — TP Concepteur développeur d'applications

**BC01 — Développer une application sécurisée**

- Installer et configurer son environnement de travail
- Développer des interfaces utilisateur
- Développer des composants métier

**BC03 — Préparer le déploiement d'une application sécurisée**

- Préparer et exécuter les plans de tests

#### RNCP37674 — TP Développeur web et web mobile

**BC01 — Développer la partie front-end d'une application web ou web mobile sécurisée**

- Installer et configurer son environnement de travail web
- Réaliser des interfaces utilisateur statiques
- Développer la partie dynamique des interfaces utilisateur

## 5. Programme

Demi-journée — 3 h 30 (210 minutes).

| Séquence | Contenu | Durée |
|---|---|---|
| Accueil et cadrage | Objectifs, place du module dans le cours Angular, vérification de l'environnement | 10 min |
| 01 · L'application | Bootstrap, composant racine, providers, structure du projet, fonctionnement sans zone.js | 15 min |
| 02 · Le composant de page | Template, liaisons, control flow, entrées et sorties, page | 20 min |
| 03 · Le routeur | Routes, paramètres, chargement différé, gardes | 20 min |
| 04 · `signal()` | Création, lecture, modification, nouvelles références | 10 min |
| 05 · `computed()` | Valeurs dérivées, mémoïsation, dépendances suivies | 10 min |
| 06 · Les services | `@Service()`, `inject()`, portée des instances, `InjectionToken` | 15 min |
| 07 · Les directives | Directive d'attribut, `host`, `hostDirectives` | 10 min |
| 08 · Les pipes | Pipes intégrés, pipe personnalisé, pur ou impur, locale | 10 min |
| 09 · Les appels HTTP | `httpResource`, validation, `HttpClient`, intercepteurs | 20 min |
| 10 · La gestion de session | Service de session, garde d'authentification, intercepteur de jeton, réponse 401 | 15 min |
| 11 · WebSocket | `webSocket` de RxJS, signaux, reconnexion, fermeture propre | 15 min |
| 12 · Les tests avec Vitest | Fichiers `*.spec.ts`, `TestBed`, doublures, couverture | 20 min |
| 13 · Générer du code | `ng generate`, options utiles, snippets par type | 10 min |
| Synthèse | Récapitulatif, questions, renvois au cours Angular | 10 min |

## 6. Méthodes pédagogiques

- Lecture guidée des fiches, de l'introduction aux pièges courants, avec démonstration des extraits de code.
- Mise en pratique dans le projet Pokedev du cours Angular, puis prolongement dans le projet Time To en autonomie.
- Alternance de présentations courtes et de manipulation, adaptée à une demi-journée.
- Fiches conçues pour être relues seules après la session : chacune rappelle l'essentiel, les pièges et les liens pour approfondir.

## 7. Moyens

- Support : 12 fiches notions et 1 mémo de génération de code, en Markdown, dans le dépôt du cours.
- Environnement technique : Node.js 22 ou 24 LTS, Angular 22, TypeScript 6, Vitest 4 et RxJS 7.8.
- Poste de travail avec éditeur de code, terminal et navigateur ; accès réseau pour les appels HTTP et les WebSockets.

## 8. Modalités d'évaluation

Ce module de référence ne comporte pas d'épreuve propre. Les compétences qu'il travaille sont évaluées dans le cadre des titres visés, selon les modalités France Compétences : présentation d'un projet réalisé en amont, entretien technique et questionnaire professionnel.

## 9. Accessibilité

Les supports sont fournis en Markdown : texte structuré, lisible par les lecteurs d'écran et compatible avec les outils d'agrandissement. Les besoins d'aménagement sont examinés avec l'organisme de formation.

## 10. Ressources

- Dépôt du cours : [DiginamicAcademy/Angular22-toolbox](https://github.com/DiginamicAcademy/Angular22-toolbox), version v1.3.0.
- Cours Angular : [DiginamicAcademy/Angular](https://github.com/DiginamicAcademy/Angular).
- Documentation Angular : [angular.dev](https://angular.dev).
- Référence RxJS `webSocket` : [rxjs.dev/api/webSocket/webSocket](https://rxjs.dev/api/webSocket/webSocket).
- WebSocket — MDN : [developer.mozilla.org/fr/docs/Web/API/WebSocket](https://developer.mozilla.org/fr/docs/Web/API/WebSocket).
- Fiches France Compétences : [RNCP37873](https://www.francecompetences.fr/recherche/rncp/37873/) et [RNCP37674](https://www.francecompetences.fr/recherche/rncp/37674/).

## 11. Mise à jour

Syllabus régénéré le 3 décembre 2026 à partir de la version v1.3.0 du cours Angular 22 — Toolbox. Toute nouvelle version publiée du cours donne lieu à une régénération.
