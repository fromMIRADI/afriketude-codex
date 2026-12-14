Afrikétude App

# Analyse et conception

Version 1.1 • Décembre 2026 • Afrique Études

Référence : Cahier des charges fonctionnel et technique V1.0, 13 décembre 2026.

# 1. Analyse du besoin

# 1.1 Contexte et objectifs

Les étudiants doivent identifier des études internationales accessibles malgré la dispersion des critères, des coûts et des calendriers. Afrique Études doit centraliser les dossiers, réduire les tâches répétitives et conserver le contrôle des décisions sensibles. Le produit relie orientation gratuite, accompagnement payant et suivi des candidatures.

| Objectif | Indicateur de réussite |
| --- | --- |
| Orientation pertinente | Recommandations sourcées, critères explicables et profils terminés. |
| Conversion commerciale | Commandes payées, aucun dossier dupliqué. |
| Efficacité opérationnelle | Délai de prise en charge, dossiers complets, actions en retard. |
| Confiance | Traçabilité, accès privés, décisions réelles et validations humaines. |

Périmètre : admissions prioritaires, bourses complémentaires, matching hybride, paiement, documents, rédaction assistée, dépôt manuel et suivi. Hors V1 : CRM complet, dépôt automatique, visa intégral et garantie d’admission. Les cibles quantitatives sont à valider.

# 1.2 Acteurs

| Acteur | Responsabilités |
| --- | --- |
| Visiteur | Découvrir le service, commencer le questionnaire, créer un compte. |
| Étudiant | Profil, matching, favoris, paiement, pièces, accords et suivi de ses dossiers. |
| Agent équipe | Dossiers affectés, contrôle, préparation, propositions, dépôt et décisions réelles. |
| Superviseur (proposé) | Contrôle interne, revue des incidents et clôture motivée. |
| Administrateur | Rôles, affectations, catalogue, tarifs, intégrations et exploitation. |
| Agent IA / worker | Analyse, brouillons, tâches automatisées dans un périmètre limité. |
| Systèmes externes | Notion, prestataire de paiement, email, stockage et fournisseur IA. |

# 1.3 Besoins fonctionnels

| ID / domaine | Exigences et résultat attendu |
| --- | --- |
| BF01 Identité | Inscription, consentement versionné, vérification email, sessions, récupération et modification du compte. |
| BF02 Orientation | Six étapes sauvegardées : situation, parcours, projet, langues, budget, préférences. Suggestions et saisie libre. |
| BF03 Matching | Évaluer les règles impératives puis le contexte IA/RAG ; classer pays et formations, bourses séparées ; expliquer les résultats et conserver l’historique. |
| BF04 Catalogue | Fiches pays, écoles, formations, bourses, campagnes, sources et favoris ; synchroniser Notion sans perdre les données valides. |
| BF05 Commerce | Afficher service et frais distincts, créer commande, lancer paiement et confirmer côté serveur. |
| BF06 Dossier | Référence unique, statut, historique, échéances, actions, suivi par cible. |
| BF07 Pièces | Checklist adaptée, dépôt privé, versions, contrôle, refus motivé et relances ciblées. |
| BF08 Rédaction | Formulaire personnalisé après réception des pièces, CV, lettres et projets sans faits inventés. |
| BF09 Validations | Contrôle équipe, approbation des versions par étudiant, correction et accord individuel sur les cibles. |
| BF10 Candidatures | Contrôle humain préalable, dépôt manuel ou action étudiant, preuve, suivi et décisions réelles. |
| BF11 Administration | Recherche, affectation, règles, tarifs, catalogue, incidents, audit et clôture. |
| BF12 Notifications | Emails transactionnels, relances, préavis, reprise sur erreur et rapprochement Gmail. |

# Parcours et exceptions

Étudiant : accueil → questionnaire → compte → matching → fiche → commande → paiement → dossier → pièces → formulaire → validations → suivi. Équipe : affectation → contrôle → préparation → accords → contrôle humain → dépôt → décision. Si aucun résultat, expliquer les blocages ; si paiement en attente, ne pas ouvrir de dossier ; si pièce refusée, demander remplacement ; si IA indisponible, résultat déterministe limité ou reprise.

# 1.4 Besoins non fonctionnels

| ID | Exigence / vérification |
| --- | --- |
| BNF01 Sécurité | TLS, hash Argon2id ou bcrypt, sessions révocables, CSRF, contrôle serveur par objet, MFA équipe proposé. |
| BNF02 Confidentialité | Stockage privé chiffré, URL temporaires, analyse de fichiers, minimisation IA, consentements et conservation définie. |
| BNF03 Performance | Objectif proposé : p95 API ordinaire < 500 ms hors fournisseurs ; matching long asynchrone ; test réseau mobile. |
| BNF04 Disponibilité | Objectif proposé 99,5 % mensuel ; sauvegarde quotidienne, RPO 24 h, RTO 4 h ; restauration testée. |
| BNF05 Accessibilité | Mobile First, labels, focus clavier, contrastes, erreurs lisibles ; WCAG 2.2 AA proposé. |
| BNF06 Fiabilité | Transactions atomiques, idempotence, contraintes SQL, reprise des jobs, journalisation et réconciliation. |
| BNF07 Maintenabilité | Modules séparés, TypeScript proposé, OpenAPI, migrations, tests et CI/CD. |
| BNF08 Traçabilité | Historique horodaté, acteur, motif, sources et versions ; aucun secret dans les journaux. |

# 1.5 Règles de gestion

| ID | Règle |
| --- | --- |
| RG01 | Email unique ; jetons liés au compte, expirants, à usage unique. |
| RG02 | Moyenne entre 0 et barème 4, 20 ou 100 ; budget non négatif ; rentrée mois et année ensemble ou absents. |
| RG03 | Préférences facultatives ; continents restrictifs uniquement si refus explicite ; public et privé cumulables. |
| RG04 | Critère impératif vérifié non satisfait = incompatible ; incertitude = à vérifier ; campagne close exclue. |
| RG05 | IA ne neutralise pas une règle impérative ; chaque piste référence une offre réelle et des sources. |
| RG06 | Coûts comparés sur période commune, conversion vérifiée ; frais externes séparés. |
| RG07 | Prix serveur figé à la commande ; paiement signé, montant et devise vérifiés ; une commande payée = un dossier. |
| RG08 | Pièce refusée : motif et nouvelle version ; relance arrêtée dès réception ou clôture. |

# Règles de gestion — suite

| ID | Règle |
| --- | --- |
| RG09 | Pièces attendues sous un mois depuis la demande, plus tôt si échéance officielle ; à trois mois préavis et revue humaine ; à six mois après ouverture, dossier incomplet hors actifs. |
| RG10 | Chaque version approuvée est immuable ; toute modification concernée exige une nouvelle validation. |
| RG11 | Accord par cible ; sélection d’établissement non obligatoire pour bourse si non exigée. |
| RG12 | Dépôt interdit avant pièces conformes, écrits et cibles approuvés, frais communiqués, éléments disponibles et contrôle humain. |
| RG13 | Décision uniquement sur preuve réelle ; états distincts par candidature ; complément ou liste d’attente ne clôt pas automatiquement. |
| RG14 | Clôture anticipée motivée par humain ; six mois ne signifie pas effacement ; nouvelle demande pour reprise. |
| RG15 | Dossier source de vérité ; accord email rapproché et tracé ; outbox persistante ; aucun document sensible joint aux emails sortants. |
| RG16 | Accès limité par rôle et affectation ; IA sans droit de validation, dépôt ou décision. |
| RG17 | Synchronisation Notion versionnée ; anomalies en quarantaine ; panne ne supprime pas le catalogue actif. |

# 2. Conception

Modèle relationnel normalisé, avec identifiants UUID, dates UTC, montants en unités mineures et devises ISO. Les versions de profil, règles, tarifs et documents permettent de reconstituer une décision passée. Les champs flexibles sont réservés aux critères et instantanés validés.

# Conventions du dictionnaire et du MLD

PK : clé primaire ; FK : clé étrangère ; U : unique ; ? : nullable ; NN : obligatoire. Tous les identifiants sont UUID sauf codes de référence. Les champs created_at et updated_at sont de type timestamptz sur les entités modifiables ; les événements immuables portent created_at. Les noms techniques ci-après constituent une proposition de conception, non un schéma déjà déployé.

# 2.1 Dictionnaire de données et MLD

Chaque ligne définit une relation logique, ses attributs typés et ses contraintes. Les FK pointent vers la PK de la relation nommée. Les tables d’association ont une clé primaire composée sauf indication contraire.

# Identité et orientation

| Relation | Attributs / types | Contraintes |
| --- | --- | --- |
| users | id UUID PK; email text U; password_hash text; first_name text; last_name text; phone text; email_verified_at timestamptz?; status text | Email normalisé ; état pending/active/disabled. |
| roles / user_roles | roles(code text PK, label text); user_roles(user_id FK users, role_code FK roles) | PK composée ; rôles multiples. |
| sessions | id PK; user_id FK users; token_hash text U; expires_at timestamptz; revoked_at timestamptz? | Session révocable. |
| tokens | id PK; user_id FK users; purpose text; token_hash text U; expires_at timestamptz; used_at timestamptz?; pending_email text? | Vérification, changement, récupération. |
| consents | id PK; user_id FK users; policy_type text; version text; accepted_at timestamptz | Historique immuable. |
| profiles | id PK; user_id FK users U; step smallint; status text; current_version_id FK profile_versions? | Étape 1–6 ; brouillon ou complet. |
| profile_versions | id PK; profile_id FK profiles; version int; age smallint?; nationality_id FK countries?; residence_id FK countries?; last_degree text?; current_level text?; school text?; activity text?; field text?; specialty text?; graduation_year int?; grade numeric?; scale int?; degree_status text?; expected_date date? | U(profile_id,version) ; instantané immuable ; moyenne valide. |
| profile_versions (suite) | target_degree text?; target_field text?; target_program text?; career_goal text?; hesitation text?; intake_year int?; intake_month int?; available_budget bigint?; annual_budget bigint?; currency char(3)?; family_funding text?; other_funding text?; guarantor text?; open_regions boolean?; language_training boolean?; context jsonb? | Mois 1–12 ; année et mois ensemble ; contexte académique complémentaire. |
| profile_languages | version_id FK profile_versions; language_code text; level text | PK(version_id,language_code) ; A1–C2/NONE. |
| profile_regions / profile_sectors | version_id FK profile_versions; region_id FK regions / sector text | PK composée ; choix multiples. |

# Catalogue et connaissances

| Relation | Attributs / types | Contraintes |
| --- | --- | --- |
| countries / regions | countries(id PK, code text U, name_fr text, description text?); regions(id PK, name text U) | Pays et territoires ; régions multiples. |
| country_regions | country_id FK countries; region_id FK regions | PK composée. |
| institutions | id PK; country_id FK countries; name text; sector text; city text?; recognition_status text; official_url text? | Public/privé ; reconnaissance vérifiée. |
| programs | id PK; institution_id FK institutions; title text; degree text; field text; language text? | Formation rattachée à une école. |
| scholarships | id PK; title text; organization text; degree text?; funding text? | Bourse indépendante. |
| scholarship_countries | scholarship_id FK scholarships; country_id FK countries | PK composée. |
| campaigns | id PK; program_id FK programs?; scholarship_id FK scholarships?; opens_at date?; closes_at date?; intake text?; status text; version int; notion_key text? | XOR programme/bourse ; état vérifié. |
| sources | id PK; url text; owner text; checked_at timestamptz; valid_until date?; status text; notion_key text? | Provenance et fraîcheur. |
| campaign_sources | campaign_id FK campaigns; source_id FK sources | PK composée. |
| rules | id PK; campaign_id FK campaigns; source_id FK sources; rule_key text; version int; criterion jsonb; mandatory boolean; valid_from date; valid_until date? | U(campaign_id,rule_key,version) ; règles versionnées. |
| costs | id PK; campaign_id FK campaigns; source_id FK sources; kind text; amount bigint?; currency char(3); period text; exemption text? | Scolarité, vie, candidature ; inconnu distinct de zéro. |
| sync_runs / knowledge_chunks | sync_runs(id PK, status text, started_at timestamptz, ended_at timestamptz?, error text?); knowledge_chunks(id PK, source_id FK sources, content text, version int, embedding_ref text?) | Index RAG proposé ; anomalies et reprise. |

# Matching et commerce

| Relation | Attributs / types | Contraintes |
| --- | --- | --- |
| matching_runs | id PK; profile_version_id FK profile_versions; status text; model text?; prompt_version text?; catalog_version text; completed_at timestamptz? | Historique reproductible. |
| matching_results | id PK; run_id FK matching_runs; campaign_id FK campaigns; compatibility text; category text; score numeric?; reasons jsonb; checks jsonb; evidence jsonb | U(run_id,campaign_id) ; raisons et références versionnées. |
| favorites | user_id FK users; campaign_id FK campaigns; created_at timestamptz | PK composée. |
| services / prices | services(id PK, name text, description text, active boolean); prices(id PK, service_id FK services, country_id FK countries?, amount bigint, currency char(3), valid_from timestamptz, valid_until timestamptz?) | Tarifs configurables ; montant positif. |
| orders | id PK; user_id FK users; price_id FK prices; campaign_id FK campaigns; amount bigint; currency char(3); status text; terms_version text; idempotency_key text | U(user_id,idempotency_key) ; prix figé. |
| payments | id PK; order_id FK orders; provider text; provider_tx_id text?; amount bigint; currency char(3); method text; status text; confirmed_at timestamptz? | U(provider,provider_tx_id) ; au plus un succès affecté par commande. |
| webhook_events | id PK; provider text; external_id text; status text; received_at timestamptz; payload_hash text | U(provider,external_id) ; preuve de traitement. |

# Dossiers et documents

| Relation | Attributs / types | Contraintes |
| --- | --- | --- |
| dossiers | id PK; order_id FK orders U; reference text U; status text; opened_at timestamptz; first_request_at timestamptz?; due_at timestamptz?; closed_at timestamptz?; close_reason text?; revision int | Propriétaire via commande ; verrou de version. |
| assignments | id PK; dossier_id FK dossiers; agent_id FK users; assigned_at timestamptz; ended_at timestamptz? | Affectations historisées. |
| dossier_events | id PK; dossier_id FK dossiers; actor_id FK users?; from_status text?; to_status text; reason text?; correlation_id text | Événements immuables. |
| document_requirements | id PK; dossier_id FK dossiers; type text; status text; required boolean; due_at timestamptz? | Checklist par dossier. |
| document_versions | id PK; requirement_id FK document_requirements; version int; storage_key text U; mime text; size_bytes bigint; uploader_id FK users; review_status text; reviewer_id FK users?; review_reason text? | U(requirement_id,version) ; accès privé. |
| questionnaires | id PK; dossier_id FK dossiers; version int; questions jsonb; answers jsonb?; status text | U(dossier_id,version). |
| drafts | id PK; dossier_id FK dossiers; kind text; version int; content_ref text; author_id FK users?; review_status text | Versions immuables après publication. |
| draft_approvals | id PK; draft_id FK drafts; student_id FK users; decision text; reason text?; decided_at timestamptz; channel text | Accord sur version exacte. |

# Candidatures et exploitation

| Relation | Attributs / types | Contraintes |
| --- | --- | --- |
| targets | id PK; dossier_id FK dossiers; campaign_id FK campaigns; revision int; external_fee bigint?; currency char(3)?; instructions text; status text | U(dossier_id,campaign_id,revision) ; cible versionnée. |
| target_approvals | id PK; target_id FK targets; student_id FK users; decision text; decided_at timestamptz; channel text | Accord sur cible exacte. |
| internal_reviews | id PK; dossier_id FK dossiers; reviewer_id FK users; snapshot jsonb; decision text; reason text?; reviewed_at timestamptz | Snapshot des pièces, versions et cibles contrôlées. |
| applications | id PK; target_id FK targets U; status text; submitted_at timestamptz?; external_reference text?; proof_key text?; submitted_by FK users? | Preuve obligatoire avant état envoyé. |
| decisions | id PK; application_id FK applications; kind text; proof_key text; recorded_by FK users; received_at timestamptz; due_at timestamptz?; details text? | Historique des réponses réelles. |
| outbox | id PK; event_key text U; dossier_id FK dossiers?; recipient text; template text; payload jsonb; status text; next_attempt_at timestamptz | Événement persistant, déduplication. |
| email_attempts | id PK; outbox_id FK outbox; status text; provider_id text?; error text?; attempted_at timestamptz | Tentatives horodatées. |
| audit_logs | id PK; actor_id FK users?; action text; object_type text; object_id UUID?; reason text?; correlation_id text | Journal append-only, sans secrets. |

# 2.2 Modèle conceptuel de données (MCD)

Cardinalités Merise : (0,N) = zéro à plusieurs ; (1,1) = exactement un ; (0,1) = facultatif unique. Les schémas sont divisés par domaine pour rester lisibles. Les attributs figurent dans le dictionnaire précédent.

Lecture : un profil appartient à un étudiant ; une version peut générer plusieurs matchings. Une campagne concerne exactement un programme ou une bourse (exclusion mutuelle). Les cardinalités près des entités dans le schéma indiquent le nombre de liens pour une occurrence de cette entité.

# MCD — commerce et traitement

Associations complémentaires : étudiant–favori–campagne (N:N), pays–région (N:N), bourse–pays (N:N), version de profil–langue/préférence (1:N), dossier–agent via affectation (N:N), dossier–revue interne (1:N), cible–accord (1:N), dossier–questionnaire (1:N), outbox–tentative email (1:N).

# Contraintes de cohérence du MLD

FK restrictives sur données historiques ; suppression contrôlée selon politique de conservation. Index sur FK, références, états, échéances et dates de reprise. Index unique partiel pour paiement confirmé affecté. Vérifier que current_version_id appartient au profil et que les approbateurs sont propriétaires du dossier. Les transitions multi-tables utilisent transactions et verrouillage de commande/dossier. Les preuves et snapshots de validation ne sont pas écrasés.

# 2.3 Cycles de vie

# Compte, profil et matching

| Objet | Transitions et conditions |
| --- | --- |
| Compte | En attente → actif après vérification ; actif → désactivé par action autorisée ; sessions révoquées. |
| Profil | Brouillon → complet après contrôles ; modification → nouvelle version ; historique conservé. |
| Matching | En attente → en cours → terminé ou limité/échoué ; reprise sur erreur ; résultat lié à une version du profil. |
| Campagne | Brouillon → vérifiée/publiée → close ; donnée incertaine signalée ; publication après contrôle. |
| Commande | En attente → payée sur confirmation serveur ; échec/annulation → échouée ; nouvelle tentative autorisée selon état réel. |
| Paiement | Créé → en attente → confirmé ou échoué ; anomalie → revue ; réconciliation des confirmations tardives. |

# Dossier — transitions principales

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

# Cycles de vie — pièces, validations et candidatures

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

# Séquence critique : paiement

Le retour navigateur consulte l’état serveur ; il ne déclenche jamais seul la création du dossier. Un webhook répété renvoie le résultat déjà enregistré.

# 2.4 Matrice des rôles et permissions

V = visiteur, E = étudiant, A = agent équipe, S = superviseur proposé, ADM = administrateur, IA = agent logiciel. P = propriétaire, F = dossier affecté, H = autorisation humaine explicite, L = lecture, T = tâche technique limitée, — = interdit. Les droits administratifs ne donnent pas automatiquement accès aux pièces.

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

T* : visiteur limité au brouillon non authentifié ; paiement réservé au service webhook, jamais au modèle IA ; lecture IA limitée aux extraits nécessaires ; synchronisation et audit réservés aux workers autorisés. Le superviseur et la séparation des fonctions sont proposés. Un agent peut enregistrer un accord email réel mais ne peut pas consentir à la place de l’étudiant.

# Contrôle serveur

Authentifier → vérifier rôle → vérifier propriétaire/affectation → vérifier état et préconditions → exécuter transaction → journaliser. Refuser par défaut. Les liens de stockage expirent et ne sont délivrés qu’après contrôle de l’objet.

# 2.5 Architecture de l’application

Décision validée : deux applications métier, quatre codes sources et quatre déploiements indépendants, une base PostgreSQL commune. Les acteurs internes partagent le même frontend et le même backend ; les visiteurs et étudiants disposent de leur propre application.

# Architecture frontend

Deux projets React et Tailwind CSS, chacun avec Context API, client REST, session et routes protégées. Étudiant : accueil, profil, orientation, matching, catalogue, favoris, paiement, dossiers, pièces et accords. Équipe : tableau de bord, affectations, contrôles, rédaction, candidatures, catalogue, tarifs, utilisateurs et audit. TypeScript, Vite et React Router proposés. Aucun secret dans le navigateur.

# Architecture backend

Deux backends modulaires Node.js : contrôleurs REST, services métier, repositories PostgreSQL et adaptateurs externes. NestJS ou Express et ORM Prisma à arbitrer. Les agents IA et workers sont des services techniques, non des utilisateurs du frontend.

# Architecture — responsabilités et API

| Backend étudiant /api/v1 | Backend équipe /api/v1 |
| --- | --- |
| /auth/*, /me, /profile : compte étudiant | /auth/*, /staff : identité interne et RBAC |
| /matching, /matching/:id : analyse | /admin/matching : consultation autorisée |
| /countries, /institutions, /programs, /scholarships, /favorites | /admin/catalog, /admin/sync : référentiel et Notion |
| /services, /orders, /orders/:id/payment-session | /admin/services, /admin/payments : tarifs et rapprochement |
| /webhooks/payments/:provider : confirmation et ouverture | /admin/dossiers : affectation, traitement et clôture |
| /dossiers/:id/documents, /questionnaire : collecte | /admin/documents, /admin/drafts : contrôle et rédaction IA |
| /drafts/:id/approvals, /targets/:id/approvals | /admin/applications : propositions, dépôt et décision |
| /dossiers/:id, /notifications : suivi personnel | /admin/notifications, /admin/audit : relances et journal |

Chaque frontend appelle exclusivement son API. Les deux backends partagent les données validées via PostgreSQL ; aucun accès direct depuis le navigateur. Le webhook est réservé au backend étudiant ; les relances et la synchronisation Notion relèvent du backend équipe. Les workers utilisent des identités techniques limitées.

# Contrats API

OpenAPI distinct pour chaque backend. HTTP 401/403 pour accès non autorisé, 409 pour conflit de version, 422 pour validation, 429 pour limitation, 503 pour indisponibilité. Pagination, identifiant de requête, dates ISO, clés idempotentes et contrôle des transitions.

# Scénario transversal

Étudiant paie → backend étudiant vérifie le webhook et crée commande payée, dossier et événement dans une transaction → équipe lit le dossier et l’affecte → backend équipe enregistre les contrôles → étudiant récupère le statut et valide les versions → équipe dépose et enregistre la décision. Le statut est visible à la prochaine lecture ; aucun mécanisme temps réel n’est présumé.

# Architecture — données et déploiement

| Projet indépendant | Domaine proposé |
| --- | --- |
| afriketude-student-frontend | app.afriketude.com |
| afriketude-student-backend | api.afriketude.com |
| afriketude-admin-frontend | admin.afriketude.com |
| afriketude-admin-backend | api-admin.afriketude.com |

# Base PostgreSQL commune

Schémas logiques proposés : identity, orientation, catalog, commerce, admission, documents, communication, operations, audit. Ils ne constituent pas des bases distinctes. Le MLD précédent reste applicable.

| Rôle SQL proposé | Droits |
| --- | --- |
| student_api_user | Lecture catalogue publié ; opérations étudiant et paiement autorisées. |
| admin_api_user | Traitement opérationnel et configuration selon périmètre. |
| migration_user | DDL uniquement via pipeline contrôlé. |
| backup_user | Sauvegarde selon privilèges minimaux. |

Contrôles par objet dans chaque API, comptes SQL non propriétaires, privilèges minimaux, RLS proposée en défense supplémentaire. Les écritures partagées utilisent transactions, verrouillage et version optimiste. Les règles critiques sont garanties par contraintes SQL et contrats métier communs.

# Migrations et exploitation

Cinquième dépôt technique afriketude-database proposé : migrations, schémas, seeds, contraintes et documentation. Un seul pipeline applique les migrations ; changements compatibles avec les deux versions déployées (ajout, migration des données, retrait différé). Aucun backend ne lance de DDL au démarrage.

Quatre pipelines CI/CD indépendants ; frontends statiques/CDN, API conteneurisées, worker proposé rattaché à l’exploitation équipe, PostgreSQL en réseau privé, stockage objet privé, TLS, secrets distincts, sauvegardes et supervision. Environnements développement, recette et production isolés. Emails transactionnels avec réponse contact.afriqueetudes@gmail.com.

# Architecture — sécurité et validation

# Isolation et cohérence

Sessions et audiences de jetons distinctes pour étudiant et équipe ; CORS limité à chaque frontend, MFA équipe proposé. Le backend étudiant ne peut pas valider une pièce ni déposer une candidature. Le backend équipe ne peut pas fabriquer un accord étudiant ni confirmer arbitrairement un paiement. Les deux backends respectent les mêmes invariants et journalisent leurs écritures.

# Vérifications avant implémentation

Tester les accès croisés entre API, les droits SQL, la concurrence webhook et traitement équipe, les migrations compatibles, le déploiement indépendant et la restauration. Tester également reprise questionnaire, matching, invalidation des accords, transitions interdites, dossiers multicibles, relances 1/3/6 mois et reprise Notion/email.

# Arbitrages ouverts

Les noms des dépôts, domaines, schémas SQL, dépôt de migrations et worker sont proposés. Prestataires paiement et IA, tarifs, politique mineurs et conservation, champs obligatoires, cadence des relances, rôles détaillés, pondérations matching, schéma Notion, infrastructure et objectifs de service restent à valider. Audit du code et des sources avant migrations définitives.
