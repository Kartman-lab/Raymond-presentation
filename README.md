<p align="center">
  <img src="medias/logo.svg" width="88" alt="Logo Raymond">
</p>

<h1 align="center">Raymond</h1>

<p align="center">
  <strong>La carte des vins d'un restaurant, de la salle à la cave.</strong><br>
  Application web full-stack multi-restaurants : un assistant sur le téléphone des serveurs,<br>
  un outil de gestion du stock, de la cave et des ventes pour le gérant.
</p>

<p align="center">
  React · TypeScript · three.js · Node.js · Express · Prisma · SQLite / Turso
</p>

<p align="center">
  <img src="medias/recherche-etiquette.gif" width="800" alt="Recherche d'un vin épicé sur téléphone, fiche du vin, puis étiquette et contre-étiquette de la bouteille en 3D">
</p>

<p align="center">
  ▶️ <a href="medias/presentation.mp4"><strong>Voir la présentation vidéo (1 min 16, sans son)</strong></a>
</p>

> Ce dépôt présente le projet. **Le code source est privé.** Je peux montrer l'application et le code pendant un entretien : [contactez-moi sur LinkedIn](https://www.linkedin.com/in/arnaud-de-kertanguy-76a3191a3/).

**Sommaire :** [Le problème](#le-problème) · [En salle](#en-salle-sur-le-téléphone-du-serveur) · [En cave](#en-cave-pour-le-gérant) · [Études de cas](#études-de-cas) · [Architecture](#architecture) · [Tests](#tests) · [Auteur](#auteur)

---

## Le problème

Dans un restaurant, la carte des vins change souvent, les équipes aussi. Un serveur arrivé lundi doit répondre à « vous avez un rouge plutôt épicé ? », et le gérant doit savoir ce qu'il reste, où se trouve chaque bouteille et ce qui se vend.

Raymond répond aux deux besoins avec les mêmes données.

## En salle, sur le téléphone du serveur

| Recherche | Fiche du vin | Accords mets-vins | Fiche du soir |
|:---:|:---:|:---:|:---:|
| <img src="medias/phone-recherche.jpg" width="190" alt="Résultats de la recherche « épicé »"> | <img src="medias/phone-fiche-full.jpg" width="190" alt="Fiche complète : pitch serveur, profil gustatif et emplacement en cave"> | <img src="medias/phone-accords.jpg" width="190" alt="Liste des plats avec les vins conseillés en face"> | <img src="medias/phone-fiche-soir.jpg" width="190" alt="Fiche du soir avec les vins à pousser"> |

- **Recherche par le goût**, au clavier ou à la voix : « un rouge de Bourgogne, pas trop tannique » devient des filtres.
- **Bouteilles en 3D** : étiquette et contre-étiquette lisibles au zoom, avec une version 2D si WebGL n'est pas disponible.
- **Fiche de vente** : pitch prêt à dire, profil gustatif, prix par format, emplacement en cave.
- **Accords mets-vins** présentés plat par plat, par catégorie.
- **Mode guidé** pour un client qui hésite : quelques questions simples, puis les vins de la carte classés par pertinence.

<p align="center">
  <img src="medias/mode-guide.gif" width="800" alt="Mode guidé : les questions s'enchaînent, puis les vins suggérés s'affichent">
</p>

## En cave, pour le gérant

Le plan 2D et la vue 3D montrent les salles, les meubles et les places. On cherche un vin, la caméra va jusqu'à sa place et la bouteille sort du meuble.

<p align="center">
  <img src="medias/cave-3d.gif" width="800" alt="Passage du plan 2D de la cave à la vue 3D, recherche d'un vin et présentation de la bouteille">
</p>

| Réception d'une caisse | Fiche de service |
|:---:|:---:|
| <img src="medias/win-reception.jpg" width="400" alt="Réception d'une caisse de 12 bouteilles"> | <img src="medias/win-fiche-service.jpg" width="400" alt="Préparation de la fiche de service par le gérant"> |
| **Ventes lues depuis la caisse** | **Tendances** |
| <img src="medias/win-ventes.jpg" width="400" alt="Chiffre d'affaires, bouteilles et verres vendus sur 90 jours"> | <img src="medias/win-tendances.jpg" width="400" alt="Recettes par type de vin, répartition du stock et meilleures ventes"> |

- **Deux modes de stock**, au choix du restaurant : par quantité ou bouteille par bouteille.
- **Réception et sortie au code-barres**, avec l'appareil photo du téléphone.
- **Cave créée à partir de photos** : un modèle de vision propose les salles et les meubles, que le gérant corrige avant l'enregistrement.
- **Import des rapports de caisse** (CSV) : association des articles aux vins, puis mise à jour du stock ou contrôle des écarts selon le mode.
- **Fiche de service** : le gérant choisit les vins à pousser et écrit une note, l'équipe les lit sur son téléphone.

> Dans les images et la vidéo, le restaurant, les vins, les producteurs, les plats et les ventes sont **entièrement fictifs**.

---

## Études de cas

| Sujet | Question de départ |
|---|---|
| [**Une cave en 3D dans le navigateur**](etudes-de-cas/cave-3d.md) | Comment afficher des centaines de bouteilles en restant fluide sur des appareils modestes ? |
| [**Isoler les données de chaque restaurant**](etudes-de-cas/isolation-des-restaurants.md) | Comment partager une base entre restaurants sans mélanger leurs données ? |
| [**Chercher un vin à la voix**](etudes-de-cas/recherche-vocale.md) | Comment transformer une phrase dictée dans une salle bruyante en recherche utile ? |

## Architecture

```mermaid
flowchart LR
    S["Serveur<br/>téléphone"] --> C
    G["Gérant<br/>ordinateur"] --> C
    C["Client<br/>React · TanStack Query · three.js"] -->|"REST + JWT"| A
    A["API Express<br/>authentification · rôles · modes"] --> M["Logique métier<br/>vins · cave · caisse · service"]
    M --> P["Prisma"]
    P --> D[("SQLite en local<br/>Turso en production")]
    M -.->|"optionnel"| V["Gemini<br/>analyse de photos"]
```

L'API est réorganisée **progressivement** en modules par domaine, sans tout réécrire d'un coup. Dans les modules déjà migrés, chaque partie a son rôle : les requêtes HTTP, les règles métier ou l'accès aux données.

| Partie | Technologies |
|---|---|
| **Client** | React 18, TypeScript, Vite, Tailwind CSS, TanStack Query, three.js, Framer Motion, Recharts, ZXing |
| **API** | Node.js 20, Express 4, Prisma 5, JWT, bcrypt, Pino |
| **Données** | SQLite en local, Turso (libSQL) en production |
| **Tests et CI** | Jest, Supertest, Vitest, Testing Library, Playwright, GitHub Actions |
| **Hébergement** | Railway (API), Vercel (client) |

## Tests

| Suite | Contenu | Nombre |
|---|---|---:|
| **Jest + Supertest** | Règles métier, routes de l'API, authentification, rôles, modes de stock | 539 |
| **Vitest + Testing Library** | Composants, recherche, géométrie 2D et 3D, moteur du mode guidé | 441 |
| **Playwright** | Parcours en cave, réception, plan 2D, vue 3D, interface du serveur | 40 scénarios |

À chaque pull request vers la branche principale, la CI lance les tests Jest et Vitest, vérifie les types TypeScript et construit le client. Les scénarios Playwright se lancent à part.

---

## Auteur

**Arnaud de Kertanguy** — conception et développement.

[**Me contacter sur LinkedIn**](https://www.linkedin.com/in/arnaud-de-kertanguy-76a3191a3/) pour une démonstration de l'application ou une présentation du code.

© 2026 Arnaud de Kertanguy. Tous droits réservés sur les textes et le code dont je suis l'auteur. Les contenus, noms et marques de tiers restent la propriété de leurs titulaires.
