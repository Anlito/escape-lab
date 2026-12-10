# Escape Lab

> Contexte à lire si besoin (pas plus) : `../_claude/prof-techno.md`, `../_claude/regles-code.md`, `../_claude/verification.md` (avant de finir). Le README est un long historique : n'en lire que la section utile.

Outil collaboratif de conception d'un escape game pour trois classes de 3e : histoire, frise des énigmes, bibliothèque commune, fiche énigme, programmation Labo Blocs, jour J, espace prof et régie.

- Dépôt : Anlito/escape-lab. Site statique, marche en `file://` (Chrome ou Edge).
- Pages : `site/index.html` (élèves ; `?prof` pour le suivi), `site/prof.html`, `site/regie.html`. Bouton « Classe fictive » pour essayer.
- Exception à la règle commune : Labo Blocs est **copié** dans `site/vendor/labo-blocs/` par `npm run vers-projet` (depuis labo-blocs) et n'est jamais modifié ici.
- Suivi : `SUIVI.md` (long, chercher la section utile) ; recette : `docs/RECETTE.md`.

## Commandes
`npm test`, `npm start` (http://localhost:8080).
