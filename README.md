# eDoctorat — Frontend React (JSX)

Frontend de la plateforme **eDoctorat** de l’Université Sidi Mohamed Ben Abdellah de Fès,
réécrit en **React + Vite**, avec une architecture proche du projet Angular d’origine.

## Lancer le projet

Prérequis : **Node.js 20.19+ ou 22.12+**

```bash
npm install
npm start        # ou : npm run dev  → http://localhost:4200
```

Autres commandes : `npm run build` (production), `npm test` (tests des règles métier).

## Architecture

```
src/
├── app/
│   ├── auth/                 Connexion, inscription, vérification de l’e-mail
│   ├── core/
│   │   ├── candidat/         Espace candidat (profil, pièces du dossier, parcours, sujets, candidatures)
│   │   ├── professeur/       Espace professeur (profil, sujets, candidats, commissions, inscriptions, PV)
│   │   ├── directeur-labo/   (à venir)
│   │   ├── directeur-ced/    (à venir)
│   │   ├── directeur-pole/   (à venir)
│   │   └── scolarite/        (à venir)
│   ├── enums/                Rôles et statuts
│   ├── guards/               Protection des routes par rôle (RequireRole)
│   ├── models/               Données de démonstration et actualités
│   ├── public/               Accueil, calendrier, notifications, en-tête public
│   ├── shared/               Composants communs, layout des espaces, contexte, hooks, services
│   ├── utils/                Génération des PDF
│   ├── App.jsx               (≈ app.component)
│   └── app.routes.jsx        (≈ app-routing.module)
├── assets/                   Logo USMBA et photos
├── environments/             URL de l’API Spring Boot
├── main.jsx                  (≈ main.ts)
└── styles.css                Thème rouge & bleu USMBA
```

## Parcours de démonstration

- **Candidat** : Accueil → Se connecter → « Essayer le compte de démonstration »,
  ou S’inscrire → vérification de l’e-mail → connexion.
- **Professeur** : Accueil → Espace Professeur → « Se connecter avec le compte institutionnel ».

Les données sont simulées côté navigateur (`src/app/models/mock-data.js`) ;
`src/app/shared/services/portal.js` est le point d’intégration avec le backend Spring Boot.
