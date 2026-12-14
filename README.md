# Afrikétude App — Monorepo

Quatre applications autonomes, deux agents full-stack, quatre déploiements et une base PostgreSQL commune.

| Application | Responsable | Stack |
|---|---|---|
| afriketude-student-frontend | Student | React, Tailwind, Context API |
| afriketude-student-backend | Student | Node.js, Sequelize |
| afriketude-admin-frontend | Admin | React, Tailwind, Context API |
| afriketude-admin-backend | Admin | Node.js, Sequelize |

## Démarrage des agents
Lire AGENTS.md puis PROMPT-AGENT-STUDENT.md ou PROMPT-AGENT-ADMIN.md. Commencer par P0 (audit et plan), sans implémentation avant approbation. Les instructions locales complètent les règles racine.

## Référentiel
`afriketude-shared/` contient les spécifications, règles métier, permissions, cycles de vie, design system, modèle de données, contrats et décisions. Les contrats existants sont des ébauches à valider. Les migrations sont centralisées. Ajouter le ZIP étudiant dans `afriketude-shared/references/student-frontend/` après contrôle de sécurité.

## Développement et déploiement
Chaque application possède ses dépendances, lockfile, configuration et pipeline. Documenter les commandes réelles dans chaque README après audit. Aucun déploiement production ni migration sans accord. Les agents travaillent sur branches distinctes et synchronisent leurs travaux via PR.
