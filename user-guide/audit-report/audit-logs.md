---
type: how-to
title: "How to review Audit Logs"
description: "How to review Audit Log information in the Reporting Dashboard"
resource: https://docs.aembit.io/user-guide/audit-report/audit-logs/
interface: web-ui
tags: ["audit-report"]
timestamp: 2026-12-08T14:26:39-05:00
---

# How to review Audit Logs

Your Aembit Tenant includes detailed audit log information so you can troubleshoot issues in your environment. This data helps you diagnose issues as they arise and gives you detailed information about each event.

## Retrieving audit log data

To retrieve event information from audit logs, perform the following steps:

1. Log into your Aembit Tenant.

2. Click **Reporting** in the left sidebar.

3. At the top, select **Reporting ☰ Audit Logs**.

   Aembit displays the **Audit Logs** page with a list of existing Audit Logs.

   ![Audit Logs Main Page](https://docs.aembit.io/_astro/reporting-audit-logs-main-page.Dsb2-ytK_1PAgpc.webp)

4. By default, Aembit displays the logs from the last month. You can filter the results using the following:

   * **Timespan** - The period of audit log data to display.

     Default - **Last 1 Month**

     Options - **Relative** or **Absolute**

     **Relative** is a span that ends now. Pick a preset, or enter a **Duration** and pick a **Unit of Time**. The presets are:

     * **Minutes** - 10, 15, 30, or 45
     * **Hours** - 3, 6, 12, or 24
     * **Days** - 2, 3, 4, or 5
     * **Weeks** - 1, 2, 3, or 4
     * **Months** - 3, 6, 9, or 12

     **Absolute** is a span from a **Start Date** and **Start Time** to an **End Date** and **End Time**.

   * **Category** - The type of event information to display.

     Default - **All**

     Options - `AccessConditions`, `AccessPolicies`, `AgentControllers`, `Agents`, `Authentication`, `ContentSecurity`, `CredentialProvider`, `CredentialProviderIntegrations`, `DiscoveryIntegration`, `GlobalPolicyCompliance`, `IdentityProviders`, `Integrations`, `LogStreams`, `PkiSettings`, `ResourceSets`, `Roles`, `Routing`, `SignOnPolicies`, `StandaloneCertificateAuthorities`, `Tenant`, `TrustProvider`, `Users`, `Workloads`.

   * **Severity** - The level of importance of the event.

     Default - **All**

     Options - `Alert`, `Warn`, `Info`

5. After you select your filtering options, Aembit displays the matching audit log information in the table.

### Audit logs reporting example

To review detailed audit log information for an event, select the event. The event expands to show a summary on the left side of the information panel and detailed JSON output on the right side.

The following example shows the audit log for a failed Trust Provider attestation.

![Audit Logs Reporting Example](https://docs.aembit.io/_astro/reporting-audit-log-attestation.CcuzlOH4_ZLBwEd.webp)

In the left side of the information panel, you see a summary of the event information displayed, including:

* **Timestamp** - The time Aembit recorded the event.
* **Actor** - The entity responsible for the request.
* **Category** - The category of the event.
* **Activity** - The type of request.
* **Target** - The identifier of the entity that you are running the activity against. For example, if you are editing a Credential Provider, the target is the name of the Credential Provider.
* **Result** - The result of the event.
* **Client IP** - The IP address of the user or workload that executed the action the audit log records.
* **Browser** - The browser used by the client.
* **Operating System** - The operating system used by the client.
* **User Agent** - The User-Agent HTTP header included in the API request that generated the audit log activity.

In the right side of the information panel, you see the more granular, detailed information, including:

* **ExternalID** - The external ID of the audit log.
* **Resource Set ID** - The Resource Set ID of the entity affected by the audit log generating activity.
* **Category** - The category of the event in the audit log.
* **Actor** - The entity responsible for the request.
* **Activity** - The type of request.
* **Target** - The target entity of the action represented by the audit log record.
* **Client** - The metadata for the Client (for example, browser) environment.
* **Outcome** - The verdict of the request.
* **Trust Provider** - The Trust Provider used in the request. This value applies only to Trust Provider attestation-based authentication, for example, Agent Controller attested authentication or Proxyless authentication.
* **Severity** - The severity of the event.
* **Created At** - The time of the request.

## SSO login failures

When a single sign-on (SSO) login fails, Aembit can record an audit log event with category `Authentication`, result `Failure`, and severity `Alert`. The **Activity** field names the step that failed, and the **Outcome** field gives the reason. A rate limit that all SSO failure events in your Aembit Tenant share can drop any of these events, even for a first failure. The following table lists each activity and what failed:

| Activity                                | What failed                                                                                    |
| --------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `OIDC SSO Token Validation`             | Aembit failed to validate the OpenID Connect (OIDC) Identity Provider (IdP) response           |
| `OIDC SSO Remote Protocol`              | The OIDC IdP returned an error                                                                 |
| `OIDC SSO Dynamic Parameter Resolution` | Aembit could not resolve a value in the OIDC IdP’s **Additional Parameters**                   |
| `SAML SSO IdP Resolution`               | Aembit failed to load the Security Assertion Markup Language (SAML) IdP’s metadata             |
| `SSO User Provisioning`                 | No IdP claim held an email address, so Aembit refused the sign-in, even for an existing user   |
| `SSO Role Mapping`                      | The IdP has no role mappings, or the user’s claims matched none of them                        |
| `MCP Auth SSO Callback`                 | The SSO callback for a Model Context Protocol (MCP) authorization login was missing or invalid |
| `failed sign in using OIDC SSO`         | The user has no account, an inactive account, or no active role                                |
| `failed sign in using SAML SSO`         | The user has no account, an inactive account, or no active role                                |

## MCP server authorizations

When an end user who signs in through an MCP client authorizes an MCP server, or revokes that authorization, Aembit records an audit log event with category `CredentialProvider`. These events come from MCP User-Based Access Token Credential Providers. The **Actor** field holds the end user’s email address, and the **Target** field holds the Credential Provider’s name. Each kind of event carries its own result and severity:

| Event                | Result    | Severity | What happened                                                                                                                            | Activity                                                                     |
| -------------------- | --------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Authorization        | `Success` | `Info`   | The end user authorized the MCP server                                                                                                   | `successfully authorized MCP User Based Access Token credential provider`    |
| Revocation           | `Success` | `Info`   | The end user [revoked their authorization](../access-policies/mcp-identity-gateway/end-user-sign-in.md#revoke) for the MCP server | `successfully revoked MCP User Based Access Token credential provider`       |
| Failed authorization | `Failure` | `Warn`   | Aembit could not complete the authorization                                                                                              | `failed to authorize MCP User Based Access Token credential provider <name>` |

In a failed authorization, `<name>` is the Credential Provider’s name. On an issuer mismatch, `: issuer mismatch` follows the name.
