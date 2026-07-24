Le workflow de déploiement publie automatiquement le site sur GitHub Pages quand du contenu web est modifié.

### Déclenchement

Le workflow se lance quand :

1. Un push est fait sur la branche main.
2. Le push contient des changements dans le dossier `web`.
3. Le push contient des changements dans le fichier du workflow de déploiement.

### Ce que fait le workflow

1. Construit le site avec Node 24.
2. Installe les dépendances avec npm ci.
3. Exécute le build du site.
4. Téléverse le dossier build comme artéfact GitHub Pages.
5. Déploie cet artéfact sur GitHub Pages.

## Configuration à faire dans l’interface GitHub

Ces étapes sont importantes, surtout quand le dépôt est un fork.

### 1) Activer GitHub Pages via Actions

1. Ouvrir Settings du dépôt.
2. Aller dans Pages.
3. Dans Build and deployment, choisir Source = GitHub Actions.
4. Enregistrer.

### 2) Activer l’exécution des workflows (cas fork très fréquent)

1. Ouvrir l’onglet Actions du dépôt.
2. Cliquer sur le bouton d’activation des workflows (ex: Enable workflows).
3. Si GitHub affiche un message de sécurité pour les forks, confirmer l’activation.

### 3) Vérifier les permissions Actions

1. Ouvrir Settings.
2. Aller dans Actions, puis General.
3. Vérifier que les workflows sont autorisés.
4. Conserver les permissions par défaut du GITHUB_TOKEN si vous n’avez pas de contrainte spéciale.
5. Ne pas bloquer les permissions pages: write et id-token: write dans les jobs, car elles sont requises pour le déploiement Pages.

### 4) Premier lancement

1. Faire un commit dans web puis push sur main.
2. Aller dans Actions et ouvrir le run de déploiement.
3. Vérifier que le job Build est vert puis Deploy est vert.
4. Ouvrir ensuite la section Environments, environnement github-pages, pour voir l’URL publiée.

## URL de votre site web

Format habituel :
[https://info.cegepmontpetit.ca/NOM_DE_VOTRE_REPO/](https://info.cegepmontpetit.ca/depinfo-gabarit/)

## Points d’attention (fork)

1. Sur un fork, les workflows peuvent être désactivés par défaut.
2. Tant que l’activation n’est pas faite dans Actions, rien ne se déploie.
3. Si Pages n’est pas réglé sur GitHub Actions, le workflow peut réussir partiellement sans publication visible.
4. Un nouveau push dans web est parfois nécessaire après activation pour déclencher un premier déploiement propre.
