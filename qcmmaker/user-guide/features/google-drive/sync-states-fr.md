# États de synchronisation

Chaque quiz suivi par Google Drive a un **état**. QcmMaker l’affiche :

- par une petite **icône** sur la carte du quiz de l’écran d’accueil (toujours
  en mode « Choisir les projets » ; seulement quand quelque chose demande votre
  attention en mode « Tout synchroniser ») ;
- par un **badge** sur l’image du quiz dans les paramètres Google Drive ;
- par l’**icône en haut à droite du menu ⋮** du quiz.

Toucher l’icône ouvre l’écran qui explique l’état : le plus souvent la
**feuille d’état** du quiz, la feuille [Une autre copie](other-copy-fr.md), ou
un écran dédié pour un conflit, une copie perdue ou un problème de connexion
(voir [Conflits et problèmes](conflicts-fr.md)).

![Feuille d’état d’un quiz synchronisé](assets-en/status-sheet-synchronized.png)

## La feuille d’état

La feuille affiche toujours, de haut en bas :

1. le quiz, son badge d’état et le **nom de l’état** ;
2. une phrase qui explique l’état ;
3. les **informations** utiles : dernière synchronisation, modifications en
   attente d’envoi, dernière vérification, dossier Drive, nombre de copies sur
   cet appareil, quand et depuis quel appareil le quiz a été arrêté ou
   supprimé… ;
4. pour un quiz en pause ou présent seulement sur Drive, son **action
   principale** sous forme de grand bouton ;
5. les autres **options**, chacune avec son explication **(?)**
   ([Options d’un quiz synchronisé](options-fr.md)) ;
6. un lien **Paramètres Google Drive**.

## Tous les états

| État affiché | Ce que cela signifie | Options proposées |
|---|---|---|
| **Synchronisé** | Le quiz est identique sur cet appareil et sur Drive. Vos modifications sont envoyées et arrivent sur vos autres appareils. | Ouvrir le quiz · Voir les copies (s’il y en a plusieurs) · les trois arrêts |
| **Synchronisation en cours…** / **Synchronisation planifiée** | Un transfert est en cours ou va démarrer. | Comme Synchronisé |
| **Modifications en attente (hors-ligne)** | Des modifications ont été faites sans connexion ; elles seront envoyées au retour de la connexion. | Comme Synchronisé |
| **En attente de sa première synchronisation** | Le quiz vient d’être ajouté ; il sera envoyé à la prochaine synchronisation. | Ouvrir le quiz · Arrêter la synchronisation sur cet appareil |
| **Sur Drive, pas sur cet appareil** | Le quiz est sauvegardé sur Drive mais n’a pas encore de copie sur cet appareil. | **Télécharger sur cet appareil** · Arrêter sur tous les appareils · Arrêter et supprimer la copie Drive |
| **Synchronisation arrêtée sur cet appareil** | Vous avez arrêté ce quiz sur cet appareil ; il reste synchronisé sur vos autres appareils. | **Reprendre sur cet appareil** · Ouvrir le quiz |
| **Non synchronisé sur cet appareil** | Le quiz n’est plus synchronisé ici, le plus souvent parce que sa copie locale a été supprimée ; il peut encore l’être ailleurs. | **Resynchroniser sur cet appareil** (quand c’est encore possible) |
| **Arrêté sur tous les appareils** | Plus aucun appareil ne synchronise ce quiz ; la copie Drive est conservée. | **Réactiver sur tous les appareils** · Ouvrir le quiz |
| **Suppression de la copie Drive** | La copie Drive est en cours de suppression ; ce fichier est conservé. | Ouvrir le quiz |
| **Plus sauvegardé sur Google Drive** | La copie Drive a été supprimée ; la synchronisation est arrêtée partout ; ce fichier est intact. | **Relancer avec cette copie** · Ouvrir le quiz |
| **Conflit à résoudre** | Le quiz a été modifié sur deux appareils en même temps. | **Résoudre** et les options habituelles |
| **Copie locale manquante ou ambiguë** | QcmMaker ne sait plus quel fichier de cet appareil est le fichier synchronisé. | **Résoudre** et les options habituelles |
| **Connexion ou autorisation requise** | Le compte Google doit être reconnecté ou autorisé de nouveau. | **Résoudre** et les options habituelles |
| **Opération échouée** / **Contenu invalide ou corrompu** | La dernière synchronisation de ce quiz a échoué. | **Réessayer** (quand c’est possible) et les options habituelles |
| **Une autre copie est synchronisée** | Cette carte est une copie d’un quiz synchronisé, pas la copie synchronisée. Ce n’est pas une erreur. | Voir [Une autre copie est synchronisée](other-copy-fr.md) |

Les options en **gras** sont l’action principale de l’état.
