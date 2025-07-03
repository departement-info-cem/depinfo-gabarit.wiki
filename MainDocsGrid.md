Créé pour générer une grille de cours. La composante ne permet aucuns paramètres, mais se fit sur plusieurs attributs définis dans [`sidebars.js`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js) et dans [l'en-tête des documents](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/docs/01-cours/01-rencontre1.1.md?plain=1#L1).

## Fonctionnement 

La composante MainDocsGrid se base sur [`sidebar.js`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js) pour générer son contenu. Il y aura donc autant de case qu'il y aura d'éléments définis dans l'attribut [`docs`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js#L5).

### Titre

Le titre d'un bloc peut être définit de 2 façons :

- Avec l'attribut [`title`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/docs/01-cours/01-rencontre1.1.md?plain=1#L2) dans le haut du document.
- Si l'attribut n'est pas définit dans le haut du document, l'attribut [`label`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js#L8) de l'élément du sidebar est utilis.

### Description (Optionnel)

Attribut [`description`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/docs/01-cours/01-rencontre1.1.md?plain=1#L3) dans le haut du document. Si l'attribut n'est pas défini, il n'y aura simplement pas de description affichée dans le bloc.

### Avancement (Optionnel)

C'est possible de définir un sous-titre dans le bas de chaque cases. L'idée initiale était de spécifier où un étudiant devrait être rendu dans son travail pratique.

Un exemple est disponible [ici](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js#L33).

### Pourcentage d'avancement (Optionnel)

Permet d'afficher une barre de progression en lien avec l'avancement. L'idée initiale était de spécifier où un étudiant devrait être rendu dans son travail pratique. La valeur définie doit être entre 0 (0%) et 1 (100%).

Un exemple est disponible [ici](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js#L34).

### Calendrier

Au survol sur un élément de la liste, les dates où le cours a lieu pour les différents enseignants s'affichent. C'est possible de définir ces dates dans la propriété `customProps >` [`calendrier`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js#L11) du cours dans la sidebar.

ll faut fournir une liste de clés - valeurs où la clé est la nom de l'enseignant, et la valeur la date où le cours aura lieu. Les dates doivent être au format `YYYY-MM-DD`.

### Couleur d'arrière plan

C'est possible de définir des couleurs d'arrière plan pour certain champs en fournissant le champ [`className`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js#L110) dans la sidebar. L'idée initiale était de spécifier les dates importantes dans la session, comme les remises de travaux pratiques et les examens.

Les classes css peuvent être créées dans [`custom.css`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/src/css/custom.css).

Présentement les classes suivantes sont déjà fournies avec le template :

- [examen](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/src/css/custom.css#L41)
- [remise-tp1](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/src/css/custom.css#L46)
- [remise-tp2](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/src/css/custom.css#L56)
- [remise-tp3](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/src/css/custom.css#L66)
- [remise-tp4](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/src/css/custom.css#L76)

## Exemple d'utilisation

```jsx
<MainDocsGrid />
```

Tel que mentionné plus haut, l'utilisation est très simple. Les options sont définies dans `sidebars.js` et dans l'en-tête des documents.

## Démonstration

![Démonstration](https://github.com/user-attachments/assets/ad7472c5-fded-4fce-b418-e44b9727ea3b)
 