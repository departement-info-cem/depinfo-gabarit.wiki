Le workflow de déploiement publie automatiquement le site web sur GitHub Pages à chaque mise à jour pertinente.

## Déclenchement

Le workflow se lance quand :

1. Un push est fait sur la branche main.
2. Le push modifie soit le dossier `web` qui est à la racine du projet, soit le fichier du workflow de déploiement.

## Fonctionnement

1. Le job Build récupère le code et installe Node.js 24 avec cache npm.
2. Il exécute npm ci dans web.
3. Il exécute npm run build dans web.
4. Il corrige les permissions des fichiers générés dans web/build.
5. Il téléverse web/build comme artéfact Pages.
6. Le job Deploy récupère cet artéfact et le publie sur GitHub Pages.

## URL du site déployé

Après un déploiement réussi, l’URL publique est exposée par GitHub dans la sortie page_url du job de déploiement.

Pour les sites webs qui ont été forkés à partir de ce repo, sur le GitHub du département, l’URL finale est généralement : [https://info.cegepmontpetit.ca/NOM_DE_VOTRE_REPO/](https://info.cegepmontpetit.ca/depinfo-gabarit/)

## Notes utiles

- Le workflow annule les exécutions précédentes en cours sur la même branche (concurrency), ce qui évite les déploiements en double.
- Le site n’est redéployé que si web ou le workflow de déploiement changent.