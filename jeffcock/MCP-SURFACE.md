# MCP surface for Behorighet-Behorigheter-OAuth2 (v5.1.9)

This document describes a **deliberately small** MCP surface over the Skatteverket *behörigheter* API and explains why each item is included (or left out).

> **Operating model.** The API is an internal **system API**. The MCP server runs in a trusted environment, holds **one** service-account `client_id` / `client_secret` pair injected at deploy time, and exposes no per-user authentication on its own interface. Reach implies use. Therefore the MCP surface should be **minimal, narrative, and easy to govern**, not a faithful 1:1 mirror of the HTTP API.

---

## Business meaning of the API

In one sentence: **“Who may act on whose behalf, in which role, and how do I start appointing someone?”**

Everything else in the RAML is plumbing or admin (HEAD, bulk POST, paginated reverse search, presentation ordering). A business user almost never asks those things directly.

The shortlist of real questions:

1. *Can X act for Y right now, and as what?*
2. *Show me everything X may do.*
3. *Who has authority to act for my company?*
4. *Help me appoint Z to act for my company in role(s) R.*
5. *What does role code ABC mean?* (rare; reference)

A surface aimed at those questions is **two tools and one resource**.

---

## API → fit (final)

| Endpoint | Decision | Why |
|----------|----------|-----|
| `GET /aktorer/{aktor}` | Folded into **`find_representation_rights`** | Same business question as `/omfragade/...` and `/dagensroller`, just different sides of the relationship. |
| `GET /omfragade/{omfragad}` | Folded into **`find_representation_rights`** | Same as above. |
| `GET /aktorer/{aktor}/omfragade/{omfragad}/dagensroller` | Folded into **`find_representation_rights`** | The “today” shortcut for a specific pair. Choosing it server-side is cheaper than asking the LLM to pick. |
| `POST /aktorer/{aktor}` (bulk) | **Skip** | Niche optimization. The LLM can iterate in the rare cases this matters. |
| `POST /omfragade` (reverse search) | **Skip** | Admin / reporting use case, paginated text body, not a chat question. |
| `POST /aktorer/.../djuplank/utseombud` | **`appoint_representative`** tool | Side effect; the only write in the API. |
| `GET /roller` | **Resource** (`behorigheter://roller`) | Stable reference data; small enough to fetch and cache once. |
| All `HEAD` endpoints | **Skip** | Cache plumbing; no business value through an LLM. |

---

## Tools (2)

### 1. `find_representation_rights` — *unified read*

**One tool that answers the four read questions** by routing to the right HTTP endpoint internally and enriching role codes with human-readable descriptions before returning.

#### Inputs (all optional except “at least one of `aktor` / `omfragad`”)

| Argument | Purpose |
|----------|---------|
| `aktor` | The party acting (agent side). |
| `omfragad` | The party represented (principal side). |
| `roll` | Optional role-code filter. |
| `asOfDate` | Optional reference date. Default: today. |
| `dateRange` | Optional `{ from, to }` for historic / forward windows. |

#### Routing rules (server-side)

| Inputs | Routes to | Notes |
|--------|-----------|-------|
| `aktor` + `omfragad`, no range, default date | `GET .../dagensroller` | Cheapest, current-state answer. |
| `aktor` + `omfragad`, with range or non-today date | `GET /aktorer/{aktor}` filtered to `omfragad` | Uses date filters supported by RAML. |
| `aktor` only | `GET /aktorer/{aktor}` | Agent-side portfolio. |
| `omfragad` only | `GET /omfragade/{omfragad}` | Principal-side exposure. |

#### Enrichment (chain)

After the upstream call, the server **joins role codes with the cached `/roller` catalogue** and returns a normalized shape:

```text
{
  rights: [
    {
      aktor, omfragad,
      roll,                 // canonical code
      rollbeskrivning,      // Swedish description from the catalogue
      presentationExtern?,  // friendly UI label if present
      giltigFrom, giltigTom?, uppdaterad?
    }
  ],
  asOf: "<resolved date>"
}
```

That hides the quirks of the API (e.g. the bulk endpoint’s `namn` field, `/dagensroller` returning only codes) and gives the LLM a single shape to talk about.

#### Why one tool instead of three

- The **business question is the same** — “rights between two parties, possibly bounded in time.” The HTTP shape changes for performance reasons, not user-facing reasons.
- The LLM has **fewer choices to make**, so it’s harder to pick the wrong tool.
- We can **add caching, enrichment, and normalization in one place**.

### 2. `appoint_representative` — *create appointment deep link*

Wraps `POST /aktorer/{aktor}/omfragade/{omfragad}/djuplank/utseombud`.

#### Inputs

| Argument | Purpose |
|----------|---------|
| `aktor` | The party that will act (12 chars, per RAML). |
| `omfragad` | The party being represented (12 chars). |
| `ombudsroller[]` | One or more role codes. |
| `giltigTom?` | Optional end-of-validity date. |

#### Output

`{ djuplank: <url> }` — a single-use deep link the **end user** opens in a browser to actually complete the appointment in Skatteverket’s interactive channel. The MCP call **does not commit** the appointment by itself.

#### Why keep it as its own tool

- It has a **side effect**, even though only via a URL.
- It needs **stricter argument validation** (12-char IDs) than the read tool.
- It must be **clearly named** so the LLM never confuses “show me rights” with “issue an appointment link.”

---

## Resource (1)

### `behorigheter://roller` — role catalogue

Returns the full role catalogue (sorted by `roll`) once, as JSON. The MCP server fetches `/roller` on startup, caches it, and refreshes on a schedule (or on demand).

#### Why a resource, not a tool

- It’s **fixed reference data**, not a query.
- It’s small, so giving the LLM the whole list is cheap.
- It enables `find_representation_rights` to **enrich responses** without a second tool call from the model.
- Hosts that support resources can **attach** the catalogue to context like a glossary, instead of treating each lookup as a function call.

#### Optional: an external view

`behorigheter://roller?extern=true` (filtered by the `extern` flag) for clients that only want roles intended for external presentation. Skip until needed.

#### Not exposed

A per-code lookup tool. The catalogue is already small enough that the model and the enrichment step can both filter in memory.

---

## Prompts (0)

Still none. Two tools and one resource, with clear descriptions, are enough.

We considered:

- **Appointment walkthrough** — already implicit in `appoint_representative`’s description.
- **Cross-side reasoning playbook** — already implicit in `find_representation_rights`.

If a future client repeatedly hand-rolls the same instructions, that’s the moment to add a prompt. Not now.

---

## Summary

| Primitive | Count | Purpose |
|-----------|-------|---------|
| **Tools** | 2 | One unified read with enrichment, one write to issue an appointment link. |
| **Resources** | 1 | Role catalogue (with optional `extern` view). |
| **Prompts** | 0 | Tool/resource descriptions are sufficient. |

### What we explicitly removed and why

- **Bulk `POST /aktorer/{aktor}`** — micro-optimisation; not a real user question.
- **Reverse search `POST /omfragade`** — admin/reporting; paginated text body sits awkwardly in chat.
- **All HEAD endpoints** — caching plumbing; the MCP server can do its own caching for the catalogue and current-state pair.
- **Standalone `get_role_description` tool** — replaced by the resource and the enrichment chain inside `find_representation_rights`.

### What we explicitly kept and why

- A single, **router-style** read tool because the business question (“rights between two parties”) is one question with three HTTP shapes.
- A **dedicated write** tool because side-effects deserve clear naming and stricter validation.
- A **resource** for the role catalogue because it's the only stable, addressable, small-and-shared piece of data in this API.

Less is more — and what’s left is what a business user would recognise.
