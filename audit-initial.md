## Audit GreenIT

**Résultat de l'analyse initiale avec le plugin navigateur GreenIT :**

| Date                | Url                    | Nombre requÃªtes | Taille(kb) | Taille du dom | GES (gCO2e) | Eau (cl) | ecoIndex | Note |     |
| ------------------- | ---------------------- | ---------------- | ---------- | ------------- | ----------- | -------- | -------- | ---- | --- |
| 10/06/2026 11:30:05 | http://localhost:3000/ | 1762             | 20306      | 140           | 2.10        | 3.15     | 44.84    | D    |     |

### Problèmes principaux

- Nombre de requêtes trop élevées (Lucide ?)
- Ressources non compréssées (fichiers, images...)
- Trop d'imports de Police dans le fichier css
- 3 police(s) de caractères spécifique(s)
- Utilisation du protocole HTTP/1
- Temps de chargement très long (chargement de la page, hover...)
