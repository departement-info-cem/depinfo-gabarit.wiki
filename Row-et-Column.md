Une `Column` permet de séparer une partie d'une page en plusieurs parties.

Les `Column` doivent toujours être définies dans des `Row`.

En arrière, c'est la grille de [Bootstrap](https://getbootstrap.com/docs/5.3/layout/css-grid/) qui est utilisée.

## Paramètres d'un `Row`

Aucuns

## Paramètres d'une `Column`

### `size` (optionnel)

Taille de la colonne sur 12.

- La taille doit absolument être entre 1 et 12.
- La valeur doit être numérique (ex: `size={3}`).
- Par défaut, toutes les colonnes se partagent l'espace disponible.

### `vCenter` (optionnel)

- Centre verticalement le contenu de la colonne (`vCenter` ou `vCenter={true}`).

## Exemples d'usage

### Usage simple

```mdx
<Row>

<Column size={3}>

:::danger Contenu de la première colonne.

Elle prend le 3/12ième de l'espace.

:::

</Column>
<Column size={4} vCenter>

:::tip Contenu de la 2ième colonne.

Elle prend le 4/12ième de l'espace. Sera aussi centré verticalement.

:::

</Column>
<Column>

:::info Contenu de la 3ième colonne.

Elle prend le reste de l'espace disponible, soit le 5/12ième de l'espace.

:::

</Column>
</Row>
```

![image](https://github.com/departement-info-cem/depinfo-gabarit/assets/19349898/df2ac87d-a91b-4bfb-991c-c0e86eac2e83)

### Emboîter

Il possible d'emboîter des `Row` dans des `Column`.

```mdx
<Row>

<Column>

:::danger Première colonne.

:::

</Column>
<Column>

:::tip Deuxième colonne.

  <Row>
    <Column>
      Première colonne emboîtée dans la deuxième.
    </Column>
    <Column>
      Deuxième colonne emboîtée dans la deuxième.
    </Column>
  </Row>

:::

</Column>

</Row>
```

![image](https://github.com/departement-info-cem/depinfo-gabarit/assets/19349898/b15f01d5-2848-4ba6-8ee8-f81ae951b6d0)
