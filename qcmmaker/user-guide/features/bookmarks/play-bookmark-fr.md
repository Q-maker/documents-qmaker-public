# Jouer un signet

Jouer un signet lance une session composée **uniquement des questions que vous
avez enregistrées**. C’est le moyen le plus rapide de réviser ce qui compte pour
vous sans rejouer des quiz entiers.

Vous découvrez les signets ? Commencez par [Signets](README-fr.md) pour
apprendre à les remplir.

## Dans ce guide

- [Comment un signet est joué](#comment-un-signet-est-joué)
- [Jouer depuis le gestionnaire de signets](#jouer-depuis-le-gestionnaire-de-signets)
- [Jouer rapidement un quiz](#jouer-rapidement-un-quiz)
- [Créer une session personnalisée](#créer-une-session-personnalisée)
- [Jouer depuis l’aperçu d’un quiz](#jouer-depuis-laperçu-dun-quiz)
- [Comprendre les avertissements](#comprendre-les-avertissements)

## Comment un signet est joué

Un signet peut réunir des questions de **plusieurs quiz**. Chaque quiz garde ses
propres réglages (modes de jeu, durée, notation) ; QcmMaker propose donc deux
façons de jouer :

| Façon | Ce qui est joué | Quand l’utiliser |
|---|---|---|
| **Lecture rapide** | Les questions enregistrées d’**un** quiz, avec les réglages de ce quiz | Une révision ciblée sur un sujet |
| **Session personnalisée** | Les questions enregistrées d’**un ou plusieurs** quiz, avec les réglages de votre choix | Une révision transversale, ou un entraînement chronométré avec un nombre de questions fixé |

Seuls les quiz lisibles à cet instant sont joués. Un quiz qui demande votre
attention est mis de côté jusqu’à sa réparation (voir
[Comprendre les avertissements](#comprendre-les-avertissements)).

## Jouer depuis le gestionnaire de signets

Ouvrez le menu latéral de l’accueil, choisissez **Mes signets**, puis touchez la
commande de lecture du signet, à droite de sa ligne dans le
[gestionnaire](README-fr.md#ouvrir-le-gestionnaire-de-signets). Le résultat
dépend de son contenu.

| Le signet contient | Jouer |
|---|---|
| Un seul quiz jouable, avec un seul mode de jeu | Lance la session immédiatement |
| Un seul quiz jouable, avec plusieurs modes de jeu | Vous demande le mode à utiliser (Examen, Challenge…) |
| Plusieurs quiz jouables | Ouvre le volet du signet avec la liste de ses quiz |
| Aucun quiz jouable pour l’instant | La commande de réparation ouvre la liste de ses quiz |
| Aucune question | Vous indique que le signet est vide |

Un sablier s’affiche pendant la vérification des fichiers de quiz. Patientez
jusqu’à ce que la commande de lecture apparaisse.

Dans le volet du signet, le bouton **?** en haut affiche les informations du
signet : son contenu, le nombre de questions jouables et un lien vers cette page.

## Jouer rapidement un quiz

![Volet du signet TestMe avec les quiz Demo et Just for fun et leurs boutons de lecture](assets-fr/quiz-list.png)

Le haut du volet récapitule le contenu du signet. Sur chaque ligne, le nombre de
questions indique ce que vous allez jouer en choisissant ce quiz. Par exemple,
touchez le bouton de lecture à côté de **Demo** pour réviser la question
enregistrée de ce quiz.

![Menu de lecture rapide avec les modes Examen et Challenge](assets-fr/quick-play-mode.png)

Une flèche à côté du triangle indique que plusieurs modes sont disponibles.
Choisissez le mode dans le menu qui s’ouvre. Avec un seul mode, la lecture
démarre directement.

## Créer une session personnalisée

Pour choisir vos réglages ou mélanger les questions de plusieurs quiz, touchez
**Créer une session personnalisée** en bas du volet. La même commande est disponible dans
le [menu du signet](README-fr.md#gérer-vos-signets).

### Étape 1 : choisir les quiz

![Choix des quiz avec deux cases cochées, trois questions et le bouton Suivant](assets-fr/quiz-selection.png)

Cochez les quiz à inclure ou utilisez **Tout sélectionner**. Le compteur se met
à jour quand vous cochez ou décochez un quiz. Dans cet exemple, **Demo** et
**Just for fun** fournissent trois questions. Pour une longue liste, recherchez
un quiz par son titre. Sélectionnez au moins un quiz, puis touchez **Suivant**.

### Étape 2 : régler la session

![Réglages de la session avec le récapitulatif des quiz, le mode Examen, la durée et la correction](assets-fr/session-settings.png)

Le récapitulatif affiche les quiz retenus, le nombre de questions et la durée
prévue. Dans cet exemple, la session comporte trois questions issues de deux
quiz et la durée automatique est de 42 minutes.

| Réglage | Choix |
|---|---|
| **Mode de jeu** | Les modes proposés par les quiz choisis, comme Examen ou Challenge. |
| **Durée** | **Automatique** (calculée d’après les quiz choisis), **Manuel** (une durée que vous fixez) ou **Illimitée** (sans contrainte de temps). |
| **Affichage de la correction** | **Immédiate** (après chaque réponse, seulement dans les modes qui le permettent), **À la fin** ou **Masquée**. L’auteur du quiz a le dernier mot (voir ci-dessous). |
| **Questions par session** | Déplacez le curseur ou touchez le nombre pour saisir une valeur. Si vous demandez moins de questions que le total, QcmMaker les tire au hasard. |
| **Entrée intelligente** | Adapte les aides à la saisie pendant que vous répondez. |

**C’est l’auteur du quiz qui décide de la correction visible.** Une session
personnalisée ne montre jamais plus de correction que ses quiz n’en permettent
lorsque vous les jouez seuls :

- si un quiz choisi **masque** sa correction, seule l’option **Masquée** est
  disponible, et elle est sélectionnée pour vous ;
- si un quiz choisi n’affiche la correction **qu’à la fin**, l’option
  **Immédiate** est verrouillée.

Les options verrouillées portent un cadenas. Lorsqu’un quiz impose une
restriction, une note indique le quiz concerné. La capture montre aussi que le
mode **Examen** désactive l’option **Immédiate**.
Si vous choisissez plusieurs quiz, le plus strict s’applique. Décochez ce quiz
pour retrouver les autres options.

![Affichage de la correction avec Immédiate verrouillée et une note sur Pet quiz, dont l’auteur n’affiche la correction qu’à la fin](assets-fr/session-author-correction.png)

Faites défiler les réglages pour afficher le curseur du nombre de questions et
l’option **Entrée intelligente**.

![Bas des réglages avec le curseur du nombre de questions, l’entrée intelligente et le bouton Démarrer](assets-fr/session-options.png)

QcmMaker retient les réglages utilisés au démarrage pour la prochaine session
du même signet.

### Étape 3 : démarrer

Touchez **Démarrer**. Utilisez **Précédent** pour revenir au choix des quiz sans
perdre vos sélections.

Quand un seul quiz est jouable et qu’aucun autre quiz ne demande votre attention,
**Créer une session personnalisée** dans le menu du signet ouvre directement les
réglages. Si des quiz demandent votre attention, le choix des quiz s’affiche
d’abord. Vous pouvez continuer avec le quiz disponible.

## Jouer depuis l’aperçu d’un quiz

Vous pouvez aussi partir d’un quiz : dans sa page d’aperçu, utilisez l’action de
signet pour lister les signets qui contiennent des questions de ce quiz.

![Aperçu d’un quiz avec l’action de signet encadrée dans la barre du haut](assets-fr/preview-bookmark-action.png)

Sélectionnez un ou plusieurs signets, puis touchez **Jouer** : seules les
questions de ce quiz appartenant aux signets choisis sont jouées.

![Fenêtre Jouer mes signets avec Before the exam et Skipped questions](assets-fr/bookmark-chooser.png)

## Comprendre les avertissements

![Bandeau du volet indiquant 70 questions jouables sur 81 et trois quiz à corriger](assets-fr/source-warning.png)

Le bandeau indique combien de quiz demandent votre attention. Dans cet exemple,
11 questions sont mises de côté et les 70 autres restent disponibles. Faites
défiler la liste pour atteindre les actions de réparation.

| Vous voyez | Signification | Que faire |
|---|---|---|
| « X questions jouables sur Y » | Certains quiz du signet ne peuvent pas être lus pour l’instant | Ouvrez le signet et réparez-les, ou jouez les autres |
| « N quiz à corriger » | Ces quiz sont mis de côté dans vos sessions | Utilisez **Réparer**, **Réautoriser** ou **Déverrouiller** à côté de chaque quiz |
| « Rien n’est encore jouable » | Aucun quiz du signet ne peut être lu | Réparez au moins un quiz |
| « Signet vide » | Le signet ne contient aucune question | [Ajoutez des questions](README-fr.md#ajouter-des-questions-dun-quiz-à-un-signet) d’abord |

Le détail de chaque action de réparation :
[Quand un quiz source est introuvable](README-fr.md#quand-un-quiz-source-est-introuvable).
