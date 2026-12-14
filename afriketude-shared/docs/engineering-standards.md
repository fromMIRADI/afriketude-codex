# Standards de développement
## Backend — architecture modulaire
Structure indicative, identique dans les deux backends ; adapter après audit sans multiplier les couches inutiles.
```text
src/
  app.js
  server.js
  config/             # env validé, connexion Sequelize
  modules/
    dossiers/
      dossier.model.js
      dossier.service.js
      dossier.controller.js
      dossier.routes.js
      dossier.validation.js
      dossier.repository.js  # seulement si requêtes complexes
      dossier.test.js
  database/           # registre des modèles et associations
  middlewares/        # auth, permissions, validation, erreurs, request-id
  utils/              # pagination, dates, erreurs, helpers purs
  integrations/       # paiement, stockage, IA, email, Notion
  jobs/               # tâches autorisées
  docs/               # OpenAPI
 tests/
```
Routes : déclarer méthode, chemin, middlewares et contrôleur. Contrôleurs : extraire entrées validées, appeler service, retourner HTTP ; aucune logique métier ou SQL. Services : règles métier, autorisations contextuelles, transactions, orchestration. Modèles Sequelize : mapping exact du schéma approuvé (tableName, schema, colonnes, types, contraintes, associations) ; pas de dépendance HTTP. Repositories facultatifs pour requêtes réutilisables. Utils purs, nommés, testés ; pas de fourre-tout ni de logique métier cachée. Pas de dépendances circulaires. Préférer fonctions courtes, noms explicites, composition et responsabilités uniques. Pas de duplication de règles critiques entre backends : contrat commun, contraintes SQL et tests de conformité ; proposer une extraction partagée si nécessaire.
## Sequelize et PostgreSQL
Même version majeure Sequelize compatible dans les deux backends, à fixer après audit. Comptes SQL distincts, droits minimaux, pool borné. Modèles locaux alignés sur le MLD et les migrations communes ; ne jamais créer deux définitions divergentes. Pas de sync(), sync({alter:true}) ou sync({force:true}) en environnement applicatif. Migrations uniquement dans afriketude-shared/database/migrations après validation. Transactions pour paiement, dossier, événement et transitions sensibles ; contraintes uniques et verrouillage/concurrence adaptés. Passer explicitement la transaction aux opérations concernées. Éviter N+1, sélectionner les attributs nécessaires, indexer selon requêtes mesurées ; ne pas exposer hash ou données privées. Tester sur PostgreSQL isolé.
## REST et documentation
Préfixe /api/v1 selon contrat approuvé. OpenAPI versionné : operationId, paramètres, schémas requête/réponse, exemples fictifs, sécurité, permissions, pagination, erreurs et codes HTTP. Swagger UI en développement ; accès production restreint selon décision. Contrat et implémentation doivent correspondre ; tests de contrat et validation OpenAPI en CI. Ne pas inventer les endpoints définitifs : les JSON existants sont des ébauches. Documenter démarrage, env, scripts, migrations et intégrations dans README. Erreurs centralisées, pas de stack trace côté client. Proposition de format à approuver : {error:{code,message,details,requestId}} ; 400 validation, 401 non authentifié, 403 interdit, 404 absent ou non visible, 409 conflit, 429 limitation, 500 erreur interne. 201 création, 204 suppression sans corps lorsque applicable.
## Pagination, filtres, tri
Pour les collections potentiellement longues : pagination serveur, proposition page=1&limit=20, maximum 100 ; réponse {data:[],meta:{page,limit,total,totalPages}} à valider avec les contrats. Valider entiers et bornes ; tri stable avec identifiant en départage ; filtres et colonnes de tri en liste autorisée. Appliquer permissions et filtres avant count et pagination ; compter les entités distinctes si jointures. Pas de chargement intégral pour paginer côté navigateur. Prévoir pagination curseur si volumes ou flux l'exigent, après accord. Tester page vide, limites invalides, filtres, tri et isolation des données.
## Frontend — architecture par fonctionnalités
```text
src/
  app/                # providers, router, configuration
  features/
    auth/
      components/
      pages/
      hooks/
      services/       # appels API du domaine
      context/        # uniquement si état partagé utile
      validation/
      tests/
  components/ui/      # boutons, champs, modales, tableaux, pagination
  layouts/
  hooks/              # hooks transverses
  services/           # client HTTP, erreurs, session
  contexts/
  utils/
  assets/
  styles/
```
Composants de présentation séparés de la logique ; pages orchestrent hooks et services. Context API pour session et état réellement global, pas pour chaque champ. État local pour formulaires et UI ; éviter effets et rerenders inutiles. Client HTTP central, URL via VITE_API_BASE_URL, gestion cohérente 401/403, annulation des requêtes obsolètes et erreurs. Aucun secret, SQL, appel API admin depuis Student ou inversement. Ne pas reproduire les règles d'autorisation comme seule sécurité. Pagination serveur, filtres, recherche temporisée si utile, tri et états loading/empty/error. Composants réutilisables accessibles, clavier, focus, labels, responsive ; charte commune et français. Mocks explicites en dev/test, désactivés en production. Pas de fichiers géants, de duplication de JSX ou de styles arbitraires.
## Qualité et définition de terminé
ESLint, formatage cohérent, scripts npm documentés, lockfile par application, dépendances justifiées, .env.example sans secrets. TypeScript, Vite, React Router, Zod/Joi, Jest/Supertest, Vitest/Testing Library et Playwright sont proposés, non imposés sans audit. Tests unitaires des services/utils, intégration HTTP et PostgreSQL, tests frontend des interactions, tests E2E critiques. Vérifier accès inter-comptes, RBAC, webhook répété/concurrent, transitions interdites, pagination et erreurs. Chaque PR : commandes réellement exécutées, résultats, fichiers, impacts API/SQL, risques, captures UI si pertinentes. Aucun test fictif déclaré réussi. Aucun déploiement automatique en production sans accord.
