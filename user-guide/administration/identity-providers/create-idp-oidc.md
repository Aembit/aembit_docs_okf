---
type: how-to
title: "Create an OIDC 1.0 Identity Provider"
description: "How to create an OIDC 1.0 Identity Provider for Single Sign-On"
resource: https://docs.aembit.io/user-guide/administration/identity-providers/create-idp-oidc/
interface: web-ui
tags: ["identity-provider", "administration"]
timestamp: 2026-12-15T13:52:30-08:00
---

# Create an OIDC 1.0 Identity Provider

Configuring an OpenID Connect (OIDC) 1.0 Identity Provider (IdP) allows you to offer alternate authentication methods for how users sign in to your Aembit Tenant. For example, Single Sign-On (SSO) instead of the default authentication method of an email and password.

When you configure an OIDC-capable IdP in your Aembit Tenant, Aembit provides a redirect URL that you must configure in your third-party IdP.

> **Not enabled by default**
>
> Contact [Aembit support](https://aembit.io/contact) to enable this feature.

## Before you start

Before you configure an OIDC 1.0 Identity Provider, ensure:

* You have administrator access to both your Aembit Tenant and your Identity Provider.

* You have registered Aembit as an OIDC application in your Identity Provider and have the necessary credentials (such as Client ID and, if applicable, Client Secret) available.

* You have your Identity Provider’s issuer URL.

* You have your OIDC application’s Client ID from your Identity Provider.

> **Deciding on an authentication method**
>
> When configuring the **Authentication Method** for your OIDC IdP, choose from these methods:
>
> **Client Secret**: Simpler to set up. Your IdP provides a secret string that Aembit stores securely.
>
> **Public Private Keypair**: More secure. Aembit manages a set of dynamic key pairs and provides a JWKS URL that your IdP can use to fetch the public keys dynamically. Aembit rotates these keys for enhanced security.
>
> Aembit recommends using Public Private Keypair when your IdP supports it.
>
> **Limitation**: The SSO Access Token Passthrough Credential Provider refreshes end-user tokens only with Client Secret. To use that Credential Provider, choose Client Secret, and set your IdP to accept `client_secret_post` for refresh.

## Configure an OIDC 1.0 Identity Provider

To configure an OIDC 1.0 IdP to work with Aembit, follow these steps:

1. Log into your Aembit Tenant.

2. Click **Administration** in the left sidebar.

3. Select **Administration ☰ Identity Providers**.

   Aembit displays the **Identity Providers** page with a list of existing Identity Providers.

4. Click **+ New**, revealing the **Identity Provider** pop out menu.

   ![Adding a Identity Provider page](https://docs.aembit.io/_astro/identity-providers-create-oidc.DjRSLhFm_27bElo.webp)

5. On the **Details** tab, fill out the following fields:

   * **Name** - The name of the OIDC Identity Provider (for example, Okta OIDC or Azure OIDC).

   * **Description (Optional)** - A description of the OIDC Identity Provider (this is optional).

   * **Identity Provider Type** - Select **OIDC 1.0** from the dropdown.

   * **Identity Provider Base URL** - The issuer URL of your Identity Provider, including any path. See [Provider-specific examples](#provider-specific-examples) to find this URL, then click **URL Discovery** to fill **Authorization Server Issuer** and **Token URL (Optional)** from its discovery document.

   * **Token URL (Optional)** - Leave it empty to use the token endpoint from your IdP’s discovery document. When that document lists the wrong one, click **URL Discovery** first, then enter an HTTPS token endpoint for Aembit to use instead, because **URL Discovery** overwrites this field.

   * **Identity Provider Client ID** - The Client ID from your OIDC application in your Identity Provider.

   * **Identity Provider Scopes** - The OIDC scopes required for authentication.

     * Aembit provides a default set of required scopes: `openid profile email`.

     * You can add additional scopes, such as `groups`, if your IdP supports them and you want to enable automatic user creation based on group membership. See [Configure automatic user creation](automatic-user-creation.md) for more information.

     * If your IdP sends group names only for a requested scope, add that scope when Access Policies match user groups. See [Configure user group lookup](user-group-lookup.md).

     * Add `offline_access` if you use the [MCP Enterprise Managed Access Token](../../access-policies/credential-providers/mcp-enterprise-managed-access-token.md) Credential Provider, so that Aembit receives a refresh token for each end user. See [Prepare the Identity Provider for enterprise-managed access](../../access-policies/credential-providers/mcp-enterprise-managed-access-token-idp.md).

     * Add `offline_access` if you use the SSO Access Token Passthrough Credential Provider, and configure your IdP application to issue refresh tokens.

   * **Identity Provider Audience** - (Optional) The `audience` parameter that Aembit sends on the authorization request to your IdP. Set it when your IdP needs it to issue an access token for an API, such as an MCP server behind the SSO Access Token Passthrough Credential Provider.

   * **Identity Provider Prompt (Optional)** - One or more values that Aembit sends as the OIDC `prompt` parameter on the authorization request: `login`, `consent`, or `select_account`, or `none` on its own. For example, `login` asks your IdP to have the user sign in again instead of reusing an existing session.

   * **PKCE Required** - Enable this checkbox to require Proof Key for Code Exchange (PKCE), an additional security layer for OAuth 2.0 flows. Aembit recommends leaving this enabled for enhanced security.

   * **Authentication Method** - Choose between **Client Secret** and **Public Private Keypair**:

     * **Client Secret** - If you select this option, you need to enter the client secret from your OIDC application in the **Client Secret** field.

     * **Public Private Keypair** - Configure the JWKS URL that Aembit provides in your IdP, and ensure your IdP can reach it over the internet for key validation. This allows secure communication using JWT signing without requiring a client secret.

   * **Additional Parameters** - (Optional) Parameters that Aembit adds to the authorization request it sends to your IdP. Click **New Parameter** to add one, as [Add additional parameters](#add-additional-parameters) describes.

6. Optionally, to reduce the refresh requests your IdP receives, turn off **Automatic Background Token Refresh** on the **Details** tab.

   The setting is on by default. Aembit then refreshes the stored OIDC ID tokens and SSO passthrough access tokens of every end user it holds a refresh token for, on a schedule, before they expire. With the setting off, Aembit refreshes an end user’s tokens only when a request needs them. See [Token refresh](../../access-policies/credential-providers/about-sso-access-token-passthrough.md#token-refresh) and [MCP Enterprise Managed Access Token](../../access-policies/credential-providers/about-mcp-enterprise-managed-access-token.md).

7. Optionally, on the **Details** tab, turn on **User Groups & MCP Policy Access** so Aembit can read your end users’ groups from UserInfo and keep them current for Access Policies. See [Configure user group lookup](user-group-lookup.md).

8. Optionally, in the **Mappings** tab of the **Identity Provider** page you can specify mapping information between group claims configured in your IdP and user roles available in your Aembit Tenant.

   Adding this information enables automatic user creation based on the information in the OIDC ID token sent by your IdP.

   See [Configure automatic user creation](automatic-user-creation.md) for more information.

9. Click **Save**.

   Aembit displays the newly created OIDC IdP on the **Identity Provider** page. Now, when users log in to your Aembit Tenant, the login UI displays the available OIDC SSO option.

10. Click the new Identity Provider to open it, and copy its **Aembit Redirect URL**.

    Aembit displays the **Aembit Redirect URL** only after you save the Identity Provider. Configure this URL in your third-party IdP as the redirect URI or callback URL of your OIDC application.

    After **Aembit Redirect URL**, the **Details** tab also shows a read-only **Aembit Client ID**. An application sends this value as its Client ID in [embedded user authorization](../../access-policies/mcp-identity-gateway/embedded-user-authorization.md).

During sign-in, if your IdP’s UserInfo endpoint fails with an HTTP error or a network error, sign-in continues with the claims from the ID token. Sign-in still fails when the UserInfo response names a different subject (`sub`) than the ID token.

> **Terraform**
>
> In version 1.36.0 and later of the Aembit Terraform provider, the `aembit_identity_provider` resource sets **Token URL (Optional)** with `oidc.token_url` and **Identity Provider Prompt (Optional)** with `oidc.prompt`. It has no attribute for **Identity Provider Audience**. In version 1.36.0, it has no attribute for **Additional Parameters**.

## Add additional parameters

Use **Additional Parameters** when your IdP needs a parameter in the authorization request that no other field configures. Aembit adds each parameter to the authorization request it sends to your IdP.

> **Limitation**
>
> Aembit sends Additional Parameters only with the authorization request: to your IdP’s authorization endpoint, or to its pushed authorization request endpoint when your IdP lists one. An IdP that requires a parameter at its token endpoint for the code exchange rejects sign-in. An IdP that requires one only for token refresh rejects each refresh.

Each parameter has a **Name**, a **Value**, and a value type:

* **Literal** - Aembit sends a fixed value.
* **Dynamic** - Aembit copies a query parameter or header from the request that started the authorization flow into the authorization request it sends to your IdP. The request that started the flow is often the one an MCP client sends to Aembit.

A Dynamic value holds one or more expressions in one of these forms:

* `${http.request.query.<key>}` - The value of the query parameter `<key>`, matched case-sensitively.
* `${http.request.headers.<key>}` - The value of the header `<key>`, matched case-insensitively.

Aembit keeps any text around an expression, so `user:${http.request.query.user_id}` sends `user:` followed by the value of the `user_id` query parameter.

> **Characters in a key**
>
> A `<key>` holds only the letters `A` to `Z` and `a` to `z`, digits, and the characters `-`, `_`, `.`, `:`, and `/`. For a `<key>` that starts or ends with a dot, or holds two dots in a row, use the bracket form, such as `${http.request.query['<key>']}`.

### Additional parameter guardrails

Aembit checks Additional Parameters when you save the Identity Provider, and again when it builds each authorization request.

To save the Identity Provider, its parameters must meet these limits:

* An Identity Provider has at most 20 parameters.
* Each name and each value has 1 to 256 characters, not counting leading and trailing spaces.
* Each name is unique, ignoring case.
* A Literal value has no `${`.
* A Dynamic value has at least one complete `${...}` expression, and every `${` it opens has a closing `}`.
* An expression uses only letters, digits, and the characters `-`, `_`, `.`, `:`, `/`, `[`, `]`, `'`, `"`, and `\`.
* Each name differs from the reserved names in the next paragraph, ignoring case.

Aembit reserves these names for parameters it sets itself: `client_id`, `redirect_uri`, `response_type`, `response_mode`, `scope`, `state`, `nonce`, `code_challenge`, `code_challenge_method`, `client_assertion`, `client_assertion_type`, `client_secret`, `request`, `request_uri`, `prompt`, and `audience`. To send `prompt` or `audience`, use **Identity Provider Prompt (Optional)** or **Identity Provider Audience**.

To send the authorization request, Aembit must resolve each Dynamic value, which needs these:

* The expression uses the `http.request.query` or `http.request.headers` form.
* Its `<key>` uses only the characters that [Add additional parameters](#add-additional-parameters) lists. A key in the dot form does not start or end with a dot or hold two dots in a row.
* The expression reads no sensitive value, such as the `Authorization` or `Cookie` header, or the `code`, `code_verifier`, `access_token`, `refresh_token`, `id_token`, `password`, or `token` query parameter.
* The request that started the authorization flow carries the query parameter or header exactly once, with a value that is not blank.
* The resolved value has at most 1,024 characters and no control characters.

When any active Identity Provider that the authorization flow offers reads a header, Aembit also needs these. Without them, every Dynamic value in the flow fails, query values included:

* The user picks an Identity Provider within 5 minutes of the request that started the authorization flow.

* The headers that the flow’s active Identity Providers read stay within these limits:

  * 1,024 characters for each value.
  * About 4,000 characters for all names and values together, after Aembit encodes them.
  * 20 different headers.

When a Dynamic value does not resolve, Aembit stops before it sends the authorization request to your IdP. Aembit can then record an [Audit Log](../../audit-report/audit-logs.md#sso-login-failures) event with the activity `OIDC SSO Dynamic Parameter Resolution`, and the event’s outcome names the parameter and the reason. A rate limit that this event shares with the other SSO failure events in your Aembit Tenant can drop it, even for a first failure.

## Provider-specific examples

* Okta

  To use the Aembit integration from the Okta app catalog instead of a custom application, see [How to set up Okta SSO with your Aembit Tenant](okta/set-up-sso.md).

  Follow these steps to configure Okta as an OIDC 1.0 Identity Provider for Aembit.

  1. In Okta, create a new OIDC application or select an existing one.

  2. Copy the **Client ID** from the application’s settings.

  3. For the **Identity Provider Base URL**, use your Okta domain in this format: `https://your-org.okta.com`

     If an MCP Identity Gateway dynamic claim reads a claim you added to an Okta custom authorization server, use that server’s URL instead, such as `https://your-org.okta.com/oauth2/default`. See [Trust Provider in Set up MCP Identity Gateway](../../access-policies/mcp-identity-gateway/setup-mcp-gateway.md#trust-provider).

  4. If using **Public Private Keypair**:

     * In Okta, go to your application’s **General Settings**.

     * Set **Client authentication** to **Public key / Private key**.

     * Enable **Require Proof Key for Code Exchange (PKCE)**.

     * Configure the JWKS URL option and paste the JWKS URL provided by Aembit.

  5. If using **Client Secret**:

     * Copy the client secret from your Okta application.

     * Paste it into the **Client Secret** field in Aembit.

  6. Save the Identity Provider in Aembit, then open it and copy its **Aembit Redirect URL**.

  7. In Okta, add the Aembit Redirect URL to your application’s **Sign-in redirect URIs**, and save the application.

* Azure AD

  Follow these steps to configure Azure AD (Microsoft Entra ID) as an OIDC 1.0 Identity Provider for Aembit.

  1. In Azure Portal, go to **App registrations** and register a new application (or select an existing one).

  2. Copy the **Application (client) ID**.

  3. For the **Identity Provider Base URL**, go to **Endpoints** in your Azure application.

     Copy the portion of the URL that contains your tenant ID. The format is: `https://login.microsoftonline.com/{tenant-id}/v2.0`

  4. If using **Public Private Keypair**:

     * Azure AD supports JWT bearer authentication.

     * Configure the JWKS URL from Aembit in your Azure application settings.

  5. If using **Client Secret**:

     * Go to **Certificates & secrets** in your Azure application.

     * Click **New client secret**.

     * Copy the secret value and paste it into the **Client Secret** field in Aembit.

  6. Save the Identity Provider in Aembit, then open it and copy its **Aembit Redirect URL**.

  7. In Azure, go to your application’s **Authentication** settings.

  8. Under **Platform configurations**, add a **Web** platform if not already present.

  9. Add the Aembit Redirect URL to the **Redirect URIs**.

  10. Click **Configure** to save.

## Testing your OIDC SSO setup

Before enabling “Require Single Sign On” for your entire organization, test your OIDC SSO configuration:

1. Open an incognito or private browser window.

2. Go to your Aembit Tenant login page.

3. Click your new OIDC SSO option (for example, “Okta OIDC” or “Azure OIDC”).

4. Verify your browser redirects to your IdP’s login page.

5. Log in using your IdP credentials.

6. Verify your browser redirects back to Aembit and you log in successfully.

7. Do not enable “Require Single Sign On” in your Sign-On Policy until you have successfully tested SSO login with at least one user.

> **Test SSO before requiring it**
>
> Do not enable “Require Single Sign On” in your [Sign-On Policy](../sign-on-policy/overview.md) until you have successfully tested SSO login with at least one user. Otherwise, Aembit might lock out users who encounter issues.

## Troubleshooting

The following sections describe common issues you might encounter when setting up OIDC SSO and how to resolve them.

### SSO button does not appear on login page

**Solution**: Wait a few moments and refresh the page. If the button still does not appear, verify that you clicked **Save** in the Identity Provider configuration.

### Error after IdP login

**Solution**: Verify that the Redirect URL in your IdP exactly matches the Redirect URL provided by Aembit.

### Authentication fails with PKCE error

**Solution**: Ensure that you enable PKCE in both Aembit (PKCE Required checkbox) and your IdP’s OIDC application settings.

### Invalid or expired tokens

**Solution**: If using Public Private Keypair authentication, verify that your IdP can access the JWKS URL provided by Aembit. Check for any firewall or network restrictions that might block this URL.

### Token endpoint in the discovery document is wrong

**Solution**: Enter the correct token endpoint in **Token URL (Optional)**, after any **URL Discovery** run, and click **Save**. Aembit sends its token requests for sign-in and for token refresh to that URL. The token endpoint is the only endpoint you can override, and Aembit reads the others from the discovery document.

### IdP rejects silent sign-in

**Symptom**: Sign-in fails with an `access_denied` error from your IdP when the user already has a session there.

**Solution**: Set **Identity Provider Prompt (Optional)** to `login`. Aembit then sends `prompt=login` on the authorization request, which asks your IdP to have the user sign in again instead of reusing the existing session.

### Authorization fails because of a Dynamic parameter

**Symptom**: Authorization fails for an Identity Provider with Dynamic parameters, with an `invalid_request` error and the description `Required identity provider parameter could not be resolved.` The Audit Logs can show an `OIDC SSO Dynamic Parameter Resolution` event.

**Solution**: If the event exists, read its outcome for the parameter name and the reason. Match the reason to a guardrail in [Additional parameter guardrails](#additional-parameter-guardrails), then fix the parameter’s value or the request that starts the authorization flow. If no event exists, check each Dynamic value against those guardrails. If the reason matches no guardrail, start the authorization flow again from the beginning. If it fails again, contact [Aembit support](https://aembit.io/contact).

## See also

* [Identity Providers overview](overview.md) - Understand how Identity Providers work with Aembit
* [Automatic User Creation](automatic-user-creation.md) - Configure automatic user creation with Identity Providers
* [How to set up Okta SSO with your Aembit Tenant](okta/set-up-sso.md) - Set up Okta SSO with the Aembit integration from the Okta app catalog
* [Sign-On Policy](../sign-on-policy/overview.md) - Configure Sign-On policies including SSO requirements
* [Configure user group lookup](user-group-lookup.md) - Let Access Policies match the groups your end users belong to
* [Set up embedded user authorization](../../access-policies/mcp-identity-gateway/setup-embedded-user-authorization.md) - Let your application authorize end users for MCP servers through this Identity Provider
