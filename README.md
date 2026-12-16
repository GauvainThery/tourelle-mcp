# Tourelle MCP Server — French Public Procurement for AI Assistants

[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue)](https://modelcontextprotocol.io/)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%2B%20PKCE-green)](https://tourellepublique.fr/mcp)
[![Website](https://img.shields.io/badge/Web-tourellepublique.fr-black)](https://tourellepublique.fr/mcp)

Official remote **Model Context Protocol (MCP)** server for **[Tourelle](https://tourellepublique.fr)** — AI-powered monitoring of **French public procurement tenders (*marchés publics*)** across **97 public sources** (BOAMP, TED, regional & local buyer portals, MAPA).

Connect Tourelle directly to **Claude**, **ChatGPT**, **Codex**, **Cursor**, **Antigravity**, or any MCP-compatible client to search open tenders, run Go/No-Go feasibility analyses against your company profile, and triage your Kanban pipeline without leaving your AI assistant.

- **Endpoint (Streamable HTTP):** `https://mcp.tourellepublique.fr/mcp`
- **Documentation & Sign-up:** [tourellepublique.fr/mcp](https://tourellepublique.fr/mcp)
- **Web App:** [app.tourellepublique.fr](https://app.tourellepublique.fr)

---

## Quick Setup

Authentication uses **OAuth 2.1 with PKCE** — no manual API key required. When you add the remote server URL, your browser opens the official Tourelle authorization page where you can grant read-only (`mcp:read`) or read+write (`mcp:read mcp:write`) access.

### Claude (Web & Desktop)
1. Go to **Settings → Connectors → Add custom connector**.
2. Paste `https://mcp.tourellepublique.fr/mcp`.
3. Sign in with your Tourelle account and approve the requested scopes.

### Claude Code
```bash
claude mcp add --transport http tourelle https://mcp.tourellepublique.fr/mcp
```

### ChatGPT
1. Go to **Settings → Apps & Connectors → New MCP connector**.
2. Paste `https://mcp.tourellepublique.fr/mcp`.
3. Sign in with your Tourelle account.

### Cursor / Antigravity / Codex / Generic MCP Client
Add the remote Streamable HTTP server to your `mcp_config.json` (or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "tourelle": {
      "url": "https://mcp.tourellepublique.fr/mcp"
    }
  }
}
```

---

## Capabilities

### Tools

| Tool | Scope | Description |
|---|---|---|
| `lister_mes_marches` | `mcp:read` | Lists your personalized **« Mes marchés »** feed sorted by AI fit score (`0–3`), with short rationale, Kanban status, notes, and counters. |
| `detail_marche` | `mcp:read` | Fetches the complete notice of an open tender (full description, lots, CPV codes, buyer, estimated value, deadlines, source/DCE links) with your account match context. |
| `rechercher_marches` | `mcp:read` | Searches all **97 open French procurement sources** by keywords, departments, CPV prefixes, contract nature (`travaux`, `services`, `fournitures`), budget range, and remaining deadline. |
| `mon_profil` | `mcp:read` | Reads your active Tourelle company profile (activity, departments, keywords, exclusions, CPV) so the assistant can ground Go/No-Go analyses. |
| `classer_marche` | `mcp:write` | Updates a tender's Kanban status (`nouveau`, `a_etudier`, `repondu`, `ecarte`) and feeds Tourelle's vector preference learning (*taste*). |
| `enregistrer_note` | `mcp:write` | Adds or updates a personal note on a tracked tender (summary, site visit, target lot, etc.). |

### Resources

| URI | Description |
|---|---|
| `tourelle://profil` | Structured JSON summary of your active company profile. |
| `tourelle://resume-du-jour` | Daily Kanban counters + top 10 highest-ranked new tenders. |

### Prompts

| Prompt | Description |
|---|---|
| `brief_matinal` | Generates a morning brief of new « Très adapté » (`fit 3`) tenders and upcoming deadlines (< 7 days) in *À étudier*. |
| `analyser_marche` | Runs a structured Go/No-Go feasibility review for a given `marche_id` against your company profile. |

---

## Example Prompts

- *"Fais-moi mon brief matinal Tourelle : quels sont mes nouveaux marchés Très adaptés cette semaine ?"*
- *"Recherche les marchés publics ouverts en développement web Drupal ou React en Île-de-France avec une échéance après le 15 janvier."*
- *"Analyse le marché `<id>` par rapport à mon profil métier et prépare un avis Go/No-Go."*
- *"Classe ce marché en « À étudier » et ajoute une note avec les 3 points de vigilance clés."*

---

## Security & Quotas

- **OAuth 2.1 + PKCE:** Per-account isolated tokens, revocable at any time; your assistant never sees your Tourelle password.
- **Prompt-injection guardrails:** Every response includes structured JSON with explicit untrusted-content notices because tender texts originate from third-party public portals. Write tools are opt-in (`mcp:write`) and reversible.
- **Rate limits:**
  - **Read tools:** up to **500 requests / day** (burst: 60 req/min).
  - **Kanban write actions:** up to **200 actions / day** (burst: 30 actions / 15 min).

---

## About Tourelle

**[Tourelle](https://tourellepublique.fr)** monitors 97 French public procurement platforms continuously (BOAMP, TED, PLACE, Maximilien, Mégalis, AWS, Dematis, Agysoft, AJI, etc.), deduplicates multi-platform notices, learns from your triage feedback via vector matching, and delivers a clean daily digest.

- Website: [https://tourellepublique.fr](https://tourellepublique.fr)
- MCP page: [https://tourellepublique.fr/mcp](https://tourellepublique.fr/mcp)
- Public sources list: [https://tourellepublique.fr/sources](https://tourellepublique.fr/sources)
- Contact: `bonjour@tourellepublique.fr`
