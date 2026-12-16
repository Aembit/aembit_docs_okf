---
type: explanation
title: "Client Workload identification in MCP Identity Gateway"
description: "How MCP Identity Gateway identifies which end user makes each request when multiple end users share it."
resource: https://docs.aembit.io/user-guide/access-policies/mcp-identity-gateway/client-workload-identification/
tags: ["mcp-identity-gateway", "access-policy"]
timestamp: 2026-12-15T20:48:43-08:00
---

# Client Workload identification in MCP Identity Gateway

Every MCP request through MCP Identity Gateway carries a blended identity: the AI agent’s workload identity *and* the end user’s identity. When multiple end users share one MCP Identity Gateway, it needs to determine which end user is behind each request. MCP Identity Gateway resolves the end-user side of that blended identity, and that identification flows through Access Policies, credential isolation, and audit events.

## How identification works

MCP Identity Gateway identifies end users through the OAuth identity embedded in their access token. When an end user first connects through an AI agent, the following happens:

1. The end user authenticates with their Identity Provider (IdP) through single sign-on (SSO)
2. The Aembit Authorization Server validates the IdP token and issues an Aembit access token
3. The Aembit access token embeds the end user’s identity claims (such as email, subject, or preferred username)
4. The AI agent presents this token with every subsequent MCP request

MCP Identity Gateway extracts identity claims from the token on each request. These claims are the foundation for all downstream identification: policy evaluation, credential isolation, and audit logging.

## What MCP Identity Gateway uses for identification

MCP Identity Gateway relies on claims from your IdP token to identify end users. You configure which claims to use when you set up the Client-to-Gateway Access Policy.

Common identification claims:

| Claim                | Example value      | When to use                                                                              |
| -------------------- | ------------------ | ---------------------------------------------------------------------------------------- |
| `email`              | `jane@example.com` | Most common. Works when all end users have unique email addresses in your IdP.           |
| `sub`                | `auth0\|abc123`    | Use when email is not guaranteed unique or when you need a stable, immutable identifier. |
| `preferred_username` | `jdoe`             | Use when your IdP provides a human-readable username that is unique across end users.    |

You specify the claim in the Credential Provider dynamic claim expression:

```text
${oidc.identityToken.decode.payload.<user-claim>}
```

Replace `<user-claim>` with the claim from your IdP that uniquely identifies end users.

Aembit identifies the MCP client, the other half of the blended identity, by the Client Workload’s MCP client identifiers:

* [Redirect URI](../client-workloads/identification/redirect-uri.md) - The MCP client’s OAuth callback URL.
* [CIMD Client ID](../client-workloads/identification/cimd-client-id.md) - The URL of the MCP client’s Client ID Metadata Document.
* [OAuth Client ID](../client-workloads/identification/oauth-client-id.md) - The OAuth client ID of an [OAuth Private Client Trust Provider](../trust-providers/oauth-private-client-trust-provider.md), for an MCP client that authenticates with an OAuth client ID and client secret. It matches only together with a Redirect URI on the same Client Workload.

For details on configuring identity claims, see [End-user identity in MCP traffic](../../deploy-install/mcp-identity-gateway/concepts-mcp-gateway.md#end-user-identity-in-mcp-traffic).

## What identification impacts

End-user identification affects three areas of MCP Identity Gateway:

### Access Policies

The client-to-Gateway Access Policy uses the end user’s identity to determine whether to allow the request. The Trust Provider validates that a trusted IdP issued the token and that the end user’s claims meet the policy requirements.

The Gateway-to-server Access Policy authorizes MCP Identity Gateway to access MCP servers on behalf of the authenticated end user. The end user’s identity determines which credentials an MCP User-Based or Enterprise Managed Access Token Credential Provider retrieves.

### Credential isolation

With those Credential Provider types, each end user gets their own set of credentials for each MCP server. When end user `A` connects to an MCP server through MCP Identity Gateway, Aembit stores end user `A`’s credentials in isolation from end user `B`’s credentials.

This isolation means:

* End users cannot access each other’s MCP server sessions
* Revoking one end user’s access does not affect other end users
* Audit trails show each end user’s credential usage

### Audit and workload events

Workload events in Aembit Cloud capture the end-user identity associated with each request. This enables you to answer questions like:

* Which end user accessed which MCP server and when?
* Which tools did a specific end user invoke?
* Are there unusual access patterns for a particular end user?

## Multi-user shared MCP Identity Gateway

The most common deployment pattern is a single MCP Identity Gateway shared by multiple end users. In this model:

* All end users connect to the same MCP Identity Gateway URL
* Each end user authenticates with their own IdP credentials
* MCP Identity Gateway identifies each end user by the claims in their access token
* Aembit evaluates Access Policies and credentials for each end user, not for each MCP Identity Gateway

This works because MCP Identity Gateway is stateless for authentication purposes. It does not maintain end-user sessions in the traditional sense. Instead, it extracts the end user’s identity from the access token on every request and evaluates policies accordingly.

## See also

* [Blended identity](../blended-identity.md) - How Aembit combines end-user and workload identity in access decisions
* [MCP Identity Gateway concepts](../../deploy-install/mcp-identity-gateway/concepts-mcp-gateway.md) - Architecture and security model
* [Set up MCP Identity Gateway](setup-mcp-gateway.md) - Deploy and configure MCP Identity Gateway
* [About MCP User-Based Access Tokens](../credential-providers/about-mcp-user-based-access-token.md) - Credential management for each end user
