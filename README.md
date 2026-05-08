# pappers-apis — Claude Code Skill

A Claude Code skill that serves as a consolidated reference for integrating **Pappers** data into AI agents, n8n workflows, scripts, and any infrastructure that needs French legal data.

## What it does

When this skill is active, Claude knows how to:

- Route requests to the right Pappers MCP tool (30+ tools across 4 domains)
- Query **company data** — SIREN lookup, full profiles, financial accounts, shareholder mapping, KYC/AML compliance
- Search **case law** — keyword or semantic search, AI-generated legal briefs
- Retrieve **political data** — MPs, senators, votes, amendments, speeches
- Navigate **legislation** — law texts, article details
- Call the **HTTP API directly** when MCP tools aren't available (documents, surveillance, associations, autocomplete)
- Avoid common pitfalls (credit costs, `return_fields` enum constraints, diffusion partielle, pagination beyond 400 results)

## Domains covered

| Domain | Key tools |
|---|---|
| **Companies** | `sirenisateur`, `informations-entreprise`, `recherche-entreprises`, `cartographie-entreprise`, `comptes-entreprise`, `conformite-personne-physique` |
| **Justice** | `recherche-decisions-justice`, `question-juridique` |
| **Politics** | `recherche-acteurs-politiques`, `recherche-votes`, `recherche-amendements`, `cartographie-politique` |
| **Legislation** | `recherche-textes-loi`, `details-article-loi` |
| **HTTP only** | `/association`, `/suggestions`, `/document/*`, `/suivi-jetons`, surveillance lists + webhooks |

## Installation

```bash
# From your Claude Code skills directory (~/.claude/skills/)
git clone https://github.com/BapetouX/pappers-apis-skill.git pappers-apis
```

Or copy `pappers-apis/SKILL.md` into your skills folder manually.

Requires the [Pappers MCP server](https://www.pappers.fr/api) to be configured in your Claude Code environment for MCP tool calls. HTTP endpoints work without MCP.

## What's in the skill

- **Routing table** — maps user intent to the first tool to call
- **`champs_supplementaires` credit cost table** — complete pricing for all 20+ optional fields (from 0 to 30 credits)
- **Pagination guide** — cursor-based pagination for queries returning more than 400 results
- **HTTP API reference** — base URL, auth, all endpoints including document downloads and surveillance webhooks
- **Pitfall warnings** — `diffusable=false` behavior, `nom_entreprise` trap, financial filter gotchas

## Data sources

Pappers aggregates data from RCS, BODACC, INSEE, INPI, and official parliamentary sources.

## Related skills

- [`bodacc-api`](https://github.com/BapetouX/bodacc-api-skill) — BODACC announcements API (creations, collective procedures, sales, filings)
