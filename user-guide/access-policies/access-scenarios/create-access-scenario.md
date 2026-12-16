---
type: how-to
title: "Create an Access Scenario"
description: "How to give an AI agent access to MCP servers through MCP Identity Gateway with the Access Scenario wizard"
resource: https://docs.aembit.io/user-guide/access-policies/access-scenarios/create-access-scenario/
interface: web-ui
tags: ["access-scenario", "access-policy"]
timestamp: 2026-12-16T00:22:46-08:00
---

# Create an Access Scenario

An Access Scenario gives one AI agent access to one or more MCP servers through the MCP Identity Gateway. You create it in a wizard, and Aembit saves nothing until you click **Create Access Scenario** on the last step. The one exception is **Activate** on the **Client** step, which activates an inactive Client Workload right away, even if you cancel the wizard later. For what an Access Scenario creates, see [Access Scenarios](overview.md).

> **Not enabled by default**
>
> Contact [Aembit support](https://aembit.io/contact) to enable this feature.

## Prerequisites

* An MCP Identity Gateway endpoint for your Aembit Tenant. See [Request your MCP Identity Gateway endpoint](../mcp-identity-gateway/setup-mcp-gateway.md#request-your-mcp-identity-gateway-endpoint).
* An active OIDC 1.0 Identity Provider whose ID tokens carry the user’s email address in an `email` claim. Turn on its **User Groups & MCP Policy Access** setting and set its **Group Claim Attribute**, as [Configure user group lookup](../../administration/identity-providers/user-group-lookup.md) describes.
* The names of the Identity Provider groups whose users can use the AI agent.
* A role with **Read/Write** access to **Access Scenarios**, **Client Workloads**, **Server Workloads**, **Credential Providers**, and **Trust Providers**, and at least **Read Only** access to **Access Policies** and **Identity Providers**.

## Start the wizard

1. Log in to your Aembit Tenant.

2. Click **Access Policies** in the left sidebar, then click the **Scenarios** tab.

3. Click **New**.

   The wizard opens on the **Overview** step, which lists what the Access Scenario configures.

4. Click **Next: Client**.

## Choose the client

The **Client** step sets the MCP client the Access Scenario gives access to. An Access Scenario has one client.

1. Choose the client from one of the three tabs:

   * **Select from Catalog** - Click one of the catalog clients: **Antigravity**, **ChatGPT**, **Claude CLI**, **Claude Web / Desktop**, or **Copilot Studio**. When a Client Workload already has exactly that client’s identifiers, the tile shows **Existing**, and the Access Scenario uses that Client Workload.
   * **Add Custom Client** - Enter a **Name**, then under **Client Identification** choose a **Type** and enter its **Value**. **CIMD Client ID** and **Redirect URI** are the recommended types, and only they make users sign in through the Identity Provider you choose in the next step.
   * **Select Existing Client** - Click a Client Workload. The list shows only Client Workloads identified by **CIMD Client ID** or **Redirect URI**.

   When the catalog client’s existing Client Workload is inactive, the step says so and shows **Activate**. Clicking **Activate** activates the Client Workload at once, even if you cancel the wizard later.

2. Click **Next: Human Context**.

When the client’s identifier is a **Redirect URI** or a **CIMD Client ID**, Aembit turns on Enforce SSO for its Client Workload. Aembit also adds the Identity Provider you choose in the next step, for a new Client Workload and a reused one alike. A client with any other identifier type gets neither. Every client’s client-to-Gateway Access Policy gets a Trust Provider for that Identity Provider, whatever the identifier type.

## Choose the Identity Provider and groups

The **Human Context** step sets which users can use the client.

1. From the **Identity Provider** dropdown, select the Identity Provider your users sign in through.

   The dropdown lists only OIDC Identity Providers with **User Groups & MCP Policy Access** turned on. If yours is missing, turn on that setting in [Configure user group lookup](../../administration/identity-providers/user-group-lookup.md).

2. In **Authorized Groups**, enter each group name exactly as it appears in your Identity Provider, then press Enter or type a comma.

   Add at least one group. The step adds each name as you enter it, so check the spelling.

3. Click **Next: Target Servers**.

Users in any of the groups can use the client to reach every MCP server in the Access Scenario.

## Choose the MCP servers

The **Target Servers** step sets the MCP servers the client can reach.

1. Add each MCP server from one of the three tabs:

   * **Select from Catalog** - Click an MCP server in the catalog. An **Existing** badge means a Server Workload with that host already exists, and the Access Scenario reuses it.
   * **Add Custom Server** - Enter a **Name**, a **Host**, and, if the MCP server needs one, a **URL Path**. Expand **Connection details** to change the **Application Protocol**, **Transport Protocol**, **Port**, **TLS**, or **Authentication Method**, then click **Add to Selected Targets**.
   * **Select Existing Server** - Click a Server Workload.

   Each MCP server you add appears under **Selected Target Servers**.

2. Click **Next: Server Authentication**.

## Set up server authentication

The **Server Authentication** step sets the Credential Provider Aembit uses for each MCP server. The step shows one MCP server at a time.

1. For the first MCP server, choose one of the two tabs:

   * **Create New Provider** - Enter a **Name**, select a **Credential Type**, and fill in its required fields. For an MCP server from the catalog, Aembit fills in the settings it can find.
   * **Use Existing Provider** - Click a Credential Provider. The Access Scenario uses it unchanged.

2. Click **Confirm & Continue to Next Server**, and repeat for each MCP server. On the last MCP server, click **Confirm Server Authentication**.

3. Click **Next: Gateway**.

The **Credential Type** list groups four types under **Recommended**. They are MCP User-Based Access Token, MCP Enterprise Managed Access Token, OAuth 2.0 Authorization Code, and OAuth 2.0 Client Credentials. To choose between the first three, see [Choosing a credential type](../mcp-identity-gateway/setup-mcp-gateway.md#choosing-a-credential-type).

## Check the MCP Identity Gateway endpoint

The **Gateway** step shows the **Gateway Endpoint**, your Aembit Tenant’s MCP Identity Gateway address. You cannot change anything on this step.

1. Check that the **Gateway Endpoint** is your MCP Identity Gateway endpoint.
2. Click **Next: Review**.

## Review and create

The **Review** step summarizes the client, the Identity Provider, the groups, and the MCP servers. It also states how many Access Policies creating the Access Scenario configures, with two counts beside it:

* **Workloads** - A new Client Workload for the MCP client and new Server Workloads for the MCP servers
* **Credential Providers** - The Credential Providers you set up under **Create New Provider** for the MCP servers the Access Scenario does not skip

The step shows no count of zero. It does not count the MCP Identity Gateway Client Workload and Server Workload, the OIDC ID Token Credential Provider, or the Trust Providers. Aembit also creates those when no matching one exists.

![Review step with a summary of the client, groups, and MCP server, and a breakdown of two Access Policies](https://docs.aembit.io/_astro/review-step.PLlWiT_U_1m4twe.webp)

1. Read any message the **Review** step shows, and act on it:

   | What the message reports                                        | What to do                                                      |
   | --------------------------------------------------------------- | --------------------------------------------------------------- |
   | The client already belongs to an Access Scenario                | Edit that Access Scenario instead                               |
   | The client already has an Access Policy to MCP Identity Gateway | Delete that Access Policy, or choose another client             |
   | Every MCP server already has a Gateway-to-server Access Policy  | Choose MCP servers that have no Gateway-to-server Access Policy |
   | Some MCP servers already have a Gateway-to-server Access Policy | Nothing; the Access Scenario skips those MCP servers            |

   The first three messages stop you from creating the Access Scenario. To change an earlier step, click **Change** beside it under **Scenario Progress**.

2. To see each Access Policy the Access Scenario creates, click **View Policy Breakdown**.

3. Click **Create Access Scenario**.

Aembit creates the Access Scenario and opens its view, which shows the Access Policies it created. Aembit names the Access Scenario after the client and the MCP servers, such as `Claude Web / Desktop to Notion MCP`.

To add a skipped MCP server to this Access Scenario later, first remove its Gateway-to-server Access Policy. Remove the MCP server from the Access Scenario it belongs to, or delete its Access Policy when it belongs to none. Then edit this Access Scenario and add the MCP server.

## Authorize Credential Providers

An OAuth 2.0 Authorization Code Credential Provider cannot supply credentials until you authorize it, and a new one starts in a pending state. Authorize each one the Access Scenario uses that is not **Ready**, whether the Access Scenario created it or you picked an existing one.

1. Click **Credential Providers** in the left sidebar.
2. Click a Credential Provider the Access Scenario uses that is not **Ready**.
3. Click **Authorize**, then sign in to the third-party service and grant access.

The Credential Provider’s state changes to **Ready**.

With an MCP User-Based Access Token Credential Provider, each user completes their own consent flow the first time they reach the MCP server, so there is nothing to authorize here.

## Next steps

* Connect the AI agent to your MCP Identity Gateway endpoint. See [Verify the connection](../mcp-identity-gateway/setup-mcp-gateway.md#verify-the-connection).
* [Manage Access Scenarios](manage-access-scenarios.md) - View, edit, and delete the Access Scenario
* [Access Scenarios](overview.md) - What an Access Scenario creates and its limitations
