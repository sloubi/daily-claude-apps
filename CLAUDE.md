# Règles du repo Daily Claude Apps

Chaque jour, une session crée UNE nouvelle appli web. Règles :

1. **Lire `apps.json` d'abord.** La nouvelle appli doit être vraiment différente de toutes les précédentes : autre concept, autre mécanique, pas une variante d'une appli existante (pas de « Snake mais avec… » si un Snake existe, pas un 2e convertisseur, etc.).
2. **Varier les catégories**, sans reprendre la catégorie de la veille. Catégories : `jeu`, `utilitaire`, `outil créatif`, `générateur`, `simulation`, `visualisation`, `jouet interactif`, `éducatif`, `puzzle`, `musique/son`. On peut en ajouter de nouvelles.
3. **Un seul fichier** `apps/AAAA-MM-JJ-slug/index.html` : HTML + CSS + JS inline, aucune dépendance externe (pas de CDN, pas d'API, pas de clé), fonctionne hors ligne.
4. **Jouable sur mobile et sur ordinateur** (tactile + souris/clavier), responsive.
5. **Interface en français.** Un lien discret « ← Galerie » vers `../../index.html`.
6. **Finie et soignée** : pas de bug, pas de TODO, un vrai design propre à l'appli (pas un gabarit générique). Si l'état mérite d'être gardé, `localStorage` dans un try/catch.
7. **Ajouter l'entrée dans `apps.json`** (en fin de tableau) :
   `{ "date": "AAAA-MM-JJ", "slug": "...", "name": "...", "category": "...", "description": "une phrase", "mechanic": "la mécanique ou l'idée centrale en quelques mots", "emoji": "🎲" }`
8. **Ne pas toucher** à `index.html` (la galerie lit `apps.json`), sauf pour corriger un bug de la galerie.
9. **Un commit par jour** sur `main` : `App du AAAA-MM-JJ : <nom>`.
