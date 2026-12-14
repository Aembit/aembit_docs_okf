---
type: how-to
title: "Configure SSO Access Token Passthrough"
description: "Create an SSO Access Token Passthrough Credential Provider so MCP Identity Gateway sends each end user's own OIDC Identity Provider access token to the MCP server"
resource: https://docs.aembit.io/user-guide/access-policies/credential-providers/sso-access-token-passthrough/
interface: web-ui
tags: ["credential-provider", "access-policy"]
timestamp: 2026-12-08T14:26:39-05:00
---

# Configure SSO Access Token Passthrough

The SSO Access Token Passthrough Credential Provider sends an MCP server the end user’s own access token from your OIDC Identity Provider. Use it in a Gateway-to-Server Access Policy of [MCP Identity Gateway](../../deploy-install/mcp-identity-gateway/overview.md) when the MCP server accepts access tokens from the Identity Provider your end users sign in with.

Aembit stores the end user’s access token at sign-in, and replaces it each time it refreshes the token. MCP Identity Gateway sends the current token to the MCP server with each request, so the end user goes through no authorization flow with the MCP server. The Server Workload must use the **Bearer** or **Header** authentication scheme.

Refresh needs the following:

* `offline_access` in the Identity Provider’s **Identity Provider Scopes**. Without it, Aembit discards the refresh token at sign-in.
* An Identity Provider that issues a refresh token.
* The **Client Secret** authentication method, on an Identity Provider application that accepts `client_secret_post`. Aembit sends the client ID and client secret in the refresh request body.

See [About the SSO Access Token Passthrough Credential Provider](about-sso-access-token-passthrough.md) for how the token reaches the MCP server and when to choose this type.

## Before you start

* **An active OIDC Identity Provider that your end users sign in through.** The Credential Provider’s **Identity Provider** list shows only active OIDC Identity Providers. See [Create an OIDC 1.0 Identity Provider](../../administration/identity-providers/create-idp-oidc.md).
* **The Identity Providers permission.** Your Aembit role needs it to load the **Identity Provider** list.
* **An Identity Provider application that uses a client secret and issues refresh tokens.** Aembit sends the client ID and client secret in the refresh request body, so the application must accept `client_secret_post` for refresh.
* **An MCP server that accepts your Identity Provider’s access tokens.** The MCP server must validate tokens that your Identity Provider issues, for the audience you request.

## Prepare the Identity Provider

Change these settings on the OIDC Identity Provider before end users sign in, because Aembit stores the token at sign-in. Refresh needs these settings:

| Requirement                                                 | Why it matters                                                                            |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `offline_access` in **Identity Provider Scopes**            | Without it, Aembit discards the refresh token at sign-in.                                 |
| An Identity Provider application that issues refresh tokens | Without one, the Credential Provider returns no token after the end user’s token expires. |
| **Client Secret** authentication method                     | Aembit refreshes only with the client ID and client secret.                               |
| An application that accepts `client_secret_post`            | Aembit sends the client secret in the refresh request body.                               |

For how refresh works, see [Token refresh](about-sso-access-token-passthrough.md#token-refresh).

1. Log in to your Aembit Tenant, click **Administration** in the left sidebar, and select **Identity Providers**.

2. Open the OIDC Identity Provider that your end users sign in through, and click **Edit**.

3. In **Identity Provider Scopes**, add `offline_access`. Also configure the application in your Identity Provider to issue refresh tokens.

4. In **Identity Provider Audience**, enter the audience your MCP server validates, such as `https://api.example.com`.

   Aembit sends this value as the `audience` parameter on the sign-in request. Leave it empty when your Identity Provider issues a suitable access token without it.

5. Under **Authentication Method**, select **Client Secret**, and enter the client secret from your Identity Provider’s application.

6. Click **Save**.

End users who signed in before you added `offline_access` must sign in again, so that Aembit stores a refresh token for them. For the other OIDC Identity Provider settings, such as **Token URL (Optional)**, see [Create an OIDC 1.0 Identity Provider](../../administration/identity-providers/create-idp-oidc.md).

## Create the Credential Provider

To create an SSO Access Token Passthrough Credential Provider, follow these steps:

1. In your Aembit Tenant, go to **Credential Providers** in the left sidebar.

2. (Optional) Select the [Resource Set](../../administration/resource-sets/overview.md) that you want this Credential Provider to reside in.

3. Click **+ New**, which displays the Credential Provider pop out menu.

4. Enter a **Name** and optional **Description**.

5. Under **Credential Type**, select **SSO Access Token Passthrough**, revealing the **Identity Provider** field.

6. From the **Identity Provider** dropdown, select the OIDC Identity Provider that your end users sign in through.

7. Click **Save**.

   Aembit displays the new Credential Provider in the list of Credential Providers.

   If you did not select an Identity Provider, Aembit shows “Identity Provider is a required field.” instead.

This Credential Provider type has no **Verify** option.

## Set the Server Workload’s authentication scheme

MCP Identity Gateway sends the token as a bearer token in the `Authorization` header when the MCP server’s Server Workload sets **Authentication Scheme** to **Bearer**. When it sets **Authentication Scheme** to **Header**, the token goes in the header that the Server Workload names. With any other scheme, the MCP server receives no token.

## Next step

Attach the Credential Provider to the Gateway-to-Server Access Policy that fronts the MCP server. See [Create the gateway-to-server Access Policy](../mcp-identity-gateway/setup-mcp-gateway.md#create-the-gateway-to-server-access-policy).

To test it, sign in through an MCP client that connects to MCP Identity Gateway, then invoke one of the MCP server’s tools.

## Troubleshooting

### The MCP client reports error `-32603` with `upstreamHttpStatus` 401

The MCP server rejected the request with HTTP 401. When Aembit has no token to return for the end user, MCP Identity Gateway forwards the request without an `Authorization` header, and the MCP server rejects it. Check these causes:

* The Identity Provider’s **Identity Provider Scopes** lack `offline_access`, or the Identity Provider issues no refresh token, so Aembit could not refresh an expired token.
* The Identity Provider uses the **Public Private Keypair** authentication method, or its application rejects `client_secret_post`, so Aembit could not refresh an expired token. See [End users must sign in again when their token expires](#end-users-must-sign-in-again-when-their-token-expires).
* The Identity Provider rejected the refresh request. The Credential Provider returns no token for that request, keeps the stored refresh token, and tries the refresh again on the next request.
* The end user signed in before you added `offline_access`, or an administrator revoked their MCP user sessions. Ask the end user to sign in again.
* The end user never signed in through the Identity Provider that the Credential Provider selects.
* The MCP server does not accept the token’s audience. Set **Identity Provider Audience** to the audience the MCP server validates, then have the end user sign in again.

### End users must sign in again when their token expires

Aembit refreshes an end user’s token by sending the stored refresh token with the Identity Provider’s client ID and client secret in the request body. Refresh fails, and the Credential Provider returns no token, in cases such as these:

* The Identity Provider uses the **Public Private Keypair** authentication method. Set **Authentication Method** to **Client Secret**, and enter the client secret from your Identity Provider’s application.
* The Identity Provider application does not accept `client_secret_post` for refresh. Allow `client_secret_post` on the application, because Aembit sends the client secret in the request body.
* The Identity Provider rejects the refresh request, so the Credential Provider returns no token for that request and tries the refresh again on the next one. Fix the cause, and if the refresh token expired or the Identity Provider revoked it, have the end user sign in again.
* Aembit holds no refresh token for the end user. Add `offline_access` to **Identity Provider Scopes**, configure the Identity Provider application to issue refresh tokens, and have the end user sign in again.

## Related topics

* [About the SSO Access Token Passthrough Credential Provider](about-sso-access-token-passthrough.md) - How this Credential Provider works and when to use it
* [Create an OIDC 1.0 Identity Provider](../../administration/identity-providers/create-idp-oidc.md) - Identity Provider settings, including **Identity Provider Audience** and **Token URL (Optional)**
* [MCP Identity Gateway setup](../mcp-identity-gateway/setup-mcp-gateway.md) - How to configure Gateway-to-Server Access Policies that use this Credential Provider
* [Credential Providers overview](overview.md) - All available Credential Provider types
