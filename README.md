# Your Own Melody

*Apprends à ton rythme.*

**Your Own Melody** est un prototype web qui aide à préparer une séance de révision avec un assistant IA. L’étudiant décrit son cours, son objectif, le temps dont il dispose et ce qui lui pose problème. Il choisit ensuite les méthodes qu’il souhaite essayer. Le site utilise ces réponses pour composer une mélodie et rédiger un prompt à copier dans un assistant de son choix.

Cette version a été développée collectivement par l’**équipe 1 de hackademIA 2026**, dans le cadre du cours **Open Science** à l’**Université de Genève**.

[Essayer le prototype en ligne](https://your-own-melody.jauntyhatch2.chatgpt.site/) · [Comprendre le code](#comment-le-code-est-construit) · [Ouvrir le code source](index.html)

## Sommaire

- [Le parcours en images](#le-parcours-en-images)
- [Lancer le prototype](#lancer-le-prototype)
- [Comment le code est construit](#comment-le-code-est-construit)
  - [Du formulaire aux deux résultats](#du-formulaire-aux-deux-résultats)
  - [Ce que chaque choix change](#ce-que-chaque-choix-change)
  - [Suivre une réponse du clic au résultat](#suivre-une-réponse-du-clic-au-résultat)
  - [Se repérer dans le fichier](#se-repérer-dans-le-fichier)
- [État du questionnaire et navigation](#état-du-questionnaire-et-navigation)
- [Calcul des suggestions](#calcul-des-suggestions)
- [Génération de la mélodie](#génération-de-la-mélodie)
- [Construction du prompt](#construction-du-prompt)
- [Presse-papiers et données](#presse-papiers-et-données)
- [Interface et accessibilité](#interface-et-accessibilité)
- [Modifier et vérifier le prototype](#modifier-et-vérifier-le-prototype)
- [Crédits](#crédits)

## Le parcours en images

### Décrire la séance de révision

![Écran du choix du niveau d’études avec la progression et une portée musicale](docs/images/questionnaire.jpg)

*Figure 1. Le questionnaire commence par le niveau d’études. La portée en haut de la page se remplit à mesure que l’étudiant répond.*

Les premiers écrans servent à préciser la demande. Une séance de 40 minutes pour comprendre l’intégration demande des exemples et des questions différents d’une semaine de préparation à un oral. Le questionnaire recueille donc l’objectif, les contraintes et les difficultés avant de proposer des méthodes.

| Étape commune | Ce que l’étudiant renseigne |
| --- | --- |
| 1. Niveau | Le niveau d’études, du secondaire à la formation continue. |
| 2. Sujet | La matière et, s’il le souhaite, le chapitre. |
| 3. But | Un ou plusieurs objectifs. La préparation d’un examen ouvre des champs sur le format de l’épreuve. |
| 4. Temps | 15 minutes, 40 minutes, 2 heures ou un travail réparti sur la semaine. |
| 5. Habitudes | Quand l’étudiant révise et comment il vérifie qu’il maîtrise le chapitre. |
| 6. Difficultés | Ce qui lui pose problème, par exemple commencer, se concentrer, retenir ou appliquer le cours. |
| 7. Choix du parcours | Choisir ses méthodes directement ou répondre à huit questions pour obtenir des suggestions. |

Les deux parcours rejoignent le même écran de sélection. Dans le parcours guidé, les méthodes proposées arrivent en haut de la liste et sont déjà cochées. L’étudiant peut les décocher, en ajouter ou saisir une autre méthode. Il peut aussi préciser un besoin particulier dans un champ libre.

### Récupérer le prompt

![Prompt de révision sur l’intégration et raccourcis vers neuf assistants IA](docs/images/prompt.jpg)

*Figure 2. Le résultat correspond à une révision de 40 minutes sur l’intégration. Le prompt reprend le profil et la méthode choisie. Les raccourcis ouvrent les assistants dans un nouvel onglet.*

1. Attendre la fin de la composition ou sélectionner **Passer** pour afficher le prompt.
2. Sélectionner **Copier le prompt** ou un raccourci vers un assistant.
3. Coller le texte dans l’assistant et y ajouter le cours, sous forme de texte, de notes ou de PDF selon les possibilités du service.
4. À la fin de la séance, conserver le court bilan demandé par le prompt pour pouvoir le recoller lors d’une prochaine révision.

## Lancer le prototype

La [démo en ligne](https://your-own-melody.jauntyhatch2.chatgpt.site/) permet d’essayer le questionnaire immédiatement. Pour le consulter ou le modifier en local, télécharge ou clone le dépôt, puis ouvre [`index.html`](index.html) dans un navigateur. Le code du prototype fonctionne directement en HTML, CSS et JavaScript. Il suffit d’un navigateur pour le parcours et la génération du prompt.

Pour tester la copie dans des conditions plus proches de la version hébergée, ouvre le dossier du dépôt dans VS Code et lance le fichier avec **Live Server**. Tu peux aussi lancer un serveur local depuis la racine du dépôt. Sous Linux ou macOS, lance la première commande. Sous Windows, tu peux utiliser la seconde si Python est installé.

```sh
python3 -m http.server 8000
```

```powershell
py -m http.server 8000
```

Avec le serveur Python, ouvre [http://localhost:8000/index.html](http://localhost:8000/index.html). Lors d’un accès direct au fichier ou si le navigateur refuse l’accès au presse-papiers, le texte reste sélectionnable et copiable manuellement.

## Comment le code est construit

Tout le prototype tient dans [`index.html`](index.html). Pour lire ce fichier, on peut distinguer trois rôles.

| Partie | Rôle dans le prototype |
| --- | --- |
| **HTML** | Déclare ce qui reste à l’écran pendant le questionnaire. Il crée la portée `#staff`, la zone de formulaire `#step`, la progression et les boutons de navigation. |
| **CSS** | Définit l’apparence de ces éléments. Par exemple, la règle `.step` donne à la zone du formulaire son fond, sa bordure et ses marges intérieures. La même règle s’applique à tous les écrans du questionnaire. |
| **JavaScript** | Décide quelle question afficher dans `#step`, enregistre les choix dans l’objet `S`, dessine et joue les notes, puis compose le prompt. Le navigateur exécute tout ce traitement. |

### Du formulaire aux deux résultats

Le JavaScript s’appuie sur des **catalogues** comme `BUTS`, `DIFFS` et `FORMES` pour préparer les écrans. Un catalogue contient les options proposées à tout le monde. L’objet **`S`** contient ce que la personne a choisi pendant sa séance. Les champs de la page sont reconstruits à partir de ces deux sources. C’est pour cela que le navigateur peut retrouver une case cochée quand on revient à un écran précédent. [Catalogues](index.html#L230-L271) · [État et parcours](index.html#L273-L328)

```mermaid
flowchart TD
    A["Options des catalogues"] --> B["Formulaire"]
    B -->|"Clic ou saisie"| C["État S"]
    C -->|"Changement d’étape"| B
    C -->|"Parcours guidé"| D["Méthodes suggérées"]
    D -->|"Choix de l’étudiant"| C
    C --> E["Portée et mélodie"]
    C --> F["Prompt"]
```

| Moment | Partie du code à regarder | Ce qui se passe |
| --- | --- | --- |
| La page s’ouvre | [`render(false)`](index.html#L749-L762) | Le script affiche le premier écran et branche ses interactions. |
| Une réponse est saisie | [`bind()`](index.html#L555-L589) et [`setv()`](index.html#L302-L308) | Le champ met à jour `S`. Une case à cocher ajoute ou retire une valeur. Un bouton radio remplace la valeur précédente. |
| L’étudiant avance | [`valid()`](index.html#L616-L634) et [`steps()`](index.html#L284-L290) | Le code contrôle l’écran courant avant d’avancer dans la liste des étapes. En cas de champ obligatoire manquant, il affiche un message et garde l’écran ouvert. |
| Les huit questions sont validées | [`recommander()`](index.html#L642-L660) | Les réponses donnent une liste de méthodes suggérées. L’étudiant les voit présélectionnées à l’écran suivant. Le résultat utilise les méthodes finalement cochées dans `S.formes`. |
| La mélodie prend forme | [`notes()`, `draw()` et `play()`](index.html#L354-L416) | Le code déduit la hauteur et la durée des notes, les dessine dans le SVG et peut les jouer avec Web Audio. |
| Le résultat s’affiche | [`prompt()`](index.html#L662-L747) et [`copyResult()`](index.html#L600-L612) | Le code assemble le texte à partir de `S`, puis la copie récupère le texte affiché pour le mettre dans le presse-papiers. |

La mise à jour part toujours de la réponse enregistrée. Le code fabrique la mélodie et le prompt à partir de cette réponse. Par exemple, pour **Autre**, la présence du choix est enregistrée sous l’identifiant `autre` et son détail est stocké dans `S.txt`. La mélodie utilise l’indice de l’option **Autre**, tandis que le prompt peut reprendre les mots exacts saisis. [Calcul des notes](index.html#L367-L389) · [Lecture des libellés](index.html#L320-L328)

### Ce que chaque choix change

| Choix ou action | Effet dans l’interface | Effet sur le résultat |
| --- | --- | --- |
| Renseigner le **chapitre** | Le texte est conservé dans `S.chapitre`. | Le chapitre précise le rôle du tuteur et le profil. Les notes du sujet dépendent de la longueur du nom de la matière. |
| Cocher **Préparer un examen** | La page révèle le type d’épreuve et un champ de précisions. La validation exige le type. | Les formats choisis peuvent apparaître dans le profil et ajouter des notes. Le parcours guidé peut proposer **Questions d’examen**. |
| Choisir **15 à 30 minutes** à la question sur la concentration | Le parcours guidé enregistre `"30"` dans `S.rep_q.q10`. | Le prompt prévoit une pause toutes les 20 à 30 minutes environ. La durée indiquée pour la séance reste celle choisie à l’étape **Ton temps**. |
| Cocher **Me poser des questions** | `S.formes` reçoit `interro`. Une note s’ajoute pour la méthode. | Le prompt demande à l’assistant de poser une question à la fois et d’attendre la réponse avant de corriger. |
| Cocher **Je comprends, mais j’ai du mal à l’appliquer** | `S.diff` reçoit `appl` et la portée s’enrichit. | Le prompt demande de passer aux exercices rapidement. En parcours guidé, **Cas pratiques** est aussi ajouté aux suggestions. |
| Cliquer sur **Muet** | Le bouton met à jour l’état sonore et enregistre cette préférence si le navigateur le permet. | La portée continue de se dessiner. La composition s’effectue alors en silence et le prompt reste accessible. |

Pour examiner une branche précise, commence par son effet dans ce tableau, puis remonte au tableau de choix qui donne l’identifiant. Les sections suivantes permettent de retrouver la règle et de suivre un cas complet.

### Suivre une réponse du clic au résultat

Prenons la réponse **« Je comprends, mais j’ai du mal à l’appliquer »** sur l’écran des difficultés. Suivre ce cas montre comment les trois parties du fichier travaillent ensemble et comment une même réponse intervient dans les résultats.

#### 1. Le navigateur charge la structure et affiche la première étape

Le HTML contient une section vide réservée à l’écran courant.

```html
<section class="step" id="step"></section>
```

À la fin du script, `render(false)` affiche la première étape. À chaque changement d’étape, `render()` consulte `steps()` et `step` pour identifier l’écran courant. La fonction construit le HTML de la question, le place dans `#step` avec `el.innerHTML = h`, puis appelle `bind()` pour que les nouveaux champs réagissent aux interactions. Les styles CSS s’appliquent au contenu ainsi ajouté. [Conteneur HTML](index.html#L212-L226) · [Affichage initial et navigation](index.html#L749-L762)

#### 2. Le JavaScript construit la case à cocher

Sur l’écran des difficultés, `render()` appelle `group()` avec le nom du champ `diff` et le tableau `DIFFS`. Ce tableau contient la paire suivante.

```javascript
["appl", "Je comprends, mais j'ai du mal à l'appliquer"]
```

`group()` transforme cette paire en une case à cocher avec `name="diff"` et `value="appl"`. L’étudiant voit le libellé complet dans le formulaire. Le code lit la valeur courte `appl`, que les règles réutilisent pour reconnaître la difficulté. `diff` se trouve dans `MULTI`, donc plusieurs difficultés peuvent être sélectionnées. [Données du formulaire](index.html#L230-L239) · [Fabrication des champs](index.html#L309-L319)

#### 3. Quand l’étudiant coche la case, l’état change et la portée se redessine

Le gestionnaire `change` de `bind()` lit le nom du champ, la valeur de la case et son état coché ou décoché. Pour une case de ce groupe, l’appel suivant équivaut à `setv("diff", "appl", true)` lorsqu’on la coche.

```javascript
setv(r.name, r.value, multi ? r.checked : true);
```

Si c’est la première difficulté choisie, `S.diff` passe de `[]` à `["appl"]`. Décocher la case retire `"appl"` de la liste. Pour un nouveau choix, `bind()` appelle aussi `touched()` avec la clé `diff:appl`. `touched()` appelle `draw()`, qui demande à `notes()` de recalculer les notes à partir de `S`. La fonction trouve `appl` dans la liste des difficultés et combine son indice dans cette liste avec la position de la note dans la mélodie. La portée SVG reçoit le dessin de la note. Le navigateur peut également la jouer lorsque le son est activé. [Mise à jour de l’état](index.html#L273-L308) · [Gestion du changement](index.html#L555-L568) · [Calcul et dessin des notes](index.html#L367-L427)

#### 4. Le choix reste disponible pour la navigation et les suggestions

En cliquant sur **Suivant**, l’étudiant déclenche `valid()`. Sur cet écran, la fonction vérifie qu’au moins une difficulté a été renseignée. Si la validation réussit, `step` avance et `render()` affiche le choix du parcours. Le navigateur relit toujours le même objet `S`, ce qui permet aussi de retrouver la case cochée en revenant en arrière.

Dans le **parcours guidé**, `recommander()` s’exécute après les huit questions supplémentaires. Parmi ses règles, celle-ci relit la difficulté déjà saisie.

```javascript
if (has("diff", "appl")) reco.push("casres");
```

`casres` est l’identifiant de la méthode **Cas pratiques** dans `FORMES`. La fonction ajoute cette méthode aux suggestions. Sur l’écran suivant, `render()` présélectionne les suggestions et laisse l’étudiant modifier ses choix. Dans le **parcours direct**, l’étudiant sélectionne ses méthodes lui-même. [Validation](index.html#L616-L633) · [Recommandations](index.html#L642-L660) · [Sélection des méthodes](index.html#L517-L530)

#### 5. La difficulté et les méthodes choisies deviennent des instructions

Sur l’écran du résultat, `render()` appelle `prompt()` pour produire le texte. Même en parcours direct, `prompt()` relit `S.diff` et ajoute une consigne spécifique dès qu’il y trouve `appl`.

```javascript
if (has("diff", "appl")) d4.push(
  "Comme j'ai du mal à appliquer, passe vite de l'explication à des exercices ou des cas concrets."
);
```

La difficulté et la méthode sont deux choix distincts. La difficulté produit la phrase ci-dessus dans **Comment organiser la séance**. Si l’étudiant a aussi gardé ou coché **Cas pratiques**, `prompt()` tire la consigne du champ `a` de cette méthode dans `FORMES` et l’ajoute à **Les méthodes que je veux utiliser**. Décocher **Cas pratiques** retire la consigne liée à la méthode. La phrase liée à la difficulté reste tant que la réponse `appl` est cochée. [Consignes des méthodes et organisation de la séance](index.html#L707-L729)

`render()` place le texte dans `<pre id="prompt">`. Il devient visible après la composition ou au clic sur **Passer**. Le bouton de copie lit ce même texte depuis l’écran. [Affichage du texte](index.html#L531-L544) · [Révélation et copie](index.html#L590-L612)

### Se repérer dans le fichier

| Chemin | Contenu |
| --- | --- |
| [`README.md`](README.md) | Présentation, captures, documentation technique et scénarios de vérification. |
| [`index.html`](index.html) | Page du prototype, styles CSS et logique JavaScript. |
| [`docs/images/`](docs/images/) | Captures d’écran utilisées sur la page du dépôt. |

Le logo est intégré directement au HTML. Les polices web sont demandées à Google Fonts. Les liens du tableau ouvrent les blocs de code sur GitHub dans l’ordre où ils apparaissent dans le fichier.

| Partie du fichier | Ce qu’on y trouve |
| --- | --- |
| [Styles CSS](index.html#L14-L195) | Mise en page, thèmes, style des champs, portée et animations. |
| [Structure HTML](index.html#L198-L227) | En-tête, portée SVG, progression, conteneur du formulaire et navigation. |
| [Tableaux de données](index.html#L230-L271) | Options de réponse, huit questions d’orientation et seize méthodes de révision. |
| [État et fonctions utilitaires](index.html#L273-L328) | Réponses, calcul des étapes, affichage des choix et résolution des libellés. |
| [Portée et audio](index.html#L331-L473) | Calcul des notes, dessin SVG, synthèse Web Audio et animation. |
| [Rendu et interactions](index.html#L475-L614) | Affichage des écrans, écoute des événements et copie du résultat. |
| [Validation et recommandations](index.html#L616-L660) | Champs obligatoires, scores des familles et sélection des suggestions. |
| [Génération du prompt](index.html#L662-L747) | Construction du texte à partir des réponses et des méthodes retenues. |
| [Navigation](index.html#L749-L762) | Passage à l’étape suivante, retour et remise à zéro. |

## État du questionnaire et navigation

`vide()` construit l’état initial `S`. La variable `step` est l’index de l’écran courant et commence à zéro. `steps()` renvoie la liste des écrans à partir de la réponse au choix du parcours. Celle-ci comprend neuf étapes pour le parcours direct et dix pour le parcours guidé, résultat compris.

```mermaid
flowchart TD
    A["Choix du parcours"] -->|Direct| C["Sélection des méthodes"]
    A -->|Guidé| B["Huit questions et suggestions"]
    B --> C
    C --> D["Mélodie et prompt"]
```

### Où va chaque réponse

| Valeur | Stockage dans le code et rôle |
| --- | --- |
| Niveau et durée | `S.niveau` et `S.temps` contiennent chacun un identifiant. Un bouton radio permet une seule réponse. |
| Matière et chapitre | `S.matiere` et `S.chapitre` contiennent les textes saisis. La matière est obligatoire. |
| Objectifs, habitudes et difficultés | `S.but`, `S.rep`, `S.verif` et `S.diff` sont des listes d’identifiants, car plusieurs options peuvent être cochées. |
| Examen | `S.examen` contient les formats choisis et `S.examPrecis` les précisions facultatives. Le prompt ajoute ces données si l’objectif d’examen est sélectionné. |
| Parcours guidé | `S.rep_q` regroupe les huit réponses et `S.reco` contient les identifiants des méthodes suggérées. |
| Méthodes retenues | `S.formes` conserve les identifiants cochés. `S.formeAutre` et `S.libre` contiennent la méthode personnelle et les précisions éventuelles. |
| Choix **Autre** | `S.txt` associe chaque champ concerné au texte entré par l’étudiant. |

`group()` crée un groupe de choix avec une légende, des boutons radio ou des cases à cocher selon `MULTI`, et un champ qui apparaît avec **Autre**. `setv()` écrit la valeur dans `S` ou `S.rep_q`. `vals()` fournit toujours une liste aux fonctions qui lisent les réponses. `lab()` retrouve les libellés correspondants afin que le prompt contienne le texte que l’étudiant reconnaît à l’écran.

### Ce qui se passe quand on avance ou qu’on revient

1. Les événements attachés par `bind()` mettent à jour `S` au fil des choix et des saisies.
2. **Suivant** appelle `valid()`. `manque()` exige une réponse dans chaque groupe obligatoire et du texte pour l’option **Autre**. Si l’objectif **Préparer un examen** est coché, le type d’examen devient obligatoire et les précisions restent facultatives. La sélection des méthodes accepte une case cochée ou une méthode écrite librement.
3. En quittant les huit questions, le navigateur recalcule `S.reco` et réinitialise `S.formes`. Au rendu suivant, la liste suggérée sert de sélection initiale.
4. `render()` reconstruit l’écran, `draw()` met à jour la portée et `bind()` raccorde les nouveaux champs. **Précédent** conserve les réponses déjà saisies. Si l’étudiant change de branche, les suggestions et les méthodes cochées sont réinitialisées.
5. **Recommencer** rappelle `vide()` et ramène `step` à zéro.

## Calcul des suggestions

### Des réponses aux familles de méthodes

Le parcours guidé utilise `QUESTIONS`. Les six premières questions demandent ce qui aide à découvrir un sujet, comprendre une notion, prendre des notes, réviser, surmonter un blocage et reprendre une explication difficile.

| Code | Famille | Exemples de méthodes dans le prototype |
| --- | --- | --- |
| `E` | Écrit | Réécriture de mémoire, cartes question-réponse, texte à trous. |
| `V` | Visuel | Carte mentale, tableau comparatif, frise ou arbre. |
| `O` | Oral | Questions-réponses, explication à quelqu’un, version audio, débat. |
| `P` | Pratique | Cas pratiques, exemple pas à pas, exemples du quotidien, questions d’examen. |
| `*` | Planification | Planning de révision, ajouté selon des conditions propres. |

`scores()` compte un point par case cochée pour les codes `E`, `V`, `O` et `P` dans `q1`, `q2`, `q3`, `q4`, `q5` et `q11`. Plusieurs familles peuvent recevoir un point pour une même question. Une réponse **Autre** peut enrichir le prompt avec du texte libre. Elle n’ajoute aucun point aux quatre scores.

Les deux autres questions ont des usages spécifiques. `q6` mesure la fréquence à laquelle l’étudiant essaie de retrouver un élément sans consulter ses notes. `q10` indique combien de temps il estime pouvoir se concentrer avant une pause, ce qui peut modifier l’organisation de la séance dans le prompt.

### Des scores à la liste affichée

1. `recommander()` repère les familles qui partagent le score maximal, s’il est positif. Elle parcourt `FORMES` dans l’ordre du fichier et prend au plus deux méthodes appartenant à ces familles.
2. Si ces premières méthodes ne comprennent ni `rappel` ni `interro`, la fonction en ajoute une. **Presque jamais** ou **Parfois** à `q6` conduit à **Tout réécrire de mémoire**. Les autres valeurs conduisent à **Me poser des questions**.
3. Les réponses communes ajoutent des suggestions selon les règles ci-dessous.
4. Les doublons sont retirés en conservant leur première occurrence. La fonction retient les six premiers résultats au maximum. L’ordre de `FORMES` compte donc en cas d’égalité et l’ordre des ajouts compte lorsque la liste dépasse six méthodes.

| Déclencheur | Suggestion ajoutée |
| --- | --- |
| Difficulté à appliquer une notion | Cas pratiques (`casres`). |
| Difficulté à commencer | Exemples du quotidien (`reel`). |
| Oubli rapide | Cartes question / réponse (`flash`). |
| Révisions surtout avant l’examen, objectif de mémorisation à long terme ou travail sur une semaine | Planning de révision (`plan`). |
| Objectif de préparer un examen | Questions d’examen (`examen`). |

**Exemple reproductible.** Un étudiant coche exclusivement les réponses de pratique aux six premières questions, indique qu’il se teste parfois, dispose de 40 minutes et dit avoir du mal à appliquer les notions et à commencer. Il veut comprendre le chapitre et travaille un peu sur plusieurs jours. Avec `P = 6` et les autres scores à zéro, les premières méthodes sont les **Cas pratiques** et l’**Exemple pas à pas**. La fréquence de rappel ajoute **Tout réécrire de mémoire**, puis les difficultés ajoutent une seconde occurrence des **Cas pratiques** et les **Exemples du quotidien**. Après déduplication, il reste quatre suggestions.

Les scores aident à explorer des préférences déclarées pour une tâche donnée. La pertinence d’une méthode dépend aussi du cours, de l’objectif et de ce que l’étudiant constate en l’essayant.

## Génération de la mélodie

La mélodie et le prompt utilisent les mêmes réponses, avec deux transformations différentes. Le texte garde les libellés et le sens des choix. La mélodie utilise surtout des indices dans les listes de réponses.

### Des choix aux notes

1. `notes()` parcourt `ORDER`, qui fixe l’ordre des champs sur la portée. Chaque valeur cochée obtient un indice dans la liste des options. La matière utilise le reste de la division de la longueur de son nom par quatre. Les méthodes choisies, la méthode personnelle et le commentaire libre peuvent aussi ajouter des notes.
2. Pour chaque note, `CONTOUR` fournit une hauteur de départ selon sa position dans la mélodie. Le code l’ajuste avec le reste de la division de l’indice de l’option par trois, puis borne le résultat entre 0 et 10.
3. Ce résultat sélectionne une hauteur MIDI dans `SCALE`, qui contient onze notes d’une gamme pentatonique de do. `RHY` donne une durée à chaque position.
4. `draw()` convertit les hauteurs en coordonnées sur la portée SVG et met à jour le compteur. Avant le résultat, une note grisée indique l’emplacement de la prochaine note.

Une question à choix multiple peut ajouter plusieurs notes. Le chapitre précise le prompt, tandis que la matière participe aussi au dessin et au son. Deux noms de matière de même longueur ont le même indice musical.

Le calcul des notes est déterministe. `notes()` reprend les valeurs selon `ORDER` et utilise des motifs de hauteur et de durée définis dans le fichier. Un changement de réponse peut déplacer des notes après la réponse modifiée, car les motifs dépendent aussi de la position de chaque note dans la suite. Pour un même état `S`, la suite de hauteurs et de durées reste la même.

### Des notes à l’écoute

`play()` convertit chaque hauteur MIDI en fréquence avec la formule `440 × 2^((midi − 69) / 12)`. Un oscillateur triangulaire joue la fréquence de base. Deux oscillateurs sinusoïdaux ajoutent les harmoniques à deux et trois fois cette fréquence, à des volumes plus faibles. Une enveloppe fait monter puis décroître le volume pour chaque note. Les sons passent ensuite par un gain commun et un filtre passe-bas.

Pendant la saisie, `touched()` redessine la portée et peut animer une note du champ choisi jusqu’à la portée. Au résultat, `compose()` joue les notes successivement, met en évidence la note courante, ajoute une basse toutes les quatre notes et termine par un accord. Le bouton **Son / Muet** contrôle la lecture. **Passer** révèle le résultat avant la fin de la séquence.

## Construction du prompt

`prompt()` écrit les lignes d’une consigne en français à partir de l’état courant. Le résultat est un texte Markdown affiché dans l’élément `#prompt`. Le site prépare ce texte dans le navigateur. La séance de tutorat commence lorsque l’étudiant le colle dans le service externe et y fournit son cours.

| Partie du texte | Ce qu’elle demande à l’assistant |
| --- | --- |
| **Ton rôle** | Prendre le rôle d’un tuteur pour la matière et le chapitre renseignés. |
| **Avant de commencer** | Exploiter les informations déjà disponibles si le service en dispose, privilégier le profil actuel en cas de divergence et résumer le contexte au début. |
| **Mon profil** | Tenir compte du niveau, du but, du temps, des habitudes, des difficultés et des précisions saisies. Le parcours guidé peut aussi y ajouter les préférences et les réponses libres. |
| **Mon cours** | Prendre les supports fournis comme référence principale, signaler les informations absentes et demander le cours si l’étudiant ne l’a pas encore transmis. |
| **Les méthodes que je veux utiliser** | Suivre les consignes associées aux méthodes cochées et reprendre la méthode écrite par l’étudiant, s’il en a ajouté une. |
| **Comment organiser la séance** | Évaluer les acquis avec quelques questions, avancer par notion et tenir compte des difficultés, du temps et des pauses. |
| **Règles** | Attendre la réponse de l’étudiant, proposer un indice avant la correction et expliquer celle-ci en se référant au cours. |
| **Mémoire** | Produire un profil mis à jour en cinq lignes au maximum, que l’étudiant peut recopier à la séance suivante. La mémorisation par le service dépend des fonctions qu’il propose. |

Chaque objet de `FORMES` a un identifiant `id`, un libellé `l`, une description `d`, une catégorie `c` et une consigne `a`. Le champ `a` est utilisé dans le texte généré. Par exemple, **Me poser des questions** devient une instruction d’interroger l’étudiant une question à la fois et d’attendre sa réponse avant la correction. Si l’étudiant n’a sélectionné ni cette méthode ni **Tout réécrire de mémoire**, `prompt()` ajoute un exercice de rappel à la fin de chaque partie.

Plusieurs réponses influencent directement l’organisation. Le format d’examen apparaît lorsque l’objectif correspondant est sélectionné. Une difficulté d’application ajoute une consigne de passer rapidement aux exercices. Un travail sur une semaine donne lieu à plusieurs séances. La réponse à `q10` définit un rythme indicatif de pauses. Avec une difficulté de concentration et sans durée de pause déduite de `q10`, le code propose une pause toutes les 20 minutes.

La fonction empile les lignes dans un tableau, puis les joint avec un retour à la ligne. Les titres, les règles de tutorat et la demande de bilan servent de trame commune. Les libellés des réponses, les consignes des méthodes et les phrases conditionnelles viennent s’insérer dans cette trame. Ce code génère le texte de départ. La manière de corriger un exercice ou d’expliquer un chapitre dépend ensuite du cours donné et de la réponse de l’assistant externe. [Fonction qui assemble le prompt](index.html#L662-L747)

### Exemple de bout en bout

La [capture du résultat](docs/images/prompt.jpg) utilise **Mathématiques**, chapitre **Intégration**, au niveau **Bachelor, 1re année**. L’objectif est de comprendre les notions en **40 minutes**. L’étudiant révise un peu sur plusieurs jours, vérifie sa compréhension par des exercices et dit avoir du mal à appliquer le cours. Il choisit le parcours direct et **Me poser des questions**.

Dans le texte généré, l’assistant reçoit le sujet et la durée, demande les supports s’ils manquent, commence par quelques questions et attend chaque réponse avant de la corriger. La difficulté déclarée lui indique de passer rapidement de l’explication à des exercices. Le bilan final doit indiquer les notions maîtrisées, celles à revoir et quand les reprendre. Ce scénario a été comparé entre le fichier du dépôt et la démo en ligne. Le texte généré correspond sur les deux versions.

## Presse-papiers et données

`copyResult()` lit le texte de `#prompt` et tente de le copier avec `navigator.clipboard.writeText()`. Pendant le clic sur un raccourci, cette même fonction est appelée et le navigateur ouvre l’assistant dans un nouvel onglet. Une confirmation s’affiche si la copie réussit. Le navigateur décide s’il autorise l’opération. En cas d’échec, le résultat peut être sélectionné et copié manuellement. [Documentation de l’API Clipboard](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard/writeText)

La page propose neuf raccourcis vers ChatGPT, Claude, Gemini, NotebookLM, Microsoft Copilot, Perplexity, Le Chat, DeepSeek et Grok. Le lien sert à ouvrir le service. L’étudiant contrôle le moment où il y colle le prompt et choisit les notes ou documents qu’il souhaite fournir.

| Information | Où elle se trouve |
| --- | --- |
| Réponses, suggestions et prompt | En mémoire dans la page durant la visite. Recharge la page ou sélectionne **Recommencer** pour repartir du début. |
| Son activé ou coupé | Dans `localStorage` sous la clé `yom_sound`, quand le navigateur autorise cet enregistrement. Cette préférence peut être retrouvée au chargement suivant. |
| Prompt copié | Dans le presse-papiers de l’appareil après une copie réussie. |
| Prompt collé, notes et PDF ajoutés | Dans le service que l’étudiant utilise, selon le fonctionnement de ce service. |
| Bilan de séance | Dans la réponse de l’assistant si celui-ci le produit. L’étudiant peut le conserver où il souhaite et le réutiliser. |

## Interface et accessibilité

- Le formulaire emploie des champs natifs, des libellés et des groupes `fieldset` avec `legend`. Les choix fonctionnent au clavier et l’étape courante est indiquée par `aria-current="step"`.
- `render()` place le focus sur le titre du nouvel écran après la navigation. Lorsque la composition se termine, le focus est déplacé vers le titre du résultat. Le statut de copie est mis à jour dans un élément `role="status"`.
- La mise en page s’adapte à la largeur disponible. Le CSS réagit au thème sombre et à la préférence système de réduction des animations. JavaScript évite notamment le déplacement animé d’une note lors d’un choix et accélère la séquence finale quand cette préférence est activée.
- Le compteur et la portée donnent un retour visuel même lorsque le son est coupé. **Passer** donne accès au texte pendant la composition.
- `esc()` encode les caractères spéciaux lorsque du texte saisi est réinjecté dans le balisage. Cela permet notamment à une matière contenant des chevrons d’apparaître comme du texte dans le résultat.

## Modifier et vérifier le prototype

### Points d’entrée pour une modification

| Ce que tu veux modifier | Où commencer et quoi vérifier |
| --- | --- |
| Reformuler un choix | Modifie le libellé dans le tableau concerné, par exemple `BUTS` ou `TEMPS`. Si tu modifies aussi l’identifiant, vérifie ses usages dans la validation, les suggestions et le prompt. |
| Ajouter une méthode | Ajoute un objet à `FORMES`. Vérifie que le nom et la description s’affichent et que la consigne `a` apparaît dans le résultat lorsqu’elle est choisie. L’ordre dans `FORMES` peut aussi changer les suggestions. |
| Ajuster les recommandations | Modifie `scores()` ou `recommander()`. Essaie un cas avec égalité, plusieurs choix dans la même question et une méthode ajoutée par deux règles. |
| Ajouter ou réordonner un écran | Mets à jour `steps()`, `LABELS`, `render()` et `valid()`. Vérifie aussi `bind()` si l’écran comporte des interactions spécifiques et `ORDER` si ses choix doivent contribuer à la mélodie. |
| Changer le texte du prompt | Modifie `prompt()` pour les consignes communes et `FORMES` pour celles liées à une méthode. Vérifie l’examen, les pauses, les champs libres et la répartition sur la semaine. |
| Changer le dessin ou la lecture | Modifie `draw()` pour la portée, `SCALE` pour les hauteurs disponibles, `RHY` pour les durées ou `play()` pour le timbre. Essaie avec peu puis beaucoup de réponses. |
| Modifier un raccourci | Mets à jour le lien dans l’écran `partition` de `render()`. Vérifie le nouvel onglet et la copie du résultat séparément, puisqu’ils dépendent de mécanismes distincts. |

**Exemple de modification.** Pour reformuler la description de **Cas pratiques** dans la liste, change le champ `d` de l’objet `casres`. Pour reformuler ce que l’assistant devra faire après la sélection de cette méthode, change son champ `a`. Le champ `c` peut modifier la famille à laquelle la méthode appartient et donc son apparition parmi les suggestions. Le test se fait en parcours direct pour vérifier l’affichage et le texte généré, puis en parcours guidé pour vérifier la suggestion. [Catalogue `FORMES`](index.html#L254-L271) · [Règles de suggestion](index.html#L642-L660) · [Consignes des méthodes](index.html#L707-L713)

### Scénarios de vérification manuelle

| Action | Résultat à vérifier |
| --- | --- |
| Parcours direct du cas « Intégration » | Le questionnaire guidé est sauté. Le prompt présente le bon cours, le chapitre, les 40 minutes et la méthode choisie. |
| Parcours guidé avec l’exemple « Pratique » | Les quatre suggestions calculées dans l’exemple apparaissent cochées. Une méthode décochée avant d’avancer disparaît du prompt. |
| Sélectionner **Autre** puis avancer avec le champ libre vide | Un message indique qu’il faut saisir une réponse. Une fois le champ rempli, l’étape peut être validée. |
| Cocher **Préparer un examen**, d’abord sans type, puis avec **QCM** | La validation exige le type. Après le choix, le prompt indique le QCM et reprend les précisions si elles sont remplies. |
| Saisir une matière avec des accents, des guillemets ou des chevrons | Le texte apparaît correctement dans le résultat. |
| Revenir au sujet, modifier le chapitre et avancer à nouveau | Les réponses communes sont conservées et le prompt reprend le chapitre modifié. |
| Activer **Muet**, recharger et terminer un parcours en sélectionnant **Passer** | Le réglage du son persiste si le stockage local est disponible. Le résultat est accessible après **Passer**. |
| Copier avec le bouton puis essayer un raccourci d’assistant | En cas de succès, le texte peut être collé et le raccourci ouvre un nouvel onglet. Si le navigateur refuse la copie, le texte reste sélectionnable. |
| Effectuer un parcours au clavier, puis tester sur un écran étroit | Le focus et les libellés restent visibles et le formulaire est utilisable sans souris. |
| Cliquer sur **Recommencer** depuis le résultat | Une nouvelle séance s’ouvre au premier écran avec un formulaire vide. |

Si l’écran du résultat affiche un texte inattendu, reproduis d’abord le cas avec un ensemble de réponses court. Vérifie la valeur dans `S`, le libellé renvoyé par `lab()`, puis la section concernée de `prompt()`. Pour une suggestion inattendue, compare les scores, l’ordre des objets dans `FORMES` et le résultat après déduplication. Pour le son, vérifie le bouton **Son / Muet** et clique sur un choix dans la page pour déclencher la lecture. Cette démarche permet de remonter du résultat affiché à la réponse qui a produit le comportement.

## Crédits

**Équipe Your Own Melody** — Lupe Bosshard, Blertina Kurteshi, Pablo Facundo Maiz Calle, Neroshenan Selva, Renata Manzato et Nadine Panizza.

Prototype de l’équipe 1, réalisé pendant **hackademIA 2026** dans le cadre du cours **Open Science** à l’**Université de Genève**.
