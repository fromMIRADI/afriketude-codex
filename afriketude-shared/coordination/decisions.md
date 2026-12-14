# Registre des décisions
Validé : séparation des quatre applications, PostgreSQL commune, stack imposée, contrôle humain, orientation gratuite. À valider : framework Node, TypeScript, schémas SQL, codes machine, contrats API, fournisseur IA, paiement, prix, stockage, emails, Notion, mineurs et conservation, fréquence relances. 1000 XOF est un tarif de test uniquement. Pour chaque décision : ID, date, auteur, contexte, options, décision, impact, version, approbateur. Aucun agent ne tranche seul une décision transverse.


## Architecture retenue
Monorepo unique, Sequelize obligatoire, quatre déploiements indépendants. Appliquer `afriketude-shared/docs/engineering-standards.md`. Express reste recommandé, contrats et migrations à valider. Les règles métier restent inchangées.
