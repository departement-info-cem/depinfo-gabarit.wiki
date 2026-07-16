Ce composant permet à un professeur d'insérer son horaire hebdomadaire sur un site de cours.

## Fonctionnement

Ce composant construit un horaire à partir d'un fichier JSON (`dataUrl`) ou directement à partir d'un objet (`data`).

Il est recommandé de sauvegarder les fichiers JSON d'horaire dans `web/static/`.

Un bouton Imprimer est disponible pour produire une version imprimable de l'horaire.

## Paramètres

### `title` (Optionnel)

Titre affiché au-dessus de l'horaire.

### `dataUrl` (Optionnel)

Chemin ou URL vers le JSON de l'horaire. Exemple: `"/horaire_profx.json"`.

### `data` (Optionnel)

Objet JavaScript contenant l'horaire. Si `data` est fourni, il est prioritaire sur `dataUrl`.

## Exemple d'utilisation

Pour insérer l'horaire avec un fichier statique:

```html
<WeeklySchedule title="Horaire de Professeur X" dataUrl="/horaire_profx.json" />
```

Vous pouvez aussi passer les données directement:

```jsx
<WeeklySchedule
  title="Horaire local"
  data={{
    startHour: "08:00",
    endHour: "12:00",
    days: ["lundi", "mardi"],
    events: [
      {
        day: "lundi",
        start: "08:30",
        end: "10:00",
        title: "Cours 1"
      }
    ]
  }}
/>
```

## Exemple de fichier JSON

```json
{
  "name": "Paul Meilleur",
  "startHour": "08:00",
  "endHour": "18:00",
  "slotMinutes": 60,
  "days": ["lundi", "mardi", "mercredi", "jeudi", "vendredi"],
  "categories": {
    "blue": {
      "backgroundColor": "#dbeafe",
      "textColor": "#1e3a8a",
      "darkBackgroundColor": "#1e3a8a",
      "darkTextColor": "#dbeafe"
    },
    "yellow": {
      "backgroundColor": "#fef3c7",
      "textColor": "#78350f",
      "darkBackgroundColor": "#7c5e00",
      "darkTextColor": "#fff4cc"
    },
    "green": {
      "backgroundColor": "#dcfce7",
      "textColor": "#14532d",
      "darkBackgroundColor": "#14532d",
      "darkTextColor": "#dcfce7"
    },
    "red": {
      "backgroundColor": "#fce7f3",
      "textColor": "#831843",
      "darkBackgroundColor": "#831843",
      "darkTextColor": "#fce7f3"
    },
    "purple": {
      "backgroundColor": "#ede9fe",
      "textColor": "#5b21b6",
      "darkBackgroundColor": "#5b21b6",
      "darkTextColor": "#ede9fe"
    },
    "orange": {
      "backgroundColor": "#ffedd5",
      "textColor": "#9a3412",
      "darkBackgroundColor": "#9a3412",
      "darkTextColor": "#ffedd5"
    },
    "gray": {
      "backgroundColor": "#f3f4f6",
      "textColor": "#374151",
      "darkBackgroundColor": "#374151",
      "darkTextColor": "#f3f4f6"
    }
  },
  "events": [
    {
      "id": "1a6-1010-t",
      "day": "mardi",
      "start": "12:10",
      "end": "15:00",
      "title": "Programmation INTERCAL",
      "courseCode": "420-1A6-EM",
      "courseGroup": "1010",
      "room": "D0602",
      "category": "blue"
    },
    {
      "id": "1a6-1020-t",
      "day": "mardi",
      "start": "15:10",
      "end": "18:00",
      "title": "Programmation INTERCAL",
      "courseCode": "420-1A6-EM",
      "courseGroup": "1020",
      "room": "D0602",
      "category": "blue"
    },
    {
      "id": "1a6-1010-0",
      "day": "jeudi",
      "start": "8:10",
      "end": "11:00",
      "title": "Programmation INTERCAL",
      "courseCode": "420-1A6-EM",
      "courseGroup": "1010",
      "room": "D0602",
      "category": "blue"
    },
    {
      "id": "1a6-1020-l",
      "day": "jeudi",
      "start": "12:10",
      "end": "15:00",
      "title": "Programmation INTERCAL",
      "courseCode": "420-1A6-EM",
      "courseGroup": "1020",
      "room": "D0602",
      "category": "blue"
    },
    {
      "id": "3z4-1010-t",
      "day": "lundi",
      "start": "15:10",
      "end": "17:00",
      "title": "Introduction à TempleOS",
      "courseCode": "420-3Z4-EM",
      "courseGroup": "1010",
      "room": "D0704",
      "category": "yellow"
    },
    {
      "id": "3z4-1020-t",
      "day": "lundi",
      "start": "13:10",
      "end": "15:00",
      "title": "Introduction à TempleOS",
      "courseCode": "420-3Z4-EM",
      "courseGroup": "1020",
      "room": "D0704",
      "category": "yellow"
    },
    {
      "id": "3z4-1010-l",
      "day": "mercredi",
      "start": "8:10",
      "end": "10:00",
      "title": "Introduction à TempleOS",
      "courseCode": "420-3Z4-EM",
      "courseGroup": "1010",
      "room": "D0704",
      "category": "yellow"
    },
    {
      "id": "3z4-1020-l",
      "day": "mercredi",
      "start": "10:10",
      "end": "12:00",
      "title": "Introduction à TempleOS",
      "courseCode": "420-3Z4-EM",
      "courseGroup": "1020",
      "room": "D0704",
      "category": "yellow"
    },
    {
      "id": "dispo-cai-1",
      "day": "lundi",
      "start": "10:10",
      "end": "12:00",
      "title": "Centre d'aide en informatique",
      "room": "D0008",
      "category": "green"
    },
    {
      "id": "dispo-bur-1",
      "day": "mardi",
      "start": "10:10",
      "end": "11:00",
      "title": "Disponibilité à mon bureau",
      "room": "E210",
      "category": "green"
    },
    {
      "id": "dispo-bur-2",
      "day": "jeudi",
      "start": "17:10",
      "end": "18:00",
      "title": "Disponibilité à mon bureau",
      "room": "E210",
      "category": "green"
    },
    {
      "id": "reunion-dep",
      "day": "mercredi",
      "start": "12:30",
      "end": "14:00",
      "title": "Réunion départementale",
      "category": "gray"
    }
  ]
}
```

## Démonstration

![Démonstration (clair)](https://github.com/user-attachments/assets/2c91c030-f5ba-45a3-93f7-fb969cd1a458)

![Démonstration (sombre)](https://github.com/user-attachments/assets/0e7238e8-60f7-4650-9d2f-db70dab5ac5b)