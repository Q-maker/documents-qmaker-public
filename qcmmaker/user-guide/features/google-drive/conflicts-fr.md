# Conflits et problèmes

La plupart du temps, la synchronisation fonctionne sans vous. Cette page
explique les quelques situations où QcmMaker a besoin de votre décision.

Quand des problèmes existent, les paramètres Google Drive affichent un bandeau
rouge en haut de la liste des projets (« 1 conflit à résoudre », « 2 problèmes
à examiner »…). Touchez-le : un problème unique ouvre directement son écran ;
sinon, **État de la synchronisation** liste chaque problème avec le bouton qui
le règle (**Ouvrir le résolveur**,
**Récupérer**, **Se connecter / autoriser**, **Inspecter, réessayer**). Quand
tout va bien, l’écran affiche « Tout est à jour ».

## Un conflit à résoudre

Un conflit survient quand le même quiz a été modifié **sur deux appareils**
alors qu’ils ne pouvaient pas échanger leurs modifications (hors connexion,
par exemple). QcmMaker ne choisit jamais à votre place : le quiz reste
indisponible tant que vous n’avez pas décidé. Touchez **Résoudre** (ou l’icône
de conflit du quiz) pour ouvrir **Résoudre les différences**.

La première étape demande comment continuer :

- **Revoir les différences en détail** (recommandé) : rien n’est perdu sans
  votre accord. QcmMaker vous guide ensuite dans les étapes utiles : infos du
  projet, questions ajoutées, questions supprimées, changements en collision,
  ordre des questions et revue finale. Utilisez **Continuer** et **Précédent**
  pour passer d’une étape à l’autre, puis **Enregistrer**.
- **Garder seulement une version complète** : vous choisissez la version à
  garder ; les modifications de l’autre version sont perdues.
- **Désactiver la synchronisation**.

**Abandonner** quitte l’écran ; le conflit reste ouvert.

À l’enregistrement, la version choisie est écrite sur cet appareil et sur
Drive, puis arrive sur vos autres appareils.

## La copie synchronisée est introuvable

Si le fichier synchronisé a été déplacé, renommé ou supprimé en dehors de
QcmMaker, le quiz affiche **Copie locale manquante ou ambiguë**. **Résoudre**
ouvre **Récupérer la copie synchronisée** :

| Option | Ce qu’elle fait |
|---|---|
| **Télécharger à nouveau le fichier synchronisé** | Installe une nouvelle copie depuis Drive, puis la lie. |
| **Localiser ou associer un fichier local** | Vous laisse choisir le fichier ; seul un fichier ayant la bonne identité de contenu peut être lié. |
| **Résoudre les différences avant association** | Quand la copie choisie diffère de la version synchronisée. |
| **Ignorer la synchronisation sur cet appareil** | Arrête ce quiz ici ; vos autres appareils ne sont pas concernés. |

## Vous avez supprimé un quiz synchronisé

Quand vous supprimez la copie synchronisée d’un quiz sur cet appareil,
QcmMaker demande **Supprimer aussi sur Google Drive ?**

- **Conserver la copie Drive** : le quiz est seulement retiré de cet appareil ;
  il reste synchronisé sur vos autres appareils. Il apparaît alors comme **Non
  synchronisé sur cet appareil**, et vous pourrez le synchroniser de nouveau
  plus tard.
- **Supprimer et arrêter** : la copie Drive est supprimée et la
  synchronisation s’arrête sur tous vos appareils. Leurs fichiers sont
  conservés.

## Connexion ou autorisation requise

Si Google vous demande de vous reconnecter ou de renouveler l’accès à Drive,
les quiz affichent **Connexion ou autorisation requise**. Touchez **Résoudre**
ou **Se connecter / autoriser** et suivez les écrans de Google. Rien n’est
perdu entre-temps : vos modifications attendent sur cet appareil.

## Une synchronisation a échoué

**Opération échouée** signifie que la dernière tentative n’a pas abouti,
souvent à cause du réseau. Touchez **Réessayer** dans la feuille d’état, ou
patientez : QcmMaker réessaie automatiquement.
