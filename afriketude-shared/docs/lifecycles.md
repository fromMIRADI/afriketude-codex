# Cycles de vie

| Objet | Transitions et conditions |
| --- | --- |
| Compte | En attente → actif après vérification ; actif → désactivé par action autorisée ; sessions révoquées. |
| Profil | Brouillon → complet après contrôles ; modification → nouvelle version ; historique conservé. |
| Matching | En attente → en cours → terminé ou limité/échoué ; reprise sur erreur ; résultat lié à une version du profil. |
| Campagne | Brouillon → vérifiée/publiée → close ; donnée incertaine signalée ; publication après contrôle. |
| Commande | En attente → payée sur confirmation serveur ; échec/annulation → échouée ; nouvelle tentative autorisée selon état réel. |
| Paiement | Créé → en attente → confirmé ou échoué ; anomalie → revue ; réconciliation des confirmations tardives. |

| État source → destination | Garde / acteur |
| --- | --- |
| Ouvert → attente documents | Checklist générée et demande enregistrée ; équipe/worker. |
| Attente documents → reçus | Toutes les pièces requises reçues ; formulaire déclenché. |
| Reçus → préparation | Équipe contrôle pièces et réponses ; retour collecte si refus. |
| Préparation → attente validation | Écrits contrôlés et versions transmises. |
| Attente validation → préparation | Correction demandée ; accords concernés invalidés. |
| Attente validation → sélection | Accords sur écrits ; sélection si applicable. |
| Sélection → validation interne | Cibles confirmées, frais et éléments disponibles ; pièces conformes. |
| Validation interne → inscription | Contrôle humain favorable ; sinon retour à étape corrective. |
| Inscription → envoyée → attente | Preuve de dépôt par cible ; suivi réel. |
| Attente → décision reçue | Décisions finales ou traitement terminé pour toutes les cibles actives (proposition). |
| Incomplet → inactif/clôturé | Préavis à trois mois ; clôture humaine motivée ou sortie actifs à six mois ; historique conservé. |

| Objet | Transitions / contrôles |
| --- | --- |
| Pièce | Manquante → reçue → conforme ou à remplacer → reçue (nouvelle version). Refus motivé ; relance ciblée. |
| Écrit | Brouillon → contrôlé → soumis → approuvé ou correction demandée ; nouvelle version si correction. |
| Cible | Proposée → confirmée ou refusée ; modification substantielle → nouvelle révision et nouvel accord. |
| Revue interne | En attente → acceptée ou refusée ; modification des éléments contrôlés invalide la revue. |
| Candidature | Préparation → action étudiant (si nécessaire) → envoyée → attente → décision ; preuve de dépôt requise. |
| Décision | Admission/refus final ; admission conditionnelle, complément ou liste d’attente → action/suivi puis nouvelle réponse réelle. |
| Email | En attente → traitement → envoyé ou échec ; reprise temporisée ; alerte si échec persistant. |
| Synchronisation | Planifiée → en cours → succès ou échec ; anomalies en quarantaine ; conserver dernière version valide. |

## Codes machine proposés à valider ensemble
Dossier : OPENED, WAITING_DOCUMENTS, DOCUMENTS_RECEIVED, PREPARING, WAITING_APPROVAL, SELECTING_TARGETS, INTERNAL_REVIEW, APPLYING, SUBMITTED, WAITING_RESPONSE, DECISION_RECEIVED, INACTIVE, CLOSED. Pour bourse sans sélection, passer directement à INTERNAL_REVIEW après accords applicables. Les statuts par candidature restent distincts. Toute transition doit vérifier la garde, écrire l’événement et incrémenter revision dans une transaction. Ne pas utiliser un PATCH de statut libre. Les codes des autres objets doivent être figés avant implémentation.
