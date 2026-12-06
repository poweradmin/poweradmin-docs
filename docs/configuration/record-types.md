# DNS Record Type Customization

## Overview

Poweradmin 4.0.0 allows you to customize which DNS record types are available when creating or editing records in both domain (forward) zones and reverse zones. This feature helps simplify the user interface by showing only the record types relevant to your specific DNS needs.

## Configuration Options

The record type customization is configured in the `dns` section of your `settings.php` file with two key settings:

```php
'dns' => [
    // Other DNS settings...
    
    // Record Type Settings
    'domain_record_types' => null,  // For forward zones (A, AAAA, MX, etc.)
    'reverse_record_types' => null, // For reverse zones (PTR, etc.)
]
```

### Default Behavior

By default, both settings are set to `null`, which means Poweradmin uses its built-in default sets - not every type it knows about:

- **Forward zones**: the common types (A, AAAA, CNAME, MX, NS, SOA, SRV, TXT) plus a larger set of less common but valid types (CAA, DNAME, HTTPS, NAPTR, SSHFP, SVCB, TLSA, URI and others). DNSSEC types (DNSKEY, DS, CDS, CDNSKEY, RRSIG, NSEC, NSEC3, NSEC3PARAM, ZONEMD) are merged in only when `dnssec.enabled` is true. With `dnssec.enabled` they are also appended to custom `domain_record_types` and `reverse_record_types` lists, so you do not need to list them.
- **Reverse zones**: only six types - CNAME, LOC, NS, PTR, SOA, TXT.

Types the connected PowerDNS does not support are filtered out. Only the types whose support
actually changed across recent releases are gated; everything else is assumed supported:

| Record type | Requires PowerDNS |
|---|---|
| `SVCB`, `HTTPS`, `APL` | 4.4.0 |
| `CSYNC`, `NID`, `L32`, `L64`, `LP` | 4.5.0 |
| `ZONEMD` | 4.8.0 |
| `RESINFO`, `WALLET`, `HHIT`, `BRID` | 5.1.0 |

So if `SVCB` is missing from the dropdown on a 4.3 server, that is the gate rather than a
configuration problem. See the
[PowerDNS supported record types](https://doc.powerdns.com/authoritative/appendices/types.html).

### ALIAS and LUA records

Two types have requirements on the PowerDNS side beyond simply being enabled here:

- **`ALIAS`** resolves a target name at query time and returns its A/AAAA records, which lets you
  put a CNAME-like record at a zone apex. PowerDNS needs a resolver configured (`resolver=` in
  `pdns.conf`) or it cannot expand the target. See
  [the ALIAS guide](https://doc.powerdns.com/authoritative/guides/alias.html).
- **`LUA`** records execute a Lua expression on the DNS server at query time. PowerDNS ignores them
  unless `enable-lua-records=yes` is set in `pdns.conf` or the zone carries the `ENABLE-LUA-RECORDS`
  metadata, which is neither readable nor writable over the API - set it with `pdnsutil` or in the
  database. They run code on the server, and functions such as `ifurlup` and `ifportup` make the
  DNS server connect to any address the record names. Poweradmin therefore restricts them: users limited to
  `zone_content_edit_own_as_client` cannot create or edit them, and seeding one into a zone template
  needs full edit rights. Anyone with `zone_content_edit_own` or a broader edit permission can still
  write them, so where PowerDNS runs LUA records, grant those permissions only to users you trust to
  run code on the DNS server, or remove `LUA` from the enabled record types. In API backend mode
  on PowerDNS 5.1 and later, PowerDNS also refuses LUA writes unless `enable-lua-record-updates=yes`
  is set ([details](powerdns-api.md#known-issue-lua-records-refused-on-powerdns-auth-51)). See
  [LUA records](https://doc.powerdns.com/authoritative/lua-records/index.html).

### HTTPS records and ECH

Encrypted Client Hello (ECH) keys are published in an `HTTPS` record at the site name, in the
`ech` parameter. The value is the base64 `ECHConfigList` your TLS server or CDN generates with
its ECH key; Poweradmin checks only that it is valid base64.

| Name | Type | Content |
|---|---|---|
| `example.com` | `HTTPS` | `1 . alpn=h2,h3 ipv4hint=192.0.2.1 ech="AEX+DQBB..."` |

Write the value in quotes. The PowerDNS API refuses an unquoted `ech` value with
"Not in expected format", so in API backend mode the record cannot be saved without them. From
4.4.4, 4.5.2 and 4.6.0 Poweradmin adds the quotes itself when it saves the record. In SQL mode PowerDNS serves
both forms the same way. Long values are fine: a 400-character key saves and is served unchanged.

The PowerDNS API also refuses an `SVCB` or `HTTPS` target without its trailing dot. From 4.4.4,
4.5.2 and 4.6.0 Poweradmin adds the dot in API backend mode, so `1 svc.example.com alpn=h2` is
saved as `1 svc.example.com. alpn=h2`. SQL mode stores the target as typed.

### AFSDB records

The content of an `AFSDB` record is the subtype followed by the server's hostname:

| Name | Type | Content |
|---|---|---|
| `example.com` | `AFSDB` | `1 afsdb1.example.com` |

Subtype 1 is an AFS cell database server, subtype 2 a DCE authenticated name server. Until 4.6.0,
4.5.2, 4.4.4, 4.3.8 and 4.2.9 Poweradmin stored the subtype in the priority field, which PowerDNS
ignores for AFSDB, so those records could not be served (SQL mode) or saved (API backend mode).
A hostname entered on its own still works and takes the subtype from the priority field, or 1.
A record saved the old way is repaired when you edit it.

### KX records

The content of a `KX` record is the preference followed by the key exchanger's hostname:

| Name | Type | Content |
|---|---|---|
| `example.com` | `KX` | `10 kx.example.com` |

Until 4.6.0, 4.5.2, 4.4.4, 4.3.8 and 4.2.9 Poweradmin stored the preference in the priority field,
which the PowerDNS SQL backends ignore for KX, so in SQL mode PowerDNS could not read those records and
`pdnsutil check-zone` reported them. A hostname entered on its own still works and takes the preference
from the priority field, or 10; write a preference of 0 in the content as `0 kx.example.com`. A record
saved the old way is repaired when you edit it. The API returns KX content as `10 kx.example.com` with
priority 0, like AFSDB. With the Terraform provider, write the preference in `content`, or update the
provider to a release that also accepts it in `priority`.

## Customizing Domain (Forward) Zone Record Types

To customize which record types are available when editing forward zones:

```php
'domain_record_types' => ['A', 'AAAA', 'CNAME', 'MX', 'NS', 'SOA', 'TXT', 'SRV', 'CAA'],
```

This example shows a typical configuration with common record types. You can add or remove types based on your requirements.

## Customizing Reverse Zone Record Types

Similarly, you can customize which record types are available when editing reverse zones:

```php
'reverse_record_types' => ['PTR', 'NS', 'SOA', 'TXT', 'CNAME'],
```

### Lists Limit Saves Too (v4.6.0)

From 4.6.0 a configured list also limits what a save accepts, not only what the type picker shows.
A new record, or new content, of a type outside the list for that kind of zone is refused with
"Invalid record type." on the web pages, in API v2 and in change requests. SOA and the DNSSEC
types are always accepted.

Records stored before you narrowed a list stay editable: a change to TTL, priority, disabled state
or comment saves as long as the type and content stay the same. They can also be deleted. Before
4.6.0 the lists only filtered the type picker.

## Zone Templates

When editing zone templates, Poweradmin will automatically show the combined list of both `domain_record_types` and `reverse_record_types` to ensure all potential record types for template use are available. If only one of the two is set, the other contributes only its common default set (not the longer default list).

From 4.6.0 a template record must have a type from that combined list. Applying a template, or
creating a zone from one, skips template records whose type the zone's list refuses (the apex SOA
and NS are always written), and the zone edit page names them. Re-applying a template keeps the
records of such a type that it wrote earlier.

## Pinning Popular Record Types to the Top (4.4.0)

By default, record types appear alphabetically in selectors. If you regularly create the same handful of record types, you can pin them to the top of every record type dropdown using `top_record_types`:

```php
'dns' => [
    // Other DNS settings...
    'top_record_types' => ['A', 'AAAA', 'CNAME', 'TXT', 'MX'],
]
```

Pinned types appear first in the order you list them; all remaining types follow alphabetically. Leave the setting as `null` (the default) for the original alphabetical-only behavior.

Notes:

- Pinning composes with `domain_record_types` and `reverse_record_types`. If a pinned type isn't part of the visible set for a given zone (for example, `A` in a reverse zone), it is silently skipped.
- Unknown record types in the list are silently ignored, so typos won't break the selector.
- The setting applies to every record type selector in the UI (Add Record, Edit Record, Bulk Add, etc.).

## Supported Record Types

Poweradmin knows roughly 60 record types, matching the PowerDNS
[supported types](https://doc.powerdns.com/authoritative/appendices/types.html). Any of them can be named in
`domain_record_types` or `reverse_record_types`. The table below is a selection of the most commonly used ones,
not the full list:

| Record Type | Description | Typically Used In |
|-------------|-------------|------------------|
| A | Maps a domain name to an IPv4 address | Domain zones |
| AAAA | Maps a domain name to an IPv6 address | Domain zones |
| CNAME | Creates an alias for another domain name | Both |
| MX | Specifies mail servers for the domain | Domain zones |
| NS | Specifies name servers for the domain | Both |
| PTR | Maps an IP address to a domain name (reverse lookup) | Reverse zones |
| SOA | Start of Authority, contains administrative information | Both |
| SRV | Specifies location of services (like SIP, XMPP) | Domain zones |
| TXT | Contains text information (often used for verification) | Both |
| CAA | Specifies which Certificate Authorities can issue certificates | Domain zones |
| DNSKEY | Public key for DNSSEC | Both |
| DS | Delegation Signer, contains hash of DNSKEY record | Both |
| NAPTR | Name Authority Pointer for ENUM and other transformations | Domain zones |
| SSHFP | SSH Public Key Fingerprint | Domain zones |
| TLSA | TLS Authentication association | Domain zones |
| LOC | Geographical location of the host | Both (part of the default reverse-zone set) |

## Use Cases

1. **Simplifying the Interface**: Hide rarely used record types to make the interface cleaner
2. **Preventing Errors**: Limit available record types to prevent misconfiguration
3. **Specialized Deployments**: Tailor the interface for specific DNS use cases

## Example Configurations

### Basic Web Server Configuration

```php
'domain_record_types' => ['A', 'AAAA', 'CNAME', 'MX', 'TXT'],
'reverse_record_types' => ['PTR', 'NS', 'SOA'],
```

### DNSSEC-Focused Configuration

```php
'domain_record_types' => ['A', 'AAAA', 'CNAME', 'MX', 'NS', 'SOA', 'TXT', 'DNSKEY', 'DS'],
'reverse_record_types' => ['PTR', 'NS', 'SOA'],
```

### Full-Featured Configuration

```php
'domain_record_types' => [
    'A', 'AAAA', 'CNAME', 'MX', 'NS', 'SOA', 'TXT', 'SRV', 'CAA', 
    'DNSKEY', 'DS', 'NAPTR', 'SSHFP', 'TLSA'
],
'reverse_record_types' => ['PTR', 'NS', 'SOA', 'TXT', 'CNAME'],
```