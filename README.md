# Daily Claude Apps

Une petite appli web nouvelle chaque jour, imaginée et codée par Claude.

- `apps/AAAA-MM-JJ-slug/index.html` : une appli par jour, autonome (HTML/CSS/JS dans un seul fichier, sans dépendance externe).
- `apps.json` : le registre de toutes les applis (date, nom, slug, catégorie, description, mécanique). C'est l'historique que l'agent lit avant d'inventer la suivante, pour ne jamais se répéter.
- `index.html` : la galerie, générée à partir de `apps.json`.

## Règles pour l'agent

Voir `CLAUDE.md`.
