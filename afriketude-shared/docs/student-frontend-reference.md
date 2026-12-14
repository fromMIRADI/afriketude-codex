# Référence frontend étudiant

## 1. Archive de référence

L’archive a été ajoutée au monorepo par le responsable technique. Elle se trouve au chemin suivant, relatif à la racine du dépôt :

`afriketude-shared/references/student-frontend/Afrique Etudes - Code frontend du parcours etudiant.zip`

Elle constitue la référence visuelle et fonctionnelle du parcours étudiant. L’agent Student doit impérativement l’analyser pendant la phase P0, avant toute implémentation UI. Vérifier sa présence effective dans le checkout courant ; ne pas supposer que son contenu a déjà été audité.

## 2. Inspection et extraction sécurisées

- Inventorier les fichiers avant extraction ; refuser les chemins absolus, les traversées `..` et les liens suspects.
- Extraire dans un dossier temporaire hors du code applicatif. Ne pas modifier l’archive originale ni versionner son extraction brute.
- Ne pas exécuter de scripts ni installer de dépendances avant audit.
- Vérifier la provenance, les licences, les secrets, les données personnelles, les dépendances et les ressources graphiques.
- Ne pas copier `node_modules`, les fichiers `.env`, les builds ou les fichiers sensibles.

## 3. Audit fonctionnel et visuel

Identifier les pages, les six étapes du questionnaire, les parcours de navigation, les composants, les formulaires, les styles, les ressources graphiques et les comportements effectivement présents. Comparer chaque élément au cahier des charges, à la conception et au design system. Ne pas présumer qu’une fonctionnalité existe sans l’avoir vérifiée.

Présenter une matrice avec : écran ou composant, chemin source, état constaté, écarts, décision proposée (conserver / adapter / remplacer / manquant), destination dans la nouvelle architecture et besoins API. Soumettre cette matrice et le plan d’intégration à validation avant de coder.

## 4. Intégration dans le frontend étudiant

- Conserver autant que possible l’identité visuelle et les parcours pertinents de la référence.
- Réutiliser le code fiable et autorisé plutôt que réécrire systématiquement.
- Refactoriser dans `afriketude-student-frontend/` selon l’architecture modulaire React, Tailwind CSS et React Context API et les standards de `engineering-standards.md`.
- Séparer pages, composants réutilisables, hooks, services API, validations et fonctions utilitaires.
- Connecter les véritables API Student selon les contrats approuvés ; isoler les mocks de développement. Ne jamais simuler une confirmation de paiement ou une autorisation en production.
- Compléter les fonctionnalités manquantes selon les spécifications ; vérifier accessibilité, responsive, états de chargement, erreurs et tests.

La référence visuelle ne remplace ni les règles métier, ni les contrats API, ni les exigences de sécurité. En cas de contradiction, signaler l’écart et demander une décision avant implémentation.

## 5. Périmètre et blocages

L’agent Student est responsable de l’exploitation de cette archive. L’agent Admin peut consulter la charte graphique mais ne doit pas reproduire le parcours étudiant. Aucun agent ne doit modifier l’archive ou le référentiel partagé sans autorisation.

Si l’archive est absente du checkout, illisible ou contient des éléments non autorisés, signaler précisément le blocage et poursuivre uniquement les tâches indépendantes approuvées. Ne pas inventer le contenu de la référence.
