---
type: explanation
title: "Access Scenarios"
description: "How an Access Scenario builds the Access Policies an AI agent needs to reach MCP servers"
resource: https://docs.aembit.io/user-guide/access-policies/access-scenarios/
tags: ["access-scenario", "access-policy"]
timestamp: 2026-12-16T00:22:46-08:00
---

# Access Scenarios

An Access Scenario is a guided setup in the Aembit Tenant UI that gives one AI agent access to enterprise MCP servers through the MCP Identity Gateway. You choose the MCP client, the Identity Provider groups whose users can use it, the MCP servers, and how Aembit authenticates to each MCP server. When you create the Access Scenario, Aembit creates the Access Policies that MCP Identity Gateway needs and groups them under the Access Scenario.

You can also build those Access Policies yourself in the Access Policy Builder, as [Set up MCP Identity Gateway](../mcp-identity-gateway/setup-mcp-gateway.md) describes. The Access Policies an Access Scenario creates are the same kind of Access Policy, and each one opens in the Access Policy Builder.

Access Scenarios have one type, **Workforce Agent to Enterprise MCP**.

They work with the MCP Identity Gateway that Aembit operates for your Aembit Tenant.

To create one, see [Create an Access Scenario](create-access-scenario.md).

> **Not enabled by default**
>
> Contact [Aembit support](https://aembit.io/contact) to enable this feature.

## How an Access Scenario works

MCP Identity Gateway sits between the MCP client and each MCP server, and it needs two kinds of Access Policy:

* A client-to-Gateway Access Policy lets the MCP client connect to MCP Identity Gateway. An Access Scenario has one.
* A Gateway-to-server Access Policy lets MCP Identity Gateway reach one MCP server. An Access Scenario has one for each MCP server it includes.

A request from the MCP client passes through both:

1. The client-to-Gateway Access Policy requires the user to sign in through the Identity Provider you chose. It does so only when the MCP client’s identifier is a Redirect URI or a CIMD Client ID. The Access Policy has a Trust Provider for that Identity Provider whatever the identifier type. Its Credential Provider then issues a token that carries the user’s email address and the user’s groups.
2. MCP Identity Gateway sends the request on to the MCP server. The Gateway-to-server Access Policy for that MCP server matches only users in one of the groups you authorized. Its Credential Provider supplies the credential the MCP server accepts.

Users in any authorized group can reach every MCP server in the Access Scenario.

![Request path through an Access Scenario: the user signs in through the Identity Provider, the MCP client reaches MCP Identity Gateway through the client-to-Gateway Access Policy, and MCP Identity Gateway reaches each MCP server through that server's Gateway-to-server Access Policy](https://docs.aembit.io/d2/docs/user-guide/access-policies/access-scenarios/index-0.svg)

## What creating an Access Scenario builds

Aembit saves nothing until you click **Create Access Scenario** on the last step of the wizard. The one exception is **Activate** on the **Client** step, which activates an inactive Client Workload right away. When you click **Create Access Scenario**, Aembit creates or reuses these parts and links them into the Access Policies:

* **For the client-to-Gateway Access Policy:**

  * The MCP client’s Client Workload, with Enforce SSO turned on and your Identity Provider added when its identifier is a Redirect URI or a CIMD Client ID
  * A Server Workload named **MCP Identity Gateway**
  * An OIDC ID Token Trust Provider whose issuer match rule is your Identity Provider’s **Identity Provider Base URL**. Aembit names a new one `<identity-provider-name> - OIDC ID Token`, and a reused one keeps its own name.
  * An OIDC ID Token Credential Provider, which puts the user’s groups in the token. Aembit names a new one `<access-scenario-name> - OIDC ID Token`, and reuses an existing one with the same MCP Identity Gateway audience, subject, and group claim under its own name.

* **For each Gateway-to-server Access Policy:**

  * A Client Workload named **MCP Identity Gateway**, with one User Group identifier for each group you authorized
  * A Trust Provider named `<access-scenario-name> - Gateway OIDC ID Token Trust`, which every Gateway-to-server Access Policy in the Access Scenario shares. It has one match rule for each group you authorized, and a user in any of the groups matches.
  * The Credential Provider you chose or configured for that MCP server
  * The MCP server’s Server Workload

Aembit creates every Access Policy in an active state.

![What creating an Access Scenario builds, grouped by Access Policy: the client-to-Gateway Access Policy holds the MCP client's Client Workload, a Trust Provider for your Identity Provider, an OIDC ID Token Credential Provider, and the MCP Identity Gateway Server Workload; each Gateway-to-server Access Policy holds the MCP Identity Gateway Client Workload, the shared Trust Provider, the chosen Credential Provider, and the MCP server's Server Workload](https://docs.aembit.io/d2/docs/user-guide/access-policies/access-scenarios/index-1.svg)

## What an Access Scenario reuses

An Access Scenario reuses a matching part instead of creating a second one:

* **Client Workload** - A Client Workload that already has exactly the MCP client’s identifiers. When one of those identifiers is a Redirect URI or a CIMD Client ID, the Access Scenario turns on its Enforce SSO setting and adds your Identity Provider to it.
* **Server Workload** - A Server Workload that already has the MCP server’s endpoint.
* **Credential Provider** - A Credential Provider you pick with **Use Existing Provider**, which the Access Scenario uses unchanged.
* **MCP Identity Gateway Client Workload** - One that already has exactly the groups you authorized.
* **Trust Provider for your Identity Provider** - An active OIDC ID Token Trust Provider with exactly your Identity Provider’s URL and issuer rule, and no certificate or symmetric key.

## Limitations

* **One client per Access Scenario.** A Client Workload that already has an Access Policy to MCP Identity Gateway cannot be the client of a new Access Scenario. When the client already belongs to an Access Scenario, edit that Access Scenario instead.
* **One Gateway-to-server Access Policy per MCP server.** The new Access Scenario skips an MCP server that already has a Gateway-to-server Access Policy, in another Access Scenario or on its own, and the **Review** step names it. When every MCP server you chose already has one, you cannot create the Access Scenario.
* **One Identity Provider and one set of groups.** The groups apply to every MCP server in the Access Scenario.
* **OIDC Identity Providers only.** The wizard lists only active OIDC 1.0 Identity Providers that have **User Groups & MCP Policy Access** turned on. It does not list SAML 2.0 Identity Providers.
* **Default Resource Set only.** Aembit creates Access Scenarios in the Default Resource Set.
* **No activation toggle for the Access Scenario.** Each of its Access Policies keeps its own **Active** or **Inactive** status.
* **No adopting existing Access Policies.** An Access Scenario creates its own Access Policies, and you cannot add an existing Access Policy to one.
* **Access Policies stay with their Access Scenario.** You cannot delete an Access Policy that belongs to an Access Scenario on its own. To delete one, remove its MCP server from the Access Scenario, or delete the whole Access Scenario.
* **Saving an Access Scenario overwrites changes made elsewhere.** Saving an edited Access Scenario sets the Client Workload, Credential Provider, and Trust Provider on each of its Access Policies again, with the exceptions [Edit an Access Scenario](manage-access-scenarios.md#edit-an-access-scenario) lists.
* **Deleting keeps the parts.** Deleting an Access Scenario keeps the Client Workloads, Server Workloads, Trust Providers, and Credential Providers it created.
* **No catalog entry for customer-specific MCP servers.** The MCP server catalog leaves out MCP servers whose address is different for each customer, such as Databricks and Salesforce. Add one of those as a custom server.

## Related

* [Create an Access Scenario](create-access-scenario.md) - Give an AI agent access to MCP servers through the wizard
* [Manage Access Scenarios](manage-access-scenarios.md) - View, edit, and delete an Access Scenario
* [Set up MCP Identity Gateway](../mcp-identity-gateway/setup-mcp-gateway.md) - Build the same Access Policies yourself in the Access Policy Builder
* [Blended identity](../blended-identity.md) - How Aembit evaluates a user and an AI agent together
