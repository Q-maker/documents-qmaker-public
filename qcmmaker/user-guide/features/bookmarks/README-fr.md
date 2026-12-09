# Signets

Les signets vous permettent d’enregistrer des questions précises pour les
retrouver, les réviser et les rejouer plus tard.

![Présentation des signets](images/bookmark-introduction.jpg)

> Les captures actuelles montrent l’interface en anglais. Le fonctionnement
> décrit reste identique lorsque QcmMaker affiche les commandes en français.

Bon à savoir : un signet est un outil d’étude, pas une copie du quiz entier. Il
vous ramène vers les questions choisies pour que vous vous concentriez sur
l’essentiel pendant vos révisions.

## Dans ce guide

- [Qu’est-ce qu’un signet ?](#quest-ce-quun-signet-)
- [Ajouter des questions d’un quiz à un signet](#ajouter-des-questions-dun-quiz-à-un-signet)
- [Ouvrir le gestionnaire de signets](#ouvrir-le-gestionnaire-de-signets)
- [Gérer vos signets](#gérer-vos-signets)
- [Quand un quiz source est introuvable](#quand-un-quiz-source-est-introuvable)
- [Jouer un signet](play-bookmark-fr.md), sur sa propre page

## Qu’est-ce qu’un signet ?

Un signet est une collection de questions de quiz. Vous pouvez regrouper des
questions par objectif d’étude, par difficulté ou par état de révision.

Quelques idées de signets :

- **Points faibles** : les questions ratées que vous voulez retravailler.
- **Questions passées** : les questions laissées sans réponse pendant une partie.
- **Prochain examen** : les questions à préparer avant une épreuve.
- **Sélection personnelle** : les questions que vous choisissez vous-même.

Un signet ne stocke pas les questions elles-mêmes : il retient **quelles
questions de quel quiz** vous avez enregistrées. Lorsque vous le jouez, QcmMaker
ouvre les fichiers de quiz de votre espace de travail et ne garde que ces
questions. C’est pourquoi un signet peut réunir des questions issues de
**plusieurs quiz**, et pourquoi ces fichiers doivent rester disponibles dans
votre espace de travail.

Il existe deux sortes de signets :

| Sorte | Qui le remplit | Ce que vous pouvez faire |
|---|---|---|
| **Signet personnel** | Vous, question par question | Créer, renommer, modifier la description, vider, supprimer, réordonner, jouer |
| **Signet système** (Weakness points, Skipped questions) | QcmMaker, automatiquement, d’après vos résultats | Le jouer ; il ne peut être ni renommé, ni vidé, ni supprimé |

## Ajouter des questions d’un quiz à un signet

Vous ajoutez des questions **pendant que vous étudiez un quiz** : c’est la
question affichée qui est enregistrée. Répétez l’action pour chaque question à
conserver.

### Pendant une partie en mode Challenge

Utilisez l’action de signet de l’écran de question pour enregistrer la question
en cours.

![Ajouter une question en mode Challenge](images/add-from-challenge.jpg)

### Pendant la correction

Vous pouvez aussi ajouter une question en consultant la correction d’un test.

![Ajouter une question pendant la correction](images/add-from-correction.jpg)

La correction est le bon moment pour enregistrer les questions ratées, passées
ou à revoir avant la prochaine tentative.

### Choisir les signets

La fenêtre **Ajouter aux signets** liste vos signets :

1. Cochez chaque signet auquel la question doit appartenir. Une question peut
   figurer dans plusieurs signets à la fois.
2. Décochez un signet pour en retirer la question.
3. Aucun signet ne convient ? Utilisez **Créer un signet** : donnez-lui un titre
   et, si vous le souhaitez, une description qui rappelle son but.

Une fois la question enregistrée, le signet est relié au quiz d’origine. Le même
signet pourra recevoir plus tard des questions d’autres quiz.

> Astuce : la première fois, QcmMaker vous invite à créer votre premier signet.
> Choisissez un titre court et orienté objectif, comme « Avant l’examen » ou
> « À comprendre ».

## Ouvrir le gestionnaire de signets

Ouvrez le menu latéral de l’accueil, puis choisissez **Mes signets**.

![Ouvrir les signets depuis le menu](images/drawer-bookmarks-entry.jpg)

Le gestionnaire liste vos signets. Chaque élément indique combien de questions
peuvent être jouées, depuis combien de quiz, et vous avertit lorsque certains de
ses quiz demandent votre attention.

![Gestionnaire de signets](images/bookmark-activity.png)

Touchez un signet pour afficher ses **informations** : titre, description,
nombre de questions et de quiz, questions jouables immédiatement et un rappel
de [la façon de le jouer](play-bookmark-fr.md).

## Gérer vos signets

![Gestion des signets](images/bookmark-manager.jpg)

| Pour | Faites ceci |
|---|---|
| **Créer** un signet | Utilisez l’action d’ajout du gestionnaire, puis saisissez un titre et une description facultative. |
| Le **renommer** ou **modifier sa description** | Ouvrez le menu de l’élément (⋮), puis **Renommer**. |
| Le **vider** | Menu de l’élément, puis **Vider** : toutes les questions quittent le signet, le signet lui-même reste. |
| Le **supprimer** | Menu de l’élément, puis **Supprimer**, et confirmez : le signet et son contenu disparaissent. |
| **Réordonner** vos signets | Appuyez longuement sur un élément, puis faites-le glisser vers le haut ou le bas. |
| **Revoir ses quiz** | Menu de l’élément, puis **Revoir les sources (N à corriger)**, affiché quand des quiz demandent votre attention. |

![Créer un signet](images/bookmark-add-dialog.png)

Ce que ces actions ne font jamais : vider ou supprimer un signet **ne supprime
aucun quiz ni aucune question** de vos fichiers. Seul le signet est concerné.
Vider et supprimer sont irréversibles : QcmMaker vous demande donc de confirmer.

Les signets système sont gérés par QcmMaker : une question quitte **Weakness
points** ou **Skipped questions** d’elle-même dès que vous y répondez
correctement, ou que vous y répondez tout court.

## Quand un quiz source est introuvable

Un signet a besoin des fichiers de quiz d’où viennent ses questions. Si l’un
d’eux est déplacé, supprimé, protégé ou n’est plus autorisé dans votre espace de
travail, l’élément du signet affiche un avertissement et le quiz est signalé
dans la liste du signet :

| Étiquette | Ce qui s’est passé | Ce que vous pouvez faire |
|---|---|---|
| **Fichier introuvable** | Le quiz n’est plus dans votre espace de travail (fichier déplacé ou supprimé, dossier retiré de l’espace de travail) | **Réparer** : choisissez à nouveau le fichier du quiz. QcmMaker vérifie qu’il s’agit bien du même quiz. |
| **Accès perdu** | QcmMaker n’a plus le droit de lire le fichier | **Réautoriser** : accordez de nouveau l’accès au fichier ou à son dossier. |
| **Mot de passe** | Le quiz est protégé | **Déverrouiller** : saisissez le mot de passe du quiz. |
| **Quiz modifié** | Le fichier du quiz a changé depuis l’enregistrement : certaines questions enregistrées n’y sont plus | Jouer : les questions encore présentes sont jouées. **Nettoyer** (bouton balai) : retirez les questions disparues du signet (voir ci-dessous). |
| **Plus aucune question** | Aucune des questions enregistrées n’existe encore dans le quiz | Retirez le quiz du signet. |

Vous pouvez aussi **retirer** un quiz du signet lorsque ses questions ne vous
servent plus ; l’action **Annuler** est proposée juste après.

Si vous réparez un quiz avec un fichier qui en est **une autre version**,
QcmMaker indique combien de questions enregistrées ont été retrouvées ; les
autres sont retirées du signet. Un fichier d’**un autre quiz** est refusé.

Les autres quiz du signet restent jouables pendant qu’un quiz attend sa
réparation.

### Quand un quiz a été modifié

Lorsque l’auteur d’un quiz le modifie et en supprime des questions, le signet
garde ces questions. La ligne du quiz affiche alors **Quiz modifié** et indique
combien de questions ne sont plus dans le quiz et combien restent jouables, par
exemple « 1 question n’est plus dans le quiz · 13 jouables ».

> [human] Capture à ajouter (`images/bookmark-quiz-modified.jpg`) : la ligne d’un quiz modifié dans le signet Skipped questions, avec son bouton balai.

- **Le quiz reste jouable.** Les questions disparues sont simplement ignorées.
- **Rien n’est retiré automatiquement.** Le même fichier peut revenir dans une
  version plus ancienne où ces questions existent encore ; votre signet les
  garde jusqu’à ce que vous décidiez.
- **Nettoyer**, le bouton rond en forme de balai placé juste avant **Jouer**,
  retire les questions disparues du signet, et l’étiquette disparaît. L’action
  **Annuler** est proposée juste après. Un appui long sur le bouton affiche son
  nom.

C’est surtout utile pour les signets système **Skipped questions** et
**Weakness points**. Une question n’en sort que lorsque vous y répondez, et une
question supprimée de son quiz ne peut plus recevoir de réponse. Sans
**Nettoyer**, l’étiquette **Quiz modifié** resterait affichée indéfiniment.

## Conseil d’étude

Utilisez les signets comme de courtes séries de révision. Après un test,
rejouez les questions ratées, passées ou votre sélection personnelle au lieu de
recommencer tout le quiz.

Étape suivante : [Jouer un signet](play-bookmark-fr.md).
