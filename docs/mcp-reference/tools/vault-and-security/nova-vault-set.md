# `nova.vault_set`

> **Stores or updates a username and password login credential in the encrypted vault.**

* **Core Feature Guide:** [Vault & Secret Keystore](../../../core-features/privacy/vault-and-secrets/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.vault_set` encrypts and persists credentials bound to a web domain scope using Windows DPAPI encryption.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `site` | `string` | Yes | — | — | Domain (e.g. 'github.com'). |
| `username` | `string` | Yes | — | — | Username or email for this credential. |
| `password` | `string` | No | — | — | Password to store. Encrypted at rest via DPAPI. Required unless passwordFromFile is used. |
| `passwordFromFile` | `string` | No | — | — | **Upcoming release, not published yet.** Instead of password, when it already stands in a file on this computer (.env, notes, a list of logins): the file's full path. Do not open the file to get the password - Nova reads the one entry itself and you never see it. The user confirms each time in a dialog that shows the file, the entry and where the password goes; without a user -32033, declined -32036, and nothing is stored. Needs passwordFileEntry. The answer's passwordFile {line, took} says where the value stood and whether it was taken after the name or as the whole line. |
| `passwordFileEntry` | `string` | No | — | ≤ 200 characters | **Upcoming release, not published yet.** Which password in passwordFromFile: the name in front of it ('MAIL\_PASSWORD' for MAIL\_PASSWORD=..., 'Password' for Password: ... or a two-column table row), or the line number ('12') when several entries share a name. To find the name without seeing a value, print only the names: grep -n -o -E '^\[^=:\|\]+\[=:\]' \<file\>. |
| `createdBy` | `string` | No | `"agent"` | — | Client/agent name. Defaults to 'agent'. |

**`_meta.intent` is required.** Pass a short reason for the call, e.g. `"_meta": { "intent": "why this call is needed" }`; calls without it are rejected.

Capability bundle: `vault_auth` (load it with `nova.tools_bundle(bundle='vault_auth')`).
Tool category: `high_impact` (highest risk class; Nova's agent permission settings can ask before it runs).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.vault_set",
  "arguments": {
    "site": "https://login.example.com",
    "username": "testuser@example.com",
    "password": "SuperSecretPassword123!"
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Vault entry created for login.example.com (testuser@example.com)."
    }
  ],
  "structuredContent": {
    "action": "created",
    "entryId": "a1b2c3d4",
    "site": "https://login.example.com",
    "username": "testuser@example.com"
  }
}
```

`action` is `"updated"` instead of `"created"` when an entry for the same site+username already existed.

---

## 4. Operational Best Practices

* **Zero Context Leaks:** Pass credentials directly into the vault; avoid printing them into LLM chat transcripts.

---

## 5. Related Tools

* [`nova.vault_get`](nova-vault-get.md)
* [`nova.vault_prepare_fill`](nova-vault-prepare-fill.md)
