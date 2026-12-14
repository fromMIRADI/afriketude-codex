# Instructions Codex — Afrikétude
Lire le AGENTS.md racine et les références dans `afriketude-shared/` à la racine du monorepo. Vérifier le SHA de référence et signaler toute absence. Le cahier des charges et la conception V1.1 priment sur les suggestions ; la nouvelle architecture à quatre projets est validée. Les contrats et codes proposés ne deviennent définitifs qu’après approbation. Auditer le code existant avant de réécrire. Ne pas modifier les autres projets sans autorisation. Ne jamais créer de migrations concurrentes, exposer de secrets, utiliser des données réelles en test ou déployer en production. Contrôler permissions côté serveur. Travailler par phases approuvées, avec tests, lint, build et PR ; rapporter les commandes et résultats réels, fichiers, écarts, blocages et SHA partagé. Ne pas prétendre qu’une intégration simulée fonctionne en production. Documenter les décisions et changements de contrat. Arrêter seulement la partie bloquée ; poursuivre les tâches indépendantes autorisées.

## Mission locale
Accueil, auth, orientation six étapes, matching, catalogue, favoris, commande, paiement, dossiers, pièces, accords et profil. React/Tailwind/Context API ; API Student uniquement. États UI et mocks isolés.

## Validation
Tests unitaires et intégration des parcours locaux, contrôle des erreurs, documentation README et .env.example sans secrets. Les commandes exactes sont définies après audit du projet.

## Standards
Appliquer intégralement `afriketude-shared/docs/engineering-standards.md`. Architecture par fonctionnalités, composants/hooks/services réutilisables, Context API ciblée, client HTTP central et pagination serveur.
Lire `afriketude-shared/docs/student-frontend-reference.md` et auditer le ZIP avant implémentation UI.
