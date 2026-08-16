# BUENO-APETITO

Application web de gestion pour une entreprise de boulangerie-pâtisserie
multi-sites — un site de production et cinq cafétérias (**RUKECO**,
**MARCHE**, **KIRINZI**, **GASENYI**, **MIHIGO**) — conforme au cahier des
charges fourni.

Stack technique : **Node.js + Express.js** (API REST) côté serveur,
**React.js** (Vite) côté client. Les données sont stockées en mémoire côté
serveur (jeu de démonstration régénéré à chaque démarrage) ; l'architecture
est prête pour un remplacement par PostgreSQL + Prisma sans changer le
frontend (voir *Aller plus loin* en fin de document).

## Structure du dépôt

```
BUENO-APETITO/
├── backend/     API REST Express (authentification, règles métier, données)
└── frontend/    Application React (Vite) — interface utilisateur
```

Chaque dossier a son propre `package.json` et se lance indépendamment.

## Démarrage rapide

Prérequis : Node.js 18+ (testé avec Node 22) et npm.

**1. Backend**

```bash
cd backend
npm install
cp .env.example .env      # ajuster si besoin (port, secret JWT...)
npm run dev                 # démarre l'API sur http://localhost:4000
```

**2. Frontend** (dans un second terminal)

```bash
cd frontend
npm install
npm run dev                 # démarre l'interface sur http://localhost:5173
```

Ouvrez ensuite `http://localhost:5173`. En développement, le frontend relaie
automatiquement tous les appels `/api/...` vers le backend (voir
`frontend/vite.config.js`), donc aucune configuration CORS supplémentaire
n'est nécessaire.

### Comptes de démonstration

L'écran de connexion affiche des boutons pré-remplissant automatiquement
chaque compte (un par rôle) : `admin`, `direction`, `prod.jean`,
`magasinier1`, `caisse.rukeco`, `resp.marche`, `vendeur.kirinzi`,
`comptable1`, `livreur1`.

## Fonctionnalités

Toutes les données sont réellement persistées côté serveur (en mémoire) et
partagées entre utilisateurs pendant la durée de vie du processus backend :
deux personnes connectées voient les mêmes stocks, ventes, etc.

- **Authentification & rôles** — connexion par jeton JWT, mots de passe
  hachés (bcrypt), 9 rôles avec menus et actions différenciés, contrôle
  d'accès appliqué **côté serveur** sur chaque route (pas seulement caché
  dans l'interface).
- **Tableau de bord** — indicateurs clés et graphiques (Recharts) : CA par
  site, produits les plus vendus, alertes récentes.
- **Catalogue** — produits, matières premières, recettes/fiches techniques
  avec calcul automatique du coût et de la marge.
- **Production** — ordres de fabrication, calcul automatique des besoins en
  matières premières à partir des recettes, et à la clôture d'un ordre :
  consommation réelle des matières + réapprovisionnement du stock de
  produits finis, calculés côté serveur.
- **Stocks & transferts** — stock par site, transferts inter-sites avec
  workflow (Demandé → Approuvé → Expédié → Reçu) et mouvements de stock
  appliqués à chaque étape.
- **Ventes** — point de vente (POS) avec vérification de stock en temps
  réel, caisses (ouverture/clôture avec calcul d'écart), commandes clients
  spéciales, suivi des livraisons.
- **Achats & finance** — fournisseurs, achats (créditent automatiquement le
  stock), dépenses, pertes/invendus (débitent automatiquement le stock).
- **Comparaison des cafétérias & rapports** — classement des 6 sites,
  rapport de ventes par produit, rapport de production, rapport financier.
- **Système** — gestion des utilisateurs (admin), notifications, historique
  et traçabilité (journal d'audit), paramétrage des sites.

## Sécurité & validation

- Mots de passe hachés avec **bcrypt** (jamais stockés en clair).
- Sessions par **JWT** (8h), vérifiées à chaque requête protégée.
- Autorisations par rôle appliquées sur **chaque route** de l'API
  (`requireRole(...)`), pas seulement dans l'affichage du frontend.
- Validation systématique des entrées avec **zod**, réutilisant les mêmes
  expressions régulières que le frontend (codes produits `PRD-0000`,
  matières `MP-0000`, ordres de production `OP-AAAA-NNNNN`, transferts
  `TR-AAAA-NNNN`, téléphones `+257XXXXXXXX`, montants, quantités, dates
  ISO...) — voir `backend/src/utils/regex.js` et
  `frontend/src/utils/regex.js`.
- Un utilisateur rattaché à un site (ex. responsable de cafétéria) ne peut
  agir que sur les données de son propre site ; les rôles transverses
  (admin, direction, comptable) voient l'ensemble.

## Détails techniques

### Backend (`backend/`)

```
backend/
├── src/
│   ├── index.js                 Point d'entrée Express (montage des routes)
│   ├── data/store.js            "Base de données" en mémoire + jeu de démo
│   ├── middleware/auth.js       JWT, garde de rôle, garde de site
│   ├── utils/
│   │   ├── regex.js              Expressions régulières de validation
│   │   ├── validate.js           Wrapper de validation zod pour Express
│   │   └── crudRouter.js         Fabrique de routes CRUD génériques
│   └── routes/                  Une route Express par ressource métier
├── package.json
└── .env.example
```

### Frontend (`frontend/`)

```
frontend/
├── src/
│   ├── main.jsx / App.jsx        Point d'entrée + routage (React Router)
│   ├── nav.js                     Menu et permissions par rôle (partagé)
│   ├── api/
│   │   ├── client.js               Client axios (jeton JWT automatique)
│   │   └── useResource.js          Hook générique liste + CRUD
│   ├── context/                   Auth, Toasts, filtre de site (UI)
│   ├── components/                Sidebar, Topbar, Modal, formulaires génériques...
│   ├── pages/                     Une page par module (Dashboard, POS, Production...)
│   ├── utils/                     Regex, formatage
│   └── index.css                  Thème visuel (variables CSS, "univers ticket de caisse")
├── vite.config.js                 Proxy /api vers le backend en développement
└── package.json
```

Le frontend utilise **Recharts** pour les graphiques du tableau de bord et
**React Router** pour la navigation, avec des gardes de route qui
redirigent automatiquement un utilisateur vers la première page autorisée
pour son rôle s'il tente d'accéder à une page non permise.

## Aller plus loin

Ce projet utilise une base de données en mémoire pour rester simple à lancer
sans dépendance externe. Pour un déploiement réel :

1. Remplacer `backend/src/data/store.js` par un accès **Prisma +
   PostgreSQL** (le schéma des collections en mémoire correspond déjà de
   près aux tables suggérées par le cahier des charges).
2. Ajouter des migrations et un script de seed Prisma reprenant les mêmes
   données de démonstration.
3. Aucune modification n'est nécessaire côté frontend, qui ne connaît que
   les routes `/api/...`.
4. Pour la production, construire le frontend (`npm run build` dans
   `frontend/`) et servir le contenu de `frontend/dist/` (par exemple via
   Express en statique, ou un CDN), en pointant `VITE_API_PROXY_TARGET`
   / l'URL de l'API vers le backend déployé.
