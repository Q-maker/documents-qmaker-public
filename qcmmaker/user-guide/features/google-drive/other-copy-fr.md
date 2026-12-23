# Une autre copie est synchronisée

Un quiz peut exister plusieurs fois sur le même appareil : une copie
téléchargée, une sauvegarde, un fichier reçu deux fois… QcmMaker reconnaît ces
fichiers comme des **copies du même quiz**. **Une seule** d’entre elles est
synchronisée avec Google Drive : les autres restent intactes, et rien n’est
perdu.

Quand une carte de votre espace de travail est l’une de ces autres copies,
elle affiche une icône de nuage avec un petit document. **Ce n’est pas une
erreur.**

## La feuille « Une autre copie »

Touchez l’icône de la carte, ou la même icône en haut à droite du menu **⋮**
de la carte, pour ouvrir cette feuille :

![Une autre copie est synchronisée](assets-en/other-copy-sheet.png)

| Option | Ce qu’elle fait |
|---|---|
| **Comprendre la situation** | Explique pourquoi ce fichier n’est pas la copie synchronisée. |
| **Ouvrir la copie synchronisée** | Ouvre la copie synchronisée avec Drive sur cet appareil. |
| **Utiliser cette copie pour la synchronisation** | Fait de ce fichier la copie synchronisée. Son contenu est comparé à la copie Drive ; s’ils diffèrent, QcmMaker vous demande d’examiner les différences. L’ancienne copie synchronisée reste intacte. |
| **Voir toutes les copies** | Liste toutes les copies du quiz sur cet appareil. |

Chaque option a un bouton **(?)** à sa droite, avec son explication et un lien
vers cette page.

![Comprendre la situation](assets-en/understand-the-situation.png)

## Toutes les copies d’un quiz

**Voir toutes les copies** (ou **Voir les copies** dans la feuille d’état)
liste chaque copie trouvée sur cet appareil, avec son dossier et son nom de
fichier :

![Copies d’un quiz sur cet appareil](assets-en/copies-sheet.png)

- **Copie synchronisée** : celle qui est envoyée sur Drive et mise à jour
  depuis Drive.
- **Identique à la copie synchronisée** / **Différente de la copie
  synchronisée** / **Non comparée** : la comparaison de chaque autre copie avec
  elle.
- **Suivre celle-ci** : fait de cette copie la copie synchronisée. Une copie
  différente passe d’abord par la comparaison des versions (voir
  [Conflits et problèmes](conflicts-fr.md)).

## Quand vous modifiez une autre copie

Si vous ouvrez l’éditeur sur une copie qui n’est pas synchronisée, QcmMaker
vous prévient d’abord (**Cette copie n’est pas synchronisée**) : la modifier
ne changera pas la version synchronisée. Vous pouvez quand même **Modifier
cette copie**, **Utiliser pour la synchro**, ou **Ouvrir la copie
synchronisée**.
