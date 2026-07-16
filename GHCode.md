Afficher le contenu d'un fichier de code source qui est hébergé sur Github.

## Paramètres

### `user` (Optionnel) (Valeur par défaut = `departement-info-cem`)

Utilisateur Github sous lequel le code est hébergé.

### `repo`

Nom du repo sous lequel le code est hébergé.

### `filePath`

Chemin sur le repo vers le fichier à afficher.

### `language` (Optionnel)

Language à prendre en compte pour l'affichage du code.

Ce paramètre est optionnel puisque par défaut le language en inféré selon l'extension du fichier à afficher. Par exemple, on est capable de déduire que `Bonjour.cs` est en C# en raison de l'extension `.cs`.

### startLine (Optionnel) (Valeur par défaut = `0`)

Ligne à partir de laquelle on commence à afficher le contenu du fichier.

### endLine (Optionnel)

Ligne à partir de laquelle cesse d'afficher le contenu du fichier.

Si ce paramètre n'est pas spécifié, on affiche le contenu du fichier jusqu'à la fin.

### showLineNumber (Optionnel) (Valeur par défaut = `false`)

Afficher le numéro de chaque ligne dans le rendu du fichier.

### readonly (Optionnel) (Valeur par défaut = `false`)

Affiche le bloc dans un mode lecture seule (classe CSS dédiée).

### branch (Optionnel) (Valeur par défaut = `main`)

Branche git sur laquelle le code se trouve.

### ignore (Optionnel)

Ensemble de lignes à ignorer lors du rendu. Une synthaxe très spécifique doit être respectée.

Tout les exemples donnés ici peuvent être combinés ensemble.

#### Ignorer un ensemble de lignes

Ex : Ignorer les lignes 4 à 12 :

`4-12`

#### Ignorer plusieurs ensembles de lignes.

Ex : Ignorer les lignes 20 à 29 et 34 à 45 :

`20-29,34-45`

#### Remplacer un ensemble de lignes par un bout de texte :

Ex : Ignorer les lignes 14 à 34, et les remplacer par la chaîne de caractères "  // Reste du code ici..." :

`14-34-  // Reste du code ici...`

#### Remplacer un ensemble de lignes, en ne commençant / terminant pas à au début de chaque lignes

Ex : Ignorer de la ligne 78 à la colonne 12 jusqu'à la ligne 101 à la colonne 78.

`78:12-101:78`

## Exemples d'usage

Afficher les lignes 10 à 29 du fichier `code/RecetteRecyclerViewString/app/src/main/java/org/depinfo/recetterecyclerview/adapter/MonAdapter.kt` qui est dans le repo `3N5-Prog3`, de l'utilisateur `departement-info-cem`, tout en ignorant les lignes 10 à partir de la colonne 17 jusqu'à la ligne 10 colonne 90, et les lignes 19 à 28. 

```mdx
<GHCode
  repo="3N5-Prog3"
  filePath="code/RecetteRecyclerViewString/app/src/main/java/org/depinfo/recetterecyclerview/adapter/MonAdapter.kt"
  ignore="10:17-10:90,19-28"
  startLine={10}
  endLine={29}
  showLineNumber={true}
  readonly={true}
/>
```

<img width="1082" alt="Capture d’écran, le 2024-06-06 à 17 38 26" src="https://github.com/departement-info-cem/depinfo-gabarit/assets/19349898/524b0325-8c80-4eb9-81fe-3378279071f1">

