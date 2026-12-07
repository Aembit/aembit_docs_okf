---
type: explanation
title: "About the MCP User-Based Access Token Credential Provider"
description: "How the MCP User-Based Access Token Credential Provider manages per-user OAuth credentials for MCP server access"
resource: https://docs.aembit.io/user-guide/access-policies/credential-providers/about-mcp-user-based-access-token/
tags: ["credential-provider", "access-policy"]
timestamp: 2026-12-07T07:32:05-08:00
---

# About the MCP User-Based Access Token Credential Provider

The MCP User-Based Access Token Credential Provider retrieves and manages OAuth 2.0 credentials on a per-user basis for [Model Context Protocol (MCP)](../../deploy-install/about-mcp.md) server access. The standard [OAuth 2.0 Authorization Code](oauth-authorization-code.md) Credential Provider stores tokens for the Aembit administrator who authorizes the integration. This type stores tokens for each end user who authenticates through the MCP authorization flow.

Use this Credential Provider with the MCP Identity Gateway, where multiple users access MCP servers through a shared MCP Identity Gateway. Each user completes their own OAuth consent flow, and Aembit stores and rotates their tokens individually.

See [Configure MCP User-Based Access Token](mcp-user-based-access-token.md) to create one.

## How it works

When a user signs in to MCP Identity Gateway from an MCP client:

1. Aembit shows the **AI Access Authorized** page, which lists the MCP servers the user can use.
2. The user clicks **Authorize** for an MCP server, then signs in to the MCP server and grants consent.
3. Aembit stores the resulting tokens for that user.
4. On later requests, Aembit retrieves the user’s stored credentials. Aembit refreshes them when the MCP server’s authorization server issues a refresh token.

With [embedded user authorization](../mcp-identity-gateway/embedded-user-authorization.md), any consent at the MCP server happens during the authorization flow your application starts, not when the person first accesses the MCP server.

A user can revoke their authorization for an MCP server while they sign in from an MCP client. Aembit then deletes the user’s stored tokens, and retrieves no credentials for that user and MCP server until they authorize again. See [Revoke an MCP server authorization](../mcp-identity-gateway/end-user-sign-in.md#revoke).

### Auto-populate fields from server metadata

After you enter the **MCP Server URL**, click **Discover** to auto-populate fields from the MCP server’s OAuth metadata. This works with MCP servers that publish a standard `/.well-known/oauth-authorization-server` metadata document. **Discover** fills the following fields:

* **Client Id**
* **Client Secret**
* **Scopes**
* **Authorization URL**
* **Token URL**
* **Introspection URL**
* **Issuer URL**

**Discover** replaces any values already in these fields, and clears each field the metadata has no value for. If the metadata lists an endpoint that does not use HTTPS, **Discover** shows an error and changes no fields.

## When to use this type

**Required** - Use **MCP User-Based Access Token** when:

* You are configuring a **Gateway-to-Server** Access Policy for the [MCP Identity Gateway](../../deploy-install/mcp-identity-gateway/overview.md) and need per-user credential isolation
* The MCP server requires per-user OAuth credentials (most SaaS MCP servers)
* Multiple users share the same Access Policy but each user must authenticate individually

This is the standard Credential Provider type for Gateway-to-Server policies. Most MCP Identity Gateway deployments require it because SaaS MCP servers issue credentials scoped to individual users.

**Not required** - Use **[OAuth 2.0 Authorization Code](oauth-authorization-code.md)** instead when:

* An Aembit administrator authorizes the integration once and all users share those credentials
* The MCP server accepts a single shared credential (for example, a service account)
* Per-user credential isolation isn’t needed

**Also per-user, without a consent prompt**—Use **[MCP Enterprise Managed Access Token](about-mcp-enterprise-managed-access-token.md)** instead when the MCP server and your OIDC Identity Provider both support Enterprise-Managed Authorization. With that type, the identity provider decides access rather than each user.

**Also per-user, with your Identity Provider’s own token** - Use [SSO Access Token Passthrough](about-sso-access-token-passthrough.md) instead when the MCP server accepts access tokens from your OIDC Identity Provider. The MCP server then receives each user’s current access token from that Identity Provider.

## Role in MCP Identity Gateway

The [MCP Identity Gateway](../../deploy-install/mcp-identity-gateway/overview.md) requires a Credential Provider for its Gateway-to-Server Access Policy. Which type you use depends on whether the MCP server issues credentials per user or accepts a shared credential:

* **Per-user credentials (most SaaS MCP servers)** - Use MCP User-Based Access Token. The MCP server issues OAuth tokens scoped to individual users, so each person must complete their own authorization flow. This is the standard configuration for most MCP Identity Gateway deployments.
* **Per-user tokens from your own Identity Provider** - Use [SSO Access Token Passthrough](about-sso-access-token-passthrough.md) when the MCP server accepts access tokens from your OIDC Identity Provider. The MCP server receives the user’s current Identity Provider access token, so the user completes no OAuth consent flow with it.
* **Shared credentials** - Use [OAuth 2.0 Authorization Code](oauth-authorization-code.md) or [Aembit Access Token](aembit-access-token.md). An administrator authorizes the integration once, and all users share those credentials. This works when the MCP server accepts a single service account or shared token.

### Why per-user credentials matter

The MCP Identity Gateway enforces a separation between the credentials AI agents use and the credentials for MCP servers:

* **Agent-to-Gateway** - The AI agent holds a token that identifies both the agent and the user. This token is only valid against the MCP Identity Gateway.
* **Gateway-to-MCP server** - The Credential Provider manages tokens that are valid against the MCP server. The MCP Identity Gateway never exposes these tokens to AI agents.

MCP traffic carries two identities: the MCP client (workload) identity and the user (human) identity. The MCP client identity determines *which* AI agents can connect, while the user identity determines *who* can access which MCP servers. When you use MCP User-Based Access Token, the Credential Provider uses the user identity to store and retrieve the correct OAuth tokens for each individual. Credential isolation holds even though all users share the same Access Policy.

For the full architectural explanation, see [MCP Identity Gateway concepts](../../deploy-install/mcp-identity-gateway/concepts-mcp-gateway.md).

## Related topics

* [Configure MCP User-Based Access Token](mcp-user-based-access-token.md) - Step-by-step configuration guide
* [MCP Identity Gateway setup](../mcp-identity-gateway/setup-mcp-gateway.md) - How to configure Gateway-to-Server Access Policies that use this Credential Provider
* [MCP Identity Gateway concepts](../../deploy-install/mcp-identity-gateway/concepts-mcp-gateway.md) - How the MCP Identity Gateway uses per-user credentials
* [Embedded user authorization](../mcp-identity-gateway/embedded-user-authorization.md) - How your application authorizes people for MCP servers with no Aembit pages
* [Revoke an MCP server authorization](../mcp-identity-gateway/end-user-sign-in.md#revoke) - How a user revokes their authorization for an MCP server
