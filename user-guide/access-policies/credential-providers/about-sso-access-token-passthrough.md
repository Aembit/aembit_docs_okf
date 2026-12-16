---
type: explanation
title: "About the SSO Access Token Passthrough Credential Provider"
description: "How the SSO Access Token Passthrough Credential Provider gives an MCP server the end user's current OIDC Identity Provider access token, and when Aembit can refresh it"
resource: https://docs.aembit.io/user-guide/access-policies/credential-providers/about-sso-access-token-passthrough/
tags: ["credential-provider", "access-policy"]
timestamp: 2026-12-15T20:48:43-08:00
---

# About the SSO Access Token Passthrough Credential Provider

The SSO Access Token Passthrough Credential Provider sends an MCP server the end user’s own access token from your OIDC Identity Provider. Use it in a Gateway-to-server Access Policy of [MCP Identity Gateway](../../deploy-install/mcp-identity-gateway/overview.md) when the MCP server accepts access tokens from the Identity Provider your end users sign in with.

Aembit stores the end user’s access token at sign-in, and replaces it each time it refreshes the token. MCP Identity Gateway sends the current token to the MCP server with each request, so the end user goes through no authorization flow with the MCP server. The Server Workload must use the **Bearer** or **Header** authentication scheme.

Refresh needs the following:

* `offline_access` in the Identity Provider’s **Identity Provider Scopes**. Without it, Aembit discards the refresh token at sign-in.
* An Identity Provider that issues a refresh token.
* The **Client Secret** authentication method, on an Identity Provider application that accepts `client_secret_post`. Aembit sends the client ID and client secret in the refresh request body.

See [Configure SSO Access Token Passthrough](sso-access-token-passthrough.md) to create one.

## How it works

MCP Identity Gateway sends the MCP server the end user’s current access token from your Identity Provider, when the Server Workload uses the **Bearer** or **Header** authentication scheme.

![Sequence diagram showing Aembit Cloud storing the Identity Provider's access token at sign-in and MCP Identity Gateway passing it to the MCP server](https://docs.aembit.io/d2/docs/user-guide/access-policies/credential-providers/about-sso-access-token-passthrough-0.svg)

1. **Sign-in.** An end user signs in through your OIDC Identity Provider, from an MCP client or the Aembit Tenant UI. Aembit stores the access token that the Identity Provider returns, encrypted, for that end user and Identity Provider. When the Identity Provider also returns a refresh token, which needs the `offline_access` scope, Aembit stores it too.
2. **Access Policy evaluation.** The MCP client sends an MCP request to MCP Identity Gateway, and Aembit Cloud evaluates the Gateway-to-server Access Policy for the end user behind the request.
3. **Credential retrieval.** The Credential Provider returns the end user’s stored access token. When that token is missing or near expiry, Aembit refreshes it first. Without a refresh token, or without `offline_access` in the scopes, the Credential Provider returns no token instead. Aembit sends the refresh request to **Token URL (Optional)**, or to the token endpoint in the discovery document. Expiry here means the earlier of the access token’s expiry and a stored expiry. Aembit sets the stored expiry at sign-in, to the earlier of the ID token’s and access token’s expiry, and updates it on each refresh. Aembit caches the returned token for up to five minutes.
4. **Credential injection.** For a Server Workload that uses the **Bearer** authentication scheme, MCP Identity Gateway forwards the request to the MCP server. The access token goes as a bearer token in the `Authorization` header. For a Server Workload that uses the **Header** authentication scheme, the token goes in the header the Server Workload names. Other authentication schemes receive no token.

The MCP server receives a token from your Identity Provider, so it must validate the token against that Identity Provider. Aembit does not issue the token or change its claims.

## When to use this type

Use **SSO Access Token Passthrough** when:

* The MCP server accepts access tokens that your OIDC Identity Provider issues, for the audience the server validates.
* End users must reach the MCP server without an authorization flow or consent screen of the MCP server’s own.
* End users sign in to Aembit through an OIDC Identity Provider.

When the MCP server accepts only tokens from its own authorization server, use **MCP User-Based Access Token** instead. Use **MCP Enterprise Managed Access Token** only when that authorization server also supports Enterprise-Managed Authorization and your Identity Provider supports token exchange for it.

## Prepare the Identity Provider

Three settings on the [OIDC Identity Provider](../../administration/identity-providers/create-idp-oidc.md) shape the token that reaches the MCP server and whether Aembit can refresh it:

* **Identity Provider Audience** - Aembit sends this value as the `audience` parameter on the sign-in request. Set it to the token audience your MCP server validates, when your Identity Provider needs that parameter to issue an access token for your API.
* **Identity Provider Scopes** - Include `offline_access`, and configure the application in your Identity Provider to issue refresh tokens, so that Aembit receives a refresh token at sign-in. Without `offline_access` in the scopes, Aembit discards the refresh token at sign-in.
* **Authentication Method** - Select **Client Secret**, so that Aembit can refresh the token. Aembit sends the client ID and client secret in the refresh request body, so the Identity Provider must accept `client_secret_post` for refresh.

## Token refresh

Aembit refreshes an end user’s stored token at two points:

* **During credential retrieval.** When the stored access token expires within 60 seconds, Aembit refreshes it before it returns the token.
* **In the background.** Every 5 minutes, Aembit refreshes the stored tokens that expire within the next 20 minutes. It does so even for end users who send no requests.

Background refresh is on by default. It refreshes tokens before end users’ requests need them. To reduce the refresh requests your Identity Provider receives, turn background refresh off. To do so, turn off **Automatic Background Token Refresh** on the OIDC Identity Provider’s **Details** tab. The setting does not affect refresh during credential retrieval. Aembit then refreshes a token only when an end user’s request needs it: during credential retrieval or during [group lookup](../../administration/identity-providers/user-group-lookup.md). Your Identity Provider then receives refresh requests only for end users who send requests. Aembit keeps the stored refresh tokens.

When the Identity Provider returns a new refresh token with the new access token, Aembit stores the new refresh token in place of the old one.

### When refresh fails

Refresh fails, or never starts, in these cases:

* **No refresh token from the Identity Provider.** Aembit cannot refresh the token without `offline_access` in the scopes, or when the Identity Provider issues no refresh token. The Credential Provider then stops returning the token around the earlier of the sign-in expiry Aembit stored and the access token’s own expiry.
* **Public Private Keypair authentication.** Aembit sends refresh requests with the client ID and client secret and no client assertion, so refresh works only when the Identity Provider uses **Client Secret**.
* **The Identity Provider rejects the refresh request.** The Credential Provider returns no token for that request, and Aembit keeps the stored refresh token and retries on the next request.
* **End users who signed in before you added `offline_access`.** Aembit holds no refresh token for them, so they must sign in again before Aembit can refresh their token.
* **Removing `offline_access` later.** Aembit deletes every refresh token it stored for that Identity Provider.
* **Revoked MCP user sessions.** Revoking an end user’s MCP user sessions also deletes that end user’s stored refresh token for the Identity Provider. See [MCP user sessions](../mcp-identity-gateway/mcp-user-sessions.md).

When the Credential Provider returns no token, MCP Identity Gateway forwards the request to the MCP server without an `Authorization` header. If the MCP server rejects that request with HTTP 401, the MCP client receives a JSON-RPC error with code `-32603` and `upstreamHttpStatus` set to `401`.

## End users without an email address

The Credential Provider works for end users whose Identity Provider tokens carry no `email` claim. Aembit stores each end user’s tokens under their email address when the token has one. Otherwise, it uses another identifying claim, such as `sub`, `upn`, or `preferred_username`.

## Role in MCP Identity Gateway

[MCP Identity Gateway](../../deploy-install/mcp-identity-gateway/overview.md) requires a Credential Provider for each of its Gateway-to-server Access Policies. SSO Access Token Passthrough is one of the options for that policy that obtain credentials for each end user. Each end user’s request carries that end user’s own token, while every end user shares the same Access Policy.

For the full architectural explanation, see [MCP Identity Gateway concepts](../../deploy-install/mcp-identity-gateway/concepts-mcp-gateway.md).

## Limitations

* **Refresh needs Client Secret authentication.** Aembit can refresh an end user’s token only when the OIDC Identity Provider uses the **Client Secret** authentication method and its application accepts `client_secret_post` for refresh.
* **OIDC only.** The Credential Provider lists only active OIDC Identity Providers. SAML Identity Providers are not supported.
* **The MCP server must accept the Identity Provider’s token.** Aembit passes the token through unchanged, so the MCP server must trust your Identity Provider and the audience the token carries.
* **Bearer or Header authentication only.** The token reaches the MCP server only when its Server Workload uses the **Bearer** or **Header** authentication scheme.
* **One stored token for each end user and Identity Provider.** An end user who has never signed in through the selected Identity Provider gets no token.
* **No Terraform support.** The Aembit Terraform provider cannot create this Credential Provider or set **Identity Provider Audience**.

## Related topics

* [Configure SSO Access Token Passthrough](sso-access-token-passthrough.md) - Step-by-step configuration guide
* [Create an OIDC 1.0 Identity Provider](../../administration/identity-providers/create-idp-oidc.md) - Identity Provider settings that shape the token
* [MCP Identity Gateway setup](../mcp-identity-gateway/setup-mcp-gateway.md) - How to configure Gateway-to-server Access Policies that use this Credential Provider
