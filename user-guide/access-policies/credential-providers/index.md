* [Credential Providers](overview.md) - This document provides a high-level description of Credential Providers
* [About the JWT-SVID Token Credential Provider](about-spiffe-jwt-svid.md) - This page describes the JWT-SVID Token Credential Provider and how it works
* [About the MCP Enterprise Managed Access Token Credential Provider](about-mcp-enterprise-managed-access-token.md) - How the MCP Enterprise Managed Access Token Credential Provider exchanges an end user's corporate SSO identity for an MCP server access token without asking each end user for consent
* [About the MCP User-Based Access Token Credential Provider](about-mcp-user-based-access-token.md) - How the MCP User-Based Access Token Credential Provider manages each end user's OAuth credentials for MCP server access
* [About the OIDC ID Token Credential Provider](about-oidc-id-token.md) - This page describes the OIDC ID Token Credential Provider and how it works
* [About the SSO Access Token Passthrough Credential Provider](about-sso-access-token-passthrough.md) - How the SSO Access Token Passthrough Credential Provider gives an MCP server the end user's current OIDC Identity Provider access token, and when Aembit can refresh it
* [About the X.509-SVID Credential Provider](about-spiffe-x509-svid.md) - This page describes the X.509-SVID Credential Provider and how it works
* [Configure a Claude WIF Credential Provider](claude-workload-identity-federation.md) - Configure a Claude Workload Identity Federation Credential Provider so workloads call the Claude API with short-lived tokens.
* [Configure a Google GCP WIF Credential Provider](google-workload-identity-federation.md) - How to create a Google GCP Workload Identity Federation (WIF) Credential Provider
* [Configure a HashiCorp Vault Client Token Credential Provider](vault-client-token.md) - How to configure a Credential Provider for HashiCorp Vault Client Token
* [Configure a JSON Web Token (JWT) Credential Provider](json-web-token.md) - How to create and use a JSON Web Token (JWT) Credential Provider
* [Configure a Managed GitLab Account Credential Provider](managed-gitlab-account.md) - How to create and use a Managed GitLab Account Credential Provider
* [Configure a Username & Password Credential Provider](username-password.md) - How to create and use a Username & Password Credential Provider
* [Configure an Aembit Access Token Credential Provider](aembit-access-token.md) - How to create and use an Aembit Access Token Credential Provider
* [Configure an API Key Credential Provider](api-key.md) - How to create and use an API Key Credential Provider
* [Configure an AWS Secrets Manager Value Credential Provider](aws-secrets-manager.md) - How to add and use the AWS Secrets Manager Credential Provider with Server Workloads
* [Configure an AWS STS Federation Credential Provider](aws-security-token-service-federation.md) - How to add and use the AWS Security Token Service (STS) Federation Credential Provider with Server Workloads
* [Configure an Azure Entra WIF Credential Provider](azure-entra-workload-identity-federation.md) - This page describes the Azure Entra Workload Identity Federation (WIF) Credential Provider and its usage with Server Workloads.
* [Configure an OAuth 2.0 Client Credentials Credential Provider](oauth-client-credentials.md) - How to create and use an OAuth 2.0 Client Credentials Credential Provider
* [Configure an OpenAI WIF Credential Provider](openai-workload-identity-federation.md) - Configure an OpenAI Workload Identity Federation Credential Provider so workloads call the OpenAI API with short-lived tokens.
* [Configure MCP Enterprise Managed Access Token](mcp-enterprise-managed-access-token.md) - Create an MCP Enterprise Managed Access Token Credential Provider so MCP Identity Gateway can obtain each end user's MCP server tokens from your corporate identity provider
* [Configure MCP User-Based Access Token Credential Provider](mcp-user-based-access-token.md) - How to create and use an MCP User-Based Access Token Credential Provider for OAuth credentials scoped to each end user with MCP servers
* [Configure multiple Credential Providers](multiple-credential-providers.md) - Overview of configuring multiple Credential Providers in a single Access Policy
* [Configure OAuth 2.0 Authorization Code Credential Provider](oauth-authorization-code.md) - How to create and use an OAuth 2.0 Authorization Code Credential Provider
* [Configure SSO Access Token Passthrough](sso-access-token-passthrough.md) - Create an SSO Access Token Passthrough Credential Provider so MCP Identity Gateway sends each end user's own OIDC Identity Provider access token to the MCP server
* [Create a JWT-SVID Token Credential Provider](spiffe-jwt-svid.md) - How to create a JWT-SVID Token Credential Provider
* [Create an Azure Key Vault Credential Provider](azure-key-vault.md) - How to create and use the Azure Key Vault Credential Provider
* [Create an OIDC ID Token Credential Provider](oidc-id-token.md) - How to create an OIDC ID Token Credential Provider
* [Create an X.509-SVID Credential Provider](spiffe-x509-svid.md) - How to create an X.509-SVID Credential Provider
* [How Aembit uses AWS SigV4 and SigV4a](aws-sigv4.md) - How Aembit's AWS STS Federation Credential Provider works with the AWS SigV4 and Sigv4a request signing protocols
* [Prepare the Identity Provider for enterprise-managed access](mcp-enterprise-managed-access-token-idp.md) - Configure your OIDC Identity Provider and Okta so Aembit can exchange an end user's SSO identity for an MCP server access token
* [Private Network Access for Credential Providers](private-network-access.md) - How to use Private Network Access to retrieve credentials from secrets managers in private networks
* [Using multiple AWS STS Federation Credential Providers in a single Access Policy](aws-security-token-service-multiple.md) - How to add and use multiple AWS Security Token Service (STS) Federation Credential Providers to an Access Policy
* [Using Multiple JWT Credential Providers in a Single Access Policy](json-web-token-multiple.md) - How Aembit routes requests to multiple JWT Credential Providers based on username or HTTP values
* [Advanced Credential Provider Options](advanced-options/index.md) - Overview of advanced configuration options for Aembit Credential Providers
* [Credential Provider integrations overview](integrations/index.md) - An overview of what Credential Provider integrations are and how they work
