Le dossier `papier` contient des fichiers [Typst](https://typst.app/) que l'action GitHub des [archives de projets](Archives) compile en PDF. Les PDF sont attachés à la même Release que les zips du dossier `code`.

## Déclenchement

Le workflow se lance à chaque push sur la branche main qui modifie le dossier `code`, le dossier `papier` ou le fichier `.github/workflows/generer-zips-code.yml`.

## Organisation

Les sous-dossiers sont libres et peuvent être imbriqués. Chaque fichier `.typ` devient un PDF nommé d'après son chemin, avec des tirets à la place des `/` :

| Fichier | PDF publié |
| --- | --- |
| `papier/plan-de-cours.typ` | `plan-de-cours.pdf` |
| `papier/examens/intra/examen-a.typ` | `examens-intra-examen-a.pdf` |

Les fichiers et dossiers dont le nom commence par `_` ou `.` ne sont pas compilés. C'est là qu'on place les gabarits et les modules importés, par exemple `papier/_commun/gabarit.typ`.

## Règles

- Les noms de fichiers et de dossiers contiennent seulement des lettres sans accents, des chiffres, `.`, `-` et `_`. Pas d'espaces.
- Deux fichiers ne peuvent pas produire le même PDF, par exemple `examens/intra/a.typ` et `examens-intra/a.typ`.
- Un fichier qui ne compile pas fait échouer l'action. Aucune Release n'est alors créée, ni pour les PDF ni pour les zips.

Dans ces trois cas, l'onglet Actions indique le fichier fautif.

## Imports

La racine de compilation est le dossier `papier`. Un chemin qui commence par `/` part donc de `papier`, peu importe la profondeur du document :

```typ
#import "/_commun/gabarit.typ": gabarit
```

Les paquets de Typst Universe (`@preview/...`) sont téléchargés automatiquement.

## Polices

Le serveur de GitHub n'a que les polices incluses dans Typst. Pour utiliser une autre police, placez ses fichiers dans `papier/_polices`. Sinon, Typst la remplace par une police par défaut sans faire échouer l'action.

## Compiler localement

L'action utilise Typst 0.15.1. À partir de la racine du dépôt :

```bash
typst compile --root papier --font-path papier/_polices papier/examens/intra/examen-a.typ
```

Le PDF est créé à côté du fichier `.typ`. Git l'ignore grâce à `papier/.gitignore`.

## Lien direct vers la dernière version

https://github.com/OWNER/REPO/releases/latest/download/examens-intra-examen-a.pdf

Si le PDF n'existe pas dans la dernière Release, GitHub retourne une erreur 404.
