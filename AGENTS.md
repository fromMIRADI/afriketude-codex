# Afrikétude App — Instructions générales

## Architecture

Ce dépôt est un monorepo contenant quatre applications
indépendantes et un référentiel technique commun.

- afriketude-student-frontend
- afriketude-student-backend
- afriketude-admin-frontend
- afriketude-admin-backend
- afriketude-shared

Les quatre applications sont déployées indépendamment.
Les deux backends partagent une base PostgreSQL unique.

## Répartition des agents

### Agent Student

Mission : PROMPT-AGENT-STUDENT.md

Périmètre d'écriture :
- afriketude-student-frontend/
- afriketude-student-backend/

### Agent Admin

Mission : PROMPT-AGENT-ADMIN.md

Périmètre d'écriture :
- afriketude-admin-frontend/
- afriketude-admin-backend/

## Documentation commune

Consulter README.md et les documents pertinents dans :

- afriketude-shared/docs/
- afriketude-shared/database/
- afriketude-shared/contracts/
- afriketude-shared/coordination/

Respecter les fichiers AGENTS.md des applications
concernées.

## Règles obligatoires

1. Respecter le périmètre de la mission attribuée.
2. Ne pas modifier les applications de l'autre agent.
3. Ne pas modifier le modèle de données commun sans
   validation du responsable technique.
4. Ne pas créer de migrations PostgreSQL concurrentes.
5. Respecter les contrats API approuvés.
6. Ne pas inventer de nouvelles règles métier.
7. Ne jamais exposer de secrets ou de données sensibles.
8. Ne pas déployer en production sans autorisation.
9. Utiliser exclusivement des données fictives en test.
10. Signaler les contradictions et les blocages.

## Méthode de travail

- Auditer le code existant.
- Proposer un plan d'implémentation.
- Attendre la validation du responsable technique.
- Implémenter uniquement la phase approuvée.
- Exécuter les tests, le lint et le build.
- Documenter les modifications.
- Préparer une pull request.
- Attendre la validation avant fusion.

## Référentiel partagé

Le dossier afriketude-shared est la source de vérité
commune aux quatre applications.

Les modifications de ce dossier nécessitent une
validation explicite du responsable technique.

Les migrations sont exécutées par un pipeline unique.

## Responsable technique

Miradi assure la coordination, la validation des
contrats, les décisions architecturales et la revue
des pull requests.
