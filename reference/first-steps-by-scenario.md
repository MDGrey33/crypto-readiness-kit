# First steps by scenario (checked 4 December 2026; certificate dates updated 12 December)

Plain next steps for four common setups: what to do now, what is likely affected, and which attacks are realistic. The
scenarios and several of the steps come from the Hacker News thread "Ask HN: Let's talk immediate, easy-to-understand
next steps of moving to PQC" (https://news.ycombinator.com/item?id=50743003, read 4 December 2026). Every fact below
was checked at its primary source, named beside it; a claim from the thread that couldn't be confirmed is marked so.
For the full procedure, use the playbooks (`playbooks/01-move-rsa-ecc-to-post-quantum.md` first).

**The attack behind "do now" in every scenario** is "harvest now, decrypt later" (OpenSSH calls it "store now,
decrypt later"): anyone on the path of your traffic (a compromised Wi-Fi router, an ISP, a cloud or transit network)
can record encrypted sessions today and could decrypt them later, once a quantum computer able to break that key
exchange exists. OpenSSH's post-quantum page says such a computer hasn't been invented yet. Moving key exchange to a
post-quantum or hybrid scheme protects what is sent from then on, not what was already recorded. Signatures and
certificates matter later: forging them needs the attacker to break them at the time of use.

## Public VPS or root server

- **Do now:**
  - **SSH.** Run OpenSSH 10.0 or later on server and clients: `mlkem768x25519-sha256` is the default from 10.0
    (April 2025), supported from 9.9; `sntrup761x25519-sha512` has been the default since 9.0 (April 2022). OpenSSH
    10.1 warns when a session is not post-quantum: "WARNING: connection is not using a post-quantum key exchange
    algorithm" (source: https://www.openssh.org/pq.html, read 4 Dec 2026). `ssh -Q kex` lists what your client
    supports; on a recent server, check that `KexAlgorithms` in `sshd_config` hasn't removed them. Restricting
    `KexAlgorithms` to those two names makes the server post-quantum only, and locks out clients older than 9.0:
    check who connects first (playbook 01). Don't silence the warning globally; OpenSSH documents `WarnWeakCrypto` for
    single hosts you can't fix yet.
  - **TLS.** TLS 1.3 with the hybrid group `X25519MLKEM768` offered, and a short TLS 1.2 fallback only where a client
    truly needs it. The hybrid post-quantum key exchange exists only in TLS 1.3, but TLS 1.3 alone can still settle on
    a classical exchange: check which group each connection negotiated (playbook 01, discovery commands). For
    clients that can't do hybrid, enable P-384 (Mozilla recommends this where hybrid can't be deployed, TLS 1.2
    included) and prefer it over X25519 and P-256, this kit's interim choice; the configuration is in playbook 01,
    step 1.
  - **VPN.** WireGuard: set the optional pre-shared key on each peer pair. The protocol mixes it into the handshake
    as an extra symmetric layer "for, say, post-quantum resistance" (source: https://www.wireguard.com/protocol/, read
    4 Dec 2026). Share it over a channel that is already post-quantum (SSH with the key exchange above), never by
    email or chat, and rotate it like any key (playbook 07). Tailscale: from 1.106.3 (2 Dec 2026), the WireGuard
    handshake between peers that both run 1.106 or later includes ML-KEM-768. From 1.106.4 (3 Dec 2026),
    `tailscale status --verbose` shows `hybrid-pq` for such a connection; on 1.106.3 the label isn't shown, so its
    absence there doesn't mean the handshake isn't hybrid (source: https://tailscale.com/changelog, read 4 Dec 2026).
    Update every node, to 1.106.4 or later to see the label.
- **Likely affected:** SSH (host keys and key exchange), the web server's TLS, VPN (WireGuard, Tailscale, IPsec), the
  certificates on the box, and any encrypted backups it sends off.
- **Realistic attacks:** traffic recorded on the path now and decrypted later (SSH sessions, VPN tunnels, HTTPS); later,
  forged host keys or certificates once RSA and elliptic-curve signatures can be broken. Today's ordinary attacks
  (stolen keys, unpatched services) remain far likelier: don't trade a patch for a post-quantum change.

## In-house and home servers

- **Do now:** the same SSH, TLS and VPN steps as above, for the machines and the network gear (routers, NAS, hypervisor
  and management interfaces: these often run old SSH and TLS and get updates last). Inventory secrets kept in files and
  repositories:
  - **age and SOPS.** age 1.4.0 (1 December 2026) is "post-quantum by default": `age-keygen` makes post-quantum keys
    (`age1pq1...`), age warns on the old X25519 keys, and the release says files encrypted to old keys "could become
    retroactively decryptable in the future" (source: https://github.com/FiloSottile/age/releases, v1.3.0 and v1.4.0,
    read 4 Dec 2026). Make post-quantum keys and re-encrypt to them; a file can't mix post-quantum and old recipients.
    Where encrypted secrets sat in a repository, the old ciphertext stays in its git history and in every clone: rotate
    the secrets themselves, not only the encryption (playbook 07). Check that your SOPS version accepts `age1pq1`
    recipients; age documents `age-plugin-pq` for tools that support age plugins but not post-quantum keys yet
    (unconfirmed which SOPS release supports them natively; SOPS release notes to v3.13.3, read 4 Dec 2026, don't say).
- **Likely affected:** SSH, internal TLS (internal CA, admin panels), VPN, backups, password vaults on the network,
  secrets encrypted in repositories (SOPS, age, git-crypt, sealed secrets).
- **Realistic attacks:** the same recording of traffic, on any segment an attacker or a compromised device can see;
  encrypted backups and secret files copied now and decrypted later.

## Web servers (nginx, Apache, Caddy)

- **Do now:** TLS 1.3 with the hybrid group `X25519MLKEM768` offered; whether a server can offer it depends on its TLS
  library and its version (OpenSSL 3.5 or later prefers it by default; for others, see playbook 01's list): check the
  version and test as in `reference/discovery-commands.md` and playbook 01. Keep TLS 1.2 only as a
  short fallback for named clients. Certificates: P-384 or RSA-3072 keys, with no P-256 key anywhere in the chain
  (Windows plans to remove trust in P-256 roots in the Microsoft Trusted Root Program on 23 February 2027; Chrome's
  15 March 2027 P-256 CA-key change covers chains to its Root Store, not locally trusted private PKIs. Certbot still
  defaults to P-256, so set the key type: playbook 05). Post-quantum certificates for the public web are still to come (see the dated plans in
  `reference/current-facts.md`); automated renewal is what prepares you for a fast reissue when they, or an advisory,
  arrive (playbook 05).
- **Likely affected:** the TLS endpoint wherever it terminates (CDN, load balancer, reverse proxy, the server itself),
  and the connections from the server to its back ends and APIs.
- **Realistic attacks:** recorded HTTPS sessions decrypted later (logins, session cookies, personal data); later, a
  forged certificate once RSA or elliptic-curve signatures can be broken.

## Authentication services and apps

- **Do now:** follow your providers' advisories for password managers, identity providers and two-factor apps
  (`providers.md`, the provider-contacts skill), so their notices reach you. Make sure every login to them goes over
  TLS 1.3 with hybrid key exchange where you control the endpoint (identity provider, single sign-on proxy). Don't
  reset passwords or re-enrol two-factor codes before an advisory says why: playbook 08 says when a reset is needed.
- **Likely affected:** single sign-on and identity providers (token signing keys, SAML and OIDC certificates),
  password vaults and their sync, passkeys and two-factor seeds as stored by the service.
- **Realistic attacks:** recorded logins and vault syncs decrypted later; later, forged tokens or assertions once the
  signing algorithm can be broken, which is why identity providers will rotate signing keys (playbooks 07 and 09).
