# MLD et dictionnaire — proposition issue de V1.1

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

| Relation | Attributs / types | Contraintes |
| --- | --- | --- |
| matching_runs | id PK; profile_version_id FK profile_versions; status text; model text?; prompt_version text?; catalog_version text; completed_at timestamptz? | Historique reproductible. |
| matching_results | id PK; run_id FK matching_runs; campaign_id FK campaigns; compatibility text; category text; score numeric?; reasons jsonb; checks jsonb; evidence jsonb | U(run_id,campaign_id) ; raisons et références versionnées. |
| favorites | user_id FK users; campaign_id FK campaigns; created_at timestamptz | PK composée. |
| services / prices | services(id PK, name text, description text, active boolean); prices(id PK, service_id FK services, country_id FK countries?, amount bigint, currency char(3), valid_from timestamptz, valid_until timestamptz?) | Tarifs configurables ; montant positif. |
| orders | id PK; user_id FK users; price_id FK prices; campaign_id FK campaigns; amount bigint; currency char(3); status text; terms_version text; idempotency_key text | U(user_id,idempotency_key) ; prix figé. |
| payments | id PK; order_id FK orders; provider text; provider_tx_id text?; amount bigint; currency char(3); method text; status text; confirmed_at timestamptz? | U(provider,provider_tx_id) ; au plus un succès affecté par commande. |
| webhook_events | id PK; provider text; external_id text; status text; received_at timestamptz; payload_hash text | U(provider,external_id) ; preuve de traitement. |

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

Un seul propriétaire des migrations : responsable technique. Aucun ORM auto-sync ni DDL au démarrage. UUID, UTC, montants entiers en unités mineures, devise ISO. Contraintes FK, unicité, XOR campagne, verrouillage et révision optimiste. Les migrations SQL effectives restent à écrire et valider après audit. Comptes SQL distincts student_api_user et admin_api_user, sans DDL ; migration_user réservé au pipeline. Tests sur base éphémère, jamais production.
