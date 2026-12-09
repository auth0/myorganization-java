# Change Log

## [2.1.0](https://github.com/auth0/myorganization-java/tree/2.1.0) (2026-12-09)
[Full Changelog](https://github.com/auth0/myorganization-java/compare/2.0.1...2.1.0)

**Added**
- feat!: move organizationDetails().delete() to organization().delete(), drop read-only IdP request fields [\#79](https://github.com/auth0/myorganization-java/pull/79) ([fern-api[bot]](https://github.com/apps/fern-api))
    - Directory Provisioning: `organization().identityProviders().directoryProvisioning()`
    - IdP Connection Tests: `organization().identityProviders().tests()`
    - IdP Setup Instructions: `organization().configuration().identityProviderInstructions()` and `identityProviderProvisioningInstructions()`
    - Domains: `useForOrganizationDiscovery` on create, new `organization().domains().update()`, and `identityProviderAssociation` on `OrgDomain`
    - SCIM Tokens: `scopes` on `CreateIdpProvisioningScimTokenRequestContent`
    - Configuration: `organizationDeletionBehavior` and `useForOrganizationDiscovery` on `GetConfigurationResponseContent`
    - IdP Configs: `userAttributes` on OIDC, Okta, and SAML strategy configs
    - Retries: configurable `initialRetryDelayMillis`, `maxRetryDelayMillis`, and `retryJitterFactor` on the client, plus per-request `maxRetries` in `RequestOptions`
    - Gzip response decompression
    - `MyOrganizationApi` now implements `AutoCloseable`

**Breaking changes**
- feat!: move organizationDetails().delete() to organization().delete(), drop read-only IdP request fields [\#79](https://github.com/auth0/myorganization-java/pull/79) ([fern-api[bot]](https://github.com/apps/fern-api))
    - `organizationDetails().delete()` moved to `organization().delete()` following the delete endpoint's move from the Beta API to the EA API. The request is unchanged (`DELETE` on the base URL)
    - Removed read-only `id` and `accessLevel` fields from `IdpAdfsRequest`, `IdpGoogleAppsRequest`, `IdpOidcRequest`, `IdpOktaRequest`, `IdpPingFederateRequest`, `IdpSamlpRequest`, and `IdpWaadRequest`
    - `CreateIdpProvisioningScimTokenRequestContent.getTokenLifetime()` now returns `OptionalNullable<Integer>` (was `Optional<Integer>`), so an explicit `null` can be sent
    - `OrganizationClient` moved from `com.auth0.client.myorganization.organization` to `com.auth0.client.myorganization`; update explicit imports

## [2.0.1](https://github.com/auth0/myorganization-java/tree/2.0.1) (2026-12-07)
[Full Changelog](https://github.com/auth0/myorganization-java/compare/2.0.0...2.0.1)

**Added**
- Chore(deps): Bump com.fasterxml.jackson.datatype:jackson-datatype-jdk8 from 2.22.4 to 2.23.0 [\#77](https://github.com/auth0/myorganization-java/pull/77) ([dependabot[bot]](https://github.com/apps/dependabot))

**Security**
- Bump jackson version to 2.22.4 [\#71](https://github.com/auth0/myorganization-java/pull/71) ([tanya732](https://github.com/tanya732))

## [2.0.0](https://github.com/auth0/myorganization-java/tree/2.0.0) (2026-09-17)
[Full Changelog](https://github.com/auth0/myorganization-java/compare/1.0.0...2.0.0)

**Added**
- feat: add user stores, cross-app access, and SCIM provisioning [\#59](https://github.com/auth0/myorganization-java/pull/59) ([fern-api[bot]](https://github.com/apps/fern-api))
    - User Stores: `organization().userStores().list()`
    - Invitation Roles: `organization().invitations().roles().list()`
    - Delete Organization: `organizationDetails().delete()`
    - Cross-App Access: `CrossAppAccessResourceApp` and related config/status types
    - Third-party client access: `OrgThirdPartyClientAccessConfig` and related types
    - SCIM provisioning: `IdentityProvidersConfigProvisioningConfiguration` and per-strategy IdP config types
    - Member access levels: `OrganizationMemberAccessLevelEnum` (`none`, `readonly`, `limited`, `full`)
    - Pagination: `includeTotals` request param, plus `total` and `totalIsCapped` on paginated responses

**Breaking changes**
- feat: add user stores, cross-app access, and SCIM provisioning [\#59](https://github.com/auth0/myorganization-java/pull/59) ([fern-api[bot]](https://github.com/apps/fern-api))
    - Removed `Automatic`, `Manual`, and `FedMetadataXml` types; ADFS metadata type is now `IdpAdfsOptionsRequestFedMetadataXml`
    - `domains().identityProviders().get()` renamed to `list()`
    - `invitations().delete()` resignatured to a batch shape
    - `members().get()` now returns `OrgMemberBase` without `roles` — fetch roles via `members().roles().list()`
    - SAML IdP: `cert` renamed to `signingCert`, and additional fields are now required
    - ADFS IdP: `fedMetadataXml` is now required
    - `members().roles().unassign()` now calls `POST .../unassign-roles`

## [1.0.0](https://github.com/auth0/myorganization-java/tree/1.0.0) (2026-06-16)
[Full Changelog](https://github.com/auth0/myorganization-java/compare/1.0.0-beta.0...1.0.0)

**Added**
- Feat: Adds Organization Member, Roles and Invitation Management [\#36](https://github.com/auth0/myorganization-java/pull/36) ([fern-api[bot]](https://github.com/apps/fern-api))

## [1.0.0-beta.0](https://github.com/auth0/myorganization-java/tree/1.0.0-beta.0) (2026-04-09)

### Features

- **Organization Management** - Full SDK for managing Auth0 organization domains, identity providers, provisioning, and SCIM tokens.
- **Automatic Token Management** - `MyOrganizationClient` wraps the Fern-generated client with built-in token fetching, caching, and auto-refresh (60-second buffer before expiry).
- **Multiple Authentication Methods** - Flexible authentication options:
  - **Client Credentials** - OAuth2 client_credentials grant for M2M authentication.
  - **Private Key JWT** - Client assertion flow with RS256, RS384, RS512, ES256, ES384, ES512.
  - **Static Token** - For testing or pre-obtained tokens.
  - **Custom Token Provider** - Bring your own `TokenProvider` implementation.
- **OptionalNullable for PATCH Requests** - Three-state nullable semantics (`absent`, `null`, `present`) for partial updates.
- **Auth0 Telemetry** - Automatic `Auth0-Client` and `User-Agent` headers on every request.
- **Domain-Based URL Derivation** - Automatically derives the base URL and token endpoint from the Auth0 tenant domain.
- **Raw Response Access** - Access HTTP headers and status codes via `withRawResponse()`.
- **Configurable Retries** - Automatic retries with exponential backoff on 408, 429, and 5XX responses, respecting `Retry-After` and `X-RateLimit-Reset` headers.
- **Configurable Timeouts** - Client-level and per-request timeout configuration.
- **Custom Headers** - Add custom HTTP headers at the client or request level.

### Installation

**Gradle**

```groovy
implementation 'com.auth0:myorganization-java:1.0.0-beta.0'
```

**Maven**

```xml
<dependency>
    <groupId>com.auth0</groupId>
    <artifactId>myorganization-java</artifactId>
    <version>1.0.0-beta.0</version>
</dependency>
```

### Basic Usage

```java
import com.auth0.client.myorganization.auth.MyOrganizationClient;

MyOrganizationClient client = MyOrganizationClient.builder()
    .domain("acme.auth0.com")
    .clientCredentials("YOUR_CLIENT_ID", "YOUR_CLIENT_SECRET")
    .organization("org_abc123")
    .build();

System.out.println(client.organizationDetails().get());
```

### Dependencies

| Dependency | Version |
|---|---|
| OkHttp | 5.2.1 |
| Jackson Databind | 2.21.2 |
| Jackson Datatype JDK8 | 2.21.2 |
| Jackson Datatype JSR310 | 2.21.2 |
| Auth0 java-jwt | 4.4.0 |

**Runtime Requirements:**
- Java 8+
