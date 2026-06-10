# Backlog du projet "Optimisation Sante+"

## USER STORIES

---

### Story 1 : Chargement initial plus rapide

**En tant que** nouvel utilisateur web,  
**je veux** que l’écran d’accueil charge en moins de 1,5 s  
**afin de** ne pas décrocher lors d’un pic de réseau lent.

- 🎯 Objectif : temps de chargement < 1500 ms
- 🧱 BP associée : réduire taille des ressources / lazy-loading
- 🛠️ KPI : LCP sur web (Lighthouse)
- 📅 Tag roadmap : M2

---

### Story 2 : Réduction poids images

**En tant que** utilisateur récurrent,  
**je veux** que les visuels du dashboard soient plus légers  
**afin de** économiser de la data sur mon forfait.

- 🎯 Objectif : 80% des images converties en WebP
- 🧱 BP associée : compression d’images / formats modernes
- 🛠️ KPI : poids total dossier `/assets` < 2 Mo
- 📅 Tag roadmap : M3

---

### Story 3 : Accessibilité améliorée

**En tant que** utilisateur malvoyant,  
**je veux** que les contrastes texte/fond soient conformes AA  
**afin de** pouvoir utiliser l’app sans difficulté visuelle.

- 🎯 Objectif : conformité AA WCAG
- 🧱 BP associée : respect contrastes (RGESN 6.3)
- 🛠️ KPI : score accessibilité Lighthouse > 90
- 📅 Tag roadmap : M4

---

### Story 4 : Réduction du nombre de requêtes

**En tant que** developpeur,  
**je veux** réduire le nombre total de requêtes sur la page  
**afin de** limiter les appels inutiles et améliorer les performances.

- 🎯 Objectif : temps de chargement < 100
- 🧱 BP associée : limiter le nombre de requêtes
- 🛠️ KPI : Nombre affiché sur le plugin GreenIt
- 📅 Tag roadmap : M2

---

### Story 5 : Utilisation de police standard

**En tant que** developpeur,  
**je veux** utiliser une police système standard
**afin de** réduire le poids des ressources téléchargées et améliorer les performances du site.

- 🎯 Objectif : Supprimer les polices web externes non indispensables
- 🧱 BP associée : Favoriser les polices standard
- 🛠️ KPI : Nombre de polices externes : 6 → 0
- 📅 Tag roadmap : M2

---

### Story 6 : Privilégier HTTP/2 au lieu de HTTP/1

**En tant que** developpeur,  
**je veux** utiliser utiliser le protocole HTTP/2
**afin de** améliorer les performances de chargement et réduire les échanges réseau inutiles.

- 🎯 Objectif : Migrer le site vers HTTP/2
- 🧱 BP associée : Utiliser des protocoles réseau performants et à jour pour limiter les transferts et optimiser les temps de réponse.
- 🛠️ KPI : Version du protocole utilisée : HTTP/1.1 → HTTP/2
- 📅 Tag roadmap : M2

---

### Story 7 : Simplifier l'interface

**En tant que** utilisateur,  
**je veux** naviguer sur une interface simple et épurée
**afin de** trouver rapidement l'information recherchée sans distraction ni surcharge visuelle.

- 🎯 Objectif : Réduire les éléments visuels non essentiels
- 🧱 BP associée : Concevoir une interface simple, sobre et centrée sur les besoins utilisateurs.
- 🛠️ KPI : Réduction du nombre de composants affichés à l'écran.
- 📅 Tag roadmap : M2

---
