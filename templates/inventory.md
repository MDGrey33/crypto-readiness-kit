# Crypto inventory: <organisation>

Save as `my-readiness/inventory.md`. Keep it private: it maps your weak points. **Never write secret values here**:
only where a secret lives, its kind, algorithm and size, fingerprint (public keys and certificates), owner.

- Started: <date>. Last reviewed: <date>.
- Scope (what we safeguard): <systems, products, users>
- Permissions (what may be read, with which commands; what is off-limits): <...>
- Notification address agreed for providers: <security@example.org>

## Summary

| Total items | Quantum-vulnerable (RSA, DH, ECDH, ECDSA, EdDSA) | Protecting long-lived secrets | Can't be changed / vendor-only | Secrets found in plain view |
|---|---|---|---|---|
| | | | | |

## Items

One row per item. Areas: Passwords; Internal users; Third-party accounts; Certificates and HTTPS; Service-to-service;
SSH; VPN; Tokens and Single sign-on; Code signing; Firmware and hardware roots of trust; Licences; Data at rest; Key
management; Secrets in code and config; Backups and archives; Email; DNSSEC; Mobile and desktop apps; Libraries and
protocols; Providers.

| # | System | Area | Item | Protects (secrecy / identity / integrity) | Algorithm and size | Quantum-vulnerable? | Where it lives | Owner | Data must stay secret for | How it changes (auto / manual / vendor-only / can't) | Depends on it | Provider to contact | Found or told by | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Web shop | Certificates and HTTPS | TLS certificate shop.example.org | identity | ECDSA P-256, TLS 1.3, X25519 only | yes | load balancer | ops | n/a | ACME, auto | CDN, mobile app pin | CA, CDN | found (testssl.sh) | no hybrid group offered |
| 2 | Web shop | Passwords | Customer password hashes | secrecy | bcrypt cost 12 | no (hashing) | users DB | dev | years | app code | login | none | found (code) | |
| 3 | | | | | | | | | | | | | | |

## Areas checked

Tick when the area has been looked at for each system, so a missing area is visible rather than silently empty.

| System | Passwords | Internal users | Third-party accounts | Certificates / HTTPS | Service-to-service | SSH | VPN | Tokens / Single sign-on | Code signing | Firmware | Licences | Data at rest | Key management | Secrets | Backups | Email | DNSSEC | Mobile | Libraries | Providers |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | | | | | | | | |

## Could not see (and who could tell us)

- <item>: <person or provider>

## Discovery log

| Date | Host or account | Command or tool | Identity used | Run by |
|---|---|---|---|---|
| | | | | |
