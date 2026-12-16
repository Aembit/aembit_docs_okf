---
type: explanation
title: "About the MCP User-Based Access Token Credential Provider"
description: "How the MCP User-Based Access Token Credential Provider manages each end user's OAuth credentials for MCP server access"
resource: https://docs.aembit.io/user-guide/access-policies/credential-providers/about-mcp-user-based-access-token/
tags: ["credential-provider", "access-policy"]
timestamp: 2026-12-15T20:34:22-08:00
---

# About the MCP User-Based Access Token Credential Provider

The MCP User-Based Access Token Credential Provider retrieves and manages each end user’s OAuth 2.0 credentials for [Model Context Protocol (MCP)](../../deploy-install/about-mcp.md) server access. The standard [OAuth 2.0 Authorization Code](oauth-authorization-code.md) Credential Provider stores tokens for the Aembit administrator who authorizes the integration. This type stores tokens for each end user who authenticates through the MCP authorization flow.

Use this Credential Provider with the MCP Identity Gateway, where multiple end users access MCP servers through a shared MCP Identity Gateway. Each end user completes their own OAuth consent flow, and Aembit stores and rotates their tokens individually.

See [Configure MCP User-Based Access Token](mcp-user-based-access-token.md) to create one.

## How it works

When an end user signs in to MCP Identity Gateway from an MCP client:

1. Aembit shows the **AI Access Authorized** page, which lists the MCP servers the end user can use.
2. The end user clicks **Authorize** for an MCP server, then signs in to the MCP server and grants consent.
3. Aembit stores the resulting tokens for that end user.
4. On later requests, Aembit retrieves the end user’s stored credentials. Aembit refreshes them when the MCP server’s authorization server issues a refresh token.

With [embedded user authorization](../mcp-identity-gateway/embedded-user-authorization.md), any consent at the MCP server happens during the authorization flow your application starts, not when the end user first accesses the MCP server.

An end user can revoke their authorization for an MCP server while they sign in from an MCP client. Aembit then deletes the end user’s stored tokens, and retrieves no credentials for that end user and MCP server until they authorize again. If the Credential Provider has a **Revocation URL**, Aembit also asks the MCP server’s authorization server to revoke the tokens. See [Revoke an MCP server authorization](../mcp-identity-gateway/end-user-sign-in.md#revoke).

### Auto-populate fields from server metadata

After you enter the **MCP Server URL**, click **Discover** to auto-populate fields from the MCP server’s OAuth metadata. This works with MCP servers that publish a standard `/.well-known/oauth-authorization-server` metadata document. **Discover** fills the following fields:

* **Client Id**
* **Client Secret**
* **Scopes**
* **Authorization URL**
* **Token URL**
* **Introspection URL**
* **Revocation URL**
* **Issuer URL**

**Discover** replaces any values already in these fields, and clears each field the metadata has no value for. If the metadata lists an endpoint that does not use HTTPS, **Discover** shows an error and changes no fields.

## When to use this type

**Required** - Use **MCP User-Based Access Token** when:

* You are configuring a **Gateway-to-Server** Access Policy for the [MCP Identity Gateway](../../deploy-install/mcp-identity-gateway/overview.md) and need each end user’s credentials isolated
* The MCP server requires OAuth credentials for each end user (most SaaS MCP servers)
* Multiple end users share the same Access Policy but each end user must authenticate individually

This is the standard Credential Provider type for Gateway-to-server Access Policies. Most MCP Identity Gateway deployments require it because SaaS MCP servers issue credentials scoped to individual end users.

**Not required** - Use **[OAuth 2.0 Authorization Code](oauth-authorization-code.md)** instead when:

* An Aembit administrator authorizes the integration once and all end users share those credentials
* The MCP server accepts a single shared credential (for example, a service account)
* You do not need to isolate each end user’s credentials

**Also for each end user, without a consent prompt** - Use **[MCP Enterprise Managed Access Token](about-mcp-enterprise-managed-access-token.md)** instead when the MCP server and your OIDC Identity Provider both support Enterprise-Managed Authorization. With that type, the identity provider decides access rather than each end user.

**Also for each end user, with your Identity Provider’s own token** - Use [SSO Access Token Passthrough](about-sso-access-token-passthrough.md) instead when the MCP server accepts access tokens from your OIDC Identity Provider. The MCP server then receives each end user’s current access token from that Identity Provider.

## Role in MCP Identity Gateway

The [MCP Identity Gateway](../../deploy-install/mcp-identity-gateway/overview.md) requires a Credential Provider for its Gateway-to-Server Access Policy. Which type you use depends on whether the MCP server issues credentials for each end user or accepts a shared credential:

* **Credentials for each end user (most SaaS MCP servers)** - Use MCP User-Based Access Token, the standard configuration for most MCP Identity Gateway deployments. The MCP server issues OAuth tokens scoped to individual end users, so each end user must complete their own authorization flow.
* **Tokens for each end user from your own Identity Provider** - Use [SSO Access Token Passthrough](about-sso-access-token-passthrough.md) when the MCP server accepts access tokens from your OIDC Identity Provider. The MCP server receives the end user’s current Identity Provider access token, so the end user completes no OAuth consent flow with it.
* **Shared credentials** - Use [OAuth 2.0 Authorization Code](oauth-authorization-code.md) or [Aembit Access Token](aembit-access-token.md). An administrator authorizes the integration once, and all end users share those credentials. This works when the MCP server accepts a single service account or shared token.

### Why credentials for each end user matter

The MCP Identity Gateway enforces a separation between the credentials AI agents use and the credentials for MCP servers:

* **Client-to-Gateway** - The AI agent holds a token that identifies both the AI agent and the end user. This token is only valid against the MCP Identity Gateway.
* **Gateway-to-MCP server** - The Credential Provider manages tokens that are valid against the MCP server. The MCP Identity Gateway never exposes these tokens to AI agents.

MCP traffic carries two identities: the MCP client (workload) identity and the end-user (human) identity. The MCP client identity determines *which* AI agents can connect, while the end-user identity determines *who* can access which MCP servers. When you use MCP User-Based Access Token, the Credential Provider uses the end-user identity to store and retrieve the correct OAuth tokens for each end user. Credential isolation holds even though all end users share the same Access Policy.

For the full architectural explanation, see [MCP Identity Gateway concepts](../../deploy-install/mcp-identity-gateway/concepts-mcp-gateway.md).

## Related topics

* [Configure MCP User-Based Access Token](mcp-user-based-access-token.md) - Step-by-step configuration guide
* [MCP Identity Gateway setup](../mcp-identity-gateway/setup-mcp-gateway.md) - How to configure Gateway-to-Server Access Policies that use this Credential Provider
* [MCP Identity Gateway concepts](../../deploy-install/mcp-identity-gateway/concepts-mcp-gateway.md) - How the MCP Identity Gateway uses each end user’s credentials
* [Embedded user authorization](../mcp-identity-gateway/embedded-user-authorization.md) - How your application authorizes end users for MCP servers with no Aembit pages
* [Revoke an MCP server authorization](../mcp-identity-gateway/end-user-sign-in.md#revoke) - How an end user revokes their authorization for an MCP server
