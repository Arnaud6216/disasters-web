## Première analyse

| Date                | Url                    | Nombre requÃªtes | Taille(kb) | Taille du dom | GES (gCO2e) | Eau (cl) | ecoIndex | Note |     |
| ------------------- | ---------------------- | ---------------- | ---------- | ------------- | ----------- | -------- | -------- | ---- | --- |
| 10/06/2026 11:30:05 | http://localhost:3000/ | 1762             | 20306      | 140           | 2.10        | 3.15     | 44.84    | D    |     |
|                     |                        |                  |            |               |             |          |          |      |     |

## Deuxième analyse (après modifications)

| Date                | Url                    | Nombre requÃªtes | Taille(kb) | Taille du dom | GES (gCO2e) | Eau (cl) | ecoIndex | Note |     |
| ------------------- | ---------------------- | ---------------- | ---------- | ------------- | ----------- | -------- | -------- | ---- | --- |
| 10/06/2026 16:12:42 | http://localhost:3000/ | 29               | 11635      | 87            | 1.54        | 2.31     | 73.05    | B    |     |

### Bilan

On observe une amélioration significative des performances sur l’ensemble des indicateurs, notamment une réduction du nombre de requêtes, liée à la réintégration de lucide-react dans le pre-bundling de Vite ainsi qu’à la suppression de l’animation d’arrière-plan inutile.

### Problèmes restants

- Encore beaucoup de code inutile à nettoyer dans l'ensemble de l'application
- Fichiers et images à compresser / minimifier
- Migration HTTP/1 vers HTTP/2
