# Your Own Melody

*Apprends à ton rythme.*

**Your Own Melody** est un prototype web qui aide à préparer une séance de révision avec un assistant IA. Tu précises ce que tu veux travailler, le temps dont tu disposes et ce qui te pose problème. À partir de tes réponses, le site compose une mélodie et prépare une consigne à utiliser avec ton cours dans l’assistant de ton choix.

Prototype collectif de l’**équipe 1**, développé pendant **hackademIA 2026** dans le cadre du cours **Open Science** à l’**Université de Genève**.

[Essayer la démo](https://your-own-melody.jauntyhatch2.chatgpt.site/) · [Comprendre le code](#comment-le-code-fonctionne) · [Ouvrir le fichier commenté](your_own_melody.html) · [Lancer en local](#lancer-le-prototype-en-local)

## Du questionnaire à la séance de révision

![Écran de choix du niveau d’études avec l’indicateur de progression et la portée musicale](docs/images/questionnaire.jpg)

*Le questionnaire commence par le niveau d’études. La portée se remplit au fil des réponses.*

1. **Préciser la séance.** Tu indiques ton niveau, la matière, le chapitre si tu le souhaites, ton objectif, le temps disponible, tes habitudes et tes difficultés. Pour une préparation d’examen, tu précises aussi le format de l’épreuve.
2. **Choisir comment travailler.** Tu peux cocher directement les méthodes que tu veux utiliser ou répondre à huit questions pour obtenir des suggestions. Dans les deux cas, les choix restent modifiables et tu peux ajouter ta propre méthode.
3. **Récupérer le prompt.** Le site joue ta mélodie et affiche une consigne adaptée à tes réponses. Tu copies le texte dans l’assistant de ton choix et tu y ajoutes ton cours, sous forme de notes, de texte ou de PDF selon le service.

![Prompt de révision sur l’intégration avec le bouton de copie et les raccourcis vers les assistants IA](docs/images/prompt.jpg)

*Exemple d’une séance de 40 minutes sur l’intégration. Le prompt reprend le profil, l’objectif et les méthodes choisies.*

## Comment le code fonctionne

Le prototype tient dans [`your_own_melody.html`](your_own_melody.html). Le **HTML** installe les éléments permanents, comme la portée, la progression et les boutons. Le **CSS** règle l’apparence de ces éléments sur téléphone et sur ordinateur. Le **JavaScript** remplit l’écran courant, conserve les réponses et calcule les résultats. Toute la logique du questionnaire s’exécute dans le navigateur.

```mermaid
flowchart TD
    A["Questionnaire"] --> B["Réponses dans S"]
    B -->|Parcours guidé| C["Suggestions"]
    B -->|Choix direct| D["Méthodes retenues"]
    C --> D
    B --> E["Portée et mélodie"]
    B --> F["Prompt"]
    D --> E
    D --> F
```

### Les réponses restent disponibles d’un écran à l’autre

`S` est l’objet qui conserve les réponses. Une option a un identifiant court et un libellé. Par exemple, **« Je comprends, mais j’ai du mal à l’appliquer »** est enregistrée sous l’identifiant `appl` dans la liste `S.diff`. `render()` s’appuie sur l’étape en cours et sur `S` pour afficher le bon formulaire. `bind()` raccorde les champs à leurs événements, ce qui permet de modifier `S` à chaque choix. **Suivant** valide l’écran avant d’avancer et **Précédent** relit les réponses déjà enregistrées. [État et parcours](your_own_melody.html#L273-L328) · [Affichage des écrans](your_own_melody.html#L475-L552) · [Événements du formulaire](your_own_melody.html#L554-L589) · [Navigation](your_own_melody.html#L749-L762)

### Les suggestions et le choix final ont deux rôles

Dans le parcours guidé, six questions donnent des points à quatre familles de méthodes, l’écrit, le visuel, l’oral et la pratique. Le code prend jusqu’à deux méthodes parmi les familles en tête, puis complète selon le rappel, les difficultés, les habitudes et l’objectif. Il retire les doublons et garde jusqu’à six suggestions. Les autres questions servent à adapter le rappel ou les pauses. Les suggestions préremplissent la liste, et le choix final appartient à l’étudiant. [Données et catalogue des méthodes](your_own_melody.html#L230-L271) · [Calcul des suggestions](your_own_melody.html#L635-L660)

### Les mêmes choix produisent une mélodie et un texte

- **Pour la mélodie**, `notes()` convertit les réponses et les méthodes en notes d’une gamme pentatonique. `draw()` les place sur une portée SVG. Le navigateur crée le son avec Web Audio et joue la séquence finale, que tu peux passer pour accéder au résultat. [Construction de la mélodie et lecture](your_own_melody.html#L331-L473)
- **Pour le prompt**, `prompt()` assemble le profil, les méthodes retenues, le déroulement de la séance et le bilan attendu. Le texte peut aussi intégrer un format d’examen, des pauses ou un travail réparti sur plusieurs jours. L’assistant reçoit la consigne de s’appuyer sur le cours que tu lui fournis. [Construction du prompt](your_own_melody.html#L662-L747)

**Un exemple concret.** Si tu indiques que tu as du mal à appliquer le cours, le prompt demande de passer rapidement à des exercices ou à des cas concrets. Dans le parcours guidé, cette même réponse ajoute aussi **Cas pratiques** aux suggestions. Si tu gardes la méthode cochée, le prompt demande en plus un cas inédit et une correction de ton raisonnement. Chacune des deux consignes correspond à un choix différent dans le formulaire.

### Ce qui est conservé et ce qui est partagé

Les réponses et le prompt restent en mémoire dans la page. **Recommencer** ou recharger la page ouvre une nouvelle séance. La préférence **Son / Muet** peut être conservée dans le navigateur. Le bouton de copie et les neuf raccourcis tentent de mettre le prompt dans le presse-papiers. C’est toi qui le colles dans l’assistant et qui choisis les documents à y ajouter. Si le navigateur refuse la copie, le texte peut être sélectionné et copié à la main. [Affichage et copie du résultat](your_own_melody.html#L590-L614)

## Se repérer dans le fichier commenté

Les commentaires indiquent le rôle des blocs de code et expliquent les décisions qui influencent le résultat. Les liens ci-dessous permettent d’ouvrir directement chaque zone sur GitHub.

| Si tu veux comprendre ou modifier… | Commence ici |
| --- | --- |
| La page, le thème et les styles | [HTML](your_own_melody.html#L198-L227) et [CSS](your_own_melody.html#L15-L195) |
| Les questions, leurs choix et les méthodes disponibles | [Tableaux de données et catalogue des méthodes](your_own_melody.html#L230-L271) |
| Ce qui se passe après un clic et avant l’étape suivante | [Événements du formulaire](your_own_melody.html#L554-L589) et [validation](your_own_melody.html#L616-L634) |
| Les règles qui font apparaître une suggestion | [scores() et recommander()](your_own_melody.html#L635-L660) |
| Les notes affichées et le son | [Calcul des notes](your_own_melody.html#L367-L389) et [dessin de la portée](your_own_melody.html#L391-L416) |
| Les consignes communes et celles liées aux méthodes | [prompt()](your_own_melody.html#L662-L747) et [champ a des méthodes](your_own_melody.html#L254-L271) |

Les deux captures de la démo se trouvent dans [`docs/images/`](docs/images/).

## Lancer le prototype en local

Télécharge ou clone le dépôt et ouvre [`your_own_melody.html`](your_own_melody.html) dans un navigateur. Pour tester aussi le presse-papiers, tu peux ouvrir le fichier avec **Live Server** dans VS Code ou démarrer un serveur dans le dossier du projet.

```sh
python3 -m http.server 8000
```

Sous Windows, tu peux lancer `py -m http.server 8000` si Python est installé. Avec les deux commandes, ouvre ensuite [la page locale](http://localhost:8000/your_own_melody.html).

Pour refaire le cas de la capture, sélectionne **Bachelor, 1re année**, **Mathématiques**, le chapitre **Intégration**, l’objectif **Comprendre les notions** et **40 minutes**. Indique que tu révises **un peu sur plusieurs jours**, que tu **fais des exercices et regardes tes erreurs** et que tu **as du mal à appliquer**. Choisis ensuite le parcours direct et **Me poser des questions**. Le texte reprend le cours et la durée, prévoit de passer rapidement aux exercices et demande à l’assistant d’attendre tes réponses avant de corriger.

## Crédits

**Équipe Your Own Melody** — Lupe Bosshard, Blertina Kurteshi, Pablo Facundo Maiz Calle, Neroshenan Selva, Renata Manzato et Nadine Panizza.
