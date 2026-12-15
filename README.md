# Lamas — source SideStore

Source unique pour toutes les applis iOS de Lamas : à ajouter une fois dans SideStore :

**https://raw.githubusercontent.com/AmakoYoko/lamas-ios/main/source.json**

`merge.sh` fusionne les sources de chaque appli listées dans `apps.txt` ; GitHub Actions le relance toutes les 30 min (et à chaque changement de `apps.txt`).

**Nouvelle appli** : son dépôt publie sa propre `source.json` (comme `music-ios` ou `courrier-ios`), puis on ajoute son URL dans `apps.txt`.


## hub.json : applis distantes de Lamas Hub

Lamas Hub lit `hub.json` à chaque passage au premier plan : chaque entrée de `apps` ajoute une tuile au hub, sans nouvelle version iOS.

```json
{ "id": "jauge", "nom": "Jauge", "sous_titre": "Budget", "icone": "gauge", "couleur": "#34d399", "couleur2": "#0ea5a4",
  "serveur": "https://jauge.lamas.one", "connexion": "/auth/login", "cookie": "jauge_sess", "ecran": "/api/hub/ecran" }
```

L'appli sert ses écrans en JSON (protocole complet : fiche Notice `lamas-hub`).
