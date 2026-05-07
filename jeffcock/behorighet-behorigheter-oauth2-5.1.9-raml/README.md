# Behorighet-Behorigheter-OAuth2

REST API for querying **representation rights** (*behörigheter*) in Skatteverket’s authority domain: who may act on behalf of whom, under which **role** (*roll*), in which validity window, plus reference data for role codes and a flow to obtain an **appointment deep link** (*djuplänk*).

| | |
|---|---|
| **Asset version** | 5.1.9 |
| **API version** (`version`) | v5 |
| **Specification** | RAML 1.0 — `behorighet-behorigheter-oauth2.raml` |
| **Media type** | `application/json` |

This README is written for publication on **Anypoint Exchange**. Replace environment hosts and security details with values approved for your organisation before external publication.

---

## Overview

The API supports four main use cases:

1. **From the agent’s perspective** — list who an *aktör* (acting party) may represent, and in which roles, optionally filtered by *omfrågad* (represented party), role code, and date range.
2. **From the principal’s perspective** — list which *aktörer* are authorised to act for a given *omfrågad*.
3. **Lightweight “today” check** — for a fixed (*aktör*, *omfrågad*) pair, return only the role codes valid **today**.
4. **Reference and workflows** — browse the master **role catalogue**, search principals by role (paginated), and request a **deep link** so an end user can complete **appointment of an agent** (*utse ombud*) in Skatteverket’s interactive channel.

---

## Base URI

```
https://{environment}:8443/behorighet/behorigheter-for-skv/{version}/behorigheter
```

| Parameter | Description |
|-----------|-------------|
| `environment` | Target stack hostname (see environments below). Some entries in the RAML enum contain trailing spaces — trim in client configuration if you hit resolution issues. |
| `version` | API version segment, e.g. `v5` (align with your deployed route). |

### Environments (from RAML)

| `environment` value | Typical use |
|---------------------|-------------|
| `localhost` | Local development |
| `api-sub05.sys.test.skv.se` | System test |
| `api-sub05.acc.test.skv.se` | Acceptance |
| `api-sub05.sbx.test.skv.se` | Sandbox |
| `api-sub05.sec.test.skv.se` | Security test |
| `api-sub05.kap.test.skv.se` | Capability test |
| `api-sub05.pro.prod.skv.se` | Production |

Confirm the correct host list with your platform team; names may change between releases.

---

## Security and headers

The RAML title references **OAuth2**. Configure **client authentication**, **scopes**, and **token endpoints** according to your Skatteverket integration agreement. The specification composes internal traits that expect standard ICC-style headers (for example client identity, correlation, and user context); wire these in your API proxy or calling application as required by the target environment.

Treat **429 Too Many Requests** as a signal to back off and retry with exponential delay.

---

## Domain glossary (Swedish → English)

| Swedish (API / docs) | Meaning in this API |
|----------------------|---------------------|
| *Behörighet* / *behörigheter* | Representation right(s): permission for one party to act for another in a given role. |
| *Aktör* | The party **acting** (often the agent / *ombud* side in queries). |
| *Omfrågad* | The party **being represented** (the principal subject of the right). |
| *Roll* | Role code (short identifier, e.g. tax-agency-specific codes in examples). |
| *Rollbeskrivning* | Human-readable role description (Swedish text). |
| *Giltig from / tom* | Validity start / end date (`giltigTom` may be absent = open-ended). |
| *Dagensroller* | “Today’s roles”: current role codes for a pair, as of the request date. |
| *Djuplänk* (*djuplank*) | Deep-link URL returned to the **user** to complete appointment in a browser/e-service — the API does not replace interactive signing or consent. |

---

## Resources

### `GET /aktorer/{aktor}`

Returns **Behörighet** rows for the given *aktör*: who they may represent, with role and validity.

**Path**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aktor` | string, 12–100 | Identifier of the acting party whose rights are queried. |

**Query (optional)**

| Parameter | Description |
|-----------|-------------|
| `omfragad` | Restrict to one represented party. |
| `roll` | Restrict to one role code. |
| `datumFrom` | Inclusive validity lower bound (date). |
| `datumTom` | Inclusive validity upper bound (date). |

**Responses**

| Code | Body |
|------|------|
| 200 | `Behorighet[]` |
| 204 | No content — no matching rows. |
| 400 | `Fel` — invalid input (example `felkod` 2). |
| 429 | Rate limit. |
| 500 | `Fel` — server error (example `felkod` 4). |

---

### `POST /aktorer/{aktor}`

Bulk lookup: for many *omfragade* IDs, return roles the *aktör* holds per principal (optional filter by `roller[]` and date range).

**Path:** same `aktor` as GET.

**Query (optional):** `datumFrom`, `datumTom`.

**Body**

| Field | Required | Description |
|-------|----------|-------------|
| `omfragade` | Yes | Array of represented-party identifiers. |
| `roller` | No | Restrict to these role codes. |

**Response 200:** JSON array; each element has `omfragad` and `roller` (array of role detail objects). **Note:** in this response, the role code field is named **`namn`**, not `roll`.

---

### `HEAD /aktorer/{aktor}`

Same query parameters as `GET /aktorer/{aktor}` for cache / existence checks. **204** when applicable.

---

### `GET /aktorer/{aktor}/omfragade/{omfragad}/dagensroller`

Returns **`ombudsroller`**: role codes valid **today** for the (*aktör*, *omfrågad*) pair.

**Path**

| Parameter | Description |
|-----------|-------------|
| `aktor` | 12–100 |
| `omfragad` | 12–13 |

**Response 200:** `{ "ombudsroller": [ "...", ... ] }`

---

### `HEAD /aktorer/{aktor}/omfragade/{omfragad}/dagensroller`

Existence / cache probe for the same pair.

---

### `GET /omfragade/{omfragad}`

Inverse of `GET /aktorer/{aktor}`: list **Behörighet** rows for one *omfrågad* — who may act for them.

**Query (optional):** `aktor`, `roll`, `datumFrom`, `datumTom`.

**Responses:** same pattern as `GET /aktorer/{aktor}` (`Behorighet[]`, 204, 400, 429, 500).

---

### `HEAD /omfragade/{omfragad}`

Same optional query parameters as GET; **HEAD** for caching.

---

### `GET /roller`

Master **role catalogue**: codes, descriptions, and optional presentation fields for internal/external ordering.

**Query (optional)**

| Parameter | Description |
|-----------|-------------|
| `roll` | Single role filter. |
| `sort` | One of: `roll`, `rollbeskrivning`, `presentationIntern`, `presentationInternOrdning`, `presentationExtern`, `presentationExternOrdning`. |
| `extern` | Filter / flag as defined by the service (type `any` in RAML). |

**Response 200:** `Roll[]`

---

### `HEAD /roller`

Cache / existence for the catalogue query.

---

### `POST /omfragade`

**Reverse search:** find *omfragade* that have certain roles (service-defined paging).

**Body**

| Field | Required | Description |
|-------|----------|-------------|
| `roller` | Yes | Role codes to search for. |
| `datum` | No | Reference date. |
| `rader` | No | Page size (string; service-defined). |
| `offset` | No | Paging cursor (string; service-defined). |

**Response 200:** `application/json` with **body type `string`** in RAML — interpret per integration guide from Skatteverket.

---

### `POST /aktorer/{aktor}/omfragade/{omfragad}/djuplank/utseombud`

Creates a **deep link** for the end user to appoint the *aktör* as agent for the *omfrågad* with the given roles. **Not** a silent grant: user completion happens outside this API.

**Path constraints:** both `aktor` and `omfrågad` are **exactly 12 characters** in the RAML.

**Body**

| Field | Required | Description |
|-------|----------|-------------|
| `ombudsroller` | Yes | Role codes for the appointment. |
| `giltigTom` | No | Optional end date for the appointment window. |

**Response 200:** `{ "djuplank": "<url>" }`

---

## Data types (summary)

### Behorighet

| Field | Notes |
|-------|--------|
| `omfragad`, `roll`, `rollbeskrivning`, `aktor` | Core identifiers and labels. |
| `giltigFrom`, `giltigTom`, `uppdaterad` | Dates (`date-only`). |
| `giltigTom` | Optional — omit means open-ended where applicable. |

### Roll

Role catalogue entry including optional **presentation** fields for UI ordering (`presentationIntern*`, `presentationExtern*`).

### Ombudsroll

Wrapper for **`ombudsroller`** string array (*dagensroller*).

### Fel

| Field | Description |
|-------|-------------|
| `felkod` | Integer 0–999 |
| `felmeddelande` | Swedish error message |

Example from RAML: `{ "felkod": 2, "felmeddelande": "Ogiltiga indata/felaktigt anrop" }`.

---

## Operational notes for Exchange consumers

- **204 responses:** treat as successful calls with **no rows**; do not assume error.
- **Bulk POST:** remember the role field name **`namn`** in nested role objects.
- **Appointment POST:** returns a URL only; guard calls behind proper auth and audit user-facing distribution of links.
- **Rate limiting:** handle **429** with backoff.

---

## Related assets

- Publish this RAML (`behorighet-behorigheter-oauth2.raml`) as the **REST API** asset on Exchange with version **5.1.9** and API version **v5**, aligned with `exchange.json` in this folder.

---

## Support

For behaviour beyond this specification (exact OAuth2 flows, header requirements in production, pagination format for `POST /omfragade`), use Skatteverket’s official integration documentation and your organisation’s contact with the tax authority.
