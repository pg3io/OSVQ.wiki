# Description
Pour déclarer les paramètres de base de votre application.

# Liste de paramètres

| Paramètre | Type | Nécessaire | Détails |
| --------- | ---- | ---------- | ------- |
| title | *string* | oui | Titre du site |
| subtitle | *string* | oui | Sous-titre du site |
| idCalendar | *string* | oui | ID de votre agenda Google |
| googleAnalytics | *string* | non | ID de votre tag Google Analytics. |
| valideTags | *list* | oui | Liste de tags que vous acceptez. |


# Exemple

```yaml
title: OSVQ
subtitle: "I'm baby prism edison bulb you probably haven't heard of them, blue bottle YOLO messenger bag kogi swag."
idCalendar: 'xxxxxxxxxxxxxxxxxxxxxxxxxx@group.calendar.google.com'
googleAnalytics: 'UA-xxxxxxxxx-x'
valideTags: 
    - afterwork
    - petitdej
    - networking
    - tech
    - formation
    - workshop
    - socialmedia
    - entrepreneuriat
```