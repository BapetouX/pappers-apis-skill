---
name: pappers-apis
description: >-
  Pappers — référence MCP pour construire des workflows, automatisations ou
  infrastructures qui consomment des données légales françaises : entreprises
  (SIREN, dirigeants, finances, cartographie actionnaires, bénéficiaires effectifs,
  conformité KYC/AML), justice (jurisprudence, synthèse IA loi+jurisprudence),
  politique (parlementaires, votes, amendements, interventions), textes de loi,
  parcelles cadastrales.
  Utiliser dès qu'on intègre Pappers dans un pipeline n8n, un agent IA, un script,
  une API, un CRM, ou toute infrastructure nécessitant des données légales françaises.
---

# Pappers — Référence MCP consolidée

Quatre domaines : **Entreprises**, **Justice**, **Politique**, **Textes de loi**.
En priorité : utiliser les outils MCP listés ci-dessous. Pour les cas non couverts (documents PDF, surveillance webhooks, associations, autocomplete), utiliser l'API HTTP directe — voir section 6.

## API HTTP directe — Infos essentielles

```
Base URL : https://api.pappers.fr/v2/
Auth     : header api-key (recommandé) ou query api_token (déconseillé)
Changelog: https://www.pappers.fr/api/changelog
```

---

## Règle universelle : `return_fields` est strict

Chaque outil Pappers accepte un paramètre `return_fields`. Les valeurs doivent être **exactement** celles des enums documentées — ne pas inventer de champ.
Si `return_fields` est omis, tous les champs sont retournés (plus lent, plus verbeux).
Toujours sélectionner uniquement les champs utiles pour la tâche.

---

## Routing — intention → outil

| Ce que l'utilisateur veut | Premier outil à appeler |
|---|---|
| Infos sur une entreprise (nom connu, pas de SIREN) | `sirenisateur` → puis `informations-entreprise` |
| Infos complètes sur une entreprise (SIREN connu) | `informations-entreprise` |
| Recherche d'entreprises par secteur / zone / finances | `recherche-entreprises` |
| Réseau d'un dirigeant / actionnaires / filiales | `cartographie-entreprise` |
| Données financières / comptes annuels | `comptes-entreprise` |
| Trouver un dirigeant ou ses mandats | `recherche-dirigeants` |
| Vérifier si une personne est PPE / sanctionnée | `conformite-personne-physique` |
| Jurisprudence (mots-clés ou question ouverte) | `recherche-decisions-justice` |
| Note de synthèse juridique (loi + jurisprudence) | `question-juridique` |
| Fiche d'un député / sénateur / eurodéputé | `recherche-acteurs-politiques` → puis `details-acteur-politique` |
| Votes d'un parlementaire ou sur un texte | `recherche-votes` |
| Amendements déposés | `recherche-amendements` |
| Interventions en séance d'un élu | `recherche-interventions-politiques` |
| Réseau politique d'un acteur | `cartographie-politique` |
| Recherche dans les textes de loi | `recherche-textes-loi` → puis `details-article-loi` |
| Parcelle cadastrale | `recherche-parcelles` |

---

## 1. Entreprises

### `sirenisateur` — Toujours en premier si pas de SIREN

Trouve le SIREN à partir d'un nom d'entreprise. Utiliser **systématiquement** avant `informations-entreprise` si le SIREN n'est pas connu.

```
Paramètres clés :
  company_name (requis)
  country_code (requis) — FR par défaut pour les entreprises françaises
  company_city / company_postal_code — pour lever les ambiguïtés
```

### `informations-entreprise` — Fiche complète

Nécessite le SIREN (9 chiffres). Retourne tout ce que Pappers sait sur l'entreprise.

**Champs fréquemment utilisés :**
```
nom_entreprise, forme_juridique, date_creation_formate,
effectif, capital_formate, siege,
code_naf, libelle_code_naf, domaine_activite,
representants, beneficiaires_effectifs,
procedure_collective_en_cours, entreprise_cessee,
finances, comptes
```

**`champs_supplementaires` — coûts complets (HTTP `/entreprise`) :**

| Champ | Coût |
|---|---|
| `sites_internet` | 1 crédit si disponible |
| `telephone` | 3 crédits si disponible |
| `email` | 3 crédits si disponible |
| `lien_linkedin` | 3 crédits si disponible |
| `labels:orias`, `labels:cci` | 0.5 crédit chacun |
| `sanctions`, `personne_politiquement_exposee` | 1 crédit chacun |
| `deces` | 0.5 crédit |
| `entreprises_dirigees` | 1 crédit si disponible |
| `observations` | 0.5 crédit |
| `decisions` | 5 crédits si dispo (0.5 si sans décisions) |
| `parcelles_detenues` | 5 crédits si disponible |
| `appels_offres_gagnes` + `appels_offres_lances` | 2 crédits au total |
| `entreprises_citees` | 3 crédits si disponible |
| `marques`, `brevets`, `dessins` | 1 crédit au total |
| `informations_boursieres` | 5 crédits si disponible |
| `informations_boursieres:documents` | 15 crédits au total |
| `finances_estimations` | 5 crédits si disponible |
| `actif_net_inferieur_moitie_capital` | 1 crédit |
| `scoring_financier` | **30 crédits** |
| `scoring_non_financier` | **30 crédits** |
| Tout le reste (`enseigne_*`, `region`, `departement`, `lien_pappers`, `labels`, `micro_entreprise`, `categorie_entreprise`, `motif_cessation`, `nom_personne_physique`, `representants_legaux`, `nomenclature_code_naf`) | Gratuit |

Toujours confirmer avec l'utilisateur avant d'appeler `scoring_financier` ou `scoring_non_financier`.

**Champ `diffusable` :** si `diffusable=false`, les champs identité/adresse peuvent être `null` — ne pas en déduire une erreur API.

**Champ `statut_consolide`** : préférer ce champ (`"actif"` / `"inactif"` / `"cessé"`) à `entreprise_cessee` seul — il consolide INSEE, RNE et RCS.

**Champs pour analyses avancées :**
- `actionnaires`, `filiales`, `maison_mere` — structure capitalistique
- `marques`, `brevets` — propriété intellectuelle
- `aides_europeennes` — subventions reçues
- `appels_offres_gagnes` / `appels_offres_lances` — marchés publics
- `sanctions`, `personne_politiquement_exposee` — conformité KYC/AML

### `recherche-entreprises` — Recherche multicritères

Recherche avancée sur toute la base Pappers.

**Pièges à éviter :**
- `nom_entreprise` = uniquement pour chercher par nom exact d'une entreprise connue. **Jamais** pour chercher par type d'activité ("boulangeries", "ESN") — utiliser `code_naf` à la place.
- Filtrer sur `chiffre_affaires_min/max` exclut toutes les entreprises n'ayant pas publié leurs comptes.

**Paramètres les plus utiles :**
```
code_naf — secteur d'activité (format : 4 chiffres + lettre majuscule, ex: "6201A")
departement / code_postal — zone géographique
effectif_min / effectif_max
date_creation_min / date_creation_max
entreprise_cessee: false — pour filtrer les actives uniquement
classement — "chiffre_affaires_consolide" ou "tranche_effectifs"
```

**Pagination > 400 résultats (curseur) :** passer `curseur=*` en première requête, puis réutiliser `curseurSuivant` de chaque réponse. `par_curseur` max = 1000. La pagination classique (`page`/`par_page`) est limitée à 400 résultats.

**Paramètre `bases` :** par défaut `"entreprises"`. Peut valoir `"dirigeants"`, `"beneficiaires"`, `"documents"`, `"publications"` — ou plusieurs séparées par virgules pour une recherche multi-base.

### `cartographie-entreprise` — Réseau actionnaires / filiales

À partir d'un SIREN, retourne les noeuds (personnes + entreprises) et liens entre eux.

```
inclure_entreprises_dirigees: true (défaut)
inclure_sci: true (défaut) — mettre false pour alléger
inclure_entreprises_citees: false (défaut) — entreprises citées dans actes
```

Utile pour cartographier les structures de contrôle, holdings, chaînes de participations.

### `comptes-entreprise` — Données financières

```
siren (requis)
annee — ex: "2023" ou "2021,2022,2023"
return_fields — ratios disponibles : chiffre_affaires, resultat, marge_nette,
  taux_croissance_chiffre_affaires, tresorerie, dettes_financieres,
  capacite_remboursement, effectif, ...
inclure_bilan_complet — liasses fiscales complètes (via return_fields)
```

### `recherche-dirigeants` — Trouver une personne et ses mandats

`q` = nom et/ou prénom du dirigeant. **Ne pas** utiliser pour chercher une entreprise.

```
return_fields utiles : nom, prenom, qualites, entreprises,
  nb_entreprises_total, nationalite, date_de_naissance_formate
```

### `conformite-personne-physique` — PPE / sanctions / décès

Vérification KYC/AML d'une personne physique. Retourne : statut PPE, listes de sanctions, avis de décès.

---

## 2. Justice

### `recherche-decisions-justice` — Jurisprudence

Deux modes de recherche combinables :
- `q` — mots-clés que la décision **doit** contenir (opérateurs AND/OR, guillemets pour phrase exacte)
- `question` — recherche vectorielle, texte libre explicatif (ex: "licenciement abusif pendant arrêt maladie")

```
Filtres utiles :
  juridiction — ["cour de cassation", "cours d'appel", "tribunaux de commerce", ...]
  date_decision_min / date_decision_max — ISO 8601
  entreprise_siren / entreprise_nom — décisions impliquant une entreprise
  dispositif — ["Rejet", "Cassation", "Annulation", ...]
  portee — ["Portée majeure", "Portée importante", ...]
  tri — "pertinence" (défaut) | "date" | "ancien"

return_fields recommandés : reference, date_decision, juridiction,
  solution, portee, mots_cles, resume, url_decision
```

### `question-juridique` — Note de synthèse IA loi + jurisprudence

Pose une question précise sur un point de droit français. L'IA rédige une synthèse articulant loi et jurisprudence.

- Maximum **3 appels simultanés** si plusieurs questions
- Filtres optionnels : `date_decision_min/max`, `juridictions`
- Ne pas utiliser pour du droit non-français

---

## 3. Politique

### `recherche-acteurs-politiques` → `details-acteur-politique`

Cherche un parlementaire par nom, groupe politique, source ou département.

```
sources_parlementaires — ["assemblee-nationale", "senat", "europe"]
groupes_politiques — ["RN", "LFI", "Renaissance", "LR", ...]
statut_mandat — ["ongoing", "finished"]
q — partie du nom suffit

return_fields utiles : denomination, groupe_politique, departement,
  circonscription, role, mandat, date_debut_mandat, statistiques,
  twitter, facebook, url_hatvp
```

Appeler `details-acteur-politique` avec l'`id` retourné pour la fiche complète (commissions, collaborateurs, patrimoine HATVP).

### `recherche-votes` — Votes parlementaires

Votes d'un acteur ou sur un texte spécifique. Utile pour les analyses de cohérence ou les pipelines de veille législative.

### `recherche-amendements` + `filtres-amendements`

Appeler `filtres-amendements` en premier pour connaître les filtres disponibles, puis `recherche-amendements`.

### `recherche-interventions-politiques` — Prises de parole en séance

Interventions d'un député ou sénateur. Utile pour sortir des citations, analyser le temps de parole.

### `cartographie-politique` — Réseau d'un acteur

Liens entre un acteur politique et d'autres acteurs / entreprises.

### `details-dossier-politique` / `details-document-politique` / `details-document-territoire`

Détails d'un dossier législatif, d'un document officiel, ou d'un document territorial.

---

## 4. Textes de loi

### `recherche-textes-loi` → `sommaire-texte-loi` → `details-article-loi`

Pipeline typique :
1. `recherche-textes-loi` — trouver le texte par mots-clés
2. `sommaire-texte-loi` — obtenir le plan du texte
3. `recherche-articles-loi` / `details-article-loi` — lire les articles spécifiques

---

## 5. Géo

### `recherche-parcelles` — Cadastre

Recherche de parcelles par adresse, commune, ou propriétaire. Utile pour les outils de due diligence immobilière ou les pipelines de sourcing foncier.

### `recherche-lieux` — Lieux administratifs

---

## Lire les documents

`lire-documents` — lit des actes, statuts ou autres documents Pappers à partir d'une URL Pappers.

---

---

## 6. HTTP uniquement (pas de MCP équivalent)

Ces endpoints n'ont pas d'outil MCP — appeler directement via HTTP (n8n HTTP node, `requests`, `fetch`, etc.).

### Associations

`GET /association` — fiche complète d'une association (RNA/WALDEC).
```
Paramètres : id_association | siren | siret  (l'un des trois)
Retour : denomination, objet, date_creation, position_activite, adresse_siege, publications_joafe
```

### Suggestions / Autocomplete

`GET /suggestions?q=googl` — autocomplétion. Fonctionne **sans clé API** (limitations quotidiennes).
Aussi accessible via `https://suggestions.pappers.fr/v2?q=googl`.
```
cibles : nom_entreprise | denomination | siren | siret | representant  (séparés virgule)
longueur : max 100 résultats
```

### Téléchargement de documents (PDF)

Tous ces endpoints retournent un binaire PDF.

| Endpoint | Description |
|---|---|
| `GET /document/telechargement?token=XXX` | Document par token (actes, statuts, comptes) |
| `GET /document/extrait_pappers` | Extrait Pappers |
| `GET /document/extrait_inpi` | Extrait INPI |
| `GET /document/avis_situation_insee` | Avis de situation INSEE |
| `GET /document/statuts` | Derniers statuts |
| `GET /document/declaration_beneficiaires_effectifs` | Déclaration bénéficiaires (habilitation requise — contact api@pappers.fr) |
| `GET /document/rapport_financier` | Rapport financier |
| `GET /document/rapport_non_financier` | Rapport non financier |

Paramètres communs : `siren` ou `siret`. Le `token` vient des champs `depots_actes` / `derniers_statuts` / `extrait_immatriculation` de la fiche entreprise.

### Suivi des crédits

`GET /suivi-jetons` — retourne `jetons_abonnement`, `jetons_abonnement_utilises`, `jetons_pay_as_you_go_restants`. Utile dans les pipelines pour vérifier le solde avant des opérations coûteuses.

### Surveillance (listes + webhooks)

Pappers permet de surveiller des entreprises et dirigeants et de recevoir des alertes webhook en cas de changement.

**Gestion des listes :**
```
POST /liste?id_liste=XXX          — ajouter entreprises à une liste  [{siren}]
POST /liste/?id_liste=XXX         — ajouter dirigeants               [{siren|denomination} ou {nom,prenom,date_de_naissance}]
DELETE /liste/?id_liste=XXX       — supprimer par siren= ou id= ou supprimer_totalite=true
POST /liste-informations          — annoter des notifications (255 chars max)
```

**Webhooks reçus :**
- `notifications.entreprises` — changements sur les entreprises surveillées
- `notifications.dirigeant` — changements sur les dirigeants surveillés
- `notifications.veille` — résultats de veille (siren_entrant, siren_sortant, siren_modifie)

---

## Fraîcheur des données

Les données Pappers proviennent du RCS, BODACC, INSEE et sources parlementaires officielles.
Ne pas inventer ni extrapoler des données non retournées par les outils.
Toujours sourcer les données retournées (RCS, BODACC, INSEE, sources parlementaires officielles) dans les outputs produits.
