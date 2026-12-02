# Your Own Melody

*Apprends à ton rythme.*

**Your Own Melody** aide à préparer une séance de révision avec un assistant IA. L’étudiant décrit son cours, son objectif et sa façon de travailler, puis choisit les méthodes qu’il veut essayer. Le site compose une mélodie à partir de ses choix et assemble une consigne à copier dans l’assistant de son choix.

Prototype collectif développé par l’**équipe 1** pendant **hackademIA 2026**, dans le cadre du cours **Open Science** à l’**Université de Genève**.

[Essayer le prototype en ligne](https://your-own-melody.jauntyhatch2.chatgpt.site/) · [Lire la documentation technique](docs/architecture.md)

## Le parcours en images

### Répondre au questionnaire

![Accueil de Your Own Melody avec une portée musicale et le choix du niveau d’études](docs/images/questionnaire.jpg)

Le niveau d’études, la matière, l’objectif et le temps disponible cadrent la séance. L’étudiant peut ensuite sélectionner ses méthodes directement ou répondre à huit questions pour obtenir des suggestions modifiables.

### Récupérer la consigne

![Extrait d’un prompt de révision sur l’intégration, avec les neuf raccourcis vers les assistants IA](docs/images/prompt.jpg)

La consigne indique à l’assistant le sujet, les méthodes choisies et la façon d’organiser la séance. L’exemple ci-dessus concerne une révision de 40 minutes sur l’intégration.

## Essayer en local

1. Télécharge ou clone le dépôt.
2. Ouvre [`your_own_melody.html`](your_own_melody.html) dans un navigateur pour essayer le questionnaire et générer une consigne.
3. Pour tester la copie automatique du prompt, lance un serveur local depuis la racine du dépôt.

```sh
python3 -m http.server 8000
```

Ouvre ensuite [la page locale](http://localhost:8000/your_own_melody.html). Si l’écriture dans le presse-papiers est refusée par le navigateur, sélectionne et copie manuellement le texte affiché. [Documentation de l’API Clipboard](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard/writeText)

## Structure du dépôt

| Chemin | Contenu |
| --- | --- |
| [`your_own_melody.html`](your_own_melody.html) | Prototype autonome avec l’interface HTML, les styles CSS et la logique JavaScript. |
| [`docs/architecture.md`](docs/architecture.md) | Guide de lecture du code, règles de recommandation, synthèse sonore, construction du prompt et scénarios de vérification. |
| [`docs/images/`](docs/images/) | Captures du prototype publié. |

## Fonctionnement et limites

Le prompt est assemblé dans le navigateur. L’étudiant choisit ensuite ce qu’il colle ou joint dans l’assistant externe. Les recommandations servent à explorer des méthodes de révision. Leur calcul repose sur les réponses du questionnaire et sur des règles explicites.

La [documentation technique](docs/architecture.md) décrit où modifier une question, une méthode de révision ou un passage du prompt. Elle permet de retrouver la logique du prototype et de documenter une personnalisation.

## Crédits

**Équipe Your Own Melody** — Lupe Bosshard, Blertina Kurteshi, Pablo Facundo Maiz Calle, Neroshenan Selva, Renata Manzato et Nadine Panizza.
