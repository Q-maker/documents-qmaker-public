# Jouer un signet

Jouer un signet lance une session composée **uniquement des questions que vous
avez enregistrées**. C’est le moyen le plus rapide de réviser ce qui compte pour
vous sans rejouer des quiz entiers.

Vous découvrez les signets ? Commencez par [Signets](README-fr.md) pour
apprendre à les remplir.

> Les captures actuelles montrent l’interface en anglais. Le fonctionnement
> décrit reste identique lorsque QcmMaker affiche les commandes en français.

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
| **Session personnalisée** | Les questions enregistrées de **plusieurs** quiz mélangées, avec les réglages de votre choix | Une révision transversale, ou un entraînement chronométré avec un nombre de questions fixé |

Seuls les quiz lisibles à cet instant sont joués. Un quiz qui demande votre
attention est mis de côté jusqu’à sa réparation (voir
[Comprendre les avertissements](#comprendre-les-avertissements)).

## Jouer depuis le gestionnaire de signets

Ouvrez le menu latéral de l’accueil, choisissez **Mes signets**, puis touchez le
bouton **Jouer** d’un signet. Le résultat dépend de son contenu :

| Le signet contient | Jouer |
|---|---|
| Un seul quiz jouable, avec un seul mode de jeu | Lance la session immédiatement |
| Un seul quiz jouable, avec plusieurs modes de jeu | Vous demande le mode à utiliser (Examen, Challenge…) |
| Plusieurs quiz jouables | Ouvre le volet du signet avec la liste de ses quiz |
| Aucun quiz jouable pour l’instant | Ouvre la liste de ses quiz pour que vous les répariez |
| Aucune question | Vous indique que le signet est vide |

Pendant que QcmMaker vérifie les fichiers de quiz (« Vérification des
quiz… »), patientez un instant avant de jouer.

Dans le volet du signet, le bouton **?** en haut affiche les informations du
signet : son contenu, le nombre de questions jouables et un lien vers cette page.

## Jouer rapidement un quiz

Dans le volet du signet, chaque quiz indique combien de ses questions sont
enregistrées. Touchez son bouton **Jouer** pour lancer ces questions seulement.
Si le quiz propose plusieurs modes de jeu, choisissez-en un dans le menu qui
s’ouvre.

> [human] Capture à ajouter : le volet du signet avec la liste de ses quiz.

## Créer une session personnalisée

Une session personnalisée mélange les questions enregistrées des quiz que vous
choisissez. Ouvrez-la avec **Créer une session personnalisée**, en bas du volet
du signet ou depuis le menu de l’élément (⋮).

### Étape 1 : choisir les quiz

Cochez les quiz à inclure. **Tout sélectionner** coche tous les quiz jouables ;
le compteur indique le nombre de quiz et de questions choisis. Avec beaucoup de
quiz, utilisez le champ de recherche pour en trouver un par son titre. Touchez
ensuite **Suivant**.

> [human] Capture à ajouter : l’étape de choix des quiz.

### Étape 2 : régler la session

| Réglage | Choix |
|---|---|
| **Mode de jeu** | Les modes proposés par les quiz choisis, comme Examen ou Challenge. |
| **Durée** | **Automatique** (calculée d’après les quiz choisis), **Manuel** (une durée que vous fixez) ou **Illimitée** (sans contrainte de temps). |
| **Affichage de la correction** | **Immédiate** (après chaque réponse, seulement dans les modes qui le permettent), **À la fin** ou **Masquée**. L’auteur du quiz a le dernier mot (voir ci-dessous). |
| **Questions par session** | De 1 à toutes les questions disponibles. Si vous en choisissez moins, QcmMaker les tire au hasard. |
| **Smart Input** | Adapte les aides à la saisie pendant que vous répondez. |

**C’est l’auteur du quiz qui décide de la correction visible.** Une session
personnalisée ne montre jamais plus de correction que ses quiz n’en permettent
lorsque vous les jouez seuls :

- si un quiz choisi **masque** sa correction, seule l’option **Masquée** est
  disponible, et elle est sélectionnée pour vous ;
- si un quiz choisi n’affiche la correction **qu’à la fin**, l’option
  **Immédiate** est verrouillée.

Les options verrouillées portent un cadenas, et une note nomme le quiz concerné.
Si vous choisissez plusieurs quiz, le plus strict s’applique. Décochez ce quiz
pour retrouver les autres options.

Le résumé en haut indique ce que vous allez jouer, par exemple « 10 questions
au hasard sur 18 · 3 quiz · ≈ 8 min ». QcmMaker retient vos réglages pour la
prochaine session du même signet.

> [human] Capture à ajouter : l’étape de réglage de la session.

### Étape 3 : démarrer

Touchez **Démarrer**. Utilisez **Précédent** pour revenir au choix des quiz sans
perdre vos sélections.

Si le signet ne contient qu’un seul quiz jouable, le volet s’ouvre directement
sur le réglage de la session.

## Jouer depuis l’aperçu d’un quiz

Vous pouvez aussi partir d’un quiz : dans sa page d’aperçu, utilisez l’action de
signet pour lister les signets qui contiennent des questions de ce quiz.

![Liste des signets depuis l’aperçu](images/preview-bookmark-list.jpg)

Sélectionnez un ou plusieurs signets, puis touchez **Jouer** : seules les
questions de ce quiz appartenant aux signets choisis sont jouées.

![Choix des signets](images/bookmark-chooser.jpg)

## Comprendre les avertissements

| Vous voyez | Signification | Que faire |
|---|---|---|
| « X questions jouables sur Y » | Certains quiz du signet ne peuvent pas être lus pour l’instant | Ouvrez le signet et réparez-les, ou jouez les autres |
| « N quiz à corriger » | Ces quiz sont mis de côté dans vos sessions | Utilisez **Réparer**, **Réautoriser** ou **Déverrouiller** à côté de chaque quiz |
| « Rien n’est encore jouable » | Aucun quiz du signet ne peut être lu | Réparez au moins un quiz |
| « Signet vide » | Le signet ne contient aucune question | [Ajoutez des questions](README-fr.md#ajouter-des-questions-dun-quiz-à-un-signet) d’abord |

Le détail de chaque action de réparation :
[Quand un quiz source est introuvable](README-fr.md#quand-un-quiz-source-est-introuvable).
