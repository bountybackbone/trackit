# Track'it — Suivi de candidatures

> Un outil de suivi de candidatures **100 % local**, sans installation, sans serveur, sans connexion internet.  
> Un seul fichier HTML. Ouvre-le dans un navigateur, c'est tout.

![Version](https://img.shields.io/badge/version-1.0.0-7F77DD?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-brightgreen?style=flat-square)
![HTML](https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-blue?style=flat-square)

---

## Aperçu

Track'it est un tableau de bord minimaliste avec un design glassmorphisme pour gérer tes candidatures en recherche d'emploi ou d'alternance.

**Vue Kanban**  
![kanban](https://raw.githubusercontent.com/bountybackbone/trackit/main/preview-kanban.png)

**Vue Liste**  
![liste](https://raw.githubusercontent.com/bountybackbone/trackit/main/preview-liste.png)

---

## Fonctionnalités

- **Vue Kanban** — colonnes par statut, glisser-déposer pour changer de statut
- **Vue Liste** — tableau filtrable avec alternance pair/impair
- **Recherche & filtres** — par mot-clé, type de contrat, statut
- **Stats en temps réel** — total, entretiens, taux de réponse, à relancer
- **Alertes relance** — indicateur visuel si une candidature "Envoyée" dépasse 7 jours sans retour
- **Export / Import JSON** — sauvegarde portable, transfert entre machines
- **Dark mode** — bascule en un clic, mémorisé
- **8 palettes de couleurs** — fond personnalisable, mémorisé
- **100 % offline** — aucune dépendance externe, fonctionne sur clé USB

---

## Installation

### Option A — Utilisation locale (clé USB / PC)

1. Télécharge le fichier [`trackit.html`](https://github.com/bountybackbone/trackit/releases/latest/download/trackit.html)
2. Ouvre-le dans n'importe quel navigateur moderne (Chrome, Firefox, Edge, Safari)
3. C'est tout ✓

> Les données sont sauvegardées dans le `localStorage` du navigateur utilisé.  
> Pour transférer tes données sur un autre navigateur ou ordinateur → utilise **Exporter / Importer**.

### Option B — Utilisation en ligne (GitHub Pages)

👉 [**trackit.netlify.app**](https://bountybackbone.github.io/trackit) *(remplace par ton URL une fois GitHub Pages activé)*

---

## Mise à jour

Les mises à jour ne touchent **jamais** tes données.  
Les candidatures sont stockées dans `localStorage`, indépendamment du fichier HTML.

### Si tu utilises la version locale

1. Télécharge le nouveau `trackit.html` depuis la page [Releases](https://github.com/bountybackbone/trackit/releases)
2. Remplace l'ancien fichier par le nouveau
3. Ouvre-le — tes données sont toujours là ✓

> ⚠️ Si tu utilises plusieurs navigateurs ou profils différents, pense à **exporter** tes données depuis l'ancienne version et les **importer** dans la nouvelle avant de supprimer l'ancien fichier.

### Si tu utilises la version en ligne

La mise à jour est automatique — la page GitHub Pages est toujours à jour avec la dernière version.

---

## Champs disponibles par candidature

| Champ | Description |
|---|---|
| Entreprise | Nom de l'entreprise |
| Poste | Intitulé du poste |
| Type de contrat | Alternance, Stage, CDI, CDD |
| Statut | À envoyer → Envoyée → En cours → Entretien → Refus |
| Date d'envoi | Date de la candidature |
| Ville | Localisation du poste |
| Contact | Nom ou e-mail du recruteur |
| Source | LinkedIn, Indeed, réseau, site entreprise… |
| Lien de l'offre | URL de l'annonce |
| Notes | Impressions, points à préparer, infos utiles |

---

## Export & Import

- **Exporter** → télécharge un fichier `trackit_AAAA-MM-JJ.json`
- **Importer** → charge un fichier JSON exporté depuis Track'it

Ce fichier JSON est lisible, tu peux le versionner, l'envoyer par mail ou le mettre sur un drive.

---

## Stack technique

- HTML5 / CSS3 / JavaScript vanilla
- Aucune dépendance, aucun framework, aucune librairie externe
- `localStorage` pour la persistance des données
- `Drag and Drop API` native pour le kanban
- Taille du fichier : ~50 Ko

---

## Contribution

Les issues et PR sont les bienvenues.  
Si tu trouves un bug ou tu as une idée de fonctionnalité → ouvre une [Issue](https://github.com/bountybackbone/trackit/issues).

---

## Roadmap

- [ ] Rappels par date (date de relance planifiée)
- [ ] Statistiques avancées (graphiques)
- [ ] Tri des colonnes en vue liste
- [ ] Tags personnalisés
- [ ] Support multilingue (EN / FR)

---

## Licence

MIT — libre d'utilisation, de modification et de distribution.

---

*Fait avec ❤️ pour simplifier la galère de la recherche d'emploi.*
