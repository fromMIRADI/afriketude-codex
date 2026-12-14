# afriketude-admin-backend

## Mission
Authentification interne, permissions, catalogue, affectations, traitement des dossiers, contrôle documentaire, candidatures, communications et audit.

## Références
Lire `../AGENTS.md`, `AGENTS.md`, `../PROMPT-AGENT-ADMIN.md` et `../afriketude-shared/docs/engineering-standards.md`. Le référentiel commun est accessible dans le monorepo ; ne pas le dupliquer.

## Architecture
Node.js, Sequelize, PostgreSQL, REST et OpenAPI. Express proposé. Modules métier avec models, services, controllers, routes et validations ; middlewares, utils, intégrations et jobs transverses. Les contrôleurs restent minces. Les migrations sont exclusivement communes ; aucun sequelize.sync().

## Configuration
Prévoir un .env.example documentant PORT, NODE_ENV, la connexion PostgreSQL à droits minimaux et les paramètres de session et intégrations nécessaires. Aucun secret dans Git. Documenter les paramètres effectivement retenus.

## API
Préfixe /api/v1 et Swagger UI en développement selon contrat approuvé. Pagination serveur, filtres autorisés, tri stable, erreurs centralisées. Maintenir OpenAPI et tests de contrat synchronisés.

## Démarrage et validation
Après initialisation, documenter la version Node, le gestionnaire de paquets, les prérequis et les commandes réelles. Prévoir npm ci, npm run dev, npm run lint, npm test et npm run build lorsque pertinent. Ces scripts sont des objectifs, pas des commandes vérifiées sur le dépôt actuel. Ajouter les instructions de tests et de déploiement indépendant.

## Contribution
Une branche et une PR par phase approuvée. Rapporter les résultats réels, écarts et impacts sur les contrats. Ne pas modifier les applications de l’autre agent ni le référentiel sans accord.
