---
type: reference
title: "End-user sign-in and MCP server authorization"
description: "What an end user sees when their MCP client signs in to MCP Identity Gateway, and how they authorize, reauthorize, and revoke MCP servers on the AI Access Authorized page."
resource: https://docs.aembit.io/user-guide/access-policies/mcp-identity-gateway/end-user-sign-in/
interface: mcp
tags: ["mcp-identity-gateway", "access-policy"]
timestamp: 2026-12-15T20:48:43-08:00
---

# End-user sign-in and MCP server authorization

End users can authorize, reauthorize, and revoke each MCP server on the **AI Access Authorized** page when the MCP server’s Credential Provider type is [MCP User-Based Access Token](../credential-providers/about-mcp-user-based-access-token.md). Aembit shows the page in the end user’s browser during an interactive sign-in to the MCP Identity Gateway when all these conditions are true:

* The Client Workload for the MCP Client has **Enforce SSO** on. See [Redirect URI](../client-workloads/identification/redirect-uri.md).
* The client-to-Gateway Access Policy uses an [OIDC ID Token](../credential-providers/about-oidc-id-token.md) Credential Provider.
* At least one Gateway-to-server Access Policy that applies to the end user uses an MCP User-Based Access Token Credential Provider.
* The MCP client does not use [embedded user authorization](embedded-user-authorization.md).

## Sign in

The end user completes the following steps during a sign-in:

1. The end user connects their MCP client to MCP Identity Gateway.

   The sign-in opens in the end user’s browser.

2. The end user signs in with your organization’s Identity Provider.

   Aembit shows the **AI Access Authorized** page, which names the Identity Provider the end user signed in with.

   ![The AI Access Authorized page with two authorized MCP servers.](https://docs.aembit.io/_astro/mcp-ai-access-authorized-page.BlfegCR7_2tH5yI.webp)

3. Under **Approved MCP Servers**, the end user clicks **Authorize** on each MCP server they want to use that is not **Ready**.

   The MCP server’s own sign-in and consent screens open. When the end user approves access and Aembit gets tokens from the MCP server’s authorization server, Aembit returns the end user to the page, and the row shows **Ready**.

4. To finish signing in and go back to their MCP client, the end user clicks **Return to**.

   After **Return to**, the label shows the **Name** you gave the Client Workload for the MCP client in your client-to-Gateway Access Policy. When Aembit cannot find that name, the label reads **Return to your MCP client**.

Authorizing is optional at sign-in. An end user can return to their MCP client without authorizing every MCP server. Their tool calls to an MCP server they have not authorized fail. They can authorize it during their next interactive sign-in.

The page lists each MCP server by the **Name** of its Server Workload. An MCP server appears only when the Client Workload in its Gateway-to-server Access Policy identifies the end user with a [User Group](../client-workloads/identification/user-group.md) identifier or an [OIDC ID Token](../client-workloads/identification/oidc-id-token.md) identifier. The dedicated OIDC ID Token Audience, Issuer, and Subject identifiers also work.

## Statuses

Each row shows the buttons the end user can click. After the end user first authorizes an MCP server, the row also shows a status:

| Status      | Meaning                                                                  | Buttons                     |
| ----------- | ------------------------------------------------------------------------ | --------------------------- |
| No status   | The end user has never authorized the MCP server.                        | **Authorize**               |
| **Pending** | The end user has not finished authorizing, declined consent, or revoked. | **Authorize**               |
| **Ready**   | Aembit holds the end user’s tokens and retrieves credentials with them.  | **Reauthorize**, **Revoke** |
| **Error**   | Authorizing or renewing the tokens failed.                               | **Authorize**               |
| **Expired** | The tokens expired before Aembit renewed them.                           | **Authorize**               |

Aembit tries to renew **Ready** tokens shortly before they expire, unless the row shows **Expiration not available**. Renewal needs a refresh token from the MCP server’s authorization server. Without one, the row changes to **Error** before the tokens expire. An end user whose row shows **Error** or **Expired** clicks **Authorize** to authorize the MCP server again.

Under each MCP server’s name, a line shows when the authorization ends:

| Line                         | Meaning                                                                                 |
| ---------------------------- | --------------------------------------------------------------------------------------- |
| **Auth renews by**           | Followed by the time the tokens expire. On a **Ready** row, Aembit tries to renew them. |
| **Auth expired**             | Followed by the time the tokens expired.                                                |
| **Not yet authorized**       | The end user has no usable authorization for the MCP server.                            |
| **Expiration not available** | Aembit could not determine when the tokens expire, so it does not renew them.           |

The page shows dates in the end user’s local time.

## Authorize, reauthorize, or revoke

### Authorize

**Authorize** opens the MCP server’s sign-in and consent screens. When the end user approves access and Aembit gets tokens from the MCP server’s authorization server, Aembit stores the tokens, and the row shows **Ready**. When Aembit cannot get tokens, the row shows **Error**. When the end user declines consent, the row shows **Pending**.

### Reauthorize

**Reauthorize** runs the same flow for a **Ready** row and replaces the stored tokens. When it fails, Aembit deletes the stored tokens, and the row shows **Error** or **Pending**.

### Revoke

End users revoke an authorization when they no longer want their MCP clients to reach an MCP server. They can authorize it again later.

Only the end user can revoke their authorization, and only from the **AI Access Authorized** page during a sign-in. Revoking an MCP user session does not revoke the end user’s authorizations for MCP servers. See [MCP user sessions](mcp-user-sessions.md).

**Revoke** appears only on a **Ready** row. When the end user clicks **Revoke**, Aembit revokes the authorization without asking for confirmation. The row then shows **Pending** and offers **Authorize**.

Aembit deletes the end user’s tokens for that MCP server, and retrieves no credentials for it until they authorize again. This has the following effects:

* The end user’s tool calls to that MCP server through MCP Identity Gateway fail.
* The revocation applies in every MCP client the end user signs in from, not only the one they used to revoke.
* An application that connects the end user to that MCP server through embedded user authorization loses access.
* Aembit records the revocation in the audit log. See [MCP server authorizations](../../audit-report/audit-logs.md#mcp-server-authorizations).

Whether Aembit also asks the MCP server’s authorization server to revoke the tokens depends on whether the MCP server’s Credential Provider has a **Revocation URL**:

* **If it has a Revocation URL**, Aembit asks the MCP server’s authorization server to revoke the end user’s refresh and access tokens. This request can make **Revoke** take longer to finish.
* **If it does not**, Aembit sends nothing to the MCP server’s authorization server.

Aembit deletes its own copy of the tokens even if the request to the authorization server fails.

## Limitations

* MCP Identity Gateway does not prompt an end user to authorize an MCP server when a tool call to it fails.

## Related

* [Set up MCP Identity Gateway](setup-mcp-gateway.md)
* [About MCP User-Based Access Tokens](../credential-providers/about-mcp-user-based-access-token.md)
* [Configure MCP User-Based Access Token Credential Provider](../credential-providers/mcp-user-based-access-token.md)
* [Embedded user authorization](embedded-user-authorization.md)
* [MCP user sessions](mcp-user-sessions.md)
* [How to review Audit Logs](../../audit-report/audit-logs.md)
