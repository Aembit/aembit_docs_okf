---
type: reference
title: "OidcIdentityProviderDTO"
description: "Individual SSO Identity Provider"
resource: https://docs.aembit.io/dev-guide/api/cloud/api-reference-cloud/
interface: api
timestamp: 2026-12-16T00:04:49-08:00
---

# OidcIdentityProviderDTO

**Extends:** [SSOIdentityProviderDTO](sso-identity-provider-dto.md)

Individual SSO Identity Provider

**Type:** object

**Properties:**

- **type** *(required)*: null,string - Type of the remote SSO Identity Provider (e.g. SAMLv2 (default) or OIDCv1)
- **externalId** *(optional)*: string (uuid)
- **name** *(required)*: string - Name of the Entity
- **description** *(optional)*: null,string - Description of the Entity
- **isActive** *(required)*: boolean (boolean) - True/False value that determines if this entity is Active or Disabled
- **tags** *(optional)*: null,array
- **createdAt** *(optional)*: string (date-time)
- **modifiedAt** *(optional)*: null,string (date-time)
- **createdBy** *(optional)*: null,string
- **modifiedBy** *(optional)*: null,string
- **ssoStatementRoleMappings** *(optional)*: null,array - Collection of mappings of SAML attributes to Aembit roles
- **userAccessEnabled** *(optional)*: boolean - Whether user access via this Identity Provider is enabled
- **userAccessTokenLifetime** *(optional)*: null,integer (int32) - User access token lifetime in seconds (sliding inactivity lifetime)
- **userAccessAbsoluteLifetime** *(optional)*: null,integer (int32) - User access absolute lifetime in seconds (maximum session duration)
- **enableUserinfoGroupLookup** *(optional)*: boolean - Whether UserInfo group lookup is enabled for this identity provider
- **groupClaimAttribute** *(optional)*: null,string - Claim attribute name for extracting group memberships
- **groupCacheTtlMinutes** *(optional)*: integer (int32) - Group cache TTL in minutes
- **oidcBaseURL** *(required)*: string
- **clientId** *(required)*: string
- **scopes** *(required)*: string
- **authType** *(required)*: [OidcClientAuthType](oidc-client-auth-type.md)
- **clientSecret** *(optional)*: null,string
- **pkceRequired** *(optional)*: boolean
- **aembitRedirectUrl** *(optional)*: null,string
- **aembitJwksUrl** *(optional)*: null,string
- **aembitCustomRedirectUrl** *(optional)*: null,string - Read-only Redirect URL for custom domain
- **aembitCustomJwksUrl** *(optional)*: null,string - Read-only JWKS URL for custom domain (available when AuthType is KeyPair)
- **aembitClientId** *(optional)*: null,string
- **issuer** *(optional)*: null,string
- **audience** *(optional)*: null,string
- **tokenUrl** *(optional)*: null,string
- **prompt** *(optional)*: null,string
- **customParameters** *(optional)*: null,array
- **backgroundTokenRefreshEnabled** *(optional)*: boolean - Whether automatic background token refresh is enabled for this identity provider
