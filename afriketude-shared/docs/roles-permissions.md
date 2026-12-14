# Rôles et permissions — référence V1.1

| Action | V | E | A | S | ADM | IA |
| --- | --- | --- | --- | --- | --- | --- |
| Catalogue public | L | L | L | L | L | L |
| Profil / matching | T* | P | L/F | L/F | — | T |
| Favoris / commande | — | P | — | — | — | — |
| Confirmer paiement | — | — | — | — | — | T* |
| Lire dossier / pièces | — | P | F | F | — | T* |
| Déposer pièce | — | P | F | F | — | — |
| Contrôler pièce | — | — | F | F | — | — |
| Rédiger / proposer | — | — | F | F | — | T |
| Valider écrit / cible | — | P | — | — | — | — |
| Tracer accord email | — | — | F | F | — | — |
| Contrôle interne | — | — | H/F | H/F | — | — |
| Dépôt / décision | — | — | H/F | H/F | — | — |
| Clôture motivée | — | — | — | H/F | — | — |
| Affecter dossier | — | — | — | H | H | — |
| Catalogue / tarifs | — | — | — | L | H | T* |
| Rôles / intégrations | — | — | — | — | H | — |
| Audit / incidents | — | — | F | F | H | T* |

P = propriétaire ; F = dossier affecté ; H = habilitation humaine explicite ; L = lecture ; T = tâche technique limitée. V visiteur, E étudiant, A agent, S superviseur proposé, ADM administrateur, IA agent logiciel. Refus par défaut. Le service webhook est une identité distincte de l’IA. L’administrateur n’a pas automatiquement accès aux pièces. Un accord email doit être réel, attribué à l’étudiant et associé à une preuve et à la version exacte. Vérifier audience, rôle, objet, affectation et état côté serveur ; tester les accès croisés et les identifiants devinés. Les rôles proposés nécessitent validation avant production.
