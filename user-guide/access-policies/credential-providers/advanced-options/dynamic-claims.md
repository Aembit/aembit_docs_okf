---
type: how-to
title: "Dynamic Claims"
description: "Learn how to use dynamic claims to extract and use values from workload or user identity, drawing from OIDC token claims, environment variables, and SAML assertions."
resource: https://docs.aembit.io/user-guide/access-policies/credential-providers/advanced-options/dynamic-claims/
interface: web-ui
tags: ["advanced-option", "credential-provider", "access-policy"]
timestamp: 2026-12-10T14:41:12-08:00
---

# Dynamic Claims

Dynamic claims in the [OIDC ID Token Credential Provider](../oidc-id-token.md), [JWT-SVID Token Credential Provider](../spiffe-jwt-svid.md), and [X.509-SVID Credential Provider](../spiffe-x509-svid.md) place values from the requesting identity in the credential data. These values produce personalized, context-aware credentials that reflect the workload or user behind the request.

Dynamic claims draw from the identity evidence a Trust Provider validated and from the process environment of Agent Proxy or Aembit CLI. See [Supported claim sources](#supported-claim-sources).

For the OIDC ID Token and JWT-SVID Token Credential Providers, dynamic expressions resolve in custom claims and the subject field. For the X.509-SVID Credential Provider, X.509 certificates don’t carry arbitrary custom claims. Dynamic expressions resolve in the certificate’s **Subject** and **Spiffe ID** identity fields instead.

This functionality is useful wherever a credential must carry the requesting workload’s or user’s own attributes. Examples include cloud-native applications, CI/CD pipelines, and microservices architectures.

## How dynamic claims work

Dynamic claims operate with two main components:

1. **Template Definition** - Use expressions in a Credential Provider instead of static values to define dynamic values
2. **Runtime Resolution** - Aembit collects the referenced information and replaces template variables with actual values

The process follows these steps:

1. You configure template expressions in any Credential Provider field that accepts dynamic expressions
2. When a workload requests a credential, the Trust Provider validates the incoming identity evidence, such as an OIDC token or a SAML 2.0 response
3. Aembit extracts the referenced values from that evidence, or from the process environment, using your template expressions
4. Aembit inserts the extracted values into the generated credential

## Dynamic claims syntax

Dynamic claims use this syntax: `${expression}`

Fields that accept an expression offer a **Literal** or **Dynamic** choice. Set the field to **Dynamic** to use a `${...}` expression. Aembit rejects a **Literal** value that contains `${...}`, and a **Dynamic** value without a valid expression.

### Basic syntax patterns

* **OIDC Token Claims**: `${oidc.identityToken.decode.payload.claim_name}`
* **GitLab Token Claims**: `${gitlab.identityToken.decode.payload.claim_name}`
* **GitHub Token Claims**: `${github.identityToken.decode.payload.claim_name}`
* **SAML Assertion Claims**: `${saml.response.subject.nameId}`
* **Environment Variables**: `${os.environment.VARIABLE_NAME}`
* **Combined Values**: `${oidc.identityToken.decode.payload.user_login}_suffix`

### Common expression examples

| Expression                                                | Description                                  | Example Result             |
| --------------------------------------------------------- | -------------------------------------------- | -------------------------- |
| `${oidc.identityToken.decode.payload.user_email}`         | Extract workload email from OIDC token       | `workload@company.com`     |
| `${oidc.identityToken.decode.payload.user_login}`         | Extract workload login/username              | `ci-workload`              |
| `${oidc.identityToken.decode.payload.groups}`             | Extract workload groups                      | `["developers", "admins"]` |
| `${gitlab.identityToken.decode.payload.project_path}`     | Extract GitLab project path                  | `group/project`            |
| `${gitlab.identityToken.decode.payload.ref}`              | Extract GitLab branch/tag reference          | `main`                     |
| `${gitlab.identityToken.decode.payload.job_id}`           | Extract GitLab CI job ID                     | `123456789`                |
| `${github.identityToken.decode.payload.actor}`            | Extract GitHub workflow actor                | `octocat`                  |
| `${github.identityToken.decode.payload.repository}`       | Extract GitHub repository                    | `owner/repo`               |
| `${github.identityToken.decode.payload.workflow}`         | Extract GitHub workflow name                 | `ci.yml`                   |
| `${os.environment.K8S_POD_NAME}`                          | Extract Kubernetes pod name from environment | `my-app-pod-12345`         |
| `${oidc.identityToken.decode.payload.user_login}_dynamic` | Combined value                               | `ci-workload_dynamic`      |

## Configuration examples

### OIDC ID Token Credential Provider

Configure dynamic claims in an [OIDC ID Token Credential Provider](../oidc-id-token.md) as follows:

### Subject field

```plaintext
${oidc.identityToken.decode.payload.user_login}
```

### Custom claims

* **Claim Name**: `workload_email`

* **Value**: `${oidc.identityToken.decode.payload.user_email}_verified`

* **Claim Name**: `dynamic_role`

* **Value**: `${oidc.identityToken.decode.payload.role}`

### JWT-SVID Token Credential Provider

Configure dynamic claims in a [JWT-SVID Token Credential Provider](../spiffe-jwt-svid.md) for SPIFFE-compliant tokens:

#### Subject field (SPIFFE ID)

```plaintext
spiffe://your-domain/ns/${oidc.identityToken.decode.payload.kubernetes\.io.namespace}/sa/${oidc.identityToken.decode.payload.kubernetes\.io.serviceaccount.name}
```

#### Custom claims

* **Claim Name**: `namespace`

* **Value**: `${oidc.identityToken.decode.payload.kubernetes\.io.namespace}`

* **Claim Name**: `cluster`

* **Value**: `${os.environment.KUBERNETES_PROVIDER_ID}`

### X.509-SVID Credential Provider

Configure dynamic values for the **Subject** and **Spiffe ID** fields in an [X.509-SVID Credential Provider](../spiffe-x509-svid.md). Aembit then derives each workload’s identity at issuance time from its Trust Provider attestation.

Unlike OIDC ID Tokens and JWT-SVID Tokens, X.509-SVID certificates don’t carry arbitrary custom claims. Dynamic expressions on this Credential Provider therefore apply to the certificate’s identity fields:

* **Spiffe ID**: Resolves to the URI Subject Alternative Name (SAN) on the issued certificate. This is the primary identity field for SPIFFE-aware Server Workloads.
* **Subject**: Resolves to the X.509 Subject Distinguished Name (DN). SPIFFE conveys identity through the URI SAN, so this field is typically left empty. Populate it when a Server Workload that isn’t SPIFFE-aware reads the Subject DN for authorization. You can also populate it to embed descriptive metadata in the certificate. For example, you might set the Subject to `CN=payments-service,OU=billing,O=acme` so the receiving Server Workload can match on the Common Name.

#### SPIFFE ID field examples

For Kubernetes workloads attested by OIDC ID Tokens:

```text
spiffe://example.com/ns/${oidc.identityToken.decode.payload.kubernetes\.io.namespace}/sa/${oidc.identityToken.decode.payload.kubernetes\.io.serviceaccount.name}
```

The expression syntax and supported claim sources on this page apply identically to the Subject and Spiffe ID fields on an X.509-SVID Credential Provider.

## Step-by-step example

This example demonstrates extracting GitLab workload information from an OIDC token and using it in generated credentials.

1. **Create an OIDC ID Token Credential Provider** with dynamic claims:

   * **Subject**: `${oidc.identityToken.decode.payload.user_login}test_dynamic`
   * **Custom Claim**: `dynamic_claim1` = `${oidc.identityToken.decode.payload.user_email}_email`

2. **Create supporting Aembit components**:

   * An Access Policy linking your workload to the Credential Provider
   * A Client Workload representing your OIDC token source (for example, GitLab CI job)
   * A Server Workload representing your target service

3. **Make a credential request** using your OIDC token

4. **Verify the result** - the generated credential contains:

   * **Subject**: `ci-workload_test_dynamic` (if `user_login` was `ci-workload`)
   * **dynamic\_claim1**: `ci.workload@company.com_email` (if `user_email` was `ci.workload@company.com`)

## Supported claim sources

A claim source is the identity evidence a Trust Provider validated, such as an OIDC token or a SAML 2.0 response. It can also be the process environment of Agent Proxy or Aembit CLI. The source has no effect on the Credential Provider type. An OIDC ID Token Credential Provider issues an OIDC ID Token whether its values come from an OIDC token or a SAML assertion. The following sections describe each source and how to reference it.

### OIDC token claims

Extract any claim from the incoming OIDC token’s payload:

```text
${oidc.identityToken.decode.payload.<CLAIM_NAME>}
```

To read a nested claim, separate each level with a period. When a claim name contains a period, such as `kubernetes.io` in a Kubernetes service account token, escape that period with a backslash:

```text
${oidc.identityToken.decode.payload.kubernetes\.io.namespace}
```

**Common GitLab CI OIDC claims**

* `user_login` - GitLab username
* `user_email` - Workload’s email address
* `project_path` - Full project path
* `ref` - Git branch or tag reference
* `job_id` - CI job identifier

**Common GitHub Actions OIDC claims**

* `actor` - GitHub username who triggered the workflow
* `repository` - Repository name in format `owner/repo`
* `ref` - Git reference (branch/tag)
* `workflow` - Workflow filename

**Common Jenkins OIDC claims**

* `sub` - Subject claim (by default, the URL of the Jenkins job)

* `iss` - Jenkins instance issuer URL

* `aud` - Audience claim (configurable)

* `build_number` - Build number (included by default)

* Custom claims - Jenkins allows administrators to configure additional claims through “Claim templates” using build variables such as:

  * `${JOB_NAME}` - Name of the Jenkins job
  * `${BUILD_NUMBER}` - Build number for the job run
  * `${NODE_NAME}` - Jenkins node where the job ran
  * `${BUILD_USER}` - Username that triggered the build (if available)
  * `${BRANCH_NAME}` - Git branch name (if applicable)
  * Any other Jenkins environment variables

  > **Note**
  >
  > Unlike GitLab and GitHub which have standardized claim names, Jenkins OIDC claims are highly customizable and depend on your configuration.

### Environment variables

You can extract environment variables from the Agent Proxy or Aembit CLI process for use in dynamic claims:

```text
${os.environment.<VARIABLE_NAME>}
```

#### Allowlist requirement

By default, Agent Proxy and Aembit CLI capture **no** custom environment variables. To enable capture for dynamic claims, set the [`AEMBIT_ENV_VAR_ALLOWLIST`](../../../../reference/edge-components/edge-component-env-vars.md#aembit_env_var_allowlist) environment variable to a comma-separated list of permitted variable names.

```shell
AEMBIT_ENV_VAR_ALLOWLIST=CORPORATE_APP_ID,WEBSITE_HOSTNAME,AWS_LAMBDA_FUNCTION_NAME
```

For platform-specific guidance on injecting environment variables and the allowlist into the Agent Proxy process, see [Configure custom environment variables for Agent Proxy](../../../deploy-install/advanced-options/agent-proxy/configure-custom-env-vars.md).

#### Always-available variables

Dynamic claims can read the following variables regardless of `AEMBIT_ENV_VAR_ALLOWLIST`, provided each one exists in the Agent Proxy or Aembit CLI process environment:

* [`AEMBIT_RESOURCE_SET_ID`](../../../../reference/edge-components/edge-component-env-vars.md#aembit_resource_set_id)
* [`CLIENT_WORKLOAD_ID`](../../../../reference/edge-components/edge-component-env-vars.md#client_workload_id)

When Agent Proxy runs on Kubernetes, dynamic claims can also read the following variables without the allowlist. The Aembit Helm chart sets `K8S_POD_NAME` and `K8S_NAMESPACE` in the Agent Proxy container for you. In every other deployment, add these variables to `AEMBIT_ENV_VAR_ALLOWLIST` to read them:

* [`K8S_POD_NAME`](../../../../reference/edge-components/edge-component-env-vars.md#k8s_pod_name)
* [`K8S_NAMESPACE`](../../../../reference/edge-components/edge-component-env-vars.md#k8s_namespace)
* [`KUBERNETES_PROVIDER_ID`](../../../../reference/edge-components/edge-component-env-vars.md#kubernetes_provider_id)

#### Common examples

* `${os.environment.K8S_POD_NAME}` - Kubernetes pod name
* `${os.environment.CLIENT_WORKLOAD_ID}` - Aembit Client Workload identifier
* `${os.environment.CORPORATE_APP_ID}` - your custom application identifier (must be in the allowlist)

### SAML assertion claims

To use these expressions, a [SAMLv2 Response Trust Provider](../../trust-providers/saml-response-trust-provider.md) must attest the request. That Trust Provider validates the SAML 2.0 response and supplies the assertion. These expressions only read values from an assertion it has already validated. Without that attestation there is no assertion to read, and the expression resolves to no value.

Aembit exposes the following values from the validated assertion. These expressions use SAML concepts, so there is no `decode.payload` step, and an OIDC expression doesn’t translate to SAML by analogy.

| Expression                              | Description                                                |
| --------------------------------------- | ---------------------------------------------------------- |
| `${saml.response.subject.nameId}`       | The Subject NameID, which identifies the end user.         |
| `${saml.response.issuer}`               | The Identity Provider that issued the assertion.           |
| `${saml.response.attributes['<name>']}` | A named attribute from the assertion’s AttributeStatement. |

Aembit receives SAML 2.0 responses when end users sign in through the MCP Authorization Server or [MCP Identity Gateway](../../mcp-identity-gateway/setup-mcp-gateway.md#credential-provider). For an Access Policy that authenticates end users through SAML, set the [OIDC ID Token Credential Provider](../oidc-id-token.md) Subject to `${saml.response.subject.nameId}`. Each end user who signs in through SAML then receives a credential bound to their own identity rather than one shared identity. For the full procedure, see [Create a Credential Provider](../../mcp-authorization-server/setup-mcp-auth-server.md#create-a-credential-provider) in the MCP Authorization Server setup guide.

**Adding an attribute as a custom claim**

To carry an attribute into the credential, add a custom claim on the Credential Provider. **Claim Name** is the name you want in the issued token, for example `groups`. **Value** is the expression, for example `${saml.response.attributes['groups']}`.

**Attribute names**

Copy `<name>` verbatim from your Identity Provider, matching its exact spelling and case. The name can be a short name such as `groups` or a full URI such as `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress`. Both resolve the same way. Single or double quotes around the name both work. An attribute that carries more than one value produces one claim value per attribute value, so the custom claim is an array. The Subject must resolve to exactly one value. A multi-valued or empty attribute in the Subject fails closed.

**Behavior when a value is missing**

If a `${saml.response.*}` expression can’t resolve to a value, Aembit denies the request and issues no credential rather than an empty one. Check the expression and the assertion before you look at network connectivity.

**Keeping subjects unique**

`${saml.response.subject.nameId}` is the normal subject expression, and a bare NameID is unique within one Identity Provider. If you authenticate end users from more than one Identity Provider, the same NameID can appear in each. To keep subjects distinct across Identity Providers, qualify the NameID with the issuer, for example `${saml.response.issuer}/${saml.response.subject.nameId}`.

## Behavior and scope

### Process boundary

Aembit reads environment variables only from the **Agent Proxy** or **Aembit CLI** process environment. Variables set only in the Client Workload process aren’t visible to dynamic claims.

### Behavior on missing or non-allowlisted variables

When a Credential Provider references a variable that’s absent from both [`AEMBIT_ENV_VAR_ALLOWLIST`](../../../../reference/edge-components/edge-component-env-vars.md#aembit_env_var_allowlist) and the [always-available variables](#always-available-variables), Agent Proxy logs a warning (`requested env variable <name> is not in allow list`) and omits the variable from the credential request. Without that value, Aembit Cloud denies the request with `Incorrect dynamic claim configuration`. Aembit Cloud also denies the request when the variable exists but its value is empty.

### Supported platforms

Aembit captures custom environment variables on Agent Proxy (Linux Virtual Machines, Windows Virtual Machines, and Kubernetes) and Aembit CLI (Linux and Windows Virtual Machines).

## Best practices

The following best practices help you use dynamic claims in every Credential Provider that supports them:

### Security considerations

* **Validate input claims** - Ensure the identity evidence contains the expected values before extraction
* **Limit scope** - Only extract necessary claims to minimize exposure
* **Review generated credentials** - Use tools like [jwt.io](https://jwt.io) to decode and verify generated tokens
* **SPIFFE compliance** - For JWT-SVID tokens, ensure dynamic SPIFFE IDs follow the `spiffe://` format

### Template design

* **Use descriptive names** - Make custom claim names clear and meaningful
* **Combine values with care** - When combining values, ensure the result remains valid for your target service
* **Test the result** - Verify dynamic claims work correctly with your specific token structure

## Troubleshooting

### Missing claims

If an expression references a value that the identity evidence does not contain, Aembit denies the request and issues no credential. Check each expression’s source prefix and claim name against the evidence your Trust Provider validates.

For requests through MCP Identity Gateway or MCP Authorization Server, a custom claim whose expression does not resolve gets an [access authorization event](../../../audit-report/access-authorization-events.md). When the Client Workload enforces SSO, this denial comes after the user signs in to the Identity Provider.

The event shows the failure in two places:

* The outcome reason names the claim, as in `Dynamic claim resolution failed for parameter 'groups'.`
* The `credentialProvider` entry has the reason `DynamicClaimResolutionFailed` and an `attribute` field that holds the Credential Provider claim name, such as `groups`.

That name can differ from the evidence claim the expression reads, so open that claim’s expression to find what is missing.

For requests from Aembit Edge, such as Agent Proxy, Aembit Cloud denies the request with `Incorrect dynamic claim configuration`.

### Claim issued by a different authorization server

In Okta, a claim you add to a custom authorization server appears only in tokens from that server, at `https://your-org.okta.com/oauth2/<server-id>`. Request the token from that server with the claim set to **ID Token** and **Always**. Enter that server’s URL in the Trust Provider’s OIDC Endpoint and Issuer match rule. For MCP Identity Gateway, the Identity Provider Base URL also needs that server’s URL, as [Trust Provider in Set up MCP Identity Gateway](../../mcp-identity-gateway/setup-mcp-gateway.md#trust-provider) describes.

### Other checks

* **Token format** - Ensure your OIDC token follows proper formatting and contains the expected payload structure
* **Permissions** - Verify your OIDC provider includes the necessary claims in the token
* **Environment variable not in the allowlist** - If a Credential Provider references an environment variable that isn’t in [`AEMBIT_ENV_VAR_ALLOWLIST`](../../../../reference/edge-components/edge-component-env-vars.md#aembit_env_var_allowlist) or the [always-available variables](#always-available-variables), Agent Proxy logs a warning. The warning resembles `requested env variable <name> is not in allow list`. Agent Proxy omits the variable from the credential request, so Aembit denies the request. Add the variable name to the allowlist and restart the Agent Proxy or Aembit CLI process so the claim resolves.
* **Environment variable missing from the process** - Agent Proxy or Aembit CLI only sees variables in its own process environment. See [Configure custom environment variables for Agent Proxy](../../../deploy-install/advanced-options/agent-proxy/configure-custom-env-vars.md) for platform-specific injection guidance.

## Related docs

* [Configure custom environment variables for Agent Proxy](../../../deploy-install/advanced-options/agent-proxy/configure-custom-env-vars.md): how to inject custom variables and set the allowlist on each platform
* [Edge Component environment variables reference](../../../../reference/edge-components/edge-component-env-vars.md)
* [Create an OIDC ID Token Credential Provider](../oidc-id-token.md)
* [About the OIDC ID Token Credential Provider](../about-oidc-id-token.md)
* [Create a JWT-SVID Token Credential Provider](../spiffe-jwt-svid.md)
* [About the JWT-SVID Token Credential Provider](../about-spiffe-jwt-svid.md)
* [SAMLv2 Response Trust Provider](../../trust-providers/saml-response-trust-provider.md): the Trust Provider that validates the SAML 2.0 response the `${saml.response.*}` expressions read
* [Vault Dynamic Claims](dynamic-claims-vault.md) (for Vault-specific dynamic claims)
