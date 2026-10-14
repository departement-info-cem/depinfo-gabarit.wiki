Ce composant permet d'animer un quiz en direct en classe (façon Kahoot / Wooclap) ou de laisser les étudiant·e·s le refaire seul·e·s pour réviser.

Aucun serveur à déployer : la communication se fait directement entre le navigateur de l'enseignant·e et ceux des étudiant·e·s (pair-à-pair avec [PeerJS](https://peerjs.com/)). Ça fonctionne donc tel quel avec GitHub Pages.

## Paramètres

| Paramètre | Valeur par défaut | Description |
| --- | --- | --- |
| `file` | _(aucun)_ | Chemin vers le fichier de questions dans `static/` (ex. `"/quiz/2.1-base.md"`). Fichier markdown (recommandé) ou JSON, selon l'extension. |
| `peerOptions` | _(aucun)_ | Options PeerJS avancées (serveur TURN, serveur de courtage). Voir le [README du plugin](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/plugins/quiz/README.md). |

## Exemple d'utilisation

1. Déposer le fichier de questions dans `web/static/quiz/`, par exemple `web/static/quiz/2.1-base.md`.
2. Ajouter le composant dans la page de la rencontre :

```mdx
## Quiz

<Quiz file="/quiz/2.1-base.md" />
```

## Écrire un quiz

Un quiz s'écrit dans un fichier markdown. L'aperçu markdown de VS Code montre le quiz à peu près comme il sera affiché.

````md
---
titre: Quiz - Les notions de base
duree: 15
---

## Quelle sera la valeur de la variable resultat à la fin ?

```csharp
int nbre1 = 23;
int nbre2 = 7;
int resultat = nbre1 % nbre2;
```

- [ ] 1
- [x] 2
- [ ] 3
- [ ] 4

## Comment écrit-on un commentaire sur une seule ligne en C# ?

<!-- duree: 10 -->

- [x] `// Ceci est un commentaire`
- [ ] `/* Ceci est un commentaire */`
- [ ] Ceci est un commentaire

## Laquelle de ces boucles affiche les nombres de 0 à 4 ?

<!-- duree: 30 -->

- [x] Celle-ci :

  ```csharp
  for (int i = 0; i < 5; i++)
  {
      Console.WriteLine(i);
  }
  ```

- [ ] Celle-là :

  ```csharp
  for (int i = 1; i <= 5; i++)
  {
      Console.WriteLine(i);
  }
  ```
````

| Élément | Rôle |
| --- | --- |
| En-tête `---` … `---` | `titre` du quiz et `duree` par défaut de chaque question, en secondes (20 si absente). Les deux sont optionnels. |
| `## …` | Commence une nouvelle question. Tout ce qui suit jusqu'aux choix (texte, blocs de code, listes…) fait partie de l'énoncé. |
| `- [ ]` | Un mauvais choix. |
| `- [x]` | **La** bonne réponse : exactement une par question, avec au moins deux choix. |
| `<!-- duree: 30 -->` | Change la durée d'une seule question. Invisible dans l'aperçu markdown. |

Quelques précisions :

- Un choix peut contenir du `code en ligne`, ou un bloc de code **indenté de deux espaces** sous le choix.
- Les `##` et `- [ ]` à l'intérieur d'un bloc de code ne sont pas interprétés.
- En cas d'erreur dans le fichier (aucune bonne réponse cochée, texte non indenté après les choix, etc.), le mode enseignant affiche un message avec le numéro de la question et de la ligne en cause.

Les anciens quiz en JSON fonctionnent toujours. Le format est décrit dans le [README du plugin](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/plugins/quiz/README.md), mais le markdown est beaucoup plus simple dès qu'il y a du code.

## Les trois modes

En ouvrant la page, on choisit un mode.

### Mode enseignant

1. Le quiz se charge et un code à 5 chiffres s'affiche (ex. `48213`) : le projeter en classe.
2. La liste des participant·e·s se remplit au fur et à mesure. Cliquer sur « Démarrer le quiz » quand tout le monde est là.
3. Pour chaque question : le nombre de réponses reçues s'affiche ; « Révéler la réponse » montre la bonne réponse, le nombre de personnes ayant choisi chaque choix et le classement.
4. « Question suivante » (placé au-dessus du classement) passe à la suite, jusqu'au résultat final.

⚠️ La partie ne dure que le temps où l'onglet de l'enseignant·e reste ouvert : le fermer ou le rafraîchir met fin à la session pour tout le monde.

**Retirer un·e participant·e** (ex. pseudonyme inapproprié) : le bouton `✕` à côté de son nom l'exclut de la partie et bloque ce pseudonyme. La personne peut revenir avec un autre pseudonyme. Le bouton `↺` lève le blocage.

### Mode étudiant

On entre le code affiché par l'enseignant·e et un pseudonyme. On peut rejoindre une partie déjà commencée : on arrive directement sur la question en cours, avec le temps qu'il reste, et on commence avec 0 point.

Une bonne réponse rapporte entre 500 et 1000 points selon la rapidité ; une mauvaise réponse ou une absence de réponse n'en rapporte aucun.

### Mode solo

Pour réviser seul·e, à son rythme : pas de code, pas de connexion, pas de chronomètre. Après chaque réponse, la bonne réponse s'affiche aussitôt. À la fin, on peut réessayer seulement les questions ratées ou recommencer tout le quiz.

## Problèmes de connexion

- **« Création de la session… » prend du temps** : la première connexion au service PeerJS peut prendre jusqu'à une dizaine de secondes. Au-delà, un message d'erreur s'affiche avec un bouton pour réessayer.
- **« Impossible d'établir une connexion directe avec l'enseignant·e »** : les deux navigateurs n'ont pas trouvé de chemin réseau direct pour se parler.
  - Sur Mac, vérifier que le navigateur a accès au réseau local : Réglages Système → Confidentialité et sécurité → Réseau local, puis relancer le navigateur. C'est souvent le cas de Firefox quand Chrome fonctionne.
  - Essayer un autre navigateur ou un autre réseau.
  - Certains réseaux très restrictifs bloquent toute connexion directe. Il faut alors un serveur relais (TURN), voir le [README du plugin](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/plugins/quiz/README.md).
