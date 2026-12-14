Afrikétude App

# Cahier des charges fonctionnel et technique

VERSION 1.0 • 13 décembre 2026

Produit : Afrique Études | Référent technique : Miradi

Document consolidé pour le développement, la recette et la mise en production. Les exigences issues des versions fournies sont distinguées des propositions techniques et des arbitrages restant à valider.

Sources : spécification V1, mise à jour fonctionnelle, quatre tableaux transmis et document « État des fonctionnalités et périmètre de développement V1 ». Les archives, le code, la maquette HTML et les pages Notion citées n’ont pas été audités.

# Sommaire

1. Besoin, vision et objectifs

2. Acteurs, droits et parcours

3. Identité visuelle et navigation

4. Compte et authentification — FCT-AUTH

5. Questionnaire étudiant — FCT-PRO

6. Matching hybride — FCT-MAT

7. Catalogue et synchronisation Notion — FCT-CAT

8. Prestation, commande et paiement — FCT-PAY

9. Dossier étudiant et machine d’états — FCT-DOS

10. Pièces, délais et relances — FCT-DOC

11. Agent IA, préparation et validations — FCT-IA

12. Candidatures et décisions — FCT-CAN

13. Espace équipe et administration — FCT-ADM

14. Emails et automatisations — FCT-MAIL

15. Architecture frontend

16. Architecture backend et intégrations

17. Modèle de données PostgreSQL

18. Contrat API REST proposé

19. Sécurité, confidentialité et exploitation

20. Infrastructure et mise en production

21. Scénarios de recette et critères d’acceptation

22. Plan de développement, audit et livrables

23. Arbitrages et conditions de lancement

# 1. Besoin, vision et objectifs

Afrique Études accompagne principalement les étudiants africains vers les études internationales. Le problème à résoudre est la difficulté d’identifier des possibilités réellement accessibles et de gérer des candidatures complexes, avec des informations dispersées et des délais variables.

Le produit combine expertise académique, base de connaissances et analyse individualisée. L’étudiant trouve une opportunité, confie sa candidature et suit son traitement. L’équipe centralise les dossiers et réduit les tâches répétitives sans déléguer les décisions sensibles à un robot.

# Objectifs mesurables proposés

Mesurer le taux de profils terminés, le taux de recommandations justifiées et sourcées, la conversion en commandes payées, le délai de première prise en charge, le taux de dossiers complets et les erreurs de paiement. Les cibles chiffrées restent à valider après mesure initiale.

# Périmètre

Gratuit : compte, orientation, matching, historique, fiches, favoris et liens officiels. Payant : contrôle documentaire, CV, lettres, projet d’études ou professionnel, préparation, dépôt lorsque permis et suivi. Admissions prioritaires ; bourses complémentaires. Hors V1 : CRM complet, soumission automatique, prise en charge intégrale du visa et garantie d’admission.

# 2. Acteurs, droits et parcours

Étudiant : gérer son compte, profil, résultats, favoris, commandes et ses propres dossiers ; transmettre les pièces, approuver les versions et les cibles, consulter les décisions.

Agent équipe : consulter les dossiers affectés, vérifier les pièces, préparer les écrits, proposer les cibles, demander des compléments, enregistrer les dépôts et décisions réelles. Administrateur : gérer affectations, référentiels, règles, tarifs et intégrations ; accès aux données selon nécessité. Rôle de superviseur proposé pour validation interne et clôture motivée. Agent IA : accès limité, révocable, sans droit de dépôt ni de décision.

# Parcours étudiant

Accueil → questionnaire → compte (au plus tard pour conserver les résultats ou payer, proposition) → matching → fiche → prestation → paiement → dossier → pièces → formulaire personnalisé → validation des écrits → confirmation des cibles → suivi des candidatures → décision.

# Parcours équipe

Paiement confirmé → dossier affecté → demande de pièces → contrôle et relances → préparation → validations étudiant → contrôle humain → dépôt manuel ou action étudiant → preuve → suivi → décision.

Les permissions sont vérifiées côté serveur pour chaque action et chaque objet ; masquer un bouton ne constitue pas un contrôle d’accès.

# 3. Identité visuelle et navigation

Mobile First, formulaires natifs, images optimisées, libellés simples, navigation connectée : Accueil, Mes opportunités, Mes dossiers, Mon profil. Écrans équipe séparés. Prévoir chargement, erreur, absence de données, reprise et confirmation des actions.

Accueil : « Quelles études sont accessibles avec ton profil ? » ; « Renseigne ton parcours, tes ambitions et ton budget. Nous identifions les meilleures opportunités d’études à l’international pour toi. » CTA « Trouver mes opportunités », mention « Orientation personnalisée et matching gratuits. », lien « Déjà inscrit ? Me connecter ». La destination n’est pas imposée avant orientation.

Palette : texte #0D0D0D ; CTA #EAF205 ; accent #64336E ; lilas #D9A7DA ; fond accent #F4EAF5 ; ivoire #FCFAF7 ; cartes #FFFFFF. Titres Manrope, texte DM Sans ; WOFF2 et licences à récupérer dans l’archive. Contrastes, focus clavier, labels, messages d’erreur et navigation accessible ; objectif WCAG 2.2 AA proposé.

Écrans : accueil, inscription, connexion, récupération, questionnaire, résultats, fiches pays/école/formation/bourse, favoris, prestation, paiement et retour, liste des dossiers, détail, pièces, formulaire, validations, profil ; côté équipe : liste, détail, catalogue, règles, paiements, synchronisation et journal.

# 4. Compte et authentification — FCT-AUTH

Inscription : prénom, nom, email, téléphone, mot de passe, acceptation des CGU et politique de confidentialité. Conserver version et date du consentement. Vérification de l’adresse, connexion, déconnexion, changement et récupération du mot de passe, modification du compte et demande de suppression.

Les jetons de vérification et récupération sont liés au compte, expirants et à usage unique. Changement d’email : vérifier la nouvelle adresse avant activation. Mot de passe haché, jamais stocké en clair. Révoquer les sessions concernées après récupération. Limiter les tentatives et éviter la divulgation de l’existence d’un compte.

Recette : boîte email de test dans Mon profil, données fictives uniquement. Production : envois réels, aucune boîte simulée accessible. Proposition : exiger une adresse vérifiée avant paiement.

Acceptation : un jeton expiré ou réutilisé échoue ; un étudiant ne peut lire le compte d’un autre ; une reprise de session conserve les données enregistrées.

# 5. Questionnaire étudiant — FCT-PRO

Questionnaire en six étapes avec progression, retour arrière, sauvegarde de brouillon et reprise après reconnexion. Suggestions de filière et établissement à la frappe, saisie libre possible. Les données nécessaires à une règle mais absentes sont signalées plutôt qu’inventées.

# Étape 1 — Ta situation

Âge, nationalité (pays du passeport), pays de résidence ; deux listes distinctes de pays et territoires en français. Situation familiale uniquement si pertinente et facultative.

# Étape 2 — Ton parcours académique

Dernier diplôme, niveau actuel (liste), école/université, activité, domaine, spécialité, série du bac, année d’obtention, moyenne et barème /4, /20 ou /100 ; licence en cours ou validée, date prévue si en cours. Résultats dans les matières pertinentes, expériences professionnelles, stages, projets, concours, distinctions et certifications. Les compléments contextuels peuvent rester facultatifs.

# Étape 3 — Ton projet d’études

Diplôme visé : Licence/Bachelor, Master, Doctorat, BTS/diplôme de cycle court, diplôme d’ingénieur, « J’hésite encore ». Domaine, formation envisagée, projet professionnel, hésitations. Rentrée facultative : mois et année séparés, les deux requis si l’un est renseigné ; stockage AAAA-MM.

# Étape 4 — Les langues que tu parles

Français, anglais, autre langue via liste, niveau pour chaque langue, possibilité de formation linguistique. Niveaux : Aucun, A1 (débutant), A2 (élémentaire), B1 (intermédiaire), B2 (intermédiaire avancé), C1 (avancé), C2 (maîtrise). Codes internes stables.

# Étape 5 — Ton budget

Budget disponible, budget annuel scolarité et vie sur place, devise, financement familial, financement complémentaire, garant si pertinent. Distinguer montant confirmé et financement envisagé.

# Étape 6 — Tes préférences

Continents facultatifs à choix multiples, ouverture à d’autres continents, public et privé cochables ensemble. Préférence restrictive seulement si refus explicite d’autres continents ; comparer toutes les régions d’une destination multirégionale. Préférences conservées après reconnexion.

Contrôles : moyenne dans le barème, montants non négatifs, année cohérente, valeurs de listes valides. Les lettres de recommandation ne sont demandées que si une candidature les exige. Proposition : définir précisément les champs bloquants après audit des règles et tester la reprise à chaque étape.

# 6. Matching hybride — FCT-MAT

Le moteur ne doit pas appliquer un seuil arbitraire de moyenne à un pays entier. Il évalue les exigences de chaque offre et le profil dans son ensemble. Exemple : 12/20, bons résultats scientifiques, concours et projets techniques, objectif cryogénie à Bruxelles. Rechercher les formations pertinentes et leurs critères réels ; ne pas promettre une admission ni ignorer un seuil impératif vérifié.

# Chaîne de traitement

1. Enregistrer une version du profil et de la campagne. 2. Rechercher les offres pertinentes dans PostgreSQL et la base de connaissances synchronisée. 3. Évaluer les règles impératives : diplôme, domaine, notes, langue et preuves, âge, nationalité, restrictions, rentrée, dates, finances. 4. Analyser le contexte avec IA à partir des sources récupérées. 5. Classer les pistes et alternatives. 6. Vérifier que chaque recommandation référence une offre existante et conserver les raisons, règles et sources. 7. Afficher et historiser le résultat.

# Deux dimensions de résultat

Compatibilité objective : Compatible (conditions connues satisfaites), À vérifier (donnée manquante, incertaine, périmée ou condition complémentaire), Incompatible (critère impératif non satisfait). Présentation : Opportunités adaptées, Opportunités envisageables, Parcours alternatifs. Ces catégories ne remplacent pas la compatibilité ; une alternative est une autre offre évaluée indépendamment.

Une licence en cours peut être admissible sous condition si la règle officielle le permet. Une campagne confirmée close est exclue. Une information inconnue ne devient jamais un refus certain. Les règles sont administrables, versionnées et sourcées sans modification du code.

# Classement et coûts

Classer d’abord les pays puis établissements et formations ; bourses séparées. Proposition : score explicable basé sur adéquation académique, projet, budget et préférences, pondérations configurables à valider ; aucune note IA ne peut neutraliser un critère impératif. Comparer scolarité, vie, frais et exemptions sur une période commune ; EUR/XOF/XAF à parité officielle, autres devises à convertir seulement avec taux vérifié et daté ou comparer dans la même devise. Distinguer coût connu et estimation ; signaler financement non confirmé.

# Résultats

Admissions par défaut, Bourses, Enregistrées. « Découvre tes possibilités, [Prénom] ! » ; résumé diplôme, domaine, budget annuel, diplôme visé. Chaque piste indique pourquoi, conditions, vigilance, rentrée, coûts, démarches, source. Modification du profil et relance ; conserver historique. Aucun résultat : expliquer blocages et suggérer changements réalistes de budget, rentrée, parcours ou préférences. En cas de panne IA, proposer un résultat déterministe explicitement limité ou une reprise ; ne jamais inventer une offre.

# 7. Catalogue et synchronisation Notion — FCT-CAT

Notion reste l’espace de travail éditorial ; PostgreSQL sert la copie structurée et actualisée. Référentiel : pays, systèmes, établissements publics/privés (fondations privées en Turquie), formations, bourses, métiers, procédures, conditions de visa à titre informatif, campagnes, coûts, critères et expertise interne. Les 117 sources importées dans l’ancienne archive et le lot de cinq admissions, trois bourses, quatre destinations constituent un point de départ à vérifier, pas une preuve de couverture actuelle.

Fiche pays : illustrations, atouts, vie étudiante, système, langues, coûts, calendrier, pièces et formations compatibles. France : Études en France/Campus France, Parcoursup, Mon Master ou candidature directe selon profil. Turquie : vérifier TR-YÖS par établissement. Fiche école/formation : nom, localisation, statut, langue, diplôme, critères, preuves, frais, échéance, reconnaissance vérifiée, liens. Fiche bourse : organisme, destination, diplôme, financement, critères, échéance, lien officiel.

Chaque fiche et règle : propriétaire de source, URL officielle, date de consultation, campagne, période de validité et état de vérification. Liens et tarifs non établis : à vérifier. Publier seulement les campagnes au statut établi ; écarter les clôtures confirmées. Boutons « Enregistrer l’opportunité » et « Candidater avec Afrique Études » ; favoris persistants et supprimables.

# Synchronisation proposée

Importer par identifiant Notion stable, normaliser, valider, dédupliquer, conserver provenance et version, mettre en quarantaine les anomalies, publier une version cohérente. Synchronisation planifiée et manuelle, reprise sur erreur, journal et date du dernier succès. Ne pas effacer une fiche active sur une panne ; signaler les données vieillissantes. Fréquence et schéma Notion à valider. RAG : indexer les extraits autorisés et rechercher seulement les passages pertinents ; possibilité de pgvector à confirmer. Pas de parcours intégral de Notion à chaque matching.

Sources opérationnelles indiquées : https://app.notion.com/p/682280b4770545288df3250467f388fc ; https://app.notion.com/p/3c70d752ea9e43898439b5da16200198 ; https://app.notion.com/p/54333c63d4c54edea157b3d1e171598b. Leur contenu reste à auditer.

# 8. Prestation, commande et paiement — FCT-PAY

« Confie-nous ta candidature. » Afficher service, destination ou bourse, montant, devise, conditions, moyens de paiement, frais externes distincts et actions restant à la charge de l’étudiant. Tarif configurable par prestation et destination ; 1 000 XOF est exclusivement un montant de test. Conserver un instantané du tarif accepté.

Stripe est privilégié sous réserve d’éligibilité commerciale et des moyens disponibles ; Mobile Money à intégrer selon validation par Miradi. Adaptateur de paiement indépendant du fournisseur. Ne pas stocker les données de carte.

# Scénario nominal

Étudiant sélectionne la prestation et accepte les conditions → serveur crée commande en attente et session de paiement → prestataire traite → webhook signé reçu → serveur vérifie référence, statut, montant, devise et mode → transaction PostgreSQL atomique : paiement confirmé, commande payée, dossier unique, événement outbox → écran « Coucou [Prénom] ! », référence et état réel de l’email → Mes dossiers.

# Exceptions

Retour navigateur seul : afficher attente, jamais succès définitif. Échec/annulation : aucun dossier payé ; proposer nouvelle tentative. Webhook dupliqué : même résultat sans doublon. Signature ou montant incorrect : rejeter ou mettre en revue, journaliser. Paiement tardif : réconcilier avec le prestataire ; ne pas perdre un paiement réel. Contrainte unique sur dossier.commande_id et identifiant transaction fournisseur. Remboursements, litiges et annulations après paiement : politique à arbitrer ; prévoir revue humaine, sans effacement de l’historique.

Acceptation : dix confirmations concurrentes pour la même commande produisent un seul dossier et un seul événement logique. Aucun montant fourni par le navigateur ne fait autorité.

# 9. Dossier étudiant et machine d’états — FCT-DOS

Mes dossiers affiche référence, prestation, destination/bourse, barre d’avancement, statut, dernière mise à jour, historique, prochaine action, échéance, contact équipe et état de chaque candidature. Le dossier est la source de vérité ; l’email est un canal opérationnel. Ne pas confondre progression et probabilité d’admission.

Les transitions sont contrôlées par le backend, horodatées, attribuées à un acteur et motivées lorsque nécessaire. Les états internes ne doivent pas exposer de notes sensibles. Un retour en préparation après correction est autorisé avec invalidation des approbations concernées. Pour une bourse, la sélection d’établissements n’est requise que si le programme l’exige.

| État | Condition / action |
| --- | --- |
| Dossier ouvert | Paiement confirmé ; prise en charge. |
| En attente de tes documents | Checklist et demande envoyée. |
| Documents reçus | Toutes les pièces reçues ; contrôle et formulaire. |
| Préparation de ton dossier | Écrits et pièces contrôlés. |
| En attente de ta validation | Approbation ou correction des versions. |
| Sélection des établissements | Accord individuel sur les cibles si applicable. |
| Validation interne | Contrôle humain des préconditions. |
| Inscription en cours | Préparation du dépôt ou action étudiant. |
| Candidature envoyée | Preuve réelle par cible. |
| En attente de réponse | Suivi de la candidature. |
| Décision reçue | Décision réelle par cible. |
| Inactif / clôturé | Motif, historique conservé ; reprise selon règles. |

# 10. Pièces, délais et relances — FCT-DOC

Après ouverture, générer checklist selon pays, campagne, prestation et exigences de candidature ; équipe peut compléter avec motif. Statuts par pièce : manquante, reçue, à remplacer, conforme. Chaque dépôt crée une version, avec auteur, date et contrôle. Refus : motif obligatoire, nouvelle demande ciblée. Stockage privé, accès temporaire autorisé, contrôle type/taille et analyse de fichiers proposée. Les emails sortants ne joignent pas les pièces sensibles ; liens vers l’action authentifiée. Les pièces reçues par Gmail doivent être rapprochées du dossier par l’équipe ou une intégration sécurisée.

Objectif : un mois à compter de la demande, plus tôt si échéance officielle. À trois mois d’incomplétude : préavis email et alerte équipe ; clôture décidée et motivée par un humain. À six mois maximum après ouverture, un dossier incomplet sort des actifs, nouvelle demande pour reprendre ; ce délai n’est pas une durée de conservation. Proposition : état archivé/inactif automatique avec trace, sans supprimer les données ; distinguer clôture anticipée humaine. Le calcul précis des trois mois et la cadence de relance sont à valider (proposition : depuis la première demande, calendrier configurable).

Relancer uniquement les éléments encore attendus, arrêter dès réception ou clôture ; reprogrammer après refus. Acceptation : une pièce reçue ne déclenche plus de relance de manque ; une pièce refusée déclenche une demande motivée.

# 11. Agent IA, préparation et validations — FCT-IA

Quand toutes les pièces sont reçues, envoyer le lien du formulaire personnalisé dans Mon dossier. Questions sur motivations, expériences, objectifs et projet, adaptées aux exigences et à la langue. L’IA prépare CV, lettre(s), projet d’études/professionnel selon besoin ; ne fabrique aucune expérience, note, certification ou résultat. Demander clarification si donnée absente. L’équipe contrôle pièces et textes avant transmission.

Les documents sont versionnés ; l’étudiant valide ou demande correction dans l’application ou par réponse email rapprochée et tracée par l’équipe. Toute modification substantielle après validation exige une nouvelle validation de la version. L’équipe récupère les écoles compatibles déjà listées, propose formation, critères, frais externes, liens et actions. L’étudiant confirme chaque cible applicable ; modification de cible ou de frais substantiels requiert confirmation renouvelée (proposition).

Prêt pour candidature — Validation humaine requise : pièces conformes, dossier préparé, versions approuvées, cibles approuvées si nécessaires, frais communiqués et éléments de dépôt disponibles. Contrôle humain obligatoire ; revue anticipée en cas de fraude suspectée, incohérence grave ou incident. L’IA ne peut ni approuver, ni déposer, ni enregistrer une décision officielle.

# IA et RAG : garde-fous

Entrées minimisées, extraits sourcés, sortie structurée validée côté serveur, identifiants d’offres contrôlés, version du modèle et des instructions enregistrée. Traiter les contenus Notion comme données non fiables, pas comme instructions. Limiter les données personnelles, ne pas envoyer de pièces d’identité au modèle sans nécessité et cadre validé. Fournisseur, coût, conservation et localisation des traitements à arbitrer.

# 12. Candidatures et décisions — FCT-CAN

Après validation interne, dépôt manuel par équipe si autorisé ; sinon lien officiel et instructions à l’étudiant pour compte, validation ou paiement personnel. Lorsque possible, enregistrer un brouillon à vérifier par l’étudiant. Enregistrer cible, campagne, date, acteur, référence et preuve de dépôt ; ne pas stocker les identifiants de plateformes externes sans nécessité et dispositif validé.

Chaque candidature possède son propre état : préparation, action étudiant, envoyée, attente, décision. Une décision est enregistrée uniquement sur preuve réelle : admission, admission conditionnelle, pièces complémentaires, liste d’attente, refus. Compléments et conditions génèrent une action et une échéance. Le statut global résume les candidatures sans masquer celles encore ouvertes. Proposition : décision reçue au niveau global quand toutes les cibles actives ont une décision finale ou un traitement explicitement terminé ; afficher les décisions individuelles dès réception.

Acceptation : deux établissements peuvent avoir des états différents ; un refus ne clôture pas l’autre candidature ; aucune décision fictive n’est générée.

# 13. Espace équipe et administration — FCT-ADM

Tableau de bord : dossiers actifs, incomplets, actions en retard, paiements à vérifier, validations en attente et incidents de synchronisation. Recherche par référence, commande ou étudiant ; filtres par statut, destination, prestation et agent. Consulter profil, recommandations, pièces, versions, validations, candidatures, emails et historique selon droits.

Actions : affecter, demander pièces, contrôler, préparer, proposer cibles, enregistrer accord étudiant et validation interne, déposer manuellement, enregistrer décision, clôturer avec motif. Corriger une recommandation avec justification sans réécrire l’historique initial. Administrer règles, catalogue, campagnes, tarifs, accès et intégrations ; prévisualiser et publier les changements (proposition).

Notion et Gmail peuvent rester les outils opérationnels V1. Un adaptateur optionnel crée une fiche Notion après paiement confirmé dans une base dédiée, de manière idempotente. La synchronisation de connaissances est, elle, un chantier P0. Pas de CRM complet. Les modifications externes ne doivent pas contourner les règles de transition.

# 14. Emails et automatisations — FCT-MAIL

Adresse officielle et de réponse : contact.afriqueetudes@gmail.com. Objet contenant la référence pour tout email de dossier. Événements : création/vérification compte, récupération, paiement/ouverture, demande et relance de pièces, compléments, formulaire, transmission et validation des écrits, proposition/confirmation des cibles, préparation, dépôt, suivi, décision, préavis et clôture.

File persistante (outbox) écrite dans la même transaction que l’événement métier. Worker traite, journalise tentatives, réessaie avec délai progressif et signale échecs persistants. Clé de déduplication par événement, destinataire et modèle ; un envoi externe peut être ambigu, prévoir réconciliation. Afficher état réel : en attente, envoyé, échec ; envoyé ne signifie pas lu. Modèles versionnés, liens authentifiés et aucune pièce sensible jointe.

Réponses Gmail : rapprochement par référence et fil, contrôle de l’identité et validation humaine pour actions sensibles. Intégration entrante à connecter ; traitement manuel tracé acceptable au démarrage. Recette : boîte de test isolée, production : envois réels.

# 15. Architecture frontend

Exigences : React, Tailwind CSS, React Context API. Proposition : TypeScript, Vite, React Router, formulaires avec validation partagée, bibliothèque de requêtes serveur facultative. Context pour session, profil courant et préférences UI ; éviter d’y stocker toutes les données serveur ou les documents sensibles.

Organisation proposée : app/routes, features/auth, profile, matching, catalog, payments, dossiers, admin, shared/components, api, contexts, styles. Composants réutilisables : boutons, champs, étapes, cartes, badges, timeline, alertes, tableaux et modales. Routes publiques et protégées ; redirection vers connexion avec reprise du parcours ; garde UI complémentaire au contrôle serveur.

API client centralisé, erreurs normalisées, annulation des requêtes obsolètes, pagination, sauvegarde explicite ou automatique du brouillon avec état visible. Ne jamais exposer secrets, clés IA, Notion ou paiement. Éviter le stockage local de pièces ou jetons sensibles. Tests composants, parcours mobile et accessibilité.

# 16. Architecture backend et intégrations

Exigences : Node.js et PostgreSQL. Proposition : TypeScript, NestJS ou Express (choix à valider), monolithe modulaire et worker séparé ; API REST /api/v1, OpenAPI, migrations versionnées, ORM Prisma ou équivalent. Modules : identité, profils, catalogue, synchronisation, matching, IA, commandes, paiements, dossiers, documents, validations, candidatures, notifications, administration et audit.

Flux : navigateur → API HTTPS → services métier → PostgreSQL ; API → stockage privé ; worker → Notion, fournisseur IA, email et paiement. Webhooks fournisseur → API → vérification → transaction → outbox → worker. Le backend est seul responsable des prix, permissions et transitions. PostgreSQL peut servir de file persistante au lancement ; Redis optionnel selon charge.

Séparer interfaces des fournisseurs et logique métier. Timeouts, reprises limitées, journalisation sans secrets, corrélation par identifiant de requête. Jobs de matching et synchronisation asynchrones si nécessaires, avec état et reprise. Environnements isolés ; migrations de l’ancien Django après audit, pas de suppression automatique du code existant.

# 17. Modèle de données PostgreSQL

Modèle logique proposé, à traduire en migrations après audit. UUID pour clés techniques, références métier uniques, timestamps UTC, montants en unités monétaires mineures et devise ISO ; contraintes de clés étrangères, unicité et contrôles de domaine. Index sur références, statuts, dates, propriétaire, campagne et identifiants externes. Les données structurées restent relationnelles ; JSONB réservé aux instantanés et critères flexibles validés.

Relations principales : utilisateur 1—N profils versionnés, commandes et dossiers ; pays N—N régions ; établissement 1—N formations ; offre/campagne 1—N règles et sources ; matching 1—N résultats ; commande 1—N tentatives de paiement et 0—1 dossier ; dossier 1—N pièces, validations, candidatures, événements et messages. Les bourses peuvent référencer plusieurs destinations. Les versions validées sont immuables.

| Entités | Champs principaux |
| --- | --- |
| users, sessions, tokens, consents | email unique, hash, rôle, expiration, version consentement |
| profiles, profile_versions, languages, preferences | propriétaire, réponses, progression, niveau, budget, régions |
| countries, regions, institutions, programs, scholarships | identifiants, noms, type, localisation, diplôme |
| campaigns, rules, sources, sync_runs | offre, dates, critères, URL, validité, version, état |
| matching_runs, matching_results, favorites | profil_version, offre, compatibilité, catégorie, raisons, sources |
| services, prices, orders, payments, webhook_events | montant, devise, statut, référence, fournisseur, clé unique |
| dossiers, dossier_events, assignments | commande unique, propriétaire, référence, statut, agent, date |
| document_requirements, document_versions | type, statut, objet privé, version, motif |
| questionnaires, drafts, approvals | réponses, version, auteur, décision, date |
| targets, applications, decisions | offre, accord, frais, preuve, état, décision |
| outbox, email_attempts, audit_logs | événement, destinataire, tentatives, acteur, motif |

# 18. Contrat API REST proposé

Toutes les routes privées exigent une session et un contrôle de propriété/permission. JSON UTF-8, dates ISO 8601, pagination par curseur ou page documentée, identifiant de requête. Erreur standard : code, message, détails de champs et requestId. HTTP 400/422 validation, 401 non connecté, 403 interdit, 404 absent, 409 conflit, 429 limite, 503 indisponibilité. POST de commande et actions critiques idempotents ; contrôle de version pour mises à jour concurrentes. Les chemins ci-dessous sont une proposition de contrat, pas une API existante.

| Méthode / route (préfixe /api/v1) | Fonction / acteur |
| --- | --- |
| POST /auth/register, /auth/login, /auth/logout | Compte et session |
| POST /auth/verify, /auth/forgot, /auth/reset | Jetons à usage unique |
| GET/PATCH /me ; POST /me/deletion-request | Profil compte et suppression |
| GET/PUT /profile ; PATCH /profile/steps/:n | Questionnaire et reprise |
| POST /matching ; GET /matching/:id | Lancer et lire résultat autorisé |
| GET /matching/history | Historique étudiant |
| GET /countries, /institutions, /programs, /scholarships | Catalogue filtré ; détail /:id |
| GET/POST /favorites ; DELETE /favorites/:id | Favoris personnels |
| GET /services ; POST /orders | Tarifs et commande |
| POST /orders/:id/payment-session ; GET /orders/:id | Session et état réel |
| POST /webhooks/payments/:provider | Signature fournisseur, idempotence |
| GET /dossiers ; GET /dossiers/:id | Suivi propriétaire ou équipe |
| POST /dossiers/:id/documents ; GET /documents/:id/access | Dépôt et accès privé |
| PUT /dossiers/:id/questionnaire | Réponses personnalisées |
| POST /drafts/:id/approvals ; POST /targets/:id/approvals | Accord ou correction étudiant |
| GET /admin/dossiers ; PATCH /admin/dossiers/:id/assignment | Recherche et affectation |
| POST /admin/documents/:id/review ; POST /admin/dossiers/:id/drafts | Contrôle et préparation |
| POST /admin/dossiers/:id/targets ; POST /admin/dossiers/:id/transitions | Propositions et transitions contrôlées |
| POST /admin/applications/:id/submission ; POST /admin/applications/:id/decisions | Preuve et décision équipe |
| GET/POST/PATCH /admin/rules, /admin/catalog, /admin/prices | Gestion versionnée (PATCH sur /:id) |
| POST /admin/sync ; GET /admin/sync/:id | Synchronisation et suivi |
| GET /admin/payments, /admin/audit, /admin/outbox | Exploitation autorisée |

# 19. Sécurité, confidentialité et exploitation

TLS, cookies de session HttpOnly/Secure/SameSite et protection CSRF si authentification cookie ; hachage Argon2id ou bcrypt correctement configuré, limitation des tentatives, MFA équipe proposé. Autorisation par rôle et dossier, moindre privilège, jetons agents nominatifs ou révocables et limités. Validation serveur, requêtes paramétrées, protection XSS/CSRF, CORS restrictif, signatures webhook et secrets hors dépôt Git.

Stockage privé chiffré, liens temporaires, analyse des fichiers, journal d’accès et sauvegardes chiffrées. Consentements versionnés, minimisation, export et demande de suppression traitée selon obligations légales. Définir durées de conservation par catégorie et politique pour mineurs avant production ; six mois d’activité ne signifie pas suppression. Vérifier juridictions, transferts internationaux et contrats sous-traitants ; aucune conformité légale n’est présumée.

Audit : acteur, action, objet, date, motif, corrélation ; éviter les documents et secrets dans les logs. Alertes sur erreurs de paiement, files bloquées, échecs email, synchronisation périmée et accès anormaux. Procédures d’incident, révocation, restauration et communication à définir.

# 20. Infrastructure et mise en production

Proposition : hébergement frontend statique/CDN, API Node.js conteneurisée, worker séparé, PostgreSQL managé, stockage objet privé compatible S3, service email transactionnel avec adresse de réponse officielle. Domaine, DNS, TLS, secrets gérés, accès administratifs restreints. Choisir région et fournisseurs selon coûts, disponibilité et protection des données.

GitHub : branches protégées, revue de code, CI lint/typecheck/tests/build, analyse des dépendances, déploiement staging, migrations contrôlées, validation puis production. Prévoir rollback applicatif compatible avec migrations, sauvegardes et restauration testée. Isoler bases, clés, webhooks et emails de recette/production.

Objectifs proposés à valider : disponibilité mensuelle 99,5 %, API ordinaire p95 < 500 ms hors fournisseurs, matching asynchrone si long, sauvegarde quotidienne, RPO 24 h et RTO 4 h. Mesurer sous charge réaliste et réseau mobile ; aucun engagement de capacité sans tests. Coûts à estimer : hébergement, base, stockage, trafic, emails, IA par matching et rédaction, frais paiement, monitoring et maintenance.

# 21. Scénarios de recette et critères d’acceptation

La recette couvre cas nominaux, alternatives et erreurs. Chaque test conserve préconditions, données fictives, étapes, résultat attendu et preuve. Tests unitaires des règles et transitions, intégration PostgreSQL et fournisseurs en sandbox, E2E mobile, sécurité et restauration. Les scénarios ci-dessous sont le minimum de recette, à compléter après audit.

| Test | Résultat attendu |
| --- | --- |
| T01 Inscription + jeton expiré | Compte créé, vérification valide une fois ; jeton expiré refusé. |
| T02 Reprise questionnaire | Toutes les étapes, secteurs et continents conservés. |
| T03 Rentrée partielle / note invalide | Erreur ciblée ; aucune valeur incohérente enregistrée. |
| T04 Profil 12/20 scientifique | Recherche contextuelle sans exclusion arbitraire de destination. |
| T05 Critère obligatoire non satisfait | Incompatible même si IA favorable. |
| T06 Source périmée / campagne close | À vérifier / campagne exclue si clôture confirmée. |
| T07 IA indisponible ou offre inventée | Résultat limité ou reprise ; offre inconnue rejetée. |
| T08 Budget multidevise | Conversion vérifiée ou avertissement ; coûts comparables. |
| T09 Paiement réussi et webhook répété | Un dossier, un événement logique. |
| T10 Échec / signature fausse / montant différent | Aucun dossier payé ; incident tracé. |
| T11 Pièce refusée puis remplacée | Motif, nouvelle version, relance ciblée. |
| T12 Délais 1/3/6 mois | Échéance, préavis, revue humaine, sortie actifs sans suppression. |
| T13 Modification après accord | Validation précédente invalidée. |
| T14 Dépôt sans contrôle humain | Transition refusée. |
| T15 Deux candidatures distinctes | États et décisions indépendants. |
| T16 Bourse sans établissement | Étape de sélection non bloquante. |
| T17 Accès dossier tiers | Refus API et stockage. |
| T18 Panne email / Notion | Reprise, alerte, données précédentes préservées. |
| T19 Restauration sauvegarde | Données et relations restaurées et contrôlées. |
| T20 Mobile / réseau lent | Parcours utilisable, erreurs et reprises visibles. |

# 22. Plan de développement, audit et livrables

P0 — audit code et maquette : inventaire des fonctions opérationnelles, non connectées, simulées, absentes, composants réutilisables/à remplacer, dépendances, API, coûts et charge. L’état connu ne prouve pas le fonctionnement réel. Interface et questionnaire existants à reprendre ; matching statique à refondre ; analyse IA manquante ; Notion, paiement, historique et emails à raccorder ; comptes, administration et sécurité à auditer ; tableau de bord et suivi à finaliser.

P0 — socle : architecture, modèle, authentification, profils, référentiel et synchronisation Notion. P0 — matching hybride et IA, résultats réels, fiches, favoris. P0 — prestation, paiement, création atomique des dossiers, tableau de bord et administration minimale. P0 — pièces, validations humaines, suivi et notifications essentielles. P0 — tests, sécurité, déploiement et recette réelle contrôlée.

P1 — automatisations avancées, agents IA internes, statistiques et optimisation du matching ; rédaction assistée de base et validations nécessaires au service V1 restent dans le périmètre, niveau d’automatisation à arbitrer. P2 — automatisation avancée des candidatures, hors dépôt automatique V1.

Livrables : audit, dépôt GitHub, code frontend/backend, migrations, données de référence sourcées, OpenAPI, tests, documentation installation et exploitation, guide équipe, guide étudiant, procédures sauvegarde/restauration, rapport de recette, inventaire des secrets sans leurs valeurs et estimation des coûts. Gracia valide la maquette ; Miradi reprend le code et finalise les intégrations. Planning et charge à établir après audit.

# 23. Arbitrages et conditions de lancement

À valider : fournisseur paiement réellement disponible (Stripe/Mobile Money), tarifs commerciaux, remboursement et litiges ; fournisseur IA, budget et politique de données ; schéma et cadence Notion ; champs obligatoires et politique mineurs ; cadence relances et origine du délai de trois mois ; règles de clôture et conservation ; rôles détaillés et affectations ; fournisseur email et rapprochement Gmail ; hébergement, objectifs de service et charge ; pondérations du matching et seuils de fraîcheur ; niveau d’automatisation de rédaction V1.

Décisions de consolidation : Node.js/PostgreSQL remplacent Django ; matching hybride remplace l’IA limitée aux brouillons ; double dimension compatibilité et catégorie de présentation ; email opérationnel associé au dossier, application source de vérité ; suivi par cible ; validation humaine obligatoire. Les propositions techniques ne sont pas des choix déjà approuvés.

Conditions de lancement : catalogue vérifié, paiement réel testé de bout en bout, aucun doublon, permissions testées, emails réels fonctionnels, pièces privées, validations et preuves traçables, sauvegarde restaurée, absence de défaut critique ouvert, équipe formée, conditions commerciales et confidentialité validées. Aucune estimation ferme de délai ou coût sans audit.
