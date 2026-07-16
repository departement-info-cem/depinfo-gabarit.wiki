Créé pour générer une grille de cours. La composante ne prend aucun paramètre, mais se base sur des attributs définis dans [`sidebars.js`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js) et dans l'en-tête des documents.

## Fonctionnement 

La composante MainDocsGrid se base sur [`sidebars.js`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js) pour générer son contenu. Il y aura donc autant de cases qu'il y aura d'éléments dans `docs`.

### Titre

Le titre d'un bloc peut être défini de 2 façons :

- Avec l'attribut [`title`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/docs/01-cours/01-rencontre1.1.md?plain=1#L2) dans le haut du document.
- Si l'attribut n'est pas défini dans le haut du document, l'attribut `label` de l'élément sidebar est utilisé.

### Description (Optionnel)

Attribut [`description`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/docs/01-cours/01-rencontre1.1.md?plain=1#L3) dans le haut du document. Si l'attribut n'est pas défini, il n'y aura simplement pas de description affichée dans le bloc.

### Avancement (Optionnel)

C'est possible de définir un sous-titre dans le bas de chaque case via `customProps.avancementLabel`.

Exemple:

```js
customProps: {
	avancementLabel: "TP2"
}
```

### Pourcentage d'avancement (Optionnel)

Permet d'afficher une barre de progression en lien avec l'avancement via `customProps.avancement`. La valeur doit être entre 0 (0%) et 1 (100%).

Exemple:

```js
customProps: {
	avancement: 0.4
}
```

### Calendrier

Au survol d'un élément, les dates des cours s'affichent selon `customProps.calendrier`.

Le format attendu est:

```js
customProps: {
	calendrier: {
		"Prof 1": [{ "1010": "2025-06-09" }],
		"Prof 2": [{ "1020": "2025-06-09" }, { "1030": "2025-06-09" }]
	}
}
```

Chaque professeur contient une liste de paires groupe/date.

### Tooltip (Optionnel)

`customProps.tooltip` permet de contrôler l'affichage de l'infobulle:

- `"visible"` (défaut)
- `"cache"` (masqué)

### Couleur d'arrière plan

C'est possible de définir des couleurs d'arrière-plan en fournissant le champ `className` dans la sidebar. Les styles fournis ciblent notamment les valeurs contenant `tp` et `examen`.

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
 