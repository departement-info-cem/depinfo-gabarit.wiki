Tabulation de différents éléments. Ressemble aux [Tabs](https://docusaurus.io/docs/markdown-features/tabs) qui sont fournis avec [Docusaurus](https://docusaurus.io/).

## Paramètres

### tabs

Tableau des tab qui sont disponibles. Chaque tab doit fournir les attributs suivants :

#### id

Id unique de la tab. Peut être réutilisé dans [defaultTabId](#defaultTabId).

#### label

Nom d'affichage de la tab.

#### icon (Optionnel)

Icône s'affichant avec le label.

#### component

Contenu de la tab. 

### defaultTabId

Id de la tab qui sera ouverte par défaut lors de la navigation initiale sur le site.

## Exemples d'utilisation

```jsx
<DocsViewer
    tabs={[
    {
        id: "tab1",
        label: "Tab 1",
        icon: "📋",
        component: <div>Première tab</div>,
    }, 
    {
        id: "tab2",
        label: "Tab 2",
        icon: "🔥",
        component: <div>Deuxième tab</div>, 
    },
    {
        id: "tab3",
        label: "Tab 3", 
        icon: "📅",
        component: <div>Troisième tab</div>, 
    },
    ]}
    defaultTabId="tab2"
/>

```