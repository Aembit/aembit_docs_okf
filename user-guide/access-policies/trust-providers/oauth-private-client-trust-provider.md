---
type: how-to
title: "OAuth Private Client Trust Provider"
description: "Create an OAuth Private Client Trust Provider so an AI chat platform can authenticate to MCP Identity Gateway with an OAuth client ID that Aembit issues and a client secret that you create"
resource: https://docs.aembit.io/user-guide/access-policies/trust-providers/oauth-private-client-trust-provider/
interface: web-ui
tags: ["trust-provider", "access-policy"]
timestamp: 2026-12-08T14:26:39-05:00
---

# OAuth Private Client Trust Provider

With the OAuth Private Client Trust Provider, an MCP client authenticates to MCP Identity Gateway as an OAuth confidential client. Aembit issues the OAuth client ID, and you create the client secrets in the Trust Provider. Use it for an MCP client, such as an AI chat platform, that can act as an OAuth confidential client. Aembit then authenticates the client by its client secret and also matches its redirect URI.

## How it works

The following work together when the MCP client connects:

* **The Trust Provider** holds the OAuth client ID and up to four named client secrets.
* **The Client Workload** identifies the MCP client by two identifiers. An [OAuth Client ID](../client-workloads/identification/oauth-client-id.md) identifier holds the OAuth client ID, and a [Redirect URI](../client-workloads/identification/redirect-uri.md) identifier holds the MCP client’s callback URL.
* **The Client-to-Gateway Access Policy** carries this Trust Provider alongside the Trust Provider that validates your end users, and Aembit checks both.

The MCP client uses the OAuth authorization code flow:

* **Client secret** - At Aembit’s token endpoint, the MCP client sends its client secret through `client_secret_basic` or `client_secret_post`.
* **Proof Key for Code Exchange (PKCE)** - Optional for this client. When the MCP client uses PKCE, its code challenge method must be `S256`.
* **Refresh tokens** - Aembit issues them only from an [OIDC ID Token](../credential-providers/oidc-id-token.md) or [Aembit Access Token](../credential-providers/aembit-access-token.md) Credential Provider with **Enable Refresh Token Support** on, which is off by default.
* **Refresh token scope** - Each refresh token works only for the OAuth client ID that received it.

## Before you start

* The MCP client’s redirect URI, the callback URL it uses for OAuth. The MCP client’s documentation or administrator settings list it.
* The Client-to-Gateway Access Policy from [Set up MCP Identity Gateway](../mcp-identity-gateway/setup-mcp-gateway.md), or a plan to create one.

## Create the Trust Provider

1. Log in to your Aembit Tenant, and go to **Trust Providers** in the left sidebar.

2. Click **+ New**.

3. Enter a **Name** and a **Description (Optional)**.

4. From the **Trust Provider** dropdown, select **OAuth Private Client**.

   The editor shows one empty client secret row. This type has no match rules.

5. Fill out the client secret row:

   1. **Secret Name** - A name that tells this secret apart from the others, such as `Primary Secret`. Each name on the Trust Provider must be unique. Names tell an old secret from its replacement when you [rotate a client secret](#rotate-a-client-secret).

   2. **Client Secret** - Click **Generate** to create a random secret, or enter your own.

   3. **Expires At (Optional)** - A date after which the secret stops working. The date must be today or later.

6. Copy the client secret now.

   > **The secret shows only until you save**
   >
   > After you save, the Aembit Tenant UI cannot show the secret again.

7. (Optional) Click **Add a Secret** to add another row, up to four in all.

8. (Optional) Select **Do not show Aembit UI for errors**. See [Keep Aembit pages out of sign-in](#keep-aembit-pages-out-of-sign-in).

9. Click **Save**.

10. Open the Trust Provider again, and copy the value of the **Edge SDK Client ID** field.

    This is the OAuth client ID for the MCP client. The field appears only after you save the Trust Provider. The OAuth client ID has this form:

    ```text
    aembit:<stack>:<tenant-id>:identity:oauth_private_client:<trust-provider-id>
    ```

## Configure the MCP client

In the MCP client’s settings for your MCP server, enter:

* The **Edge SDK Client ID** value as the OAuth client ID.
* The client secret you copied as the OAuth client secret.
* Your MCP Identity Gateway endpoint ending in `/mcp`, such as `https://<gateway-host>/mcp`, as the MCP server URL.

## Add the Trust Provider to the Access Policy

1. Create a Client Workload with an **OAuth Client ID** identifier that holds the OAuth client ID, and a **Redirect URI** identifier that holds the MCP client’s redirect URI.

   See [OAuth Client ID](../client-workloads/identification/oauth-client-id.md).

2. In the Client-to-Gateway Access Policy for that Client Workload, add this Trust Provider in the **Trust Provider** card, next to the Trust Provider that validates your end users.

3. Save and activate the Access Policy.

An Access Policy that carries an OAuth Private Client Trust Provider serves only the MCP client with that OAuth client ID. Aembit rejects a request from any other MCP client under that Access Policy. Create one Access Policy for each OAuth confidential client.

## Keep Aembit pages out of sign-in

By default, Aembit shows its own pages while an end user signs in, such as an Identity Provider picker or an error page. Select **Do not show Aembit UI for errors** on the Trust Provider to keep Aembit pages out of that experience. Use it when you offer the MCP client to your own customers. With it on, the end user stays in the MCP client and your Identity Provider:

* Aembit sends the end user straight to the Identity Provider, without a picker.
* Aembit returns errors to the MCP client’s redirect URI as OAuth `error` and `error_description` parameters. When it has no valid redirect URI, Aembit returns HTTP 400 with a JSON body.

With this setting and the Client Workload’s **Enforce SSO** both on, the Client Workload must select exactly one active Identity Provider. With none or more than one, Aembit rejects the sign-in with an `access_denied` error.

## Rotate a client secret

The editor cannot change a saved secret’s value, only its **Secret Name** and **Expires At (Optional)**. To rotate a secret:

1. Open the Trust Provider, and click **Edit**.

2. Click **Add a Secret**, and create the new secret.

3. Copy the new secret, and click **Save**.

4. Update the MCP client to use the new secret.

5. Open the Trust Provider again, and click **Edit**.

6. Remove the old secret with its **Remove secret** icon, or set its **Expires At (Optional)** date.

7. Click **Save**.

The **Remove secret** icon appears only while the Trust Provider has more than one secret.

## Limitations

* **Four client secrets at most** on each Trust Provider.
* **No Terraform support.** The Aembit Terraform provider cannot create this Trust Provider or set **Do not show Aembit UI for errors**.

## Related topics

* [OAuth Client ID](../client-workloads/identification/oauth-client-id.md) - The Client Workload identifier that pairs with this Trust Provider
* [Set up MCP Identity Gateway](../mcp-identity-gateway/setup-mcp-gateway.md) - The Client-to-Gateway Access Policy this Trust Provider joins
* [Trust Providers](overview.md) - All Trust Provider types
