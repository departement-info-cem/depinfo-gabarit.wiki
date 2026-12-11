Ce dépôt utilise une action GitHub qui crée et publie automatiquement des archives zip pour chaque sous-dossier présent dans le dossier code.

## Déclenchement

Le workflow se lance quand :

- Un push est fait sur la branche main.
- Le push contient des changements dans le dossier `code` ou `papier`, ou dans le fichier `.github/workflows/generer-zips-code.yml`.

## Fonctionnement

1. Le workflow parcourt chaque sous-dossier direct de code.
2. Il génère un zip par sous-dossier.
3. Le nom de chaque archive suit ce format : code-nom-du-dossier.zip.
4. Il compile aussi en PDF les fichiers Typst du dossier `papier` (voir [Documents PDF](Documents-PDF)).
5. Il crée ensuite une Release GitHub avec un tag de type labs-numero-du-run.
6. Toutes les archives zip et tous les PDF sont attachés à cette Release.

## Exemple

Si un dossier s’appelle mon-projet, le fichier publié sera :

code-mon-projet.zip

## Lien direct vers la dernière version

Pour télécharger toujours la dernière version publiée de ce fichier, utilise ce lien :

https://github.com/OWNER/REPO/releases/latest/download/code-mon-projet.zip

Exemple concret :

https://github.com/departement-info-cem/5N6-mobile-2/releases/latest/download/code-tape_le_lapin.zip

## Notes utiles

- Le nom dans l’URL doit correspondre exactement au nom du zip généré.
- Si le fichier n’existe pas dans la dernière Release, GitHub retourne une erreur 404.
- Ce sont des fichiers de Release (persistants), pas des artifacts temporaires d’exécution de workflow.