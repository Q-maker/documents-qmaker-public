# Synchronisation Google Drive

QcmMaker peut sauvegarder vos quiz sur **votre propre Google Drive** et les
garder identiques sur tous vos appareils. Vous continuez à travailler sur les
fichiers `.qcm` de votre espace de travail comme d’habitude : QcmMaker envoie
vos modifications sur Drive et rapporte celles faites sur vos autres appareils.

Bon à savoir : les fichiers sur Drive sont des fichiers `.qcm` ordinaires qui
vous appartiennent. Vous les voyez dans Google Drive, mais évitez de les
modifier ou de les supprimer depuis Drive : utilisez plutôt les actions de
QcmMaker, pour que chaque appareil reste informé.

> Les captures d’écran de ce guide montrent l’application en anglais.

Bon à savoir : la synchronisation Google Drive est disponible dans les
éditions de QcmMaker qui incluent la sauvegarde Google Drive.

## Dans ce guide

- [Ouvrir les paramètres Google Drive](#ouvrir-les-paramètres-google-drive)
- [Se connecter ou se déconnecter](#se-connecter-ou-se-déconnecter)
- [Activer ou suspendre la synchronisation sur cet appareil](#activer-ou-suspendre-la-synchronisation-sur-cet-appareil)
- [Choisir ce qui est synchronisé](#choisir-ce-qui-est-synchronisé)
- [Choisir le dossier Drive](#choisir-le-dossier-drive)
- [La liste de vos projets](#la-liste-de-vos-projets)
- [Consulter l’état d’un quiz](#consulter-létat-dun-quiz)
- Sur leurs propres pages :
  - [Choisir les projets à synchroniser](choose-projects-fr.md)
  - [États de synchronisation](sync-states-fr.md)
  - [Options d’un quiz synchronisé](options-fr.md)
  - [Une autre copie est synchronisée](other-copy-fr.md)
  - [Conflits et problèmes](conflicts-fr.md)

## Ouvrir les paramètres Google Drive

Ouvrez le menu latéral de l’écran d’accueil et touchez l’icône **Google Drive**
en haut du menu. Si vous n’êtes pas encore connecté, QcmMaker vous demande
d’abord de choisir un compte Google et d’autoriser l’accès à Drive ; une fois
connecté, l’icône ouvre les paramètres Google Drive ci-dessous.

![Paramètres Google Drive](assets-en/settings.png)

Le bouton **(?)** en haut à droite de cet écran ouvre ce guide.

## Se connecter ou se déconnecter

Le premier bloc affiche le compte Google utilisé sur cet appareil.

- **Se déconnecter** arrête la synchronisation sur cet appareil. QcmMaker
  demande d’abord une confirmation. Vos fichiers locaux et les copies Drive
  sont conservés ; seules les données de synchronisation de ce compte sont
  effacées de cet appareil.
- **Se connecter** apparaît quand aucun compte n’est connecté : il lance la
  connexion.

## Activer ou suspendre la synchronisation sur cet appareil

**Synchronisation activée** suspend ou reprend la synchronisation **sur cet
appareil uniquement**, sans rien supprimer. Vos autres appareils ne sont pas
concernés.

## Choisir ce qui est synchronisé

Sous **Que synchroniser ?**, choisissez un mode. Le choix se fait par appareil.

| Mode | Ce qui se passe | Icônes dans l’espace de travail |
|---|---|---|
| **Synchroniser tous mes projets** | Tous les quiz de l’espace de travail sont synchronisés, y compris les nouveaux. | Seuls les quiz qui ont un problème, ou une autre copie d’un quiz synchronisé, portent une icône. Un quiz en bonne santé reste silencieux. |
| **Choisir les projets à synchroniser** | Seuls les quiz que vous sélectionnez sont synchronisés. | Chaque quiz sélectionné affiche son icône d’état. |

Pour sélectionner les quiz dans le second mode, voir
[Choisir les projets à synchroniser](choose-projects-fr.md).

## Choisir le dossier Drive

**Dossier Drive** indique où les nouveaux quiz sont enregistrés sur Drive. Par
défaut, c’est `QcmMaker/projects`. Touchez **Changer** pour choisir un autre
dossier de votre Drive, ou pour revenir au dossier par défaut.

Le changement de dossier ne concerne que les quiz sauvegardés à partir de
maintenant : les quiz déjà sur Drive restent où ils sont.

## La liste de vos projets

Sous les paramètres, **Vos projets** liste chaque quiz suivi sur cet appareil,
avec son état et la date de sa dernière modification.

![Liste des projets des paramètres Google Drive](assets-en/settings-projects.png)

- Le petit badge sur l’image d’un quiz indique son état. Voir
  [États de synchronisation](sync-states-fr.md).
- Quand la liste mélange plusieurs états, des **filtres** apparaissent
  au-dessus (Tous, En pause, Sur Drive, Synchronisés), chacun avec son nombre.
  Dans le filtre **Sur Drive**, **Tout télécharger** télécharge chaque quiz qui
  n’est pas encore sur cet appareil.
- Un quiz en pause ou présent seulement sur Drive affiche son action
  principale sous forme de bouton sur sa ligne (par exemple **Reprendre** ou
  **Télécharger**).
- Le bouton **⋮** d’une ligne liste les autres actions de ce quiz.

![Actions d’un projet dans les paramètres](assets-en/settings-project-menu.png)

Chaque action est expliquée dans [Options d’un quiz synchronisé](options-fr.md).

Quand un quiz demande votre attention (un conflit, une copie introuvable…),
un bandeau rouge en haut de la liste compte les problèmes ; touchez-le pour
les examiner. Voir [Conflits et problèmes](conflicts-fr.md).

## Consulter l’état d’un quiz

Vous pouvez consulter la synchronisation de n’importe quel quiz suivi depuis
l’écran d’accueil :

- touchez l’**icône Google Drive** affichée sur la carte du quiz, quand il y
  en a une ;
- ou ouvrez le menu **⋮** du quiz : quand le quiz est suivi par Google Drive,
  le bouton en haut à droite du menu affiche son **icône d’état** à la place
  de la flèche habituelle. Touchez-le.

![Icône d’état dans le menu d’options du quiz](assets-en/quiz-menu-status-icon.png)

Les deux ouvrent la **feuille d’état** du quiz : ce qui se passe, depuis quand,
et ce que vous pouvez faire. Elle affiche notamment :

- la date et l’heure de la **dernière synchronisation**, ou « Pas encore
  synchronisé » ;
- les modifications faites sur cet appareil qui **attendent d’être envoyées** ;
- la **dernière vérification** de cette copie par rapport à Drive ;
- le **dossier Drive** du quiz ;
- l’emplacement de la copie synchronisée, et le nombre de copies du quiz sur
  cet appareil.

![Feuille d’état d’un quiz synchronisé](assets-en/status-sheet-synchronized.png)

Sous ces informations, la feuille liste les actions possibles dans cet état.
Chacune a un bouton **(?)** à sa droite : touchez-le pour savoir ce que fait
l’action et pourquoi elle vous est proposée. Voir
[Options d’un quiz synchronisé](options-fr.md).
