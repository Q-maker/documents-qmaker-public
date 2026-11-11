# Modifier les informations du quiz

Pour aller plus loin : [créez un barème personnalisé](scoring-policy/README-fr.md), [ajoutez un fond sonore](background-music/README-fr.md) ou [mettez en forme la description du quiz](../editor/text-style/README-fr.md).

> Les captures montrent le quiz Demo avec l'interface en anglais.

**Objectif :** expliquer le contenu du quiz et définir le comportement d'une session de jeu.

**Point de départ :** ouvrez un quiz, puis choisissez **Edit information / Modifier les informations**. Après la création d'un quiz, QcmMaker ouvre automatiquement cet écran.

Les informations descriptives aident à reconnaître et comprendre le quiz. Les réglages de session déterminent le nombre de questions, leur ordre, le temps, la correction et le mode de jeu.

## Décrire le quiz

![Informations complétées du quiz Demo anglais](images/project-information-filled.png)

Touchez le crayon placé à côté d'une ligne pour la modifier.

| Information | Rôle | Conseil |
|---|---|---|
| Image de couverture | Identifie visuellement le quiz | Choisissez une image reconnaissable même sous forme de vignette. |
| Titre | Nomme le quiz | Préférez un titre précis à un nom générique. |
| Sujet | Définit le domaine, son icône et sa courte présentation | Indiquez le thème réellement évalué. |
| Niveau de connaissance | Présente le public ou la difficulté attendue | Faites-le correspondre au niveau des questions. |
| Description | Explique l'objectif avant le démarrage | Mentionnez le but, le périmètre et les consignes utiles ; mettez en forme les passages essentiels pour les faire ressortir. |
| Politique de notation | Explique comment les réponses rapportent des points | Vérifiez-la pour les questions ayant plusieurs bonnes réponses. |

Le nom du fichier et le titre du quiz sont distincts : le premier sert à retrouver le fichier `.qcm`, tandis que le second fait partie du contenu présenté aux participants.

## Mettre en forme la description

<p align="center">
  <img src="../editor/text-style/assets-en/description-format-toolbar.png" alt="Texte en gras dans le dialogue de description du quiz, interface en anglais" width="360" />
</p>

Touchez la description ou son crayon pour ouvrir son dialogue d'édition. Faites un appui long sur le passage souhaité, puis touchez **Format**. La barre du dialogue propose le gras, l'italique, le soulignement, la couleur du texte et le surlignage.

Fermez la barre de mise en forme, puis touchez **Appliquer / Apply** pour enregistrer la description. **Annuler / Cancel** abandonne les modifications du dialogue. Utilisez **Aperçu / Preview**, puis **Lire la suite / Read more** pour une description longue, afin de contrôler le résultat présenté au participant.

Consultez [Mise en forme du texte — description du quiz](../editor/text-style/README-fr.md#mettre-en-forme-la-description-du-quiz) pour les étapes détaillées et la capture du menu de sélection.

## Configurer une session

Faites défiler l'écran sous les informations descriptives.

![Réglages de session du quiz Demo anglais](images/project-information-settings.png)

| Réglage | Effet |
|---|---|
| Nombre total de questions | Indique le nombre de questions actuellement enregistrées. |
| Mode aléatoire | Modifie l'ordre de sélection ou de présentation des questions. |
| Questions par session | Limite une session à une partie du quiz. |
| Temps par question | Définit le temps disponible lorsque le mode choisi utilise un chronomètre. |
| Langue du questionnaire | Identifie la langue du contenu. |
| Afficher la correction | Autorise ou masque la correction après la réponse ou la session. |
| Saisie intelligente | Active les aides de saisie prises en charge. |
| Verrouiller l'édition | Protège le quiz contre les modifications ordinaires. |
| Mode de jeu pris en charge | Impose un mode compatible ou laisse QcmMaker le choisir automatiquement. |

Un réglage peut ne pas influencer tous les modes. Testez toujours le quiz dans le mode qui sera réellement utilisé.

## Continuer

- Touchez **EDIT QUESTIONS / MODIFIER LES QUESTIONS** pour [modifier les questions](../editor/README-fr.md).
- Touchez **PREVIEW / APERÇU** pour contrôler les informations visibles par le participant.
- Lancez le quiz pour vérifier les réglages.

**Étape suivante :** [choisir un type et ajouter une question](../editor/question-types/README-fr.md).

---

© QmakerTech — Dernière mise à jour : 2026-11-11
