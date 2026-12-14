---
type: how-to
title: "OAuth Client ID"
description: "How to identify an MCP client that authenticates as an OAuth confidential client by the OAuth client ID that its OAuth Private Client Trust Provider issues"
resource: https://docs.aembit.io/user-guide/access-policies/client-workloads/identification/oauth-client-id/
interface: web-ui
tags: ["identification", "client-workload", "access-policy"]
timestamp: 2026-12-08T14:26:39-05:00
---

# OAuth Client ID

Use the **OAuth Client ID** identifier for an MCP client that can act as an OAuth confidential client. For example, an AI chat platform might ask you for an OAuth client ID and client secret. The MCP client authenticates with a client secret and an OAuth client ID that Aembit issues in an [OAuth Private Client Trust Provider](../../trust-providers/oauth-private-client-trust-provider.md), where you also create the client secret. Aembit authenticates the client by its client secret and also matches its redirect URI.

## Pair it with a Redirect URI

For an MCP client that authenticates as an OAuth confidential client, configure a Client Workload with both of these identifiers:

* **OAuth Client ID** - The OAuth client ID from the OAuth Private Client Trust Provider.
* **Redirect URI** - The MCP client’s callback URL, as an absolute `http` or `https` URI. See [Redirect URI](redirect-uri.md).

Aembit matches the MCP client to this Client Workload when both its OAuth client ID and its redirect URI match.

OAuth Client ID is an MCP client identifier, like Redirect URI and [CIMD Client ID](cimd-client-id.md). The Aembit Tenant UI does not let you combine MCP client identifiers with other identifier types, such as Hostname or Source IP Address.

## Create a Client Workload with an OAuth Client ID identifier

Create the OAuth Private Client Trust Provider first, and copy the value of its **Edge SDK Client ID** field. Then follow these steps:

1. Log in to your Aembit Tenant.

2. In the sidebar, click **Client Workloads**.

3. Click **+ New** to open the Client Workload form.

4. Enter the **Name** and optional **Description** for the Client Workload.

5. Under **Client Identification**, select **OAuth Client ID**.

   For **Value**, paste the OAuth client ID from the **Edge SDK Client ID** field of the [OAuth Private Client Trust Provider](../../trust-providers/oauth-private-client-trust-provider.md). It has this form:

   ```text
   aembit:<stack>:<tenant-id>:identity:oauth_private_client:<trust-provider-id>
   ```

   Aembit shows “Invalid OAuth Client ID” for a value in any other form.

6. Click **+ Additional Client Identifier**, select **Redirect URI**, and enter the redirect URI that the MCP client uses for OAuth callbacks.

7. Under **MCP Authorization Configuration**, leave **Enforce SSO** on, and select the Identity Providers your end users sign in through.

   If the OAuth Private Client Trust Provider has **Do not show Aembit UI for errors** selected, select exactly one Identity Provider.

8. Click **Save**.

   Aembit displays the new Client Workload on the **Client Workloads** page.

Use this Client Workload in a Client-to-Gateway Access Policy that also carries the OAuth Private Client Trust Provider. See [Add the Trust Provider to the Access Policy](../../trust-providers/oauth-private-client-trust-provider.md#add-the-trust-provider-to-the-access-policy).
