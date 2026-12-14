---
type: reference
title: "Identity Providers overview"
description: "Description of what Identity Providers are and how they work in the Aembit UI"
resource: https://docs.aembit.io/user-guide/administration/identity-providers/
interface: web-ui
tags: ["identity-provider", "administration"]
timestamp: 2026-12-08T14:26:39-05:00
---

# Identity Providers overview

An Identity Provider lets users sign in to Aembit with accounts your organization already manages in a system such as Okta or Microsoft Entra ID.

* **Ready to set up Single Sign-On (SSO)?** See [Creating SAML 2.0 Identity Providers](create-idp-saml.md) or [Creating OIDC 1.0 Identity Providers](create-idp-oidc.md)
* **Using Okta?** See [How to set up Okta SSO with your Aembit Tenant](okta/set-up-sso.md) to set up SSO with the Aembit integration from the Okta app catalog
* **Need to configure automatic user creation?** See [Automatic User Creation](automatic-user-creation.md)
* **Need to revoke an end user’s MCP sessions?** The **Sessions** tab on each Identity Provider lists the MCP user sessions of end users who signed in through it. See [Manage MCP user sessions](manage-mcp-user-sessions.md)
* **Need to limit MCP servers to an IdP group?** Turn on group lookup on an OIDC Identity Provider. See [Configure user group lookup](user-group-lookup.md)
* **Need user access?** To let users sign in to Aembit Desktop through an Identity Provider, see [Configure Identity Provider user access](configure-user-access.md)
* **Just exploring?** Keep reading to understand the concepts

In your Aembit Tenant, the Identity Providers feature lets you offer users alternate sign-in methods. The default authentication method is to use an email and password with the option to [enable and require Multi-Factor Authentication (MFA)](../sign-on-policy/overview.md#require-multi-factor-authentication-for-native-sign-in).

Requiring your users to remember and manually enter a username and password every time they sign in to your Aembit Tenant is tedious, error-prone, and insecure long-term. To improve user experience and security, set up SSO. Integrate an external Identity Provider (IdP) such as Okta, Google, or Microsoft Entra ID. Aembit supports both Security Assertion Markup Language (SAML) 2.0 and OpenID Connect (OIDC) 1.0 protocols for SSO authentication.

To enforce the exclusive use of SSO and prevent your users from authenticating with their username and password, enable [Require Single Sign On](../sign-on-policy/overview.md#require-single-sign-on).

> **Not enabled by default**
>
> Contact [Aembit support](https://aembit.io/contact) to enable this feature.

## SSO overview

SAML 2.0 is an open standard for cross-domain SSO. SSO allows a user to authenticate in one system—the [Identity Provider](#saml-identity-provider)—and gain access to a different system. The [Service Provider](#service-provider) accepts proof of authentication from the IdP.

### SAML Identity Provider

The SAML Identity Provider (IdP) enables SSO user authentication where Aembit acts as the Service Provider. Common SAML Identity Providers include Okta, Google, Microsoft Entra ID, and many others.

### Service Provider

The Service Provider takes this information and implicitly trusts the information given and provides access to the service or resource. The Aembit Service Provider is an example of a resource that accepts external Identity Provider data.

## Aembit SSO authentication process

The following occurs during the SSO authentication process on your Aembit Tenant:

1. A user selects the option to authenticate through an IdP on the Aembit Tenant login page.

2. Aembit redirects the user to the IdP’s log in page.

3. The IdP prompts the user to authenticate.

4. If the IdP authentication is successful, the IdP redirects the user back to your Aembit Tenant.

5. Aembit logs the user in through the successful SSO authentication.

SSO authentication fails for any of these reasons:

* The IdP’s response fails validation.
* None of the IdP’s claims holds an email address.
* Aembit cannot create the user or map them to a role.
* The user has no account, an inactive account, or no active role.

In any of these cases, Aembit returns the user to the login page with the message “Single Sign-On login failed. Check your Identity Provider configuration.” Aembit also records an [Audit Log](../../audit-report/audit-logs.md#sso-login-failures) event in the `Authentication` category that names the step that failed.

If Aembit cannot redirect the user to the IdP, the login page shows `Single Sign-On challenge failed. Please contact your administrator.`

The following diagram shows the SSO authentication flow:

![SSO authentication flow between user, Aembit, and Identity Provider](https://docs.aembit.io/d2/docs/user-guide/administration/identity-providers/index-0.svg)

## About automatic user creation

When you enable the automatic user creation feature, Aembit automatically generates new user accounts on your behalf when your users go through the [SSO authenticate process](#aembit-sso-authentication-process). This automation not only saves time and resources by reducing or eliminating the manual effort needed to manage user accounts but also minimizes errors associated with manual account management. Also, this feature provides granular control of what user roles Aembit assigns to new users it creates.

The automatic user creation feature works by extracting certain SAML attributes in the SAML response from the IdP after successful authentication with that IdP. It is important to know, however, that not all IdPs configure their SAML attributes the same way. Different IdPs use distinct attribute names to pass user group claim information.

To alleviate these inconsistencies, Aembit allows you to map your IdP’s SAML attributes to the user roles available in your Aembit Tenant. See [Configure automatic user creation](automatic-user-creation.md) for details.

### How automatic user creation works

During the SSO authentication process, when Aembit verifies the authentication response, if no user account exists for that user, Aembit initiates the automatic user creation process.

Aembit requires an email address to uniquely identify users of your Aembit Tenant. Aembit looks for it in the NameID, `email`, `upn`, and `sub` claims, in that order. Sign-in to the Aembit Tenant UI fails when none of those claims holds an email address, even for an existing user. Sign-in through the MCP Identity Gateway never creates an Aembit Tenant user, and it works without an email address. When the token carries no email, Aembit identifies the end user by another claim, such as `sub`. If it can, Aembit populates the first and last name of the users it automatically creates. If not, Aembit sets the first and last name to the user’s email address.

Aembit extracts user information from authentication response claims including email, name, and group membership. For technical details about specific claim requirements and attribute names, see [Configure automatic user creation](automatic-user-creation.md).

## About user access

User access lets users sign in to Aembit Desktop through an Identity Provider you already use for SSO. Turn it on for each Identity Provider with **Enable User Access** on the Identity Provider’s **Users** tab. The **Users** tab appears once Aembit support enables Aembit Desktop for your Aembit Tenant, and you can select it after you save the Identity Provider.

At sign-in, Aembit offers only Identity Providers that are active and have user access turned on. If exactly one qualifies, Aembit sends the user straight to it. If more than one qualifies, the user picks one from a list.

See [Configure Identity Provider user access](configure-user-access.md) to turn on user access and set session lifetimes.

## Complete setup checklist

Setting up SSO requires configuration in two places. For Okta, [How to set up Okta SSO with your Aembit Tenant](okta/set-up-sso.md) covers both, in the order the setup needs.

1. **Configure Aembit in your IdP** - Add Aembit as an application in your Identity Provider. See your IdP’s documentation for instructions.

2. **Configure your IdP in Aembit** - Add your IdP to Aembit:

   * For SAML 2.0: See [Creating SAML 2.0 Identity Providers](create-idp-saml.md)
   * For OIDC 1.0: See [Creating OIDC 1.0 Identity Providers](create-idp-oidc.md)

3. **(Optional) Configure automatic user creation** - See [Automatic User Creation](automatic-user-creation.md)

4. **(Optional) Turn on user access for Aembit Desktop** - See [Configure Identity Provider user access](configure-user-access.md)

5. **Test SSO with a test user before enforcing it** - Verify SSO works before enabling “Require Single Sign On”

## Additional resources

The following pages provide more information about working with Identity Providers:

* [Creating SAML 2.0 Identity Providers](create-idp-saml.md) - Set up SAML 2.0 SSO in your Aembit Tenant
* [Creating OIDC 1.0 Identity Providers](create-idp-oidc.md) - Set up OIDC 1.0 SSO in your Aembit Tenant
* [Automatic User Creation](automatic-user-creation.md) - Configure automatic user creation with Identity Providers
* [Configure user group lookup](user-group-lookup.md) - Let Access Policies match the groups your end users belong to in an OIDC Identity Provider
* [How to set up Okta SSO with your Aembit Tenant](okta/set-up-sso.md) - Set up Okta SSO with the Aembit integration from the Okta app catalog
* [Configure Identity Provider user access](configure-user-access.md) - Let users sign in to Aembit Desktop through an Identity Provider
