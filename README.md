# Code secret en couleurs

Jeu de déduction inspiré du Mastermind, réalisé avec Codex dans le cadre du cours à la HEG Genève.

**[Jouer en ligne](https://markup99.github.io/code-secret-couleurs/)** · **[Dépôt GitHub](https://github.com/markup99/code-secret-couleurs)** · **[Version J2 (tag `final`)](https://github.com/markup99/code-secret-couleurs/tree/final)**

## Comment jouer ?

Le programme choisit un code secret de quatre couleurs parmi **rouge, bleu, vert, jaune, orange et violet**. Les répétitions sont autorisées. Le joueur dispose de **dix essais**.

1. Choisir une couleur pour chacune des quatre positions, de gauche à droite.
2. Valider la proposition. Si elle est incomplète ou invalide, un message apparaît **sans consommer d'essai**.
3. Lire les indices : **bien placées** = bonnes couleurs aux bonnes positions ; **mal placées** = couleurs présentes ailleurs dans le secret. Chaque occurrence est comptée une seule fois, d'abord les bien placées.
4. Consulter les essais précédents et continuer. Quatre couleurs bien placées donnent la victoire, même au dixième essai. Sinon, la partie se termine après dix propositions valides. « Nouvelle partie » remet les compteurs et l'historique à zéro.

Le compteur de sélection passe de `0/4` à `4/4`. Après une proposition acceptée, les choix sont effacés et il revient à `0/4` ; après un refus, les choix sont conservés.

**Références :** « Projet — Code secret en couleurs », édition 2.1 (annexe `code-couleurs-1.0`), et « API commune de test — Code secret en couleurs », contrat 0.2, du 28 octobre 2026. Ces PDF ne sont pas reproduits dans le dépôt.
Le rôle et la disponibilité du modèle fourni en cours restent à clarifier.

## Choix et organisation avec Codex

- `js/engine.js` contient le moteur et l'état privé du jeu ; `js/app.js` partage **la même instance** avec l'interface et l'API 0.2. Ce choix évite deux calculs de score différents.
- `index.html`, `css/styles.css` et `js/ui.js` gèrent les quatre sélecteurs, les noms et pastilles de couleur, les indices, l'historique et les messages. Les commandes natives fonctionnent au clavier et à la souris ; des interactions tactiles ont aussi été testées.
- [Tests du moteur](tests/engine.test.js) et [tests de l'API et de l'interface](tests/api.test.js). Les consignes de travail à Codex figurent dans [AGENTS.md](AGENTS.md).

**Décision personnelle :** demander à Codex d'ajouter un compteur de positions remplies, pour que le joueur voie si sa proposition est complète. J'ai fait vérifier les étapes `0/4`, `1/4`, `4/4` (y compris avec des couleurs répétées), puis le retour à `0/4` après validation. Cela améliore la lisibilité sans changer les règles ou le score.

## Jouer et tester en local

Le jeu est statique, publié sur GitHub Pages. Les modules JavaScript nécessitent un serveur HTTP ; ne pas ouvrir `index.html` directement avec `file://`.

```sh
python3 -m http.server 8000
```

Ouvrir ensuite `http://localhost:8000` dans le navigateur. Pour exécuter les tests du moteur (Node.js 20 ou plus récent) :

```sh
npm test
```

Pour les tests d'API et d'interface avec Chromium et Playwright :

```sh
npm ci
npx playwright install chromium
npm run test:api
```

La suite de navigateur gère son propre serveur HTTP. Un Chromium déjà installé peut être utilisé avec `CHROMIUM_PATH=/chemin/vers/chromium npm run test:api`.

## API commune 0.2

Ouvrir le [jeu publié en mode test](https://markup99.github.io/code-secret-couleurs/?test=1) ou `http://localhost:8000/?test=1` en local. Le paramètre `test=1` expose `window.codeSecretTest` et initialise le jeu dans l'état `not-started`. Attendre que cet objet soit disponible avant le premier appel.

```js
const api = window.codeSecretTest;
api.getConfig();  // règles et configuration
api.getState();   // état de la partie
await api.startGame({ secret: ["rouge", "rouge", "bleu", "vert"] });
const resultat = await api.submitGuess(["rouge", "bleu", "rouge", "rouge"]);
console.log(api.version, resultat.lastResult, resultat.attempts);
// attendu : "0.2", { wellPlaced: 1, misplaced: 2 }, 1
```

`startGame()` et `submitGuess()` sont asynchrones ; `getConfig()` et `getState()` sont synchrones. L'interface visible et l'API utilisent la même partie.

Attendre la résolution de chaque mutation avant la suivante. `startGame()` sans options génère un nouveau secret aléatoire. Un démarrage invalide rejette avec une `Error` portant `code` et `message`. Une proposition refusée renvoie l'état avec `lastError`, sans consommer d'essai.

## Vérifications : attendu et obtenu

| Test et environnement | Attendu | Obtenu |
| --- | --- | --- |
| Moteur, `npm test`, local (5 novembre) | Règles et cas limites conformes | **48/48** réussis |
| API + interface, Chromium local (5 novembre) | Contrat 0.2, synchronisation et clavier | **62/62** réussis après l'ajout des tests du compteur |
| Neuf cas officiels T01–T09, local | Scores et états prévus par le contrat | **9/9** conformes |
| [API sur GitHub Pages](docs/VERIFICATIONS_DETAILLEES.md#contrôle-manuel-de-lapi-publiée-5-décembre-2026), Chrome (5 décembre) | Secret R-R-B-V, essai R-B-R-R : **1 bien placée, 2 mal placées, 1 essai** | **1 / 2 / 1**, version `0.2` |
| [Interface Playwright S8](docs/VERIFICATIONS_DETAILLEES.md#atelier-8--tests-de-linterface-avec-playwright-9-décembre-2026), Chromium local (9 décembre, commit `8357775`) | Neuf scénarios de saisie, refus, historique, victoire/défaite, reprise, petit écran et clavier | **9/9** réussis |

Les **neuf tests S8 sur le site publié n'ont pas pu être exécutés** : le proxy de l'environnement Codex a refusé la connexion. Il ne s'agit pas de neuf échecs du jeu. Le contrôle manuel de l'API sur le site publié est distinct des tests automatiques locaux.

**Correction documentée :** un premier test a relevé une régression du *focus* après refus d'une proposition incomplète : le sélecteur ciblé était encore désactivé au moment de lui donner le focus. La correction réactive les commandes avant ce déplacement. Le même parcours au clavier a ensuite réussi ; le refus ne consomme pas d'essai.

**Amélioration du compteur :** les tests ont confirmé `4/4` pour quatre positions remplies, y compris avec des répétitions, puis `0/4` après une validation acceptée. Le code de cette amélioration a été fusionné via la PR nº 5.

Le [détail des essais, cas T01–T09, commandes, versions et observations historiques](docs/VERIFICATIONS_DETAILLEES.md) est conservé dans un fichier séparé pour garder ce README lisible.

## Essais manuels

**[GitHub Pages (compteur)](docs/VERIFICATIONS_DETAILLEES.md#vérification-manuelle-sur-github-pages--compteur).** Les essais ont affiché `4/4` après sélection puis `0/4` après soumission, y compris en navigation privée Chrome. Une session antérieure avait affiché `0/4` malgré quatre couleurs sélectionnées. Le cache reste une hypothèse et la proposition de correction correspondante est restée hors de `main`.

**[Smartphone réel](docs/VERIFICATIONS_DETAILLEES.md#test-sur-smartphone-réel) — 3 décembre 2026.** Test du jeu publié avec **Safari sur iPhone 13**. Sélection de quatre couleurs (`4/4`), plusieurs propositions validées, numéro d'essai et indices affichés. Aucun problème bloquant observé dans ce parcours.

**[Jeu d'un camarade](docs/VERIFICATIONS_DETAILLEES.md#retour-sur-le-jeu-dun-camarade).** J'ai essayé son jeu sur ordinateur, sélectionné quatre couleurs et soumis une proposition. Les indices et l'historique étaient clairement affichés. L'interface était facile à comprendre.

## Limites et reprise

Restent à vérifier Firefox, d'autres parcours sous Safari et sur appareils physiques, l'accessibilité avec lecteur d'écran, les annonces vocales, le zoom, le contraste et les essais sur deux architectures. L'outil de test enseignant n'a pas été utilisé lors des vérifications documentées.
