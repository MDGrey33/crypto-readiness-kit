# Where cryptography hides

A checklist of places inventories commonly miss. Use it with the `crypto-inventory` skill.

- **Passwords that travel**: admin panels on plain HTTP inside the network, LDAP without TLS, SMTP AUTH, database
  connections with TLS off, legacy protocols (FTP, Telnet, SNMPv1/2c).
- **Passwords that are stored**: application databases, CI variables, configuration repositories, spreadsheets,
  password managers (which vault, who holds the master), routers and appliances.
- **Third-party accounts** nobody owns any more: registrar, DNS host, old CDN, a test cloud account, a former
  employee's SaaS admin login.
- **Internal users and service accounts**: break-glass accounts, shared admin accounts, service principals, robot
  accounts in CI, local admin accounts on servers and laptops.
- **Certificates outside the web server**: load balancers, CDNs, API gateways, mail servers, VPN concentrators,
  printers, IPMI/iDRAC/iLO, Wi-Fi controllers (EAP-TLS), Kubernetes (API server, kubelet, etcd, service mesh), message
  brokers, databases, internal CAs and their roots baked into images and devices.
- **Certificate pinning** in mobile apps, IoT firmware, partner integrations. Pinned keys break on reissue.
- **SSH**: host keys of every server and appliance, user keys on laptops and in CI, deploy keys in code hosting, SSH
  certificates and their CA, `known_hosts` files baked into images.
- **Service-to-service identification**: mTLS, HMAC-signed webhooks, JWTs between services, cloud workload identity,
  Kerberos.
- **Tokens and single sign-on**: SAML signing certificates (often 10-year RSA certificates), OIDC/JWKS keys, session
  cookie signing keys, "remember me" tokens, API tokens with no expiry.
- **Signing**: release signing keys on a developer laptop, package repository keys, container signing, Git signing,
  update servers, licence-file signing, document signing (PDF), firmware and secure boot keys, TPM attestation.
- **Licences** you consume that are verified against a vendor's public key, or activation that phones home over a
  vendor's TLS.
- **Data at rest** with keys you don't see: provider-managed encryption, customer-managed keys in a KMS, application
  field encryption, encrypted backups, PGP-encrypted exports to partners, S/MIME mailboxes.
- **Backups and archives**: offsite copies, tape, cloud snapshots, exported datasets: long-lived and often encrypted
  to RSA/ECC keys (harvest now, decrypt later).
- **Email**: DKIM keys (often RSA-1024 or 2048), MTA-STS, S/MIME and PGP keys.
- **DNSSEC** keys held by your DNS provider or registrar.
- **Secrets encrypted in files and repositories**: SOPS, age, git-crypt, sealed secrets; old ciphertext stays in git
  history and clones.
- **VPN and remote access**: IPsec/IKE, WireGuard (and whether its pre-shared key is set), SSL VPNs, SASE/ZTNA agents, site-to-site links with partners.
- **Hardware**: HSMs, smart cards, YubiKeys/security keys, TPMs, devices with burnt-in verification keys that can't be
  updated.
- **Libraries**: the TLS library in each runtime and container base image, statically linked or vendored crypto
  libraries, old language runtimes, hard-coded algorithm names in code, crypto in browser front ends.
- **Providers**: every one of the above that someone else runs for you, and whose notice you would need.
