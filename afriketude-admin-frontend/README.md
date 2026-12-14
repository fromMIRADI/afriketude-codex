# afriketude-admin-frontend

## Mission
Authentification interne, permissions, catalogue, affectations, traitement des dossiers, contrôle documentaire, candidatures, communications et audit.

## Références
Lire `../AGENTS.md`, `AGENTS.md`, `../PROMPT-AGENT-ADMIN.md` et `../afriketude-shared/docs/engineering-standards.md`. Le référentiel commun est accessible dans le monorepo ; ne pas le dupliquer.

## Architecture
React, Tailwind CSS et React Context API. Organisation par features, composants UI, hooks, services, layouts et utils. Client HTTP central vers la seule API admin. Context réservé aux états partagés ; pagination serveur, états de chargement, erreurs et accessibilité.

## Configuration
Prévoir .env.example avec VITE_API_BASE_URL ; aucune clé secrète côté navigateur. Mocks isolés, jamais activés en production.

## Démarrage et validation
Après initialisation, documenter la version Node, le gestionnaire de paquets, les prérequis et les commandes réelles. Prévoir npm ci, npm run dev, npm run lint, npm test et npm run build lorsque pertinent. Ces scripts sont des objectifs, pas des commandes vérifiées sur le dépôt actuel. Ajouter les instructions de tests et de déploiement indépendant.

## Contribution
Une branche et une PR par phase approuvée. Rapporter les résultats réels, écarts et impacts sur les contrats. Ne pas modifier les applications de l’autre agent ni le référentiel sans accord.
