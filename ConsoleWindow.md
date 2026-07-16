Ce composant simule une fenêtre de terminal.

## Paramètres

| Paramètre | Valeur par défaut | Description |
| --- | --- | --- |
| `children` | _(aucun)_ | Contenu du terminal en mode bloc. |
| `text` | _(aucun)_ | Texte brut à afficher. Si `text` est fourni, il est prioritaire sur `children`. |
| `title` | _(aucun)_ | Texte de la barre de titre. Si absent, aucune barre n'est affichée. |
| `noCopy` | _(aucun)_ | Mettre `"true"` pour désactiver la sélection du texte. |
| `backgroundColor` | `#000` | Couleur d'arrière-plan du terminal. |
| `foregroundColor` | `#fff` | Couleur du texte du terminal. |
| `titleBackgroundColor` | `#121212` | Couleur d'arrière-plan de la barre de titre. |
| `titleForegroundColor` | `#f0f0f0` | Couleur du texte de la barre de titre. |
| `language` | _(aucun)_ | Active la coloration syntaxique Prism quand spécifié. |

## Exemples d'utilisation

### Terminal simple

````jsx
<ConsoleWindow>
{`
PS C:\\Users\\vince> Set-Location -Path $env:APPDATA
PS C:\\Users\\vince\\AppData\\Roaming>
`}
</ConsoleWindow>
````

### Avec barre de titre

````jsx
<ConsoleWindow title="PowerShell" language="powershell">
{`
PS C:\\Users\\vince> Set-Location -Path $env:APPDATA
PS C:\\Users\\vince\\AppData\\Roaming>
`}
</ConsoleWindow>
````

### Avec texte brut et verrouillage de copie

```jsx
<ConsoleWindow
    title="Windows PowerShell"
    text={"PS C:\\Users\\vince> Get-ChildItem"}
    noCopy="true"
    backgroundColor="#012456"
    titleBackgroundColor="#a0a0ff"
    titleForegroundColor="#000000"
/>
```
