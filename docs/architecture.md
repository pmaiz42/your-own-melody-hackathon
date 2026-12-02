# Architecture du prototype hackademIA

[Retour au README](../README.md) · [Ouvrir le fichier source](../your_own_melody.html)

## 1. Organisation du fichier

Le prototype tient dans un seul fichier HTML. Le balisage fixe contient l’en-tête, la portée SVG, l’indicateur de progression, la zone `#step` et les boutons de navigation. Le CSS intégré adapte la mise en page à la largeur de l’écran et aux préférences de thème. Le bloc JavaScript change le contenu de `#step` à chaque étape. Le logo est intégré au document et les polices sont demandées à Google Fonts.

| Partie | Rôle |
| --- | --- |
| [Structure HTML](../your_own_melody.html#L178-L201) | Conteneurs permanents de l’interface. |
| [Données](../your_own_melody.html#L204-L240) | Options de réponse, questions et méthodes de révision. |
| [État et fonctions de lecture](../your_own_melody.html#L242-L287) | Réponses, étape courante, valeurs libres et libellés. |
| [Portée et synthèse sonore](../your_own_melody.html#L290-L410) | Calcul des notes, dessin du SVG et lecture audio. |
| [Rendu et interactions](../your_own_melody.html#L412-L535) | Affichage d’une étape, branchement du questionnaire et presse-papiers. |
| [Validation et recommandations](../your_own_melody.html#L537-L574) | Vérification des réponses et sélection de méthodes. |
| [Génération de la consigne](../your_own_melody.html#L576-L649) | Construction du texte transmis à l’assistant. |

## 2. État, parcours et validation

`vide()` initialise l’objet `S`. Les réponses ordinaires sont enregistrées dans des propriétés comme `niveau`, `matiere`, `but` ou `temps`. Les réponses aux huit questions d’orientation vont dans `S.rep_q`, et les textes saisis après avoir choisi **Autre** sont indexés dans `S.txt`. `S.formes` contient les méthodes retenues, tandis que `S.reco` conserve les suggestions calculées. La variable `step` contient l’index de l’écran courant.

`steps()` construit l’ordre des écrans. Les sept premières étapes portent sur le niveau, le sujet, l’objectif, la durée, les habitudes, les difficultés et le choix du parcours. Ensuite, les deux branches rejoignent la liste des méthodes et l’écran du prompt.

```mermaid
flowchart TD
    A["Choix du parcours"] -->|Choix direct| B["Sélection des méthodes"]
    A -->|Parcours guidé| C["Huit questions et suggestions"]
    C --> B
    B --> D["Mélodie et prompt"]
```

`render()` relit `S` pour reconstruire l’écran et dessiner la portée. `bind()` attache ensuite les événements aux nouveaux champs. Le bouton **Suivant** appelle `valid()` avant d’avancer. Si l’étudiant choisit **Autre**, `manque()` vérifie aussi que le champ libre a été rempli. Si le but est de **préparer un examen**, le type d’examen devient obligatoire. Le chapitre et les précisions sur l’examen sont facultatifs. **Précédent** conserve les réponses en mémoire, et **Recommencer** réinitialise le questionnaire.

## 3. Comment les méthodes sont proposées

Le tableau `QUESTIONS` décrit les huit questions du parcours guidé. `scores()` compte les choix des six questions portant sur l’écrit, le visuel, l’oral et la pratique, codés `E`, `V`, `O` et `P`. La fréquence du rappel sans notes et la durée de concentration sont traitées séparément.

1. `recommander()` repère la ou les familles arrivées en tête et parcourt `FORMES` pour retenir jusqu’à deux méthodes correspondantes.
2. La fonction complète la sélection avec une méthode de rappel si nécessaire. Elle exploite ensuite les difficultés, les habitudes et l’objectif. Par exemple, la difficulté à appliquer une notion ajoute les **cas pratiques**, et l’objectif de préparer un examen ajoute des **questions d’examen**.
3. Elle déduplique la liste et conserve au plus six suggestions. À l’écran, les suggestions sont signalées et présélectionnées. L’étudiant peut les enlever, en ajouter ou saisir sa propre méthode.

Les catégories représentent des préférences déclarées. Le calcul décrit une heuristique de recommandation pour ce prototype. Le code traite la durée de concentration principalement lors de la rédaction de la consigne, où il peut proposer un rythme de pauses.

## 4. Comment les réponses deviennent une mélodie

`notes()` parcourt les champs dans l’ordre défini par `ORDER`, puis ajoute les méthodes choisies et certains champs libres. Chaque valeur est ramenée à un index numérique. La longueur du nom de la matière intervient dans son index. Une table de contours et une gamme pentatonique déterminent la hauteur de chaque note, tandis que `RHY` fournit les durées.

`draw()` convertit cette liste en éléments SVG et met à jour le nombre de notes. `play()` synthétise les sons avec des oscillateurs Web Audio, applique une enveloppe de volume et les fait passer par un filtre. `compose()` joue et met en évidence les notes successivement, puis révèle le prompt. L’utilisateur peut couper le son ou passer l’animation. La préférence système de réduction des animations est prise en compte par le CSS et par une partie de la séquence JavaScript.

## 5. Comment le prompt est construit et partagé

`prompt()` assemble des sections de texte en français à partir de l’état `S`. Il précise notamment le rôle du tuteur, le sujet, les méthodes retenues, le déroulement de la séance et le bilan attendu. Les textes attachés aux méthodes proviennent du champ `a` dans `FORMES`. Si l’étudiant n’a choisi ni les questions de rappel ni la réécriture de mémoire, la fonction ajoute une demande de s’auto-interroger.

**Exemple vérifié.** Pour un niveau bachelor, le chapitre « Intégration », un objectif de compréhension et 40 minutes, le prompt demande à l’assistant de partir des supports fournis, d’avancer notion par notion et, si « Me poser des questions » est choisi, d’attendre la réponse avant de corriger. Le titre, l’extrait de consigne et les raccourcis sont visibles dans la [capture du résultat](images/prompt.jpg).

L’écran affiche la consigne dans `#prompt`. Le bouton **Copier le prompt** et les neuf raccourcis appellent `copyResult()`. La fonction lit le texte visible et tente de l’envoyer au presse-papiers via `navigator.clipboard.writeText()`. En cas de refus, elle affiche une instruction de copie manuelle. Les raccourcis ouvrent le service choisi dans un nouvel onglet. L’utilisateur colle lui-même le texte et choisit les supports à fournir. [Documentation de l’API Clipboard](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard/writeText)

### Où sont conservées les informations

| Information | Emplacement |
| --- | --- |
| Réponses au questionnaire et prompt | Mémoire de la page. Le rechargement réinitialise la séance. |
| Son activé ou coupé | Préférence `yom_sound` dans `localStorage`, lorsque le navigateur la rend disponible. |
| Prompt copié | Presse-papiers de l’appareil, après une action de l’utilisateur et si le navigateur autorise l’écriture. |
| Prompt collé, notes ou PDF ajoutés | Assistant externe choisi par l’utilisateur, selon le fonctionnement de ce service. |
| Bilan de séance | Le prompt demande à l’assistant d’en produire un. L’étudiant peut le conserver et le réutiliser. |

## 6. Où intervenir pour adapter le prototype

| Modification | Point de départ dans le code |
| --- | --- |
| Ajouter ou reformuler une réponse | Modifier le tableau concerné, par exemple `BUTS` ou `TEMPS`. Conserver des identifiants stables pour les valeurs utilisées par la logique JavaScript. |
| Ajouter une méthode | Ajouter un objet à `FORMES` avec un identifiant `id`, un libellé `l`, une description `d`, une catégorie `c` et la consigne `a`. |
| Modifier les suggestions | Ajuster `scores()` ou `recommander()`, puis vérifier les cas d’égalité et de choix multiples. |
| Changer les instructions finales | Modifier `prompt()`, en contrôlant les branches liées à l’examen, au temps et aux difficultés. |
| Ajouter ou réordonner un écran | Mettre à jour `steps()`, `LABELS`, `render()` et la validation dans `valid()`. |
| Modifier la mélodie | Ajuster `SCALE`, `CONTOUR`, `RHY` ou la synthèse dans `play()`. |

### Vérifications manuelles après une modification

- Parcours direct et parcours guidé, avec retour à l’étape précédente.
- Choix **Autre**, champ libre vide puis rempli, et objectif **Préparer un examen**.
- Affichage du prompt, cohérence du texte généré et copie manuelle si nécessaire.
- Mélodie avec son activé puis coupé, saut de l’animation et réinitialisation de la séance.
