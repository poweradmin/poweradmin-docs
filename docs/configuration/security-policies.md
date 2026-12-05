# Security Policies

Poweradmin offers various security features to protect your DNS management system. All security configurations are configured in the `config/settings.php` file under the `security` section.

## General Security Settings

- **session_key**: A unique key used for session security. Default: `change_this_key` (you should always change this)
- **password_encryption**: Password hashing algorithm. Options: 'bcrypt', 'argon2i', 'argon2id'. Default: `bcrypt`. Note: 'md5' and 'md5salt' were removed in 4.3.0
- **password_cost**: Cost factor for bcrypt algorithm. Default: `12`
- **login_token_validation**: Enable token validation for login form. Default: `true`. The login token is also checked when `global_token_validation` is on, so turning this off alone does not disable it
- **global_token_validation**: Enable token validation for all forms. Default: `true`
- **protect_last_admin_on_edit**: Refuse a user edit that moves the last super admin to a template without super admin. Default: `false` (added in 4.5.0). See [Opt-in Hardening](#opt-in-hardening-v450)
- **strict_session_gates**: Apply required MFA setup and the user agreement to internal API calls and to pages with `api` in their path. Default: `false` (added in 4.5.0, 4.4.2 and 4.3.6). See [Opt-in Hardening](#opt-in-hardening-v450)
- **client_ip_header**: Which forwarded header holds the client address: `x-forwarded-for`, `x-real-ip`, `none` (the proxy's own address only) or `auto` (`X-Forwarded-For`, then `X-Real-IP`). Set it to the header your proxy writes, so a client cannot supply the other one. Use `none` only with no proxy in front: behind one, every client would share the proxy's address for login lockout. In Docker, Caddy reads the same header. Default: `auto` (added in 4.6.0)
- **trusted_proxies**: Reverse proxy addresses allowed to set forwarded client-IP headers (`X-Forwarded-For`, `X-Real-IP`; a `Client-IP` header is ignored from 4.5.2 and 4.4.4). Supports IPs, CIDRs (IPv4/IPv6), and IPv4 wildcards. Private and loopback peers are always trusted; add public proxy addresses here so their forwarded headers are honored. Default: `[]` (added in 4.5.0)

## Rotating the Session Key

`session_key` encrypts the credentials Poweradmin holds in the session. Its strength decides whether a leaked session store yields only password hashes or usable plaintext passwords, so it is worth treating as a secret in its own right.

Replace the current value if any of these apply:

- It is still `change_this_key`, or `p0w3r4dm1n` on the 3.x line. Both are published defaults and are in the public source tree.
- The configuration file has ever been committed to version control, copied between environments, or shared in a support thread.
- The key was written for you by the web installer before 4.5.0 (4.4.1, 4.3.5, 4.2.6 and 3.9.12 on the older lines). Those releases built it with `mt_rand()`, which is seeded from a 32-bit value, so the key is far weaker than its length suggests. Installations set up through Docker are unaffected: the entrypoint has always used `openssl rand`.

Generate a replacement from a real random source:

```bash
openssl rand -hex 32
```

Then set it in `config/settings.php`:

```php
return [
    'security' => [
        'session_key' => 'the-generated-value',
    ],
];
```

Rotating logs everyone out, because sessions encrypted under the old key can no longer be read. Nothing else is affected: stored password hashes, API keys, zone data and permissions do not depend on this value.

Poweradmin shows a warning in the page header, visible to superusers, when the configured key is missing, is one of the shipped defaults, or is shorter than 32 characters. The check can only judge length and known values, not the quality of the generator that produced the key, so an installer-generated key of adequate length will not raise a warning. If you do not know where your key came from, rotate it.

## Account Lockout

These settings help prevent brute force attacks by temporarily locking accounts after multiple failed login attempts:

- **enable_lockout**: Enable account lockout after failed login attempts. Default: `false`
- **lockout_attempts**: Number of failed attempts before account is locked. Default: `5`
- **lockout_duration**: Length of the window in minutes in which failed attempts are counted. Default: `15`. From 4.6.0 a value below 1 counts as 1.
- **track_ip_address**: Lock accounts based on IP address. Default: `true`. IPv6 clients are counted per /64 network and IPv4-mapped addresses (`::ffff:192.0.2.1`) as their IPv4 address, so rotating addresses inside one subnet does not reset the count (since 4.6.0)
- **username_attempts**: With `track_ip_address` on, the number of failures per account across all addresses before it is locked. Failures through API Basic auth and DynDNS count too. Default: `0` (off) (added in 4.6.0)
- **clear_attempts_on_success**: Clear failed attempts after successful login. Default: `true`

`lockout_duration` is a rolling window, not a fixed lock length. Failed attempts older than the window stop counting, and attempts made while locked are not counted. The lock ends when the oldest of the counted failures ages out. If the failures were spread over several minutes, the lock is shorter than `lockout_duration`: ten failures over 25 minutes with a 30 minute window lock for about 5 minutes.

With `track_ip_address` on, every source address gets its own `lockout_attempts`. The /64 grouping covers a single subnet, but an attacker holding a larger IPv6 range still gets a new budget per /64. Set `username_attempts` to cap the account as a whole. The trade-off is that anyone can then lock a known username for up to `lockout_duration`, so pick a value well above `lockout_attempts`, such as 20.

These settings govern the password stage only. The second factor is throttled separately - see [Second-factor attempt limit](#second-factor-attempt-limit) below.

## Login Response Timing

A login for a username that does not exist takes the same time as one for a username that does. Previously a failed login against a real account spent time verifying the password hash while an unknown name returned straight away, and the gap was wide enough to read from a single request - enough to confirm which accounts exist without ever guessing a password (added in 3.9.12, 4.2.6, 4.3.5 and 4.4.1).

There is nothing to configure. The delay tracks `password_cost`, so raising that value slows both cases together. Accounts provisioned through LDAP, OIDC or SAML store no local password hash and are padded in the same way, so they are not distinguishable either.

Account lockout does not cover this on its own. It ships disabled, and an attempt against a name that matches no user is never recorded against it, so the limit would not apply even when enabled.

## Second-Factor Attempt Limit

A six-digit second factor is small enough to guess, so MFA verification is rate limited on its own, independently of the account lockout above. This limit is always active when MFA is enabled: it does not require `enable_lockout`, which ships disabled. The limit itself exists on every supported line; the two settings below are configurable from 4.5.0 onwards, and are fixed at 5 attempts and 15 minutes on the 4.2.x, 4.3.x and 4.4.x lines.

- **mfa.max_verify_attempts**: Wrong MFA codes tolerated before verification is refused. Default: `5` (added in 4.5.0)
- **mfa.verify_lockout_duration**: Window in minutes in which wrong codes are counted. Attempts are refused until the oldest counted failure leaves the window, so the wait can be shorter than this value. Default: `15` (added in 4.5.0)

Three behaviours differ from the password lockout, all deliberate:

- MFA failures are counted per account across every source address. `track_ip_address` does not apply, because an attacker rotating addresses would otherwise reset the counter on each request.
- `whitelist_ip_addresses` does not exempt the second factor. The whitelist exists so a bot cannot lock staff out of password login; the second factor is the only barrier left once a password is known, so it is never waived. The blacklist still applies.
- Reaching the limit invalidates any pending emailed code, and no replacement is sent until the lockout expires.
- Recovery codes are still accepted during a lockout on 4.5.x and the 4.2.x to 4.4.x lines, so they remain the way back into the account. A wrong recovery code during the lockout is written to the audit log but does not count as a further attempt. From 4.6.0 every code, recovery codes included, is refused until the lockout ends. A blacklisted source address is refused regardless.

MFA failures are tracked separately from password failures, so a wrong code never blocks a later password login, and a fresh password login does not reset the MFA counter. Setting either value to `0` is treated as `1` rather than as "unlimited"; to remove the limit entirely, disable MFA.

From 4.5.2 and 4.6.0 the same limit applies to the code asked for when a user disables MFA or regenerates recovery codes on the **Account** page. Those attempts have their own counter, so wrong codes there do not lock the user out of signing in.

## IP Address Management

These lists only affect the account lockout. They are not an access control for the application: they do not restrict pages, established sessions, API keys, dynamic DNS, OIDC or SAML sign-in. Use the web server or a firewall to restrict who can reach Poweradmin, see [Restricting Access by IP or Country](#restricting-access-by-ip-or-country).

- **whitelist_ip_addresses**: IP addresses that are never locked out after failed password logins. It does not exempt the second factor. Takes priority over blacklist. Supports IPs, CIDRs, and wildcards. Default: `[]`
- **blacklist_ip_addresses**: IP addresses whose password and second-factor login attempts are always refused as locked. Supports IPs, CIDRs, and wildcards. Default: `[]`. For the password stage the blacklist is only checked when `enable_lockout` is `true`, so with lockout off (the default) it has no effect there. The second-factor check does not depend on `enable_lockout`.

## Restricting Access by IP or Country

Poweradmin has no built-in access control by address or country. Set it up on the web server, reverse proxy or CDN in front of Poweradmin. The examples below allow the web interface only from listed networks or countries, and leave the API and dynamic DNS paths open for automation clients that call from elsewhere. Remove those exemptions if your clients also come from the allowed networks.

Private and loopback addresses have no country, so allow them by IP. If a proxy sits in front of Poweradmin, list it in `security.trusted_proxies` so logs and the lockout see the real client address.

The examples match the original request line, not the rewritten one, because Poweradmin routes every page through `index.php` and a rule on the rewritten path would block or allow everything. If Poweradmin runs under a subdirectory, add it to the exempt paths (`/poweradmin/api/` instead of `/api/`).

### nginx

IP ranges only:

```nginx
# http {} context
geo $poweradmin_ip_allowed {
    default        0;
    127.0.0.0/8    1;
    10.0.0.0/8     1;
    192.168.0.0/16 1;
    203.0.113.0/24 1;   # office
}

map $request_uri $poweradmin_exempt {
    default                   0;
    ~^/api/                   1;
    ~^/dynamic_update\.php    1;
    ~^/nic/update             1;
}

map "$poweradmin_ip_allowed$poweradmin_exempt" $poweradmin_block {
    default 1;
    ~1      0;
}

# server {} context
if ($poweradmin_block) {
    return 403;
}
```

Countries, with the [ngx_http_geoip2_module](https://github.com/leev/ngx_http_geoip2_module) and a country database (see [Country Databases](#country-databases)):

```nginx
# http {} context, together with the geo and $poweradmin_exempt blocks above
geoip2 /usr/share/GeoIP/GeoLite2-Country.mmdb {
    $geoip2_country_code country iso_code;
}

map $geoip2_country_code $poweradmin_country_allowed {
    default 0;
    LT      1;
    DE      1;
}

map "$poweradmin_ip_allowed$poweradmin_country_allowed$poweradmin_exempt" $poweradmin_block {
    default 1;
    ~1      0;
}
```

### Apache

IP ranges only, in the virtual host:

```apache
<Location "/">
    <RequireAny>
        Require ip 127.0.0.0/8 10.0.0.0/8 192.168.0.0/16 203.0.113.0/24
        Require expr "%{THE_REQUEST} =~ m#^\S+ /(api/|dynamic_update\.php|nic/update)#"
    </RequireAny>
</Location>
```

Countries, with [mod_maxminddb](https://github.com/maxmind/mod_maxminddb):

```apache
MaxMindDBEnable On
MaxMindDBFile COUNTRY_DB /usr/share/GeoIP/GeoLite2-Country.mmdb
MaxMindDBEnv MM_COUNTRY_CODE COUNTRY_DB/country/iso_code
SetEnvIf MM_COUNTRY_CODE ^(LT|DE)$ PoweradminCountryAllowed

<Location "/">
    <RequireAny>
        Require ip 127.0.0.0/8 10.0.0.0/8 192.168.0.0/16
        Require env PoweradminCountryAllowed
        Require expr "%{THE_REQUEST} =~ m#^\S+ /(api/|dynamic_update\.php|nic/update)#"
    </RequireAny>
</Location>
```

### Cloudflare

Add a WAF custom rule with the action **Block**:

```
(not ip.src.country in {"LT" "DE"}
 and not starts_with(http.request.uri.path, "/api/")
 and http.request.uri.path ne "/dynamic_update.php"
 and http.request.uri.path ne "/nic/update")
```

The rule only helps if the origin accepts traffic from Cloudflare alone. Otherwise a client can reach the server directly and skip it.

### Country Databases

The nginx and Apache modules read a local MaxMind-format (`.mmdb`) country database. Free options:

- [MaxMind GeoLite2 Country](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data): free account and licence key, updated with [geoipupdate](https://github.com/maxmind/geoipupdate)
- [DB-IP IP to Country Lite](https://db-ip.com/db/download/ip-to-country-lite): CC BY 4.0, no account, monthly download
- [IPinfo Lite](https://ipinfo.io/lite): free token, daily updates

Country data goes out of date as address blocks change hands, so schedule updates (a cron job or the `geoipupdate` container) and reload the web server afterwards.

## Example Configuration

```php
return [
    'security' => [
        'session_key' => 'random_secure_string_here',
        'password_encryption' => 'bcrypt',
        'password_cost' => 12,
        'login_token_validation' => true,
        'global_token_validation' => true,
        'trusted_proxies' => ['203.0.113.10', '2001:db8::/32'],
        'account_lockout' => [
            'enable_lockout' => true,
            'lockout_attempts' => 3,
            'lockout_duration' => 30,
            'track_ip_address' => true,
            'clear_attempts_on_success' => true,
            'whitelist_ip_addresses' => ['192.168.1.0/24', '10.0.0.*'],
            'blacklist_ip_addresses' => ['1.2.3.4', '5.6.7.0/24'],
        ],
        'mfa' => [
            'enabled' => true,
            'app_enabled' => true,
            'email_enabled' => true,
            'recovery_codes' => 8,
            'recovery_code_length' => 10,
            'max_verify_attempts' => 5,
            'verify_lockout_duration' => 15,
        ],
        'password_reset' => [
            'enabled' => true,
            'token_lifetime' => 3600,
            'rate_limit_attempts' => 5,
            'rate_limit_window' => 3600,
            'min_time_between_requests' => 60,
        ],
        'recaptcha' => [
            'enabled' => true,
            'site_key' => 'your_site_key_here',
            'secret_key' => 'your_secret_key_here',
            'version' => 'v3',
            'v3_threshold' => 0.5,
        ],
    ],
];
```

## Opt-in Hardening (v4.5.0+)

These settings tighten behaviour that earlier releases allowed. They are off by default so an upgrade changes
nothing; turn them on after checking the notes below.

| Setting | What it changes | Check before enabling |
|---|---|---|
| `security.protect_last_admin_on_edit` | The user edit form and API `PUT /users/{id}` refuse to give the last super admin a template without `user_is_ueberuser`. Delete, disable and `PATCH` always refuse this | Before 4.6.0, super admin rights held only through a group are not counted, so with that setup a valid change can be refused; give the remaining admin a super admin template directly. 4.6.0 counts them |
| `security.strict_session_gates` | While a user still has to set up enforced MFA or accept the user agreement, internal API calls answer 403 instead of being let through, and pages such as `/settings/api/logs` redirect to the setup or agreement page. Reading user preferences stays allowed so the setup pages render | Nothing for normal use; scripts that drive the internal API with a browser session of such a user stop working until the user completes setup |
| `security.password_reset.single_use_claim` | A reset link is marked as used before the new password is saved | If saving the password fails, the link is spent and the user requests a new one |

```php
return [
    'security' => [
        'protect_last_admin_on_edit' => true,
        'strict_session_gates' => true,
        'password_reset' => [
            'single_use_claim' => true,
        ],
    ],
];
```

## Security Best Practices

1. **Always change the default session key** to a unique, random string
2. Use a strong password hashing algorithm (bcrypt or argon2id)
3. Enable account lockout in production: `enable_lockout` is off by default, and `username_attempts` caps
   failures per account across addresses (see [Account Lockout](#account-lockout))
4. Restrict admin access by IP at the web server or firewall (see [Restricting Access by IP or Country](#restricting-access-by-ip-or-country)). The lockout whitelist does not do this
5. Enable both login and global token validation to prevent CSRF attacks
6. Use HTTPS for all production deployments
7. Regularly update Poweradmin to get the latest security fixes

## Post-Quantum Readiness

The near-term risk from quantum computers is traffic recorded today and decrypted later. TLS key
exchange is what protects against it, and Poweradmin itself does not block it:

- **Outbound connections** (PowerDNS API, OIDC and SAML providers, mail, LDAP) do not pin TLS
  versions, ciphers or groups, so the TLS library of the host decides. The official Docker image ships
  OpenSSL 3.5, and its HTTPS connections negotiate the hybrid group `X25519MLKEM768` with servers that
  offer it.
- **Browser connections** end at your reverse proxy, which decides the key exchange. See
  [TLS and post-quantum key exchange](../installation/reverse-proxy.md#tls-and-post-quantum-key-exchange).
- **PowerDNS API**: plain `http://` across a network has no key exchange to protect. Put a TLS proxy
  or a tunnel in front of it (see [PowerDNS API](powerdns-api.md)).
- **Passwords, API keys, TOTP secrets and session tokens** use hashing or symmetric cryptography
  (bcrypt, argon2, HMAC, random tokens), which quantum computers do not break in practice.
- **SAML and OIDC signatures** use RSA or ECDSA. No post-quantum standard exists for them yet.
- **DNSSEC**: no post-quantum DNSSEC algorithm is standardized yet. From v4.6.0 Poweradmin accepts
  algorithm numbers up to 254 in DNSKEY, CDNSKEY, DS, CDS, RKEY and DLV records (and up to 255 in SSHFP and IPSECKEY records), with a warning for numbers
  it does not know, so a future algorithm can be entered by hand. Generating keys for it depends on
  PowerDNS.

If you are writing a transition plan, for example under the
[EU post-quantum roadmap](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography)
(start by the end of 2026, high-risk use cases by the end of 2030), the list above is Poweradmin's part of the
cryptography inventory. Planned work is tracked in
[issue #1992](https://github.com/poweradmin/poweradmin/issues/1992).

## Multi-Factor Authentication (MFA)

Poweradmin supports multi-factor authentication to add an extra layer of security:

- **enabled**: Enable MFA functionality. Default: `false`
- **enforced**: Enforce MFA for users who hold the `user_enforce_mfa` permission. Default: `false`. Until such a user has set up MFA, web pages redirect to the setup page, but internal API calls (`/api/` paths) still go through unless `strict_session_gates` is `true`.
- **skip_for_external_auth**: Skip MFA enforcement for LDAP, OIDC, SAML and web server logins, where the identity provider is trusted to enforce it. Default: `false` (added in 4.5.0)
- **app_enabled**: Enable the authenticator app option (TOTP). Default: `true`. Setting it to `false` hides the option and refuses the setup request. It is ignored while email verification is unusable - disabled, or with no mail transport configured - so that disabling both methods cannot leave an enforced user with no way to complete setup.
- **email_enabled**: Enable email verification codes. Default: `true`. NIST SP 800-63B does not accept email as a second factor, because whoever can read the mailbox gets the code. Where you follow NIST, set it to `false` and use an authenticator app.
- **recovery_codes**: Number of recovery codes to generate. Default: `8`
- **recovery_code_length**: Length of recovery codes in characters. Default: `10`. From 4.6.0, shorter values are raised to 10 and longer ones are capped at 72.

From 4.6.0, recovery codes are stored as salted bcrypt hashes, as NIST SP 800-63B asks for look-up secrets this short, and each code works once. Codes created by earlier versions keep working and are re-stored the first time a code is entered. A user who is locked out after too many wrong codes has to wait until the lockout ends; a recovery code does not lift it.

## Password Reset

Secure password reset functionality with rate limiting:

- **enabled**: Enable/disable password reset functionality. Default: `false`
- **token_lifetime**: Token validity in seconds. Default: `3600` (1 hour)
- **rate_limit_attempts**: Maximum reset attempts per time window. Default: `5`
- **rate_limit_window**: Rate limit window in seconds. Default: `3600` (1 hour)
- **min_time_between_requests**: Minimum seconds between requests. Default: `60` (1 minute)
- **single_use_claim**: Mark the link as used before the new password is saved, so one link sets one password even when it is submitted twice at the same moment. Default: `false` (added in 4.5.0, 4.4.2 and 4.3.6)

An address that more than one account holds gets no reset link, and links already sent to it stop working, because Poweradmin cannot tell which account the request is for. From 4.4.4 and 4.5.2 addresses are compared without regard to case on every database, as MySQL and 4.6.0 already did, so on PostgreSQL and SQLite two accounts whose addresses differ only in case (`Alice@example.com` and `alice@example.com`) now count as sharing one. Give each account its own address to restore reset for them.

The reset token never appears in the application log: since 4.5.0 log lines carry a short fingerprint of it instead, so entries about the same link can still be matched.

### `interface.application_url` is required

When password reset is enabled, `interface.application_url` must be set to the full public URL of the Poweradmin install, e.g. `https://dns.example.com/poweradmin`. The reset link in the email is built from this value only - request headers such as `Host` are never used. If `application_url` is empty, the password-reset endpoint accepts requests but does not send mail and logs an error: `Password reset email NOT sent: interface.application_url must be configured to build a trustworthy reset link`. Because that failure is otherwise invisible to the user requesting the reset, from 4.2.6, 4.3.5, 4.4.1 and 4.5.0 superusers also see a warning on the dashboard whenever password reset is enabled and `application_url` is empty.

```php
return [
    'interface' => [
        'application_url' => 'https://dns.example.com/poweradmin',
    ],
];
```

The same setting is required for [OIDC](oidc.md#interfaceapplication_url-must-be-set) and [SAML](saml.md#interfaceapplication_url-must-be-set), which refuse to build the provider-bound redirect and metadata URLs without it. Poweradmin never derives these from the request: the web server takes `SERVER_NAME` from the client `Host` header under the official Docker image and under Apache's default `UseCanonicalName Off`.

## Google reCAPTCHA

Protect login forms from automated attacks using Google reCAPTCHA:

- **enabled**: Enable reCAPTCHA on login form. Default: `false`
- **site_key**: Your reCAPTCHA site key (public key). Default: `''`
- **secret_key**: Your reCAPTCHA secret key (private key). Default: `''`
- **version**: reCAPTCHA version: 'v2' or 'v3'. Default: `'v3'`
- **v3_threshold**: Score threshold for v3 (0.0 - 1.0). Default: `0.5`

### Setting up Google reCAPTCHA

1. Visit [Google reCAPTCHA Admin Console](https://www.google.com/recaptcha/admin)
2. Create a new site and get your site key and secret key
3. Configure the keys in your settings:

    ```php
    'security' => [
        'recaptcha' => [
            'enabled' => true,
            'site_key' => 'your_site_key_here',
            'secret_key' => 'your_secret_key_here',
            'version' => 'v3',
            'v3_threshold' => 0.5,
        ],
    ],
    ```

For more information about password policies, see the [Password Policies documentation](./password-policies.md).