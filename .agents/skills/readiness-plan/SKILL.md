---
name: readiness-plan
description: Turn the user's crypto inventory into a prioritised plan - what to move off RSA and elliptic curves first, what to make crypto-agile, what to ask vendors, what can't be upgraded and must be isolated or replaced - with owners and dates. Use after the inventory, or when asked "what should we do first".
---

# Readiness plan

Write the user's `plan.md` (template: `templates/readiness-plan.md`) from their `inventory.md`. Every line of the plan
points at inventory rows and names an owner and a target date the user agrees to.

## How to prioritise (as of 4 December 2026; check `reference/current-facts.md` for anything newer)

Rank each quantum-vulnerable item by **exposure** and **difficulty**, then work in this order unless the user's
situation says otherwise. Explain your reasons in their terms.

1. **Key exchange protecting long-lived secrets.** TLS, VPN, SSH and messaging that carry data which must stay secret
   for years, and backups or archives whose keys are wrapped with RSA/ECC. Traffic recorded today can be decrypted
   later. Action: enable hybrid post-quantum key exchange (TLS `X25519MLKEM768`, OpenSSH `mlkem768x25519-sha256`,
   vendor PQ options for VPNs) and TLS 1.3 everywhere; re-wrap archive keys. Where hybrid isn't available yet, prefer
   P-384 over X25519 and P-256 for the classical exchange, as an interim step. Playbooks 01 and 10.
2. **Anything that can't be updated in the field.** Firmware signing, hardware roots of trust and devices with a long
   life. These may need replacing, so plan procurement now (NSA, 2 Dec 2026). Playbook 11.
3. **Signatures and identities that others rely on.** Code and release signing, SSO/token signing (JWT, SAML), your
   own CAs, licence signing. Plan post-quantum or hybrid signatures as your platforms support them (ML-DSA, SLH-DSA).
   Make sure you can rotate quickly in the meantime. Playbooks 07, 11.
4. **Public TLS certificates.** Automate issuance and renewal (ACME) now. Lifetimes fall to 100 days in March 2027 and
   47 days in March 2029, and a mass reissue is only fast when it's automated. Post-quantum public certificates depend
   on browsers and CAs; follow your CA's and CDN's plans. Until then, P-384 or RSA-3072 keys with no P-256 key
   anywhere in the chain: Chrome stops trusting P-256 CA keys on 15 Mar 2027. Playbook 05.
5. **Crypto-agility gaps.** Hard-coded algorithms, pinned keys, libraries too old to offer post-quantum options, and
   protocols that negotiate only one algorithm. Upgrade libraries (for example OpenSSL 3.5 or later offers ML-KEM and
   ML-DSA) and move algorithm choices into configuration. Playbook 03.
6. **Password storage and login.** Post-quantum doesn't change good password hashing (Argon2id, scrypt, bcrypt).
   Plan resets only where an advisory or an exposure calls for them (playbook 08). Push MFA with phishing-resistant
   keys or passkeys, and watch your providers' plans for post-quantum WebAuthn.
7. **Providers.** For each provider in the inventory: their post-quantum plan and date, and the address they should
   notify you at (`provider-contacts`). A provider that can't say when it will support post-quantum is a risk; note it.

Choose ML-KEM-768 or ML-KEM-1024 and the stronger ML-DSA levels where performance allows. The 30 Nov 2026 lattice
results weaken with higher security levels, and CIRG advises "the highest security level each application can
support". Prefer hybrids (classical plus post-quantum) during the transition.

## What the plan contains

- **Now (this month):** inventory gaps to close, provider contacts set, the news watch set up and scheduled, playbooks reviewed, quick
  wins (enable hybrid key exchange where it is a configuration change, turn on automated certificate renewal).
- **Next (this quarter):** the high-priority migrations above with owners and dates.
- **Later (by the end of 2028):** everything else. NIST's dates (30 Dec 2026): curves under 384 bits, P-256 and
  Ed25519 included, are deprecated now and disallowed after 31 December 2027, so they belong in "Next"; RSA and P-384
  are deprecated after 2028; a general disallow is planned after 2032 (`reference/current-facts.md`). UK NCSC:
  discovery and plan by 2028, priority migrations 2028–2031, complete by 2035.
- **Can't fix yet:** systems that can't be upgraded. Isolate them, monitor them, and set a replacement date.
- **Questions for vendors**, one list per provider.
- **Readiness for a sudden advisory:** for each playbook, who would run it and whether the steps have been rehearsed
  (for example, a reissue of all certificates in a test environment).

## Then

Agree the plan with the user. Offer `provider-contacts` and `news-watch` if they aren't done.
