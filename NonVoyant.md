Composant utilitaire d'accessibilité pour insérer du texte réservé aux lecteurs d'écran.

## Fonctionnement

Le contenu est rendu dans un élément visuellement caché, mais toujours présent pour les technologies d'assistance.

Ce composant est utile pour:

- ajouter du contexte aux icônes;
- decrire une action sans surcharger l'interface visuelle;
- fournir un texte alternatif supplementaire dans des mises en page complexes.

## Parametres

### `children`

Texte ou contenu React à exposer uniquement aux lecteurs d'écran.

## Exemple d'utilisation

```mdx
<button>
  <span aria-hidden="true">🖨️</span>
  <NonVoyant>Imprimer l'horaire</NonVoyant>
</button>
```