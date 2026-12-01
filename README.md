# Affiches déformées

Générateur d'affiches typographiques au format A3. On écrit une phrase courte, l'outil propose 24 variantes où la typographie (IBM Plex Mono) est déformée par un ou plusieurs effets : étirement, répétition, ondulation, fragmentation. Chaque affiche se règle ensuite à la main et s'exporte en PNG haute définition, PDF ou SVG.

Tout tient dans `index.html` (aucun serveur, aucune installation). Pour l'essayer en local :

```
python3 -m http.server
```

puis ouvrir http://localhost:8000.

Police : IBM Plex Mono, sous licence SIL Open Font License (voir `fonts/LICENSE.txt`).
