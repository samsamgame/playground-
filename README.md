# playground-

Jeux web créés dans ce dépôt. L'arcade les charge automatiquement depuis `game/` et ses sous-dossiers.

## Thématiques

- [Arcade](game/arcade/)
- [Aventure](game/aventure/)
- [Éducation](game/education/)
- [Espace](game/espace/)
- [Nature](game/nature/)
- [Science](game/science/)
- [Simulation](game/simulation/)
- [Sports](game/sports/)
- [Stratégie](game/strategie/)

Les nouveaux jeux peuvent être déposés dans le dossier thématique correspondant. Les fichiers HTML directement dans `game/` restent détectés et apparaissent sous « Autres jeux ».

Pour associer automatiquement une vignette, ajoute une image portant le même nom que le fichier HTML (sans `.html`) dans `img/webp/` ou `img/jpg/`. Le format WebP est prioritaire, avec le JPG comme solution de repli. Les noms avec tirets et underscores sont aussi reconnus.
