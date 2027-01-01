# `nova.connector_update`

Updates configuration, endpoints, credentials, or signatures of an existing connection.

---

## 1. Overview

`nova.connector_update` modifies settings for a previously registered connector. Only specified fields are updated; omitted fields retain their existing values. Changing the server, login, auth mode, key path, or transport-security policy without supplying a matching new credential detaches the stale stored credential (`credentialCleared: true` in the result).

* **Core Architecture Guide:** [Connectors](../../../core-features/connectors/README.md)

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `id` | `string` | Yes | — | — | Connector id (from nova.connector\_list). |
| `displayName` | `string` | No | — | ≤ 120 characters | New display name. |
| `username` | `string` | No | — | ≤ 320 characters | New username / e-mail address, or the SNMPv3 user of an snmp v3 connector. |
| `password` | `string` | No | — | — | Write-only. Replaces the stored password (snmp: community or v3 authentication passphrase); never returned. Pass exactly 'ask' when the user knows the password but should not type it into the chat: Nova opens its own password dialog, the user types it there, and the call waits for the answer (bounded by the approval timeout). You never see the password. Closed without a password = user\_declined, unanswered or no dialog in this run (scheduled/unattended) = -32033; nothing is stored then. |
| `passwordFromVault` | `string` | No | — | — | Instead of password: the id of a Nova vault entry (from nova.vault\_list). Nova copies that entry's password into this connection internally - you never see it. The user confirms each copy in a dialog that shows the saved login next to this connection's servers, because a web login is not always the mail/server login. The user may answer 'always' for exactly this entry and these servers; then later copies of that pair (also unattended) need no prompt, while a different entry or server still asks. Mutually exclusive with password; needs authMode='password'. Without such an answer unattended runs are refused (-32033); a declined prompt returns -32036 and stores nothing. |
| `passwordFromFile` | `string` | No | — | — | **Upcoming release, not published yet.** Instead of password, when it already stands in a file on this computer (.env, notes, a list of logins): the file's full path. Do not open the file to get the password - Nova reads the one entry itself and you never see it. The user confirms each time in a dialog that shows the file, the entry and where the password goes; without a user -32033, declined -32036, and nothing is stored. Needs passwordFileEntry. The answer's passwordFile {line, took} says where the value stood and whether it was taken after the name or as the whole line. |
| `passwordFileEntry` | `string` | No | — | ≤ 200 characters | **Upcoming release, not published yet.** Which password in passwordFromFile: the name in front of it ('MAIL\_PASSWORD' for MAIL\_PASSWORD=..., 'Password' for Password: ... or a two-column table row), or the line number ('12') when several entries share a name. To find the name without seeing a value, print only the names: grep -n -o -E '^\[^=:\|\]+\[=:\]' \<file\>. |
| `authMode` | `string` | No | — | `password`, `private_key` | sftp only: new authentication method. |
| `privateKeyPath` | `string` | No | — | ≤ 2048 characters | sftp + private\_key only: new write-only host path to a private key; never returned. |
| `keyPassphrase` | `string` | No | — | — | sftp + private\_key only: write-only replacement passphrase; empty clears it. Never returned. |
| `imapHost` | `string` | No | — | ≤ 253 characters | mail: incoming (IMAP) server host. |
| `imapPort` | `integer` | No | — | 1–65535 | mail: IMAP port. |
| `imapSecurity` | `string` | No | — | `auto`, `ssl_on_connect`, `start_tls`, `none` | mail: IMAP transport security. none is the explicitly gated unencrypted mode. |
| `imapAllowInvalidCertificate` | `boolean` | No | — | — | mail only: whether this IMAP endpoint accepts an invalid TLS certificate as an explicitly gated debug exception. false restores strict validation; cannot be true with imapSecurity='none'. |
| `webInterfaceUrl` | `string` | No | — | ≤ 2048 characters | Any connector type: the web page that belongs to this connection (the webmail of a mail account, a hoster's file manager for SFTP/FTP), absolute https:// or http:// without user name/password. Empty string clears it. Nova stores only the address; how to work that page goes into nova.domain\_note for its domain, and connector\_list.webInterface lists those notes' keys as knownTasks. |
| `note` | `string` | No | — | ≤ 500 characters | Any connector type: a short free note on what is behind this connection, e.g. 'myLoc Duesseldorf, ISPConfig, Debian 12'. Shown to agents in connector\_list next to displayName. Empty string clears it. No passwords or keys: the note is returned in plain text. |
| `signatureText` | `string` | No | — | ≤ 8192 characters | mail only: the signature TEXT BLOCK (name, company, phone - the sig block below a mail, NOT a cryptographic/S-MIME signature; Nova does not sign mails), appended below every sent mail and draft after the standard "-- " line (nova.mail\_send includeSignature=false leaves it off). Empty string clears it; connector\_list shows it. |
| `signatureHtml` | `string` | No | — | ≤ 32768 characters | mail only: the same signature text block as HTML for HTML mails (not a cryptographic signature); without it an HTML mail gets the text signature. Empty string clears it. |
| `smtpHost` | `string` | No | — | ≤ 253 characters | mail: outgoing (SMTP) server host. |
| `smtpPort` | `integer` | No | — | 1–65535 | mail: SMTP port. |
| `smtpSecurity` | `string` | No | — | `auto`, `ssl_on_connect`, `start_tls`, `none` | mail: SMTP transport security. none is the explicitly gated unencrypted mode. |
| `smtpAllowInvalidCertificate` | `boolean` | No | — | — | mail only: whether this SMTP endpoint accepts an invalid TLS certificate as an explicitly gated debug exception. false restores strict validation; cannot be true with smtpSecurity='none'. |
| `host` | `string` | No | — | ≤ 253 characters | sftp/ftp: server host. |
| `port` | `integer` | No | — | 1–65535 | sftp/ftp: port. |
| `targets` | `array` of `string` | No | — | 1–64 items | snmp only: replaces the list; the IP addresses and networks this connector's community or SNMPv3 requests may be sent to, e.g. \["192.168.1.0/24", "10.0.5.2"\]. No host names (a name can point elsewhere tomorrow); IPv4 networks at least /16, IPv6 at least /48. An address outside them never gets the community or a signed request. Changing them detaches the stored secrets. |
| `snmpVersion` | `string` | No | — | `v3`, `v2c` | snmp only: protocol version, default v2c for compatibility; prefer v3. v2c: the password is the community and crosses the network readable. v3: username is the SNMPv3 (USM) user, the password is its authentication passphrase (at least 8 characters), and Nova signs every request; with snmpSecurityLevel='authPriv' Nova's password='ask' dialog also asks for the privacy passphrase (empty = the authentication passphrase encrypts too). |
| `snmpSecurityLevel` | `string` | No | — | `authPriv`, `authNoPriv` | snmp v3 only: authPriv (default) signs and encrypts (AES-128); authNoPriv signs only, answers cross the network readable. noAuthNoPriv is not offered. |
| `snmpAuthProtocol` | `string` | No | — | `sha256`, `sha1` | snmp v3 only: signature method, default sha256 (HMAC-SHA-256); sha1 only for devices without SHA-256. MD5 is not offered. |
| `snmpPrivProtocol` | `string` | No | — | `aes128` | snmp v3 + authPriv only: encryption, aes128 (default and only choice). DES is not offered. |
| `security` | `string` | No | — | `auto`, `ssl_on_connect`, `start_tls`, `none` | File-transfer transport. SFTP accepts only auto; FTP auto/start\_tls is explicit FTPS, ssl\_on\_connect is implicit FTPS, and none is plaintext FTP. |
| `allowInsecure` | `boolean` | No | `false` | — | Required as true when the resulting profile uses security=none or allows an invalid mail TLS certificate; the user's separate Settings option must also be enabled. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `connector_ops` (load it with `nova.tools_bundle(bundle='connector_ops')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.connector_update",
  "arguments": {
    "id": "conn-mail-01",
    "displayName": "Primary Work Email",
    "smtpHost": "smtp.example.com"
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Connector 'Primary Work Email' updated (id=conn-mail-01). The password is stored encrypted and never returned."
    }
  ],
  "structuredContent": {
    "id": "conn-mail-01",
    "action": "updated",
    "displayName": "Primary Work Email",
    "type": "mail",
    "username": "agent@example.com",
    "host": "imap.example.com:993",
    "hasPassword": true,
    "authenticationMode": null,
    "hasPrivateKey": false,
    "hasKeyPassphrase": false,
    "usesInsecureTransport": false,
    "allowsInvalidTlsCertificate": false,
    "signature": { "available": false, "text": null, "html": null },
    "credentialCleared": false,
    "changed": true,
    "status": "updated",
    "reasonCode": null
  }
}
```

---

## 4. Operational Best Practices

* **Type Immutability:** Connector type (`mail`, `sftp`, `ftp`) cannot be changed after creation; create a new connector if switching protocol families.
* **Credential Replacement:** Supplying a new `password`/`keyPassphrase` re-encrypts it under DPAPI; capability grants are untouched by an update. Existing capability grants stay in place.
* **Watch `credentialCleared`:** changing the server/login/auth mode/key path/transport policy without also sending the matching new credential detaches the old one — the result's `credentialCleared` flag and message say so.

---

## 5. Related Tools

* [`nova.connector_list`](nova-connector-list.md)
* [`nova.connector_delete`](nova-connector-delete.md)
