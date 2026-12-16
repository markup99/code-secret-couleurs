# Vérifications détaillées — Code secret en couleurs

Ce fichier conserve les comptes rendus détaillés et **historiques** extraits du README d'origine, avant la synthèse pour J2. Les remarques « non publié », « non fusionné » ou « à vérifier » dans les sections suivantes décrivent **l'état à la date de l'essai concerné** ; elles ne remplacent pas les vérifications plus récentes résumées dans [le README actuel](../README.md).

Les comptes rendus du contrôle manuel de l'API le 5 décembre et des essais S8 le 9 décembre proviennent des documents de préparation J2. Les résultats de novembre et de décembre se rapportent à des exécutions distinctes.

## Vérifications du moteur : attendu et obtenu

Depuis la racine du dépôt, avec Node.js 20 ou plus récent :

```sh
npm test
```

Exécution réalisée le 5 novembre 2026 avec Node.js 24.19.0 : **48 tests réussis, 0 échec, 0 ignoré**. Il s'agit de tests locaux du moteur, pas d'une validation de l'API navigateur complète.

Exemples officiels du contrat 0.2, section 5. Chaque ligne démarre une partie imposée :

| Cas | Attendu bien/mal placées | Obtenu | État obtenu |
| --- | --- | --- | --- |
| T01 | 1 / 2 | 1 / 2 | playing |
| T02 | 0 / 2 | 0 / 2 | playing |
| T03 | 0 / 4 | 0 / 4 | playing |
| T04 | 2 / 2 | 2 / 2 | playing |
| T05 | 4 / 0 | 4 / 0 | won |
| T06 | 2 / 0 | 2 / 0 | playing |
| T07 | 2 / 2 | 2 / 2 | playing |
| T08 | 4 / 0 | 4 / 0 | won |
| T09 | 1 / 2 | 1 / 2 | playing |

Les neuf tests vérifient aussi un seul essai, une entrée d'historique, les champs `lastGuess` / `lastResult` et `lastError` nul.

| Autres contrôles exécutés | Attendu | Obtenu |
| --- | --- | --- |
| Propositions invalides et priorités | Code normalisé ; seul `lastError` change | Conforme |
| Démarrages invalides | Promesse rejetée ; état entier et secret précédent conservés | Conforme |
| Neuf échecs, proposition invalide, puis proposition exacte | Refus sans essai ; victoire au dixième essai | Conforme |
| Dix échecs valides | `lost`, 10 essais, dernier résultat 0 / 0 | Conforme |
| Propositions après victoire ou défaite | `game-finished`, données de partie inchangées | Conforme |
| Redémarrage depuis playing, won ou lost | `playing`, zéro essai, historique vide, champs last… nuls | Conforme |
| Modification des entrées et résultats | Aucun effet sur l'état interne | Conforme |
| Démarrages aléatoires avec tirages contrôlés | Six couleurs accessibles, répétitions possibles, aucun ancien secret imposé conservé | Conforme |

Les tirages contrôlés vérifient le mécanisme de génération, pas une distribution statistique. Aucun exemple de correction avant/après n'est revendiqué pour cette première implémentation.

## Vérifications de l'interface et limites

- Décision : afficher les noms français des couleurs avec les pions colorés pour faciliter leur identification.
- Après l'implémentation de l'interface, le 5 novembre 2026 : `npm test` a de nouveau réussi les **48 tests existants**, sans modification du moteur ni des tests. Les contrôles de syntaxe de `js/ui.js` et `js/app.js` ont aussi réussi.
- Un script de contrôle temporaire avec Playwright et Chromium headless a réellement vérifié : six couleurs affichées, quatre sélecteurs, proposition incomplète sans essai consommé, focus sur la première position vide, ordre des couleurs dans l'historique et absence de `window.codeSecretTest`.
- Avec le secret contrôlé `[rouge, rouge, bleu, vert]` : `[rouge, rouge, rouge, rouge]` devait afficher 2 bien placées / 0 mal placée, et `[bleu, vert, rouge, rouge]` devait afficher 0 / 4. Les résultats affichés étaient conformes. Ont aussi réussi : soumission au clavier, victoire au dixième essai, défaite après dix échecs, verrouillage des sélecteurs en fin de partie et redémarrage depuis chaque état.
- Aucun débordement horizontal observé aux largeurs 320, 390, 768 et 1280 pixels ; hauteur des sélecteurs d'au moins 44 pixels. Les boutons de redémarrage et de validation ont répondu aux taps en émulation tactile Chromium. Ces contrôles ne constituent pas une validation sur téléphone réel.
- Restent à vérifier manuellement : Safari et Firefox, menus de sélection sur iOS/Android réels, lecteur d'écran et annonces dynamiques, zoom et contraste renforcé, ergonomie mobile, ainsi que le chargement sur GitHub Pages après une publication autorisée. Le modèle du cours et l'énoncé officiel 2.1 ne sont pas disponibles dans cet espace de travail. Le contrat 0.2 complet a été fourni et relu pour l'implémentation de l'API ci-dessous.

## Vérifications de l'API 0.2 : attendu et obtenu

Source lue intégralement : PDF « API commune de test — Code secret en couleurs », contrat 0.2, édition Google 1.5 du 28 octobre 2026, **six pages**, dont les cas T01–T09 et les contrôles de cycle de vie et d'intégration.

Exécution locale le 5 novembre 2026 avec Node.js 24.19.0, Playwright 1.64.1 et Chromium headless 154.0.8037.57 : `npm test` donne **48 réussites, 0 échec, 0 ignoré** ; `CHROMIUM_PATH=/usr/bin/chromium npm run test:api` donne **58 réussites, 0 échec, 0 ignoré**. Le moteur et les 48 tests existants n'ont pas été modifiés.

Les neuf cas T01–T09 ont été rejoués via `window.codeSecretTest` dans le véritable navigateur : **les neuf résultats attendus et obtenus correspondent exactement au tableau du moteur ci-dessus**, ainsi que les états `won` pour T05/T08 et `playing` pour les autres. Chaque cas vérifie un essai, une entrée d'historique, `lastGuess`, `lastResult` et `lastError` nul, ainsi que les couleurs ordonnées et les indices effectivement affichés.

| Contrôles API exécutés | Résultat attendu | Résultat observé |
| --- | --- | --- |
| Exposition et état initial | API 0.2 avec `test=1`, `not-started`, écran prêt ; absence sans ce paramètre exact | Conforme, y compris autres paramètres, clés répétées et rechargement |
| Signatures et getters | Getters synchrones sans effet sur l'écran ; mutations renvoyant des promesses ; résultats JSON | Conforme |
| Propositions invalides | Priorités état → type → longueur → couleur ; seul `lastError` change ; refus visible pendant playing | Conforme pour 15 formes, dont trous, undefined, casse, espace et traduction |
| Démarrages invalides | `Error` rejetée avec code/message ; état, écran, sélections, focus et erreur précédente inchangés | Conforme pour 15 formes d'options/secrets ; contrôle aussi depuis not-started, won et lost |
| Neuvième essai puis victoire | Refus sans essai consommé ; code exact ensuite : won à 10 | Conforme |
| Défaite et appels après la fin | lost après dix échecs à 0/0 ; game-finished prioritaire ; historique conservé | Conforme pour propositions valides et invalides après won/lost |
| Redémarrages | playing, zéro essai, historique/indices/erreurs/sélections effacés | Conforme depuis l'API et le bouton de l'interface |
| Copies défensives et getters purs | Modifier entrées, états, historique, indices, configuration ou erreurs renvoyés n'affecte pas la partie | Conforme, y compris modification des entrées avant résolution de la promesse |
| Tirages aléatoires contrôlés | Omission, undefined et {} abandonnent l'ancien secret ; six couleurs et répétitions possibles | Conforme ; ne constitue pas une preuve de distribution statistique |
| Synchronisation écran/API | À chaque résolution, essais, historique, indices, messages et commandes correspondent à l'état ; actions du joueur lisibles par getState | Conforme, sans délai ni polling ajouté après résolution des appels API |
| Exceptions inattendues | Rejet de la promesse, sans conversion en refus de saisie | Conforme pour erreurs de getters de test |
| Régression du jeu visible | Clavier, souris, mode normal sans API, absence de débordement à 320/390/768/1280 px et taps émulés | Conforme |

Un premier passage a détecté une régression du focus après un refus de formulaire : le sélecteur était encore désactivé au moment du focus. La correction réactive les commandes pendant le rendu, avant de rendre la main. Le test clavier passe dans l'exécution finale. Les contrôles de syntaxe JavaScript et `git diff --check` ont aussi réussi.

**Non exécutés :** tests de cette nouvelle version depuis l'URL GitHub Pages publiée (aucune publication autorisée), outil de test enseignant, essais sur deux architectures, autres moteurs de navigateur et vérifications manuelles d'accessibilité/appareils listées ci-dessus. Les tests utilisent le véritable DOM et Chromium sur un serveur statique local sous `/code-secret-couleurs/` ; cela vérifie les chemins relatifs, pas une publication distante.

## Petite amélioration : compteur des couleurs sélectionnées

Travail du 5 novembre 2026 à partir de `main`, commit `2e04659f0c8f9c2b42c2a8b0a6bf61352423efa7`. Objectif : rendre visible le nombre de positions remplies, avec un changement limité et des résultats attendus comparés aux observations. Le support de l'atelier enseignant du 4 novembre n'est pas disponible ici ; aucune conformité à son contenu précis n'est revendiquée. Les PDF officiels ne sont pas présents dans cet espace ; les règles, le moteur et les signatures/données de l'API 0.2 restent inchangés.

Le compteur apparaît au-dessus des quatre sélecteurs et utilise une région d'annonce `polite`. Il compte les positions remplies, même si une couleur est répétée. À la demande, une proposition acceptée efface désormais les sélections ; une proposition refusée les conserve. Ce changement de présentation ne modifie ni le score, ni les essais, ni l'historique.

Résultats attendus définis dans les assertions avant exécution, puis réellement observés dans Chromium headless :

| Action / situation | Résultat attendu | Résultat observé |
| --- | --- | --- |
| Chargement normal, état test non démarré ou démarrage d'une partie | `0/4 couleurs sélectionnées.` | Conforme, compteur visible |
| Sélection d'une couleur | `1/4 couleurs sélectionnées.` | Conforme |
| Deux puis trois positions remplies | `2/4`, puis `3/4` | Conforme |
| Quatre positions remplies avec rouge répété quatre fois | `4/4` | Conforme : les occurrences sont comptées séparément |
| Remplacement d'une couleur sans vider la position | Le compteur reste à `4/4` | Conforme |
| Effacement successif des quatre positions | `3/4`, `2/4`, `1/4`, `0/4` | Conforme |
| Validation d'une proposition incomplète à trois couleurs | `3/4`, aucun essai consommé | Conforme |
| Proposition valide `[rouge, rouge, rouge, rouge]`, secret `[rouge, rouge, bleu, vert]` | Compteur `0/4`, sélecteurs/pions vides ; 1 essai, indices 2 / 0, état playing | Conforme, historique et état API synchronisés |
| Refus API d'une proposition trop courte ou d'un démarrage invalide | Sélection et compteur `1/4` conservés ; aucun essai consommé | Conforme |
| Proposition gagnante via l'API | `0/4` dès la résolution de la promesse ; état won | Conforme |
| Nouvelle partie via bouton ou API, depuis une sélection remplie ; bouton après victoire | `0/4` | Conforme |
| Sélection au clavier en mode normal | `1/4`, sans exposition de l'API | Conforme |
| Largeurs 320, 390, 768 et 1280 pixels | Compteur visible et contenu dans l'écran, aucun débordement horizontal | Conforme |

Commandes et résultats de cette modification, avec Node.js 24.19.0, Playwright 1.64.1 et Chromium 154.0.8037.57 :

- `npm test` : **48 réussites, 0 échec, 0 ignoré** ; tests du moteur inchangés.
- `CHROMIUM_PATH=/usr/bin/chromium npm run test:api` avant l'ajout des nouveaux tests : **58 réussites, 0 échec, 0 ignoré**, suite existante inchangée.
- Même commande après ajout des quatre tests du compteur dans `tests/api.test.js` : **62 réussites, 0 échec, 0 ignoré**, dont les 58 tests existants. Cela couvre aussi les régressions de score, de cycle de vie, de clavier, de souris et de toucher émulé.
- `node --check js/ui.js`, `node --check tests/api.test.js` et `git diff --check` : réussis.

Fichiers modifiés : `index.html` (compteur visible), `js/ui.js` (décompte et remise à zéro), `tests/api.test.js` (quatre tests de comportement), `README.md` (instructions de jeu et preuves de vérification). Aucun changement de CSS, du moteur, de `js/app.js`, du contrat ou des dépendances.

Non vérifiés pour ce compteur : lecteur d'écran réel et annonces vocales, Firefox/Safari, appareils physiques et outil enseignant. Aucun commit, publication ou fusion effectué pour cette modification ; elle reste à relire.

## Vérification manuelle sur GitHub Pages : compteur

Les mentions précédentes de tests GitHub Pages non exécutés et de modification en attente de fusion décrivent l'état au moment des vérifications locales. La [PR nº 5](https://github.com/markup99/code-secret-couleurs/pull/5) (compteur et tests associés) a ensuite été fusionnée dans `main` au commit `114f16b3e93c260e2e3e0d4bac9c40f029996961`. Ce commit était la référence de `main` consultée pour le compte rendu d'origine, intégré par la [PR nº 7](https://github.com/markup99/code-secret-couleurs/pull/7). Le commit `2e04659f0c8f9c2b42c2a8b0a6bf61352423efa7` cité plus haut reste la base historique du travail sur le compteur.

Les observations ci-dessous ont été rapportées par l'utilisateur après ses tests manuels sur le [site GitHub Pages](https://markup99.github.io/code-secret-couleurs/). Codex les a consignées sans les reproduire. Le SHA des fichiers servis et chargés dans chaque session est inconnu.

| Situation vérifiée manuellement | Résultat attendu | Résultat observé rapporté |
| --- | --- | --- |
| Quatre couleurs sélectionnées | Compteur à `4/4` | `4/4`, conforme |
| Soumission d'une proposition valide | Compteur remis à `0/4` | `0/4`, conforme |
| Même séquence dans une nouvelle fenêtre de navigation privée Chrome | `4/4` après sélection, puis `0/4` après soumission valide | Même comportement conforme |
| Session de navigateur antérieure, avec quatre couleurs sélectionnées | Compteur à `4/4` | `0/4`, écart constaté |

La cause de l'écart dans la session antérieure reste **non confirmée**. Un ancien fichier JavaScript conservé en cache est une hypothèse possible, sans preuve permettant de la retenir. Le succès en navigation privée ne suffit pas à établir cette cause ni une disparition définitive du problème. Les changements de code proposés concernant le cache **n'ont pas été fusionnés** ; aucune correction de cet écart ne leur est attribuée.

Cette vérification manuelle portait uniquement sur le compteur et sa remise à zéro dans les situations rapportées. La date exacte des essais, la version de Chrome et la version des ressources chargées ne sont pas renseignées. À cette étape, les vérifications sur Firefox/Safari, sur appareils physiques, en accessibilité manuelle et avec lecteur d'écran, avec l'outil enseignant et sur deux architectures restaient ouvertes. Les spécifications PDF et le modèle du cours étaient indisponibles dans l'espace de travail à cette étape. La conformité à ces documents n'a pas été réévaluée.

La PR nº 7 portait uniquement sur `README.md`. Les vérifications ont couvert le contenu et le diff documentaire. Le site publié et les résultats de tests historiques sont restés les mêmes.

## Test sur smartphone réel

Le 3 décembre 2026, l’utilisateur a testé manuellement le jeu publié sur GitHub Pages avec Safari sur un iPhone 13. Il a sélectionné quatre couleurs et l’interface a affiché « 4/4 couleurs sélectionnées ». Il a soumis plusieurs propositions et obtenu un retour indiquant le numéro de la tentative et les nombres de couleurs bien placées et de couleurs mal placées.

Aucun problème bloquant n’a été observé. Ce test manuel n’est pas exhaustif et se limite aux actions décrites ci-dessus sur cet appareil et ce navigateur.

## Retour sur le jeu d'un camarade

J'ai testé le jeu d'un camarade sur mon ordinateur. J'ai pu sélectionner quatre couleurs et soumettre une proposition. Les indices et l'historique étaient clairement affichés. L'interface était facile à comprendre.

## Atelier 8 — Tests de l'interface avec Playwright (9 décembre 2026)

- **Version locale testée :** commit `8357775`, Chromium via Playwright ; **9 parcours réussis / 9 exécutés**.
- **Site GitHub Pages :** 0 parcours exécuté sur 9 prévus ; le proxy de l'environnement Codex refusait le domaine. Cet accès bloqué ne prouve pas une erreur du jeu.
- Parcours couverts : ordre des couleurs et répétitions ; proposition incomplète sans essai utilisé, message et focus ; indices ; victoire et défaite au dixième essai ; nouvelle partie ; lisibilité à 375 × 812 px émulés ; navigation clavier et focus visible.
- Limites : interface publiée non rejouée par cet outil, écran de téléphone émulé (pas le test physique iPhone 13), lecteur d'écran non testé.

## Contrôle manuel de l'API publiée (5 décembre 2026)

Sur `https://markup99.github.io/code-secret-couleurs/?test=1`, une vérification manuelle dans Chrome a obtenu : `api.version === "0.2"`, secret imposé `[rouge, rouge, bleu, vert]`, proposition `[rouge, bleu, rouge, rouge]`, résultat `{wellPlaced: 1, misplaced: 2}` et `attempts === 1`, conformément à l'attendu. Ce contrôle ne signifie pas que la suite automatisée entière a été exécutée sur GitHub Pages.
