---
type: how-to
title: "Manage Access Scenarios"
description: "How to view, edit, and delete an Access Scenario and open its Access Policies in the Access Policy Builder"
resource: https://docs.aembit.io/user-guide/access-policies/access-scenarios/manage-access-scenarios/
interface: web-ui
tags: ["access-scenario", "access-policy"]
timestamp: 2026-12-16T00:22:46-08:00
---

# Manage Access Scenarios

An Access Scenario groups the Access Policies it creates. After you [create one](create-access-scenario.md), you can view its Access Policies, change it in the wizard, open each Access Policy in the Access Policy Builder, and delete it. For what an Access Scenario creates, see [Access Scenarios](overview.md).

## Prerequisites

> **Not enabled by default**
>
> Contact [Aembit support](https://aembit.io/contact) to enable this feature.

* At least **Read Only** access to **Access Policies** and **Access Scenarios**, to reach the **Scenarios** tab and to open an Access Policy with **Edit Policy**
* **Read/Write** access to **Access Scenarios** to edit or delete an Access Scenario, plus the access that [Create an Access Scenario](create-access-scenario.md#prerequisites) lists, to change its parts

## View Access Scenarios

1. Log in to your Aembit Tenant.

2. Click **Access Policies** in the left sidebar, then click the **Scenarios** tab.

   The list shows each Access Scenario’s **Name**, **Type**, and the number of Access Policies in **Policies**.

3. To see an Access Scenario’s Access Policies in the list, click the arrow at the start of its row.

   Each Access Policy shows its status, its Client Workload, its Trust Provider, its Content Security, its Credential Provider, and its Server Workload.

   ![Scenarios tab with one Access Scenario expanded to show its two Access Policies](https://docs.aembit.io/_astro/scenarios-list.DrBxty8T_1MybCc.webp)

4. To open an Access Scenario’s view, click its name, or click the menu at the end of its row and select **Details**.

The Access Scenario’s view shows:

* The Access Scenario’s type, its number of targets, and its MCP Identity Gateway status
* **Access Topology**, a diagram of the client with its Identity Provider groups, MCP Identity Gateway, and each MCP server
* **Access Policies**, a table with each Access Policy’s **Policy Name**, its **Client → Target Endpoint**, and its **Status**

![Access Scenario view with its Access Topology diagram and a table of two Access Policies](https://docs.aembit.io/_astro/scenario-view.DQEGTFyN_ZL4WqQ.webp)

## Edit an Access Scenario

Editing reopens the wizard with the Access Scenario’s settings filled in.

> **Saving overwrites changes made in the Access Policy Builder**
>
> Saving an edited Access Scenario sets the Client Workload, Credential Provider, and Trust Provider on each of its Access Policies again. On the client-to-Gateway Access Policy, saving replaces every OIDC ID Token Trust Provider that your Aembit Tenant does not issue, and keeps any other Trust Provider. A Trust Provider you added to a Gateway-to-server Access Policy stays until a save changes that Access Policy’s Trust Provider, Credential Provider, or MCP Identity Gateway Client Workload.

1. On the **Scenarios** tab, click the menu at the end of the Access Scenario’s row and select **Edit**. You can also click **Edit** in the Access Scenario’s view.
2. Change the steps you need. To go back to an earlier step, click **Change** beside it under **Scenario Progress**.
3. On the **Review** step, click **Save Changes**.

Saving can create a new Credential Provider for an MCP server you kept as well as one you added. Authorize every OAuth 2.0 Authorization Code Credential Provider the Access Scenario uses that is not **Ready**, as [Authorize Credential Providers](create-access-scenario.md#authorize-credential-providers) describes.

When you save:

* An MCP server you added gets a new Gateway-to-server Access Policy, unless it already has one outside this Access Scenario, in which case Aembit skips it.
* An MCP server you removed loses its Gateway-to-server Access Policy, which Aembit deletes even when it is active.
* Aembit updates the Access Policies of the MCP servers you kept in place.
* When you changed the authorized groups and only this Access Scenario uses its MCP Identity Gateway Client Workload, Aembit updates the groups on that Client Workload in place.

When you change the client or the MCP servers, Aembit renames an Access Scenario that still has the name it generated. The Trust Provider and Credential Provider that Aembit named after the Access Scenario keep their old names.

To add a skipped MCP server, first remove its other Access Policy, as [Create an Access Scenario](create-access-scenario.md#review-and-create) describes.

## Open an Access Policy in the Access Policy Builder

1. Open the Access Scenario’s view.

2. In the **Access Policies** table, click **Edit Policy** on the Access Policy’s row.

   The Access Policy opens in the Access Policy Builder. Its **Scenario** row names the Access Scenario it belongs to, and clicking the name opens the Access Scenario’s view.

An Access Policy you change in the Access Policy Builder stays in its Access Scenario. Aembit has no Access Scenario-level switch to activate or deactivate its Access Policies. To change one Access Policy’s status, change it on the **Policies** tab or in the Access Policy Builder, as for any other Access Policy.

You cannot delete an Access Policy that belongs to an Access Scenario on its own. To delete a Gateway-to-server Access Policy, remove its MCP server from the Access Scenario. To delete every Access Policy in the Access Scenario, delete the Access Scenario.

## Delete an Access Scenario

Deleting an Access Scenario deletes all its Access Policies, including active ones. The AI agent loses access to the Access Scenario’s MCP servers through MCP Identity Gateway.

1. On the **Scenarios** tab, click the menu at the end of the Access Scenario’s row and select **Delete**. You can also click **Delete** in the Access Scenario’s view.
2. In the confirmation dialog, click **Delete**.

## Clean up what an Access Scenario created

Deleting an Access Scenario keeps the Client Workloads, Server Workloads, Trust Providers, and Credential Providers it created or reused. Another Access Scenario or Access Policy can use the same ones.

To remove the ones you no longer need, delete each from its own page under **Client Workloads**, **Server Workloads**, **Trust Providers**, or **Credential Providers** in the left sidebar. Before you delete one, check that no other Access Policy uses it.

This includes the Client Workload and Server Workload named **MCP Identity Gateway** when no other Access Scenario uses them.

## Related

* [Access Scenarios](overview.md) - What an Access Scenario creates and its limitations
* [Create an Access Scenario](create-access-scenario.md) - Give an AI agent access to MCP servers through the wizard
* [Create an Access Policy](../create-access-policy.md) - The Access Policy Builder
