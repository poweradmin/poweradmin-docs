# SAML Authentication

Poweradmin supports SAML 2.0 for single sign-on (SSO) authentication with enterprise identity providers like Azure AD, Okta, Auth0, and Keycloak.

## Overview

SAML (Security Assertion Markup Language) allows users to authenticate using their organization's identity provider. When enabled, users see additional "Sign in with..." buttons on the login page.

Key features:

- Automatic user provisioning from SAML assertions
- Link SAML accounts to existing users by email
- Sync user information from SAML attributes
- Map SAML groups/roles to Poweradmin permission templates
- Support for multiple providers simultaneously
- SP metadata generation for easy IdP configuration

## Requirements

### `interface.application_url` must be set

SAML needs it to derive the SP URLs. The `entityID`, ACS and SLO URLs advertised to the identity provider are built from `interface.application_url` alone, and no request header is consulted. With it unset and no explicit `sp` URLs configured, SAML login and `/saml/metadata` fail with:

```
Error generating SAML metadata: interface.application_url must be configured before SAML
can be used: it defines the entityID and ACS URL advertised to the identity provider.
```

Set it to the full public URL of the install:

```php
'interface' => [
    'application_url' => 'https://dns.example.com/poweradmin',
],
```

Alternatively, set `sp.entity_id`, `sp.assertion_consumer_service_url` and `sp.single_logout_service_url` explicitly (see [Service Provider Configuration](#service-provider-sp-configuration)). Those are then used as given and nothing is derived, so `application_url` is not required for SAML.

From 4.5.2 and 4.6.0 these advertised URLs are also what an incoming message is checked against: a response must have been sent to the ACS URL, and a logout request to the SLS URL. Earlier versions rebuilt the expected URL from the request PHP received, so a port mapping or proxy in front of PHP made every response fail (see [Response "received at" the wrong URL](#response-received-at-the-wrong-url)).

`interface.base_url` is also still accepted as a source for the derived SP URLs. It is a legacy fallback kept so that installs which set it by hand are not broken; prefer `interface.application_url` for new configuration.

Earlier versions derived the host from the web server's `SERVER_NAME` when this was empty. That fallback was removed in 4.2.6, 4.3.5, 4.4.1 and 4.5.0; on earlier releases of those lines the host is still derived from the request. After the removal: under the official Docker image (FrankenPHP/Caddy) and under Apache's default `UseCanonicalName Off`, `SERVER_NAME` comes from the client's `Host` header, so a forged header could advertise an attacker's ACS URL to an IdP that consumes SP metadata dynamically.

### Install `ext-gmp` for SAML

The PHP `gmp` extension is optional but recommended when SAML is on. The signature code behind SAML (phpseclib, through xmlseclibs) does its big-number work in GMP when it is loaded. Without it, a signed message that embeds a certificate can take much longer to process, which a hostile sender could use to tie up PHP workers. With `gmp` loaded the cost is negligible. The official Docker image includes it from 4.2.9, 4.3.8, 4.4.4, 4.5.2 and 4.6.0.

### HTTPS for the ACS URL *(v4.6.0+)*

From 4.6.0 Poweradmin accepts a SAML response only as the answer to a sign-in started from the same browser. The request id travels in a short-lived `__Host-saml_flow` cookie, which browsers only keep over HTTPS (or on `localhost`), because the identity provider's POST to `/saml/acs` arrives without the session cookie.

If users reach Poweradmin over plain HTTP on any other host, or you rely on sign-ins started from the identity provider's portal (IdP-initiated SSO), set `'allow_idp_initiated' => true` on that provider. It restores the pre-4.6.0 behaviour for that provider only. Responses are still checked for signature, audience and validity window.

The setting is also in 4.4.3 and 4.5.1, where it defaults to `true` so that upgrading does not change how sign-in works. Set it to `false` to refuse responses that were not started from the same browser; this needs HTTPS, as above.

## Global Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `saml.enabled` | false | Enable SAML authentication |
| `saml.auto_provision` | true | Auto-create users from SAML assertions |
| `saml.link_by_email` | true | Link SAML accounts to existing users by email |
| `saml.sync_user_info` | true | Sync user info on each login |
| `saml.require_verified_email` | false | Refuse email linking when the assertion carries no `email_verified` attribute (`settings.php` only, no Docker variable) |
| `saml.default_permission_template` | "Guest" | Default permission template for new users |
| `saml.required_attributes` | `[]` | Only admit logins whose attributes match (v4.6.0+). See [Requiring attributes](#requiring-attributes-v460) |

### Switching SAML off ends existing sessions *(v4.4.4, v4.5.2, v4.6.0+)*

Setting `saml.enabled` to false, or disabling a provider by setting its `enabled` to false or removing it from `saml.providers`, logs out everyone signed in through it on their next request. Before you switch SAML off, make sure at least one administrator can sign in with a password: an administrator created only through SAML cannot sign in with a password and is locked out until SAML is turned back on or a password is set for them.

### Superuser rights are never provisioned from an identity provider

`saml.allow_superuser_provisioning` (default `false`, added in 4.5.0) blocks two ways an
IdP claim could otherwise mint a global administrator:

- a `permission_template_mapping` entry pointing at a template that grants
  `user_is_ueberuser`, and
- a `group_mapping` entry pointing at a Poweradmin group whose template grants it - note
  the installer ships an `Administrators` group bound to exactly such a template.

With the default in place, both are refused and logged. If your deployment genuinely
relies on the IdP deciding who is an administrator, set the flag to `true`; otherwise
grant administrator rights in Poweradmin itself, where an existing administrator has to
act.

### Account linking and template resolution

`saml.default_permission_template` must name a template that exists. When a new
user matches no group mapping and the named template cannot be found, provisioning
is refused rather than falling back to an arbitrary template - the lowest template
id is normally the bundled Administrator template.

`saml.link_by_email` only links an incoming identity to an existing local account when:

- the assertion carries no `email_verified` claim, or carries one that is true. An
  address the provider has not vouched for is not treated as proof of identity.
- the matched local account does not hold `user_is_ueberuser`. A superuser account
  is never claimed by email; link it explicitly by subject instead.
- the matched local account is not already linked to another NameID at the same
  provider. An address match never moves an existing link to a new identity.
  If your provider really did change the NameID for a user, delete that user's row
  for the provider from `saml_user_links`; the next login then links by email again.
- the matched local account does not sign in through LDAP or a web server header (remote_user), and has no local password. If it does, the whole sign-in is refused and no account is created, so users you are moving from local passwords to SSO must have the password or the address cleared first.

Each check is logged when it blocks a link, so a login that stops working after
an upgrade can be traced in the application log. Since 4.6.0 a link made without an
`email_verified` claim is also logged as a warning; set `saml.require_verified_email`
to refuse such links.

A new account created at sign-in gets no email address when another account already holds it (compared without regard to case), or, with `saml.require_verified_email` on, when the provider has not verified it. The account is still created and a warning is logged. This keeps one address per account, so password reset keeps working for the existing holder. Since 4.4.4 (held addresses only), 4.5.2 and 4.6.0.

### Requiring attributes *(v4.6.0+)*

`saml.required_attributes` admits only users whose assertion carries the given attribute
values. SAML sends every attribute as a list, so the configured value must be one of its
entries. Use the attribute names your IdP sends, the same ones `user_mapping` uses:

```php
'saml' => [
    'required_attributes' => [
        'department' => 'it',
    ],
],
```

The rules are the same as for [OIDC required claims](oidc.md#requiring-claims-v460): values
are compared whole and case matters, the check runs before the account lookup so it also
applies to linked users, and a malformed setting refuses every SAML login. In Docker, set
`PA_SAML_REQUIRED_ATTRIBUTES=department=it`.

## Permission Template Mapping

Map SAML groups/roles to Poweradmin permission templates:

```php
'saml' => [
    'enabled' => true,
    'permission_template_mapping' => [
        'poweradmin-admins' => 'Administrator',
        'dns-operators' => 'DNS Operator',
        'dns-viewers' => 'Read Only',
    ],
],
```

## Group Membership Mapping

From 4.6.0, sign-in sync never demotes or removes the last active super admin. It skips that change and logs a warning on every login until another super admin exists. See [Users and Roles](../user-guide/users-roles.md#understanding-uberuser-status).

Separate from permission templates, you can also map SAML groups to Poweradmin groups. This controls zone ownership and access through group membership.

Key differences from permission template mapping:

- `permission_template_mapping` assigns **one** permission template per user
- `group_mapping` assigns **multiple** Poweradmin groups per user

```php
'saml' => [
    'enabled' => true,
    'group_mapping' => [
        'external-admins' => 'Administrators',
        'dns-managers' => 'Zone Managers',
        'dns-editors' => 'Editors',
        'dns-viewers' => 'Viewers',
        'dns-guests' => 'Guests',
    ],
],
```

A single SAML group can also be mapped to multiple Poweradmin groups by giving an array as the value (added in 4.4.0). The user is added to every Poweradmin group listed:

```php
'group_mapping' => [
    'team1' => ['Editors', 'Viewers'],
    'team2' => ['Editors'],
    'platform-admins' => 'Administrators', // single-value form still works
],
```

Predefined Poweradmin groups:

- **Administrators** - Full administrative access to all system functions
- **Zone Managers** - Full zone management including creation, editing, and deletion
- **Editors** - Edit zone records but cannot modify SOA and NS records
- **Viewers** - Read-only access to zones with search capability
- **Guests** - Temporary group with no permissions (awaiting approval)

> **Note:** Both `permission_template_mapping` and `group_mapping` read from the same SAML attribute specified by `user_mapping.groups`. Group memberships are re-evaluated on every login - users are added to or removed from mapped groups based on their current SAML assertion.

## Service Provider (SP) Configuration

Poweradmin acts as a SAML Service Provider. Configure SP settings in the `sp` section:

| Setting | Default | Description |
|---------|---------|-------------|
| `sp.entity_id` | (auto) | SP Entity ID (defaults to `{interface.application_url}/saml/metadata`) |
| `sp.assertion_consumer_service_url` | (auto) | ACS URL (defaults to `{interface.application_url}/saml/acs`) |
| `sp.single_logout_service_url` | (auto) | SLO URL (defaults to `{interface.application_url}/saml/sls`) |
| `sp.name_id_format` | emailAddress | NameID format |
| `sp.x509cert` | "" | SP certificate for signing (optional) |
| `sp.private_key` | "" | SP private key for signing (optional) |

```php
'saml' => [
    'enabled' => true,
    'sp' => [
        'entity_id' => 'https://poweradmin.example.com/saml/metadata',
        'name_id_format' => 'urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress',
    ],
],
```

## SP Metadata

Poweradmin can generate SP metadata for your identity provider. Access it at:

```
https://your-poweradmin.com/saml/metadata?provider={provider-id}
```

For example: `https://your-poweradmin.com/saml/metadata?provider=azure`. With no `provider` parameter the first configured provider is used.

> **Note:** The SP entity ID is the bare `https://your-poweradmin.com/saml/metadata`, with no provider suffix. The query parameter only selects which IdP the generated document is tailored for.

## Provider Configuration

Each provider requires IdP-specific configuration. The provider key (the array key) may contain only letters, digits and underscores; other keys are rejected with "Invalid SAML provider".

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Display label for the provider. The provider identifier is the array key, not this field |
| `display_name` | No | Text shown on login button. Falls back to `name`, then to the provider key |
| `entity_id` | Yes | IdP Entity ID |
| `sso_url` | Yes | IdP Single Sign-On URL |
| `slo_url` | No | IdP Single Logout URL |
| `x509cert` | Required | IdP X.509 certificate (PEM string, with or without `-----BEGIN CERTIFICATE-----`/`-----END CERTIFICATE-----` headers and line breaks). Without it no sign-in succeeds, because the SAML library cannot verify any signature and rejects the response. The Docker entrypoint refuses to start without it |
| `user_mapping` | No | Map SAML attributes to user fields. Missing keys default to `username`, `email`, `firstName`, `lastName`, `displayName` and `groups` |
| `allow_idp_initiated` | No | Accept responses that do not answer a sign-in started in Poweradmin: IdP-initiated SSO, or installs not served over HTTPS. Default `false` from 4.6.0, `true` on 4.4.3 and 4.5.1 |

### Azure AD (SAML)

1. In Azure Portal, go to Enterprise Applications > New Application
2. Create a non-gallery application
3. Configure Single Sign-On > SAML
4. Set Entity ID: `https://your-poweradmin.com/saml/metadata` (no provider suffix - it must match the SP entity ID exactly, or the assertion is rejected on audience mismatch)
5. Set Reply URL (ACS): `https://your-poweradmin.com/saml/acs`
6. Download the Certificate (Base64)

    ```php
    'saml' => [
        'enabled' => true,
        'providers' => [
            'azure' => [
                'name' => 'Microsoft Azure AD',
                'display_name' => 'Sign in with Microsoft',
                'entity_id' => 'https://sts.windows.net/{tenant-id}/',
                'sso_url' => 'https://login.microsoftonline.com/{tenant-id}/saml2',
                'slo_url' => 'https://login.microsoftonline.com/{tenant-id}/saml2',
                'x509cert' => 'MIICnTCCAYUCBgF...', // Base64 cert body, or a full PEM string
                'user_mapping' => [
                    'username' => 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name',
                    'email' => 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress',
                    'first_name' => 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname',
                    'last_name' => 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname',
                    'display_name' => 'http://schemas.microsoft.com/identity/claims/displayname',
                    'groups' => 'http://schemas.microsoft.com/ws/2008/06/identity/claims/groups',
                ],
            ],
        ],
    ],
    ```

### Okta (SAML)

1. In Okta Admin Console, go to Applications > Create App Integration
2. Select SAML 2.0
3. Set Single Sign-On URL: `https://your-poweradmin.com/saml/acs`
4. Set Audience URI (SP Entity ID): `https://your-poweradmin.com/saml/metadata` (no provider suffix)
5. Configure attribute statements
6. Download the IdP metadata or certificate

    ```php
    'saml' => [
        'enabled' => true,
        'providers' => [
            'okta' => [
                'name' => 'Okta',
                'display_name' => 'Sign in with Okta',
                'entity_id' => 'http://www.okta.com/{app-id}',
                'sso_url' => 'https://{domain}.okta.com/app/{app-name}/{app-id}/sso/saml',
                'slo_url' => 'https://{domain}.okta.com/app/{app-name}/{app-id}/slo/saml',
                'x509cert' => 'MIIDpDCCAoygAwIBAgIGAX...', // Certificate
                'user_mapping' => [
                    'username' => 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name',
                    'email' => 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress',
                    'first_name' => 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname',
                    'last_name' => 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname',
                    'groups' => 'http://schemas.xmlsoap.org/claims/Group',
                ],
            ],
        ],
    ],
    ```

### Auth0 (SAML)

1. In Auth0 Dashboard, go to Applications > Create Application
2. Enable SAML2 Web App addon
3. Configure SAML settings
4. Download IdP metadata

    ```php
    'saml' => [
        'enabled' => true,
        'providers' => [
            'auth0' => [
                'name' => 'Auth0',
                'display_name' => 'Sign in with Auth0',
                'entity_id' => 'urn:auth0:{tenant}:{connection}',
                'sso_url' => 'https://{tenant}.auth0.com/samlp/{client-id}',
                'slo_url' => 'https://{tenant}.auth0.com/samlp/{client-id}/logout',
                'x509cert' => 'MIIDDTCCAfWgAwIBAgIJAP...', // Certificate
                'user_mapping' => [
                    'username' => 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier',
                    'email' => 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress',
                    'first_name' => 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname',
                    'last_name' => 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname',
                    'groups' => 'http://schemas.auth0.com/roles',
                ],
            ],
        ],
    ],
    ```

### Keycloak (SAML)

1. In Keycloak Admin Console, create a new Client
2. Set Client Protocol to "saml"
3. Set Client ID: `https://your-poweradmin.com/saml/metadata` (Keycloak uses the client ID as the SP entity ID, so it must carry no provider suffix)
4. Configure endpoints and download certificate

    ```php
    'saml' => [
        'enabled' => true,
        'providers' => [
            'keycloak' => [
                'name' => 'Keycloak',
                'display_name' => 'Sign in with Keycloak',
                'entity_id' => 'https://keycloak.example.com/realms/{realm}',
                'sso_url' => 'https://keycloak.example.com/realms/{realm}/protocol/saml',
                'slo_url' => 'https://keycloak.example.com/realms/{realm}/protocol/saml',
                'x509cert' => 'MIIClTCCAX0CBgF...', // Certificate
                'user_mapping' => [
                    'username' => 'username',
                    'email' => 'email',
                    'first_name' => 'firstName',
                    'last_name' => 'lastName',
                    'display_name' => 'name',
                    'groups' => 'groups',
                ],
            ],
        ],
    ],
    ```

### Generic SAML Provider

For other SAML identity providers:

```php
'saml' => [
    'enabled' => true,
    'providers' => [
        'custom' => [
            'name' => 'Custom SAML IdP',
            'display_name' => 'Sign in with SSO',
            'entity_id' => 'https://idp.example.com/metadata',
            'sso_url' => 'https://idp.example.com/sso',
            'slo_url' => 'https://idp.example.com/slo',
            'x509cert' => 'MIIDpDCCAoygAwIBAgIGAX...',
            'user_mapping' => [
                'username' => 'uid',
                'email' => 'email',
                'first_name' => 'firstName',
                'last_name' => 'lastName',
                'display_name' => 'displayName',
                'groups' => 'groups',
            ],
            'security' => [
                'wantAssertionsSigned' => true,
                'wantNameId' => true,
            ],
        ],
    ],
],
```

## User Mapping

SAML attributes are mapped to Poweradmin user fields. Common attribute formats:

**XML URI Format** (Azure AD, Okta, Auth0):

```
http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress
http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname
http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname
```

**Simple Format** (Keycloak):

```
email
firstName
lastName
```

| Poweradmin Field | Description |
|------------------|-------------|
| `username` | User's login name |
| `email` | Email address |
| `first_name` | First name |
| `last_name` | Last name |
| `display_name` | Display name |
| `groups` | Group/role memberships |

## Security Settings

Configure security options per provider:

```php
'security' => [
    'nameIdEncrypted' => false,
    'authnRequestsSigned' => false,
    'logoutRequestSigned' => false,
    'logoutResponseSigned' => false,
    'signMetadata' => false,
    'wantAssertionsSigned' => true,
    'wantNameId' => true,
    'wantAssertionsEncrypted' => false,
    'signatureAlgorithm' => 'http://www.w3.org/2001/04/xmldsig-more#rsa-sha256',
    'digestAlgorithm' => 'http://www.w3.org/2001/04/xmlenc#sha256',
],
```

Anything you set here overrides the derived defaults below.

| Setting | Default | Description |
|---------|---------|-------------|
| `wantAssertionsSigned` | true when the provider has an `x509cert`, otherwise false | Require signed assertions |
| `wantNameId` | true | Require NameID in assertions |
| `authnRequestsSigned` | true when `sp.private_key` is set, otherwise false | Sign authentication requests |
| `logoutRequestSigned` | true when `sp.private_key` is set, otherwise false | Sign logout requests |
| `logoutResponseSigned` | true when `sp.private_key` is set, otherwise false | Sign logout responses |
| `signMetadata` | true when `sp.private_key` is set, otherwise false | Sign the generated SP metadata |
| `signatureAlgorithm` | rsa-sha256 | Signature algorithm |
| `allowRSA15KeyTransport` | false | Accept assertions and NameIDs encrypted with RSA 1.5 key transport (v4.6.0, 4.5.2, 4.4.4, 4.3.8, 4.2.9) |
| `allowCBCEncryption` | true | Accept AES-CBC encrypted content; `false` accepts only AES-GCM (v4.6.0, 4.5.2, 4.4.4, 4.3.8, 4.2.9) |

Signing therefore switches on by itself once you configure an SP key and certificate, and assertion signing is required as soon as the provider has an IdP certificate configured.

### Encrypted assertions and older identity providers *(v4.6.0, 4.5.2, 4.4.4, 4.3.8, 4.2.9)*

These releases ship php-saml 4.4 with xmlseclibs 4, which fixes several signature and decryption flaws in older xmlseclibs versions. It also refuses assertions and NameIDs encrypted with RSA 1.5 key transport. This only matters when the identity provider encrypts assertions or NameIDs for Poweradmin, which needs an SP key and certificate; signed-only setups are not affected. If an older identity provider can only use RSA 1.5, sign-in fails after the upgrade with "Authentication failed" and `RSA-1.5 key transport is disabled` in the log. In that case switch the provider to RSA-OAEP, or allow RSA 1.5 for that provider:

```php
'security' => [
    'allowRSA15KeyTransport' => true,
],
```

`allowCBCEncryption` (default `true`) controls whether AES-CBC encrypted content is still accepted; set it to `false` to accept only AES-GCM.

## SP Signing (Optional)

For IdPs that require signed requests, generate a certificate and key:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout sp-private.key \
  -out sp-certificate.crt \
  -subj "/CN=poweradmin-sp"
```

Configure in settings:

```php
'saml' => [
    'sp' => [
        'x509cert' => file_get_contents('/path/to/sp-certificate.crt'),
        'private_key' => file_get_contents('/path/to/sp-private.key'),
    ],
],
```

## Docker Configuration

Use environment variables with the `PA_SAML_` prefix:

```yaml
environment:
  PA_APPLICATION_URL: "https://dns.example.com"
  PA_SAML_ENABLED: "true"
  PA_SAML_AUTO_PROVISION: "true"
  PA_SAML_AZURE_ENABLED: "true"
  PA_SAML_AZURE_ENTITY_ID: "https://sts.windows.net/tenant-id/"
  PA_SAML_AZURE_SSO_URL: "https://login.microsoftonline.com/tenant-id/saml2"
```

> **Note:** SAML needs a URL source. From 4.2.6, 4.3.5, 4.4.1 and 4.5.0 the container exits at startup unless one of `PA_APPLICATION_URL`, `PA_BASE_URL`, or all three of `PA_SAML_SP_ENTITY_ID`, `PA_SAML_SP_ACS_URL` and `PA_SAML_SP_SLS_URL` is set. At least one provider must also be enabled - `PA_SAML_AZURE_ENABLED` above - or startup fails with "SAML is enabled but no SAML providers are configured". Both checks run only when the entrypoint generates the config.

> **Note:** The `permission_template_mapping` and `group_mapping` settings can be configured via environment variables using the `=` delimiter and comma-separated entries:
>
> ```yaml
> PA_SAML_PERMISSION_TEMPLATE_MAPPING: "admins=Administrator,editors=Viewer"
> PA_SAML_GROUP_MAPPING: "admins=Administrators,editors=Editors"
> ```
>
> Group names containing colons (e.g., SAML URNs) are supported. Whitespace around commas and delimiters is trimmed automatically.
>
> For 1:n group mappings, separate the Poweradmin groups with a pipe (`|`) so one SAML group can grant access to several Poweradmin groups (added in 4.4.0):
>
> ```yaml
> PA_SAML_GROUP_MAPPING: "team1=Editors|Viewers,team2=Administrators"
> ```

Other variables: `PA_SAML_ALLOW_SUPERUSER_PROVISIONING`, and per provider `PA_SAML_<IDP>_ALLOW_IDP_INITIATED` (default `false`, see [HTTPS for the ACS URL](#https-for-the-acs-url-v460)).

For certificates and keys, use Docker secrets:

```yaml
secrets:
  saml_idp_cert:
    file: ./secrets/idp-certificate.crt
  saml_sp_key:
    file: ./secrets/sp-private.key

services:
  poweradmin:
    environment:
      PA_SAML_AZURE_X509_CERT__FILE: /run/secrets/saml_idp_cert
      PA_SAML_SP_PRIVATE_KEY__FILE: /run/secrets/saml_sp_key
    secrets:
      - saml_idp_cert
      - saml_sp_key
```

## Multiple Providers

Configure multiple SAML providers:

```php
'saml' => [
    'enabled' => true,
    'providers' => [
        'azure' => [
            // Azure AD configuration...
        ],
        'okta' => [
            // Okta configuration...
        ],
    ],
],
```

## Troubleshooting

### "Invalid signature" error

- Verify the IdP certificate is correct and not expired
- Check if your IdP rotated certificates

### User not created after login

- Check `auto_provision` is enabled
- Verify user mapping includes required fields
- Check that required attributes are released by IdP

### NameID missing error

- Configure NameID format in IdP to match SP expectations
- Ensure IdP is configured to send NameID

### Groups not mapped

- Verify IdP is configured to release group claims
- Check the attribute name matches `user_mapping.groups`
- For Azure AD, configure Group claims in Token configuration

### "The sign-in was not started from this browser or took too long"

The response did not come with the sign-in cookie Poweradmin set when the login started. Common causes: Poweradmin is served over plain HTTP (the cookie needs HTTPS), the sign-in was started from the identity provider's portal, or more than 10 minutes passed at the identity provider. Serve Poweradmin over HTTPS, or set `allow_idp_initiated` on the provider (see [HTTPS for the ACS URL](#https-for-the-acs-url-v460)). The log names the provider and, at the start of the sign-in, warns when the ACS URL is not HTTPS.

### Response "received at" the wrong URL

The log shows an error like:

```text
The response was received at http://host/saml/acs instead of http://host:8089/saml/acs
```

PHP saw the request on a different port or host than the one advertised to the identity provider, typically a plain-HTTP container published with a port mapping such as Docker `-p 8089:80`. Before 4.5.2 and 4.6.0 every response was refused this way. Upgrade, and set `interface.application_url` (or the explicit `sp` URLs) to the address users reach, here `http://host:8089`. On 4.6.0 a plain-HTTP host other than `localhost` also needs `allow_idp_initiated`, see [HTTPS for the ACS URL](#https-for-the-acs-url-v460).

### Redirect loop

- Clear browser cookies
- Verify ACS URL matches exactly in IdP configuration
- Check for mixed HTTP/HTTPS issues

### Certificate errors

- Paste the certificate exactly as your IdP exports it (Base64 download from
  Azure / Okta / Keycloak is fine). Both raw Base64 bodies and full PEM
  strings (`-----BEGIN CERTIFICATE-----` ... `-----END CERTIFICATE-----`) are
  accepted, with or without embedded line breaks.
- If the login page logs *"x509cert is not a valid X.509 certificate"* the
  pasted value cannot be parsed by `openssl_x509_read` - check for stray
  characters, truncation, or that you copied the certificate body rather than
  the metadata wrapper.

## Related Documentation

- [OIDC Authentication](oidc.md)
- [LDAP Integration](ldap.md)
- [Security Policies](security-policies.md)
- [Passkeys and Security Keys](../user-guide/mfa.md#passkeys-and-security-keys) - require passkeys through the identity provider
