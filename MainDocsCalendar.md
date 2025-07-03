Créé pour générer un calendrier des cours. La composante mais se fit sur des attributs définis dans [`sidebars.js`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js).

## Fonctionnement

Les dates du calendrier sont définis dans la propriété `customProps >` [`calendrier`](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js#L11) de chaque cours dans la sidebar.

ll faut fournir une liste de clés - valeurs où la clé est la nom de l'enseignant, et la valeur la date où le cours aura lieu. Les dates doivent être au format `YYYY-MM-DD`.

## Attributs

### professorName

Spécifier le calendrier pour le professeur spécifié. Le nom spécifié doit être un match exact avec la clé qui est définit dans le cours dans [sidebars.js](https://github.com/departement-info-cem/depinfo-gabarit/blob/main/web/sidebars.js#L12)

## Exemple d'utilisation

```jsx
<MainDocsCalendar professorName="Prof 1" />
```

## Démonstration

![Démonstration](https://github.com/user-attachments/assets/dcd0bf8e-85f2-4d2d-9d38-cd0f402320a1)
