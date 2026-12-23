# Options d’un quiz synchronisé

La feuille d’état d’un quiz, et le bouton **⋮** de sa ligne dans les
paramètres Google Drive, listent les options qui s’appliquent à son état
actuel (voir [États de synchronisation](sync-states-fr.md)). Une option que
vous ne voyez pas ne s’applique pas à cet état.

## Le bouton (?)

Dans la feuille d’état, chaque option a un bouton **(?)** à sa droite, y
compris le bouton de l’action principale.
Touchez-le pour lire ce que fait l’option et **pourquoi elle vous est proposée
maintenant**. L’explication se termine par un lien « Pour en savoir plus,
cliquez ici » qui ouvre cette page.

![Explication d’une option](assets-en/option-help.png)

## Toutes les options

| Option | Ce qu’elle fait | Quand elle est proposée |
|---|---|---|
| **Ouvrir le quiz** | Ouvre la copie synchronisée du quiz sur cet appareil. | Dès que cet appareil en a une copie. |
| **Voir les copies (n)** | Liste les copies du quiz sur cet appareil et indique celle qui est synchronisée. Voir [Une autre copie est synchronisée](other-copy-fr.md). | Quand plusieurs fichiers partagent l’identité du quiz. |
| **Réessayer** | Relance maintenant la synchronisation de ce quiz. | Après un échec qui peut réussir au prochain essai (réseau, Drive indisponible). |
| **Résoudre** | Ouvre l’écran qui règle le problème : comparaison des versions, récupération d’une copie perdue ou connexion. Voir [Conflits et problèmes](conflicts-fr.md). | Quand la synchronisation est bloquée tant que vous n’avez pas décidé. |
| **Télécharger sur cet appareil** | Télécharge la copie Drive dans votre espace de travail ; elle est ensuite synchronisée ici. | Le quiz est sur Drive mais pas sur cet appareil. |
| **Reprendre sur cet appareil** | Synchronise de nouveau le quiz sur cet appareil. | Vous l’avez arrêté sur cet appareil. |
| **Resynchroniser sur cet appareil** | Synchronise de nouveau le quiz ici, à partir de sa copie Drive. | Il n’est plus synchronisé ici (copie locale supprimée) mais l’est encore sur d’autres appareils. |
| **Réactiver sur tous les appareils** | Relance la synchronisation sur tous vos appareils à partir de la copie Drive conservée. | Il a été arrêté sur tous les appareils. |
| **Relancer avec cette copie** | Crée une nouvelle copie Drive à partir de ce fichier et la synchronise de nouveau partout. QcmMaker demande une confirmation. | La copie Drive a été supprimée alors que ce fichier a été conservé. |
| **Arrêter la synchronisation sur cet appareil** | Arrête l’envoi et la réception des modifications sur cet appareil uniquement. Les autres appareils continuent ; la copie Drive est conservée ; vous pouvez reprendre à tout moment. | Le quiz est synchronisé, attend sa première synchronisation, ou a un problème. |
| **Arrêter la synchronisation sur tous les appareils** | Arrête la synchronisation partout. La copie Drive et vos fichiers locaux sont conservés ; vous pourrez la réactiver plus tard. | Le quiz est synchronisé, seulement sur Drive, ou a un problème. |
| **Arrêter et supprimer la copie Drive** (en rouge) | Arrête la synchronisation partout et **supprime définitivement la copie Drive**. Les fichiers locaux sont conservés. QcmMaker demande une confirmation. | Le quiz est synchronisé, seulement sur Drive, ou a un problème. |

Bon à savoir : les arrêts ne suppriment jamais les fichiers de vos appareils.
Seule l’option **Arrêter et supprimer la copie Drive** supprime quelque chose :
la copie sur Drive.

## Depuis la liste des paramètres

Dans **Vos projets**, un quiz en pause ou présent seulement sur Drive affiche
son option principale sous forme de bouton sur sa ligne (**Reprendre**,
**Resynchroniser**, **Réactiver**, **Relancer**, **Télécharger**). Le bouton
**⋮** liste les autres options.

![Options d’un projet dans les paramètres](assets-en/settings-project-menu.png)
