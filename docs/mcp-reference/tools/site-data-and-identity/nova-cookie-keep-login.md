# `nova.cookie_keep_login`

Keeps a site's sign-in across restarts of Nova, or checks or drops that.

---

## 1. Overview

Many sites keep their login in session cookies, cookies without an expiry date. Every browser drops those when it closes, so the site asks to sign in again after each restart. `nova.cookie_keep_login` keeps them for one domain (and its subdomains) in one profile: Nova saves them encrypted when it closes normally and sets them again at the next start. After a crash the saved state is discarded and the site asks to sign in as usual.

* `keep=true` creates the rule; the user confirms it in Nova first.
* `keep=false` drops the rule.
* Without `keep` the tool only reports the state.

Rules apply per profile: a rule set in a sandbox does not cover ordinary browser tabs, and the other way round. Private tabs and throwaway sandboxes are refused, because they are meant to forget their session. The user sees and removes rules in Nova's settings under AI & agents > Confirmations & audit.

> Not yet released: available from version 1.0.0-alpha.21.

* **Core Feature Guide:** [Cookies](../../../core-features/site-data-management/cookies/README.md)

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | Yes | — | — | Tab or sandbox ID whose profile keeps the sign-in. Required. |
| `domain` | `string` | No | — | — | Site domain, e.g. 'example.com' (covers its subdomains). Default: the domain of the target's current page. |
| `keep` | `boolean` | No | — | — | true keeps the sign-in, false stops keeping it. Omit to read the state only. |
| `reason` | `string` | No | — | — | Short note stored with the rule, e.g. which task needs the sign-in. |
| `keepAlive` | `boolean` | No | — | — | **Upcoming release, not published yet.** true keeps the session awake while Nova runs (implies keep=true); false stops only that, the rule stays. |
| `keepAliveMinutes` | `integer` | No | — | 5–120 | **Upcoming release, not published yet.** Minutes between two asks; a little less than the site's idle sign-out. Default 15. Implies keepAlive=true. |
| `keepAlivePath` | `string` | No | — | — | **Upcoming release, not published yet.** Path on the site that is asked, beginning with '/', e.g. '/account'. Default '/'. Pick a page that only reads: it is fetched again and again. Implies keepAlive=true. |
| `keepAliveSignedOutText` | `string` | No | — | ≤ 200 characters | **Upcoming release, not published yet.** Text only a signed-out answer of keepAlivePath contains, e.g. 'name="password"' (case-insensitive). Many sites answer signed out with 200 too, some with 403 and the sign-in form; with it, such an answer reports lastStatus 'signed\_out' instead of 'ok' or 'http\_error' (a 401 is 'signed\_out' without it). '' removes it. Implies keepAlive=true. On a kept site, a call changes only the keep-alive values it names (the others stay; the result lists each change in changed: {from, to}). |
| `keepAliveReloadOnCheck` | `boolean` | No | — | — | **Upcoming release, not published yet.** Default true: when the ask meets a human check (bot\_challenge), Nova reloads the asked page once (at most once per 30 min) and asks again a minute later before nova.keep\_alive is raised. false: never reload for it, tell at once. Implies keepAlive=true; keepAlive.reloadOnCheck in the result shows it. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `site_data_management` (load it with `nova.tools_bundle(bundle='site_data_management')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.cookie_keep_login",
  "arguments": {
    "targetId": "tab-1",
    "domain": "example.com",
    "keep": true,
    "reason": "daily order export needs the shop login"
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "The sign-in on example.com is now kept across restarts (all_browser_tabs). ..."
    }
  ],
  "structuredContent": {
    "ok": true,
    "status": "created",
    "domain": "example.com",
    "kept": true,
    "sessionCookieCount": 3,
    "keptDomains": ["example.com"],
    "scope": {
      "profileId": "Tabs",
      "profileScope": "all_browser_tabs"
    }
  }
}
```

`status` is one of `created`, `already`, `removed`, `not_found` or `status`. A target that cannot keep a sign-in returns `ok: false` with `reasonCode: "keep_login_not_possible"`.

---

## 4. Operational Best Practices

* **Check first:** call without `keep` and look at `sessionCookieCount`. If it is 0 while you are signed in, the site's login uses cookies with an expiry date, which survive a restart anyway, and the sign-out has another cause.
* **Give a reason:** the `reason` text is stored with the rule, so it can be told later why it exists.

---

## 5. Related Tools

* [`nova.cookie_list`](nova-cookie-list.md)
* [`nova.cookie_clear`](nova-cookie-clear.md)
