---
type: explanation
title: "MCP user sessions"
description: "What an MCP user session is, what revoking one does and doesn't do, and how a denial appears in events."
resource: https://docs.aembit.io/user-guide/access-policies/mcp-identity-gateway/mcp-user-sessions/
tags: ["mcp-identity-gateway", "access-policy"]
timestamp: 2026-12-08T14:26:39-05:00
---

# MCP user sessions

When an end user connects an MCP Client to the MCP Identity Gateway and signs in with your Identity Provider, Aembit can record that sign-in as an MCP user session. Revoking a session cuts off the access that sign-in granted. The Access Policy that admits the end user stays unchanged. This page explains what a session covers, what revoking it does and doesn’t do, and how a revoked session appears in events. To view and revoke sessions, see [Manage MCP user sessions](../../administration/identity-providers/manage-mcp-user-sessions.md).

## What an MCP user session is

An MCP user session represents one sign-in by one end user through one MCP client. Aembit creates a session only when the sign-in uses an OIDC ID Token Credential Provider that has **Enable Refresh Token Support** turned on. The session lasts as long as the refresh tokens from that sign-in stay valid, which the Credential Provider’s **Absolute Token Lifetime** specifies.

Other Credential Providers don’t create sessions. This includes an OIDC ID Token Credential Provider with refresh token support turned off, an Aembit Access Token Credential Provider, and an MCP Enterprise Managed Access Token Credential Provider.

Each session belongs to the Identity Provider the end user signed in with, and that Identity Provider’s **Sessions** tab lists it. Every new sign-in creates a new session, so one end user can hold more than one session for the same MCP client. The list shows the end user and the MCP client for each session, but not which device the end user signed in from.

## What revoking a session does

Revoking a session ends it for every MCP server the end user reaches through MCP Identity Gateway. To control access to one MCP server, change the Gateway-to-Server Access Policy for that server instead.

![Sequence showing an administrator revoking a session and the MCP client's next request being denied](https://docs.aembit.io/d2/docs/user-guide/access-policies/mcp-identity-gateway/mcp-user-sessions-0.svg)

After you revoke a session:

* **Aembit Cloud denies the session’s requests.** Each time Aembit Cloud evaluates an Access Policy for the MCP client’s requests, it checks the session and denies a revoked one. Tool calls fail with an error, and the affected MCP servers drop out of the MCP client’s tool lists.
* **The session’s refresh tokens stop working.** The MCP client cannot exchange a refresh token for a new access token, so the end user has to sign in again after the current access token expires.
* **Other sessions keep working, except for SSO Access Token Passthrough refresh.** Revoking one end user’s session does not affect other end users, or the same end user’s sessions in other MCP clients. It also deletes the end user’s stored Identity Provider refresh token, so [SSO Access Token Passthrough](../credential-providers/about-sso-access-token-passthrough.md) stops refreshing it in every MCP client until the end user signs in again.

A revoke takes effect within about a minute. The MCP Identity Gateway reuses each Access Policy decision for up to a minute, so requests can still succeed until the decision it holds expires. For the same reason, the MCP client can still list tools for up to a minute.

The MCP client keeps its access token until the token expires, and the MCP Identity Gateway still accepts it. Aembit Cloud denies the requests that carry that token, but the MCP client does not ask the end user to sign in again until its refresh fails. A notification stream that the MCP client opened before the revoke stays open until that access token expires.

## What revoking a session doesn’t do

* **It does not block the end user.** The end user can sign in again from the same MCP client, which creates a new session.

  * To keep an end user out, remove their access in your Identity Provider so they cannot sign in again, then revoke all their sessions.
  * Deactivating the Client-to-Gateway Access Policy also keeps them out, along with every other end user it admits, after their current access tokens expire and the next refresh fails.

* **It does not revoke the end user’s authorizations for MCP servers.** The consent the end user gave each MCP server, and the tokens Aembit stores from it, stay in place.

* **It does not change the end user’s account at the Identity Provider.** The end user’s account stays active at the Identity Provider.

* **It does not apply to Client Workloads that act without a signed-in end user.** Only end-user sign-ins create sessions.

A session is one sign-in to MCP Identity Gateway, and an authorization for an MCP server is separate from it. The end user revokes an authorization for an MCP server from the **AI Access Authorized** page during sign-in, as [Revoke an MCP server authorization](end-user-sign-in.md#revoke) describes.

## How a revoked session appears in events

Aembit Cloud records an Access Authorization Event with these values when it denies a request because of a revoked session:

| Field            | Value                        |
| ---------------- | ---------------------------- |
| `meta.severity`  | `Error`                      |
| `outcome.result` | `Unauthorized`               |
| `outcome.reason` | `McpSessionExpiredOrRevoked` |

The same reason appears when a session’s refresh tokens reach the end of their **Absolute Token Lifetime**. The event doesn’t say whether the session expired or you revoked it. The event doesn’t name the session that Aembit denied. For the event’s other fields, see [Access Authorization Events](../../audit-report/access-authorization-events.md).

## Related

* [Manage MCP user sessions](../../administration/identity-providers/manage-mcp-user-sessions.md)
* [End-user sign-in and MCP server authorization](end-user-sign-in.md)
* [OIDC ID Token Credential Provider](../credential-providers/oidc-id-token.md)
* [Set up the MCP Identity Gateway](setup-mcp-gateway.md)
* [Session persistence in the MCP Identity Gateway](../../deploy-install/mcp-identity-gateway/session-persistence-mcp-gateway.md)
