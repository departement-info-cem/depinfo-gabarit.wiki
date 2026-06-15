Ce composant simule une fenêtre de console (terminal).

## Fonctionnement

Affiche un bloc de code formatté pour qu'il ressemble à une fenêtre de terminal. Contrairement au bloc de code, les couleurs du texte et de l'arrière-plan demeurent les mêmes peu importe que le thème soit clair ou sombre. On peut personnaliser l'affichage avec ces paramètres:

| Paramètre | Valeur par défaut | Description |
| --- | --- | --- |
| `title` | _(aucun)_ | Texte de la barre de titre (aucune barre de titre si non spécifié) |
| `noCopy` | `false` | Interdit la sélection de texte |
| `backgroundColor` | `#000000` | Spécifie la couleur d'arrière-plan du terminal |
| `foregroundColor` | `#ffffff` | Spécifie la couleur du texte dans le terminal |
| `titleBackgroundColor` | `#121212` | Spécifie la couleur d'arrière-plan de la barre de titre |
| `titleForegroundColor` | `#f0f0f0` | Spécifie la couleur du texte dans la barre de titre |
| `language` | _(aucun)_ | Si spécifié, active la colorisation de syntaxe |


## Exemple d'utilisation

Voici quelques exemples d'utilisation:

### Terminal simple

````jsx
<ConsoleWindow>
```
C:\Users\vince>cd %appdata%

C:\Users\vince\AppData\Roaming>
```
</ConsoleWindow>
````

![Démonstration (simple)](https://github.com/user-attachments/assets/1d28896a-2bae-4fff-8b75-9aab35fca50b)


### Avec barre de titre

````jsx
<ConsoleWindow title="PowerShell">
```
PS C:\Users\vince> Set-Location -Path $env:APPDATA
PS C:\Users\vince\AppData\Roaming>
```
</ConsoleWindow>
````

![Démonstration (titre)](https://github.com/user-attachments/assets/4ab880dd-29d7-41eb-8832-c1ded79c9ff7)


### Autres personnalisations

````jsx
<ConsoleWindow 
    title="Windows PowerShell"
    backgroundColor="#012456"
    foregroundColor="#ffffff"
    titleBackgroundColor="#a0a0ff"
    titleForegroundColor="#000000"
    language="powershell"
    noCopy="true">
```
PS C:\Users\vince> Set-Location -Path $env:APPDATA
PS C:\Users\vince\AppData\Roaming>
```
</ConsoleWindow>
````

![Démonstration (personnalisé)](https://github.com/user-attachments/assets/95ee6ce4-4e7c-4620-91a1-efb02c79f0da)
