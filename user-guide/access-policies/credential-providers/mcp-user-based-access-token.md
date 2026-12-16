---
type: how-to
title: "Configure MCP User-Based Access Token Credential Provider"
description: "How to create and use an MCP User-Based Access Token Credential Provider for OAuth credentials scoped to each end user with MCP servers"
resource: https://docs.aembit.io/user-guide/access-policies/credential-providers/mcp-user-based-access-token/
interface: web-ui
tags: ["credential-provider", "access-policy"]
timestamp: 2026-12-15T20:34:22-08:00
---

# Configure MCP User-Based Access Token Credential Provider

The MCP User-Based Access Token Credential Provider retrieves and manages each end user’s OAuth 2.0 credentials for [Model Context Protocol (MCP)](../../deploy-install/about-mcp.md) server access. The standard [OAuth 2.0 Authorization Code](oauth-authorization-code.md) Credential Provider stores tokens for the Aembit administrator who authorizes the integration. This type stores tokens for each end user who authenticates through the MCP authorization flow.

Use this Credential Provider with the MCP Identity Gateway, where multiple end users access MCP servers through a shared MCP Identity Gateway. Each end user completes their own OAuth consent flow, and Aembit stores and rotates their tokens individually.

For background on how this type works and when to use it, see [About MCP User-Based Access Tokens](about-mcp-user-based-access-token.md).

## Create an MCP User-Based Access Token Credential Provider

To create an MCP User-Based Access Token Credential Provider, follow these steps:

1. Log in to your Aembit Tenant, and go to **Credential Providers** in the left sidebar.

2. (Optional) In the top right corner, select the [Resource Set](../../administration/resource-sets/overview.md) that you want this Credential Provider to reside.

3. Click **+ New**, which displays the Credential Provider pop out menu.

4. Enter a **Name** and optional **Description (Optional)**.

5. Under **Credential Type**, select **MCP User-Based Access Token**, revealing more fields.

6. Fill out the remaining fields:

   * **MCP Server URL** - The base URL of the target MCP server (for example, `https://<workspace-host>/api/2.0/mcp` for Databricks). Click **Discover** to auto-populate most of the remaining fields, as [Auto-populate fields from server metadata](about-mcp-user-based-access-token.md#auto-populate-fields-from-server-metadata) describes.

   * **Callback URL** - The auto-generated, read-only URL where Aembit receives OAuth authorization codes, in this form:

     ```text
     https://<tenant-id>.id.<stack>.aembit.io/mcp-auth/userauth/<cp-id>/callback
     ```

   * **Callback URL (Custom Domain)** - Aembit uses this read-only callback URL when end users sign in through your custom domain. The form shows it only when your Aembit Tenant uses a custom domain for sign-in.

   * **Client Id** - The OAuth client identifier for the MCP server. Obtain this from the MCP server vendor’s configuration or by using a dynamic client registration endpoint.

   * **Client Secret** - The OAuth client secret, if required by the MCP server.

   * **Scopes** - Space-separated list of OAuth scopes (for example, `all-apis offline_access`). **Discover** might auto-populate this field.

   * **Resource** - (Optional) The resource parameter for the token request, required only if the MCP server cannot use the auto-generated value. Some providers, such as Microsoft, require this field.

   * **Authorization URL** - The endpoint where the end user authenticates and grants consent. Auto-populated by **Discover** if the MCP server supports metadata discovery.

   * **Token URL** - The endpoint that exchanges authorization codes for access tokens. Auto-populated by **Discover**.

   * **Introspection URL** - (Optional) The token introspection endpoint, if supported by the MCP server.

   * **Revocation URL** - (Optional) Aembit calls this HTTPS endpoint to revoke an end user’s tokens when they [revoke their authorization](../mcp-identity-gateway/end-user-sign-in.md#revoke) for this MCP server. Clicking **Discover** fills this field.

   * **Issuer URL** - Read-only. The issuer identifier of the MCP server’s authorization server, which **Discover** fills.

   * **PKCE Required** - Enable this if the MCP server requires Proof Key for Code Exchange (PKCE). Recommended for security.

   * **Additional Parameters** - (Optional) Key-value pairs for custom parameters to include in the token request.

   If **Discover** fails, enter the **Authorization URL** and **Token URL** from the MCP server vendor’s documentation.

   The following screenshot shows a completed form: ![MCP User-Based Access Token Credential Provider form](https://docs.aembit.io/_astro/cp-mcp-user-based-access-token-form.Cn7Klqd__ObXN1.webp)

7. Click **Save**.

   Aembit displays the new Credential Provider in the list of Credential Providers.

8. If the MCP server’s OAuth authorization server requires callback URL registration, copy the **Callback URL** from the saved Credential Provider and register it there. Aembit assigns the final **Callback URL** when you click **Save**. If end users sign in through your custom domain, also register the **Callback URL (Custom Domain)**.

   > **Existing Credential Providers keep their original callback URL**
   >
   > Aembit changed the callback URL format for MCP User-Based Access Token Credential Providers. Providers created before that change keep their original callback URL, which takes the form `https://<tenantId>.mcp.<region>.aembit.io/userauth/<cp-id>/callback`.
   >
   > Updating a Credential Provider doesn’t regenerate its callback URL, so you may see either format depending on when you created the provider. Both formats remain valid, and you don’t need to take any action for existing providers.
   >
   > Always copy the exact value shown in the Credential Provider rather than constructing the URL yourself, and register that value with the MCP server’s own OAuth authorization server.

## Related topics

* [About MCP User-Based Access Tokens](about-mcp-user-based-access-token.md) - How this Credential Provider works and when to use it
* [MCP Identity Gateway setup](../mcp-identity-gateway/setup-mcp-gateway.md) - How to configure Gateway-to-Server Access Policies that use this Credential Provider
* [MCP Identity Gateway concepts](../../deploy-install/mcp-identity-gateway/concepts-mcp-gateway.md) - How the MCP Identity Gateway uses each end user’s credentials
* [Revoke an MCP server authorization](../mcp-identity-gateway/end-user-sign-in.md#revoke) - How an end user revokes their authorization for an MCP server
* [OAuth 2.0 Authorization Code](oauth-authorization-code.md) - The standard OAuth flow for administrator-authorized credentials
* [Credential Providers overview](overview.md) - All available Credential Provider types
