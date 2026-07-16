Créé pour générer un calendrier mensuel des cours. La composante se base sur des attributs définis dans [`sidebars.js`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js).

## Fonctionnement

Les dates du calendrier sont définies dans la propriété `customProps > calendrier` de chaque cours dans la sidebar.

Le format attendu est:

```js
calendrier: {
	"Prof 1": [
		{ "1010": "2025-06-09" }
	],
	"Prof 2": [
		{ "1020": "2025-06-09" },
		{ "1030": "2025-06-09" }
	]
}
```

Chaque professeur pointe vers une liste d'objets `{ "groupe": "YYYY-MM-DD" }`.

## Attributs

### professorName

Spécifier le calendrier du professeur ciblé. Le nom doit correspondre exactement à une clé définie dans `customProps.calendrier`.

## Exemple d'utilisation

```jsx
<MainDocsCalendar professorName="Prof 1" />
```

## Démonstration

![Démonstration](https://github.com/user-attachments/assets/dcd0bf8e-85f2-4d2d-9d38-cd0f402320a1)
