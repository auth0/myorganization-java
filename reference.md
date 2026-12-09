# Reference
## Organization
<details><summary><code>client.organization.delete()</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently delete this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().delete();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## OrganizationDetails
<details><summary><code>client.organizationDetails.get() -> OrgDetailsRead</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details for this Organization, including display name and branding options. To learn more about Auth0 Organizations, read [Organizations](https://auth0.com/docs/manage-users/organizations).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizationDetails().get();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizationDetails.update(request) -> OrgDetailsRead</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update details for this Organization, such as display name and branding options. To learn more about Auth0 Organizations, read [Organizations](https://auth0.com/docs/manage-users/organizations).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizationDetails().update(
    OrgDetails
        .builder()
        .name("testorg")
        .displayName("Test Organization")
        .branding(
            OrgBranding
                .builder()
                .logoUrl("https://example.com/logo.png")
                .colors(
                    OrgBrandingColors
                        .builder()
                        .primary("#000000")
                        .pageBackground("#FFFFFF")
                        .build()
                )
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `OrgDetails` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Configuration
<details><summary><code>client.organization.configuration.get() -> GetConfigurationResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the My Organization API configuration. Returns the `allowed_strategies`, `connection_deletion_behavior`, `organization_deletion_behavior`, and (when enabled) `third_party_client_access` settings. Identifier attributes such as `user_attribute_profile_id` and `connection_profile_id` are not included. Cache this information, as it does not change frequently.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().configuration().get();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization UserStores
<details><summary><code>client.organization.userStores.list() -> ListUserStoresResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the user stores for the associated Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().userStores().list(
    ListOrganizationUserStoresRequestParameters
        .builder()
        .isEnabled(true)
        .memberAccessLevel(
            Arrays.asList(OrganizationAccessLevelEnum.NONE)
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**memberAccessLevel:** `Optional<OrganizationAccessLevelEnum>` — When present, only connections whose Organization Member Access Level matches one of the provided values are returned. Accepted values are full, limited, readonly and none.
    
</dd>
</dl>

<dl>
<dd>

**isEnabled:** `Optional<Boolean>` — Filter the returned list by enabled status. When `true`, only enabled items are returned; when `false`, only disabled items; when omitted, all items are returned.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Domains
<details><summary><code>client.organization.domains.list() -> SyncPagingIterable&amp;lt;OrgDomain&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all pending and verified domains for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().domains().list(
    ListOrganizationDomainsRequestParameters
        .builder()
        .from("from")
        .take(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**from:** `Optional<String>` — An optional cursor from which to start the selection (exclusive).
    
</dd>
</dl>

<dl>
<dd>

**take:** `Optional<Integer>` — Number of results per page. Defaults to 50.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.domains.create(request) -> OrgDomain</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a domain for an Auth0 Organization and optionally enable Organization Discovery for members during the user login flow
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().domains().create(
    CreateOrganizationDomainRequestContent
        .builder()
        .domain("acme.com")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domain:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**useForOrganizationDiscovery:** `Optional<Boolean>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.domains.get(domainId) -> OrgDomain</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the details of an Auth0 Organization domain using its unique domain ID, including the domain name and its current verification status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().domains().get("domain_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.domains.delete(domainId)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an Auth0 Organization domain using its unique domain ID, including all associated details and verification status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().domains().delete("domain_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.domains.update(domainId, request) -> OrgDomain</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an Auth0 Organization domain. Currently only `use_for_organization_discovery` can be updated. The value must be one of the `allowed_values` configured in the Organization Template.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().domains().update(
    "domain_id",
    UpdateOrganizationDomainRequestContent
        .builder()
        .useForOrganizationDiscovery(true)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**useForOrganizationDiscovery:** `Boolean` — Whether the domain is used for organization discovery. Must be one of the `allowed_values` configured in the Organization Template.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization IdentityProviders
<details><summary><code>client.organization.identityProviders.list() -> ListIdentityProvidersResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the comprehensive list of identity providers and their respective configurations associated with an Auth0 Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().list(
    ListOrganizationIdentityProvidersRequestParameters
        .builder()
        .isEnabled(true)
        .memberAccessLevel(
            Arrays.asList(OrganizationAccessLevelEnum.NONE)
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**memberAccessLevel:** `Optional<OrganizationAccessLevelEnum>` — When present, only connections whose Organization Member Access Level matches one of the provided values are returned. Accepted values are full, limited, readonly and none.
    
</dd>
</dl>

<dl>
<dd>

**isEnabled:** `Optional<Boolean>` — Filter the returned list by enabled status. When `true`, only enabled items are returned; when `false`, only disabled items; when omitted, all items are returned.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.create(request) -> IdpKnownResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new enterprise Identity Provider utilizing the specified configuration settings and details for this Auth0 Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().create(
    IdpKnownRequest.of(
        IdpOidcRequest
            .builder()
            .strategy(IdpOidcRequestStrategy.OIDC)
            .name("oidcIdp")
            .options(
                Optional.of(
                    IdpOidcOptionsRequest
                        .builder()
                        .type(IdpOidcOptionsTypeEnum.FRONT_CHANNEL)
                        .clientId("a8f3b2e7-5d1c-4f9a-8b0d-2e1c3a5b6f7d")
                        .discoveryUrl("https://{yourDomain}/.well-known/openid-configuration")
                        .clientSecret(Optional.of("KzQp2sVxR8nTgMjFhYcEWuLoIbDvUoC6A9B1zX7yWqFjHkGrP5sQdLmNp"))
                        .build()
                )
            )
            .domains(
                Optional.of(
                    Arrays.asList("mydomain.com")
                )
            )
            .displayName(Optional.of("OIDC IdP"))
            .showAsButton(Optional.of(true))
            .assignMembershipOnLogin(Optional.of(false))
            .isEnabled(Optional.of(true))
            .build()
    )
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `IdpKnownRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.get(idpId) -> IdpKnownResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().get("idp_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.delete(idpId)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an Identity Provider specified by ID from this Organization. This will remove the association and delete the underlying Identity Provider. Members will no longer be able to authenticate using this Identity Provider.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().delete("idp_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.update(idpId, request) -> IdpUpdateKnownResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the details of an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().update(
    "idp_id",
    IdpUpdateKnownRequest.of(
        IdpOidcUpdateRequest
            .builder()
            .displayName(Optional.of("OIDC IdP"))
            .showAsButton(Optional.of(true))
            .assignMembershipOnLogin(Optional.of(false))
            .isEnabled(Optional.of(true))
            .options(
                Optional.of(
                    IdpOidcOptionsRequest
                        .builder()
                        .type(IdpOidcOptionsTypeEnum.FRONT_CHANNEL)
                        .clientId("a8f3b2e7-5d1c-4f9a-8b0d-2e1c3a5b6f7d")
                        .discoveryUrl("https://{yourDomain}/.well-known/openid-configuration")
                        .clientSecret(Optional.of("KzQp2sVxR8nTgMjFhYcEWuLoIbDvUoC6A9B1zX7yWqFjHkGrP5sQdLmNp"))
                        .build()
                )
            )
            .build()
    )
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `IdpUpdateKnownRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.updateAttributes(idpId, request) -> IdpKnownResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Refresh the attribute mapping for an Identity Provider specified by ID for this Organization. Mappings are reset to the admin-defined defaults.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().updateAttributes(
    "idp_id",
    new HashMap<String, Object>() {{
        put("key", "value");
    }}
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `Map<String, Object>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.detach(idpId)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove an Identity Provider specified by ID from this Organization. This only removes the association; the underlying Identity Provider is not deleted. Members will no longer be able to authenticate using this Identity Provider.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().detach("idp_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Members
<details><summary><code>client.organization.members.list() -> SyncPagingIterable&amp;lt;OrgMember&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all members for this Organization. The `roles` field is only included for each member when the token also carries the `read:my_org:member_roles` scope; without that scope the `roles` field is omitted from the response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().members().list(
    ListOrganizationMembersRequestParameters
        .builder()
        .fields("fields")
        .includeFields(true)
        .from("from")
        .take(1)
        .includeTotals(true)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fields:** `Optional<String>` — Comma-separated list of fields to include or exclude (based on value provided for include_fields) in the result. Leave empty to retrieve all fields.
    
</dd>
</dl>

<dl>
<dd>

**includeFields:** `Optional<Boolean>` — Whether specified fields are to be included (true) or excluded (false). Defaults to true
    
</dd>
</dl>

<dl>
<dd>

**from:** `Optional<String>` — An optional cursor from which to start the selection (exclusive).
    
</dd>
</dl>

<dl>
<dd>

**take:** `Optional<Integer>` — Number of results per page. Defaults to 50.
    
</dd>
</dl>

<dl>
<dd>

**includeTotals:** `Optional<Boolean>` — When true, the response includes a 'total' count of items in the result set (reflecting any active filters), along with a 'total_is_capped' flag. The count is best-effort and capped at 1000; when the true size may be larger, 'total_is_capped' is true and 'total' is a lower bound. Omitted when not requested.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.members.get(userId) -> OrgMemberBase</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a member specified by user ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().members().get(
    "user_id",
    GetOrganizationMemberRequestParameters
        .builder()
        .fields("fields")
        .includeFields(true)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fields:** `Optional<String>` — Comma-separated list of fields to include or exclude (based on value provided for include_fields) in the result. Leave empty to retrieve all fields.
    
</dd>
</dl>

<dl>
<dd>

**includeFields:** `Optional<Boolean>` — Whether specified fields are to be included (true) or excluded (false). Defaults to true
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Memberships
<details><summary><code>client.organization.memberships.deleteMemberships(request)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove one member from this Organization. The underlying user account is not deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().memberships().deleteMemberships(
    DeleteOrganizationMembershipsRequestParameters
        .builder()
        .members(
            Arrays.asList("auth0|1234567890")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**members:** `List<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Invitations
<details><summary><code>client.organization.invitations.list() -> SyncPagingIterable&amp;lt;MemberInvitation&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all member invitations for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().invitations().list(
    ListMemberInvitationsRequestParameters
        .builder()
        .fields("fields")
        .includeFields(true)
        .from("from")
        .take(1)
        .sort("sort")
        .includeTotals(true)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fields:** `Optional<String>` — Comma-separated list of fields to include or exclude (based on value provided for include_fields) in the result. Leave empty to retrieve all fields. Note: you cannot filter on ticket_id and this value will only be returned when fields are not filtered.
    
</dd>
</dl>

<dl>
<dd>

**includeFields:** `Optional<Boolean>` — Whether specified fields are to be included (true) or excluded (false). Defaults to true
    
</dd>
</dl>

<dl>
<dd>

**from:** `Optional<String>` — An optional cursor from which to start the selection (exclusive).
    
</dd>
</dl>

<dl>
<dd>

**take:** `Optional<Integer>` — Number of results per page. Defaults to 50.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `Optional<String>` — Field to sort by. Use field:order where order is 1 for ascending and -1 for descending. Defaults to created_at:-1
    
</dd>
</dl>

<dl>
<dd>

**includeTotals:** `Optional<Boolean>` — When true, the response includes a 'total' count of items in the result set (reflecting any active filters), along with a 'total_is_capped' flag. The count is best-effort and capped at 1000; when the true size may be larger, 'total_is_capped' is true and 'total' is a lower bound. Omitted when not requested.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.invitations.create(request) -> List&amp;lt;MemberInvitation&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create one or more member invitations for this Organization. If an active invitation already exists for a user, generating a new invitation will automatically revoke any outstanding invitations for that user. Roles specified in the payload will be granted to the user upon acceptance of the invitation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().invitations().create(
    CreateMemberInvitationRequestContent
        .builder()
        .invitees(
            Arrays.asList(
                CreateMemberInvitationInvitee
                    .builder()
                    .email("user@example.com")
                    .roles(
                        Optional.of(
                            Arrays.asList("rol_0000000000000001")
                        )
                    )
                    .build()
            )
        )
        .inviter(
            MemberInvitationInviter
                .builder()
                .name("Allison the Admin")
                .build()
        )
        .identityProviderId("con_2CZPv6IY0gWzDaQJ")
        .ttlSec(3600)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**auth0CustomDomain:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**invitees:** `List<CreateMemberInvitationInvitee>` 
    
</dd>
</dl>

<dl>
<dd>

**inviter:** `Optional<MemberInvitationInviter>` 
    
</dd>
</dl>

<dl>
<dd>

**identityProviderId:** `Optional<String>` — Identity provider identifier. At least one of identity_provider_id or user_store_id must be provided.
    
</dd>
</dl>

<dl>
<dd>

**userStoreId:** `Optional<String>` — The user store to route the invitation through. At least one of identity_provider_id or user_store_id must be provided.
    
</dd>
</dl>

<dl>
<dd>

**ttlSec:** `Optional<Integer>` — Number of seconds for which the invitation is valid before expiration. If unspecified or set to 0, this value defaults to 604800 seconds (7 days). Max value: 2592000 seconds (30 days).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.invitations.delete(request)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revoke a set of member invitations specified by IDs for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().invitations().delete(
    DeleteMemberInvitationsRequestContent
        .builder()
        .invitations(
            Arrays.asList("uinv_0000000000000001", "uinv_0000000000000002", "uinv_0000000000000003")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invitations:** `List<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.invitations.get(invitationId) -> MemberInvitation</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a member invitation specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().invitations().get(
    "invitation_id",
    GetMemberInvitationRequestParameters
        .builder()
        .fields("fields")
        .includeFields(true)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invitationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fields:** `Optional<String>` — Comma-separated list of fields to include or exclude (based on value provided for include_fields) in the result. Leave empty to retrieve all fields. Note: you cannot filter on ticket_id and this value will only be returned when fields are not filtered.
    
</dd>
</dl>

<dl>
<dd>

**includeFields:** `Optional<Boolean>` — Whether specified fields are to be included (true) or excluded (false). Defaults to true
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Roles
<details><summary><code>client.organization.roles.list() -> SyncPagingIterable&amp;lt;Role&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the list of roles available for binding to members and invitations for this Organization. Only roles made visible to this Organization by the Tenant Admin are returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().roles().list(
    ListRolesRequestParameters
        .builder()
        .from("from")
        .take(1)
        .name("name")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**from:** `Optional<String>` — An optional cursor from which to start the selection (exclusive).
    
</dd>
</dl>

<dl>
<dd>

**take:** `Optional<Integer>` — Number of results per page. Defaults to 50.
    
</dd>
</dl>

<dl>
<dd>

**name:** `Optional<String>` — An optional filter on the name (case-insensitive).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Configuration IdentityProviders
<details><summary><code>client.organization.configuration.identityProviders.get() -> IdentityProvidersConfig</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the [Connection Profile](https://auth0.com/docs/authenticate/enterprise-connections/connection-profile) for this application. When a User Attribute Profile is configured, each strategy also includes `user_attributes`: the fields an administrator must configure in their identity provider for that strategy, available before an identity provider exists. You should cache this information as it does not change frequently.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().configuration().identityProviders().get();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Configuration IdentityProviderInstructions
<details><summary><code>client.organization.configuration.identityProviderInstructions.get(strategy) -> GetIdentityProviderInstructionsResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the step-by-step instructions a client should render to guide an administrator through creating an identity provider of the given strategy. The response describes an ordered list of pages, each containing an ordered list of content items. Content items are either Markdown prose or a reference to an interactive component the client is responsible for rendering. Instructions do not depend on any existing identity provider, so you should cache this information; it does not change frequently.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().configuration().identityProviderInstructions().get(
    IdpStrategyEnum.ADFS,
    GetIdentityProviderInstructionsRequestParameters
        .builder()
        .locale(IdpInstructionsLocaleEnum.EN)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**strategy:** `IdpStrategyEnum` — The identity provider strategy.
    
</dd>
</dl>

<dl>
<dd>

**locale:** `Optional<IdpInstructionsLocaleEnum>` — The language the instructions should be returned in. Defaults to `en`. If instructions have not yet been translated into the requested locale, `en` is returned.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Configuration IdentityProviderProvisioningInstructions
<details><summary><code>client.organization.configuration.identityProviderProvisioningInstructions.get(strategy) -> GetIdentityProviderProvisioningInstructionsResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the step-by-step instructions a client should render to guide an administrator through setting up user provisioning for an identity provider of the given strategy. The response describes an ordered list of pages, each containing an ordered list of content items. Content items are either Markdown prose or a reference to an interactive component the client is responsible for rendering; components such as the SCIM endpoint URL and the bearer token are named rather than inlined, because the instructions themselves carry no organization-specific data. Instructions do not depend on any existing identity provider, so you should cache this information; it does not change frequently.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().configuration().identityProviderProvisioningInstructions().get(
    IdpStrategyEnum.ADFS,
    GetIdentityProviderProvisioningInstructionsRequestParameters
        .builder()
        .locale(IdpInstructionsLocaleEnum.EN)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**strategy:** `IdpStrategyEnum` — The identity provider strategy.
    
</dd>
</dl>

<dl>
<dd>

**locale:** `Optional<IdpInstructionsLocaleEnum>` — The language the instructions should be returned in. Defaults to `en`. If instructions have not yet been translated into the requested locale, `en` is returned.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Domains Verify
<details><summary><code>client.organization.domains.verify.create(domainId) -> OrgDomain</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Initiate the verification process for a domain specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().domains().verify().create("domain_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Domains IdentityProviders
<details><summary><code>client.organization.domains.identityProviders.list(domainId) -> ListDomainIdentityProvidersResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the list of Identity Providers associated with a domain specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().domains().identityProviders().list("domain_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization IdentityProviders Domains
<details><summary><code>client.organization.identityProviders.domains.create(idpId, request) -> CreateIdpDomainResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Associate a domain with an Identity Provider specified by ID for this Organization. The domain must be claimed and verified.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().domains().create(
    "idp_id",
    CreateIdpDomainRequestContent
        .builder()
        .domain("my-domain.com")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**domain:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.domains.delete(idpId, domain)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a domain specified by name from an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().domains().delete("idp_id", "domain");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**domain:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization IdentityProviders Provisioning
<details><summary><code>client.organization.identityProviders.provisioning.get(idpId) -> GetIdPProvisioningConfigResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the Provisioning Configuration for an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().provisioning().get("idp_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.provisioning.create(idpId) -> CreateIdPProvisioningConfigResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new Provisioning Configuration for an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().provisioning().create("idp_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.provisioning.delete(idpId)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete the Provisioning Configuration for an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().provisioning().delete("idp_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.provisioning.updateAttributes(idpId, request) -> GetIdPProvisioningConfigResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Refresh the attribute mapping for the Provisioning Configuration of an Identity Provider specified by ID for this Organization. Mappings are reset to the admin-defined defaults.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().provisioning().updateAttributes(
    "idp_id",
    new HashMap<String, Object>() {{
        put("key", "value");
    }}
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `Map<String, Object>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization IdentityProviders DirectoryProvisioning
<details><summary><code>client.organization.identityProviders.directoryProvisioning.get(idpId) -> DirectoryProvisioningConfig</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the Directory Provisioning Configuration for an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().directoryProvisioning().get("idp_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.directoryProvisioning.create(idpId, request) -> CreateDirectoryProvisioningResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Start the Google Workspace directory provisioning consent flow for an Identity Provider specified by ID for this Organization. Returns a `provisioning_ticket_url` — an Auth0-hosted ticket URL that the Organization administrator opens in a new tab, which redirects to the Google admin-consent screen to grant access. The directory synchronization configuration is not created at this point — it is created only once consent completes, which is detected by polling `POST /identity-providers/{idp_id}/directory-provisioning/verify`. Calling this endpoint again while a flow is in progress returns the existing ticket URL rather than starting a new one.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().directoryProvisioning().create(
    "idp_id",
    new HashMap<String, Object>() {{
        put("key", "value");
    }}
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `Map<String, Object>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.directoryProvisioning.delete(idpId)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete the Directory Provisioning Configuration for an Identity Provider specified by ID for this Organization. Succeeds with 204 even if no Directory Provisioning Configuration exists.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().directoryProvisioning().delete("idp_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.directoryProvisioning.update(idpId, request) -> DirectoryProvisioningConfig</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the Directory Provisioning Configuration for an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().directoryProvisioning().update(
    "idp_id",
    UpdateDirectoryProvisioningRequestContent
        .builder()
        .synchronizeAutomatically(true)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**synchronizeAutomatically:** `Optional<Boolean>` — Enable or disable periodic automatic synchronization.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.directoryProvisioning.verify(idpId, request) -> VerifyDirectoryProvisioningResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Poll the status of the Google Workspace directory provisioning consent flow for an Identity Provider specified by ID for this Organization, at a minimum interval of 5000 ms. Returns `waiting` until the administrator completes consent, then `complete` once the directory synchronization configuration exists (with automatic synchronization initially disabled).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().directoryProvisioning().verify(
    "idp_id",
    new HashMap<String, Object>() {{
        put("key", "value");
    }}
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `Map<String, Object>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization IdentityProviders Tests
<details><summary><code>client.organization.identityProviders.tests.create(idpId, request) -> CreateIdpTestResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Start a test of an Identity Provider specified by ID for this Organization. The test is created with status `in_progress`. Open the returned `test_url` to sign in with the Identity Provider; once sign-in completes, the status changes to `success` or `error`. If sign-in is not completed, the test remains `in_progress` until it expires. Retrieve the result by polling `GET /identity-providers/{idp_id}/tests/{test_id}`. Tests expire at `expires_at` and are then no longer available. Each call starts a new test; to retry a test (for example, if the URL expired or the tab was blocked), call this endpoint again. Only one test is kept per Identity Provider in the Organization: starting a test replaces the previous one, whose `id` and `test_url` stop working.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().tests().create(
    "idp_id",
    new HashMap<String, Object>() {{
        put("key", "value");
    }}
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `Map<String, Object>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.tests.get(idpId, testId) -> GetIdpTestResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve an Identity Provider test specified by ID, as returned by `POST /identity-providers/{idp_id}/tests`. Clients should poll at an interval of approximately 5000 ms until a terminal status (`success` or `error`) is returned. Tests expire at `expires_at`; once a test expires, or is replaced because a newer test was started for the same Identity Provider, this endpoint returns `404`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().tests().get("idp_id", "test_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**testId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization IdentityProviders Provisioning ScimTokens
<details><summary><code>client.organization.identityProviders.provisioning.scimTokens.list(idpId) -> ListIdpProvisioningScimTokensResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of [SCIM tokens](https://auth0.com/docs/authenticate/protocols/scim/configure-inbound-scim#scim-endpoints-and-tokens) for the Provisioning Configuration of an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().provisioning().scimTokens().list("idp_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.provisioning.scimTokens.create(idpId, request) -> IdpScimTokenCreate</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new SCIM token for the Provisioning Configuration of an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().provisioning().scimTokens().create(
    "idp_id",
    CreateIdpProvisioningScimTokenRequestContent
        .builder()
        .tokenLifetime(86400)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**tokenLifetime:** `Optional<Integer>` — Lifetime of the token in seconds. If omitted, the connection profile's default expiry applies, or its maximum allowed expiry if no default is set; if neither is set, the token does not expire. Set to null for a non-expiring token; this is rejected if the connection profile sets a maximum allowed expiry.
    
</dd>
</dl>

<dl>
<dd>

**scopes:** `Optional<List<IdentityProvidersConfigProvisioningConfigurationScimTokensScopesEnum>>` — The scopes of the token. Must be a subset of the scopes allowed by the connection profile. Defaults to all the scopes allowed by the connection profile.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.provisioning.scimTokens.get(idpId, idpScimTokenId) -> IdpScimTokenBase</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the metadata of a SCIM token specified by token ID for the Provisioning Configuration of an Identity Provider specified by ID for this Organization. The token value is never returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().provisioning().scimTokens().get("idp_id", "idp_scim_token_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**idpScimTokenId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.identityProviders.provisioning.scimTokens.delete(idpId, idpScimTokenId)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revoke a SCIM token specified by token ID for the Provisioning Configuration of an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().identityProviders().provisioning().scimTokens().delete("idp_id", "idp_scim_token_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**idpScimTokenId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Invitations Roles
<details><summary><code>client.organization.invitations.roles.list(invitationId) -> GetMemberInvitationRolesResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the roles assigned to a member invitation specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().invitations().roles().list("invitation_id");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invitationId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Members Roles
<details><summary><code>client.organization.members.roles.list(userId) -> SyncPagingIterable&amp;lt;Role&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of roles assigned to a member specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().members().roles().list(
    "user_id",
    ListOrgMemberRolesRequestParameters
        .builder()
        .from("from")
        .take(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**from:** `Optional<String>` — An optional cursor from which to start the selection (exclusive).
    
</dd>
</dl>

<dl>
<dd>

**take:** `Optional<Integer>` — Number of results per page. Defaults to 50.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.members.roles.assign(userId, request)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Assign roles to a member specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().members().roles().assign(
    "user_id",
    OrganizationMemberRolesChangeRequestContent
        .builder()
        .roleIds(
            Arrays.asList("rol_SO2j0sFo9NFa3F9w")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `OrganizationMemberRolesChangeRequestContent` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organization.members.roles.unassign(userId, request)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove roles from a member specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organization().members().roles().unassign(
    "user_id",
    OrganizationMemberRolesChangeRequestContent
        .builder()
        .roleIds(
            Arrays.asList("rol_SO2j0sFo9NFa3F9w")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `OrganizationMemberRolesChangeRequestContent` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

