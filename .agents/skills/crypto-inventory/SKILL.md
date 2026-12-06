---
name: crypto-inventory
description: Explore a system the user chose and record everything in it that depends on cryptography (passwords, certificates, keys, protocols, tokens, signing, libraries, providers), read-only and without copying secret values, into their inventory. Use after the interview, when adding a system, or when an advisory asks "where do we use X".
---

# Crypto inventory

For each system in scope, find what depends on cryptography and fill a row per item in the user's `inventory.md`
(template: `templates/inventory.md`). Work through the areas below. Use the commands in
`reference/discovery-commands.md` and the checklist in `reference/where-crypto-hides.md`.

## Rules

- **Read-only, and only what the user allowed** (recorded at the top of their inventory). Say what you will run before
  running it. Prefer existing scanners (`testssl.sh`, `ssh-audit`, `nmap ssl-enum-ciphers`, a CBOM generator such as
  `cdxgen`, cloud CLIs) over guesswork.
- **Never copy a secret's value.** Record its location, type, algorithm and size, fingerprint (where it is a public
  key or certificate), owner, and how it is rotated. Don't open files that hold secret values; find them with
  `gitleaks --redact` or by name. A secret found in plain view (a repository, a world-readable file, a log) is a
  finding and an incident: tell the user at once, suggest their incident process (rotation is playbook 07), record
  where, not what, and the ticket reference.
- **Ask when you can't see.** Many items live with a provider or in someone's head (who has the HSM PIN, which vendor
  holds the signing key). Ask, and mark the row "told by <person>" rather than "found".

## For each item, record

Name and system; area (below); what it protects (confidentiality, authentication, integrity); algorithm and size
(RSA-2048, ECDSA P-256, X25519, AES-256-GCM, bcrypt…); **quantum-vulnerable?** (RSA, DH, ECDH, ECDSA, EdDSA: yes;
symmetric and hashes at 256-bit: no); where it lives; who issues or owns it; how long the protected data must stay
secret; how it is changed (automated, manual, vendor-only, cannot be changed); dependencies (what breaks if it changes);
the provider to contact; notes.

## Areas

1. **Passwords**: how user and admin passwords are stored (hash algorithm and parameters: bcrypt, scrypt, Argon2,
   PBKDF2, or worse), where they travel (TLS? which versions?), password reset flows, shared or service passwords and
   where they are kept.
2. **Internal users**: staff accounts, admin accounts, break-glass accounts, how they authenticate (password, MFA,
   hardware keys, passkeys), directories (Active Directory, LDAP, Entra ID, Google Workspace).
3. **Third-party accounts**: SaaS, cloud, registrar, DNS, CA, payment, email-sending, monitoring, code hosting:
   who holds the admin login, whether MFA is on, which API keys exist and where they are stored.
4. **Certificates and HTTPS**: public TLS certificates (which CA, key algorithm, expiry, how renewed: ACME or manual),
   internal/private CAs, TLS versions and key-exchange groups offered (look for `X25519MLKEM768` or other hybrid
   groups), load balancers, CDNs, certificate pinning.
5. **Service-to-service** encryption and identification: mTLS, service meshes, API keys between services, signed
   requests (HMAC, JWT), message queues, database connections (TLS on or off), workload identity in the cloud.
6. **SSH**: host keys and user keys (types: `ssh-rsa`, `ecdsa`, `ed25519`), key exchange offered (look for
   `mlkem768x25519-sha256` or `sntrup761x25519-sha512`), SSH certificates, bastions, deploy keys, keys in CI.
7. **VPN** and network encryption: IPsec/IKE, WireGuard, OpenVPN, SASE/ZTNA products, Wi-Fi enterprise (EAP-TLS);
   their key exchange and certificate algorithms, and whether the vendor offers a post-quantum option.
8. **Tokens and Single sign-on**: OIDC/SAML signing keys (RS256, ES256…), JWT signing and validation, session
   cookies, refresh tokens, API tokens, OAuth client secrets, passkeys/WebAuthn credentials.
9. **Code signing**: release signing (GPG, Sigstore, Authenticode, Apple notarisation), container image signing,
   package repository keys, Git commit/tag signing, update servers that verify signatures.
10. **Firmware** and hardware roots of trust: secure boot keys, TPM/attestation, device firmware signatures, HSMs,
    smart cards. Note which can't be updated in the field: these may need replacing.
11. **Licences**: licence keys or signed licence files you issue or consume (signature algorithm, who holds the
    signing key), activation servers.
12. **Data at rest**: disk/volume encryption, database encryption, object storage encryption, application-level
    encryption, and whose keys (provider-managed, customer-managed, own).
13. **Key management**: KMS, HSM, Vault or other secrets stores, key hierarchies (which key wraps which), rotation
    schedules, backup of keys.
14. **Secrets** in code and configuration: environment files, CI variables, config repositories, container images.
    Location and kind only: find them with `gitleaks --redact` or by listing variable names; don't open the files.
15. **Backups** and archives: what is encrypted with what, how long it is kept, where copies go. Long-lived encrypted
    data protected by RSA/ECC key exchange or key wrapping is exposed to "harvest now, decrypt later".
16. **Email**: TLS between mail servers, DKIM keys (RSA size), S/MIME or PGP, signed mail from your systems.
17. **DNSSEC**: zone signing algorithms and keys, who holds them (registrar, DNS provider).
18. **Mobile** and desktop apps: pinned certificates or keys, embedded API keys, app signing, update channels.
19. **Libraries** and protocols in your own code: TLS and crypto libraries and their versions (OpenSSL, BoringSSL,
    Go crypto, Java, .NET, Node, Python `cryptography`, libsodium, Bouncy Castle), hard-coded algorithms, places where
    an algorithm can't be changed by configuration (crypto-agility gaps). A CBOM generator helps.
20. **Providers**: for every item, who you'd need to hear from if it had to change. These rows feed
    `provider-contacts`.

## Finish each system

- Summarise in a few lines: how many items, how many quantum-vulnerable, which protect long-lived secrets, which can't
  be changed or are vendor-only, which secrets were found in plain view.
- List what you could not see and who could tell you.
- Suggest the next system, or move to `readiness-plan`.
