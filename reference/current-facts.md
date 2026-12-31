# Where things stand (dated facts)

Checked 4 December 2026; updated 31 December 2026. This page ages fast: each fact carries its date and source. The
news check (the `news-watch` skill) proposes updates; update the page whenever a source changes the picture.

## The short version (4 December 2026, point 5 added 5 December, point 6 added 7 December; points 5 and 6 updated 12 December; points 5 and 6 updated and point 7 added 31 December)

1. **Two separate things happened in one week.** On 30 November Anthropic published a *theoretical* quantum attack on
   the structured lattices behind the new post-quantum standards (ML-KEM, ML-DSA). Experts say it is nowhere near
   practical. On 2 December the US government said AI companies had disclosed discoveries affecting "some
   cryptography currently in use", and urged an immediate push to post-quantum cryptography. Cloudflare's CEO told
   people to "assume anything that uses RSA or Elliptic Curve cryptography", and said the two matters are separate.
2. **The priority is to move what uses RSA and elliptic curves to post-quantum algorithms**, hybrid where you can.
   Key exchange comes first, because traffic recorded today can be decrypted later. Signatures, certificates and
   firmware follow.
3. **Build crypto-agility while you do it.** The lattice result lowers long-term confidence in structured lattices, so
   you should be able to swap an algorithm again quickly. Use hybrids and the highest security level your systems can
   carry.
4. **No one has published a practical break of RSA or elliptic curves** as of this date, and US agencies say there is no "immediate and
   widespread threat". The details behind the 2 December guidance are not public. Prepare now, so that an advisory
   saying "do X now" finds you with an inventory and a plan.
5. **On 3 December browsers and certificate authorities started acting.** Windows plans to remove trust in P-256 root
   certificates in the Microsoft Trusted Root Program on 23 February 2027. Edge, Chrome and Apple have announced
   further P-256 CA restrictions by or on 15 March 2027, with different scopes: Chrome's applies to chains leading to
   its Root Store, not locally trusted private PKIs; Apple's block covers CA certificates currently in its Root Program
   for every trust purpose. Check affected chains with your CA and replace them before the applicable deadline.
   Mozilla wrote that it understands there has been "a substantial advance in classical cryptanalysis" of
   at least one widely deployed public-key system. Certificate authorities are moving to larger keys, and on 30
   December NIST brought its deprecation dates forward (point 6). If you run websites, check your certificate chains
   now (playbook 05).
6. **What to use until post-quantum is available (7 December 2026).** For server certificates, P-384 or RSA-3072, with
   no P-256 key anywhere in the chain: for the CA certificates above yours (intermediates, cross-signs, root), the
   announced restrictions differ by trust program and start with Windows on 23 February 2027 (point 5); for your own
   certificate's key it is Chrome's strong advice, not yet a rule. For key
   exchange, hybrid post-quantum first (`X25519MLKEM768`, or `SecP384r1MLKEM1024` where both ends support it), and P-384
   where hybrid isn't available. These are interim steps, not destinations: under NIST's dates of 30 December 2026,
   elliptic curves under 384 bits (P-256 and Ed25519 among them) are deprecated now and disallowed after 31 December
   2027, RSA and P-384 are deprecated after 2028, and a general disallow is planned after 2032. The goal stays
   post-quantum (point 2). No public break of P-256 has been shown. Facts behind each step: "What to use in the
   meantime" below.
7. **Which algorithms to move first (30 December 2026).** The US agencies named them: DSA, deprecated Diffie-Hellman
   groups and pairing-based cryptography "should be mitigated immediately"; prime-field elliptic curves other than
   P-384 and P-521, such as P-256 and Ed25519, should be "quickly transitioned". RSA is not on the list. Their
   assessment "has not changed", and the discoveries themselves are still not public (see "What is not known"). Facts:
   "The 2 December guidance" and "Standards and deadlines" below.

## Facts

### The lattice papers (30 November 2026)

- **30 Nov 2026: Anthropic published four lattice-cryptography papers** (with a Lean 4 formalisation) in its
  `formal-math` repository. The main one, "Galactic quasi-polynomial quantum algorithms for integral and module
  lattices", gives a quantum algorithm for the structured (module) lattice problems under ML-KEM and ML-DSA. Its own
  README says the algorithms "are not practical for the parameter sets of ML-KEM and ML-DSA". The results were found
  with unreleased Claude models. Source: https://github.com/anthropics/formal-math/tree/main/lattices (the
  repository's commit feed was read 4 Dec 2026; the paper's wording is as quoted in press coverage, e.g.
  https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/).
- **30 Nov 2026: Anthropic's statement** (on X, as reported): the papers "lower our long-term confidence in structured
  lattices"; "We still believe that ML-KEM and ML-DSA are two of the strongest public key algorithms available"; "The
  results do not have practical, real-world consequences for today's security systems". It advised continuing the
  move to post-quantum cryptography, using the highest security levels applications support, and considering hybrids.
  Source (reporting): https://www.csoonline.com/article/4255093/anthropics-ai-driven-cryptography-breakthrough-puts-enterprise-crypto-agility-to-the-test.html
- **30 Nov 2026: the Cryptography Incident Review Group (CIRG), 21 cryptographers, published its initial
  assessment.** Even about 2^1000 quantum operations would fall far short of the attack's cost against the smallest
  ML-KEM and ML-DSA parameter sets. There was no improvement in classical attacks on any mainstream lattice scheme, and
  none in quantum attacks on unstructured lattices. Its recommendations: continue the transition to post-quantum
  cryptography, use "the highest security level each application can support", prefer hybrid designs, and keep
  systems agile so schemes "can be replaced quickly if the need arises". Source (primary, read 4 Dec 2026):
  https://cirg.org/statements/1/
- **1 Dec 2026 (updated 3 Dec): Cloudflare, "Post-quantum cryptography is still safe".** Cloudflare calls the work
  purely theoretical and notes that quantum computers are "far more likely to break elliptic curves and RSA before
  lattices". Source (primary, read 4 Dec 2026): https://blog.cloudflare.com/pq-is-still-safe/

### The 2 December guidance (RSA and elliptic curves)

- **2 Dec 2026: NSA press release, "NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National
  Security Systems".** "Frontier SI companies have engaged with the U.S. government to responsibly disclose recent
  discoveries that impact the security of some cryptographic systems currently in use." It lists these actions:
  inventory cryptographic dependencies, including firmware validation; prioritise quantum-resistant firmware signatures
  and hardware roots of trust; put CNSA 2.0 into acquisitions; plan hardware replacement where needed; ensure crypto-agility; and track
  quantum-vulnerable systems. Source (primary, read 4 Dec 2026):
  https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
- **2 Dec 2026: NSA advisory "Immediate Actions to Push Toward Post-Quantum"** (PP-26-4956). The following is as
  reported, not read at source. Its priority actions are: inventory
  (TLS, IPsec, SSH, PKI, code signing), move TLS servers to TLS 1.3 with post-quantum or hybrid key exchange, stand
  up post-quantum certificate authorities, replace certificates and code-signing keys, update software and firmware,
  and isolate and monitor what cannot be fixed yet. PDF:
  https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF; reporting:
  https://thequantuminsider.com/2026/12/02/nsa-faster-post-quantum-cryptography-migration/
  As quoted by the cryptographer Filippo Valsorda (https://words.filippo.io/nsa-advisory/, 2 Dec 2026, read 7 Dec
  2026; these lines are as he quotes them, not checked against the PDF): the
  inventory should flag "algorithms not approved in CNSA 2.0 or CNSA 1.0 (e.g., DSA, elliptic curves other than P-384
  or P-521 for ECDH or ECDSA, EdDSA ...)"; "Verify the use of RSA 3K or P-384 as the base size for roots when updating
  infrastructure" (its footnote: "2K may be required for legacy support in certain instances"); and "If needing a
  hybrid key exchange, configure according to IETF RFC 10024 specifications."
- **2 Dec 2026: joint statement by ONCD, NSA and CISA.** "Recently, American SI companies have disclosed discoveries
  that impact the security of some cryptography currently in use. Our current assessment ... is that recent SI
  advances do not present an immediate and widespread threat to that cryptography", and industry and government must
  "expeditiously upgrade our digital infrastructure". Source (primary, read 4 Dec 2026):
  https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/
- **30 Dec 2026: US follow-up joint statement by ODNI, ONCD, NSA, CISA and NIST, "USG Follow-Up Joint Statement on
  Post Quantum Cryptography".** "Our assessment has not changed." It gives the private sector "additional detailed
  guidance on the specific cryptographic algorithms used for securing sensitive information that should be prioritized
  for PQC migration in light of recent advancements by frontier SI labs": "DSA (Digital Signature Algorithm)";
  "Deprecated Diffie-Hellman groups (such as IKE groups 22, 23 and 24)"; "Elliptic Curve Pairing-based cryptography";
  and "Cryptography based on Prime Field Elliptic Curves other than P-384 or P-521 (such as EC DH P-256, EC DSA P-256,
  or Ed25519)". "Of the above, DSA, the deprecated Diffie-Hellman groups, and pairing-based cryptography are the most
  vulnerable and should be mitigated immediately"; "Elliptic curve cryptography should be quickly transitioned". RSA is
  not on the list. "Where needed as an interim step, industry should migrate to algorithms that remain approved in
  NIST’s revised cryptographic algorithm guidelines" (NIST's new dates, under "Standards and deadlines"). "High-value
  assets and related systems should be prioritized over other assets, assuming algorithms and exposure are the same",
  and prioritisation should also account for "confidentiality risks to long-term sensitive data, keys underpinning
  trust infrastructure and authentication, exposure to adversarial attack (e.g., internet-facing versus internal
  system), and time to transition". It sets no date for the private sector. Source (primary, read 31 Dec 2026):
  https://www.cisa.gov/news-events/news/usg-follow-joint-statement-post-quantum-cryptography (the same text on NIST's
  site: https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography)
- **30 Dec 2026: UK NCSC on the US follow-up.** Its CEO said: "This update does not change the calculus on PQC
  migration", and organisations with high-value data, critical systems or complex technical dependencies should keep
  "a particular focus on completing the highest priority actions by 1st January 2031". Source (primary, read 31 Dec
  2026): https://www.ncsc.gov.uk/news/statement-on-algorithms-requiring-post-quantum-cryptography-migration
- **2–3 Dec 2026: Cloudflare CEO Matthew Prince on X** (@eastdakota): "Yes, we were briefed on something. Yes, it's a
  big deal." Asked which systems are affected: "Assume anything that uses RSA or Elliptic Curve cryptography." Asked
  whether this was the lattice papers: "Two completely separate things." Later: "We're not doomed, the researchers
  have been responsible and we have time before any potential techniques are released", and he advised following the
  NSA guidance. The post texts and links are as collected by Techmeme, not read on X itself:
  https://www.techmeme.com/261203/p7 (e.g. https://x.com/eastdakota/status/2128333858798186982).
- **1 Dec 2026: age v1.4.0, "post-quantum by default".** `age-keygen` makes post-quantum keys; age warns on the old
  X25519 keys, and files encrypted to them "could become retroactively decryptable in the future". Post-quantum keys
  exist since v1.3.0. Source (primary, read 4 Dec 2026): https://github.com/FiloSottile/age/releases
- **2 Dec 2026: Tailscale 1.106.** From 1.106.3, WireGuard handshakes between peers on Tailscale 1.106 or later include
  ML-KEM-768, against "store now, decrypt later"; the `hybrid-pq` label in `tailscale status --verbose` arrives in
  1.106.4 (3 Dec), so 1.106.3 doesn't show it. Source
  (primary, read 4 Dec 2026): https://tailscale.com/changelog
- **April 2025 onwards: OpenSSH 10.0 defaults to `mlkem768x25519-sha256`; OpenSSH 10.1 warns on non-post-quantum
  sessions** ("connection is not using a post-quantum key exchange algorithm"). Source (primary, read 4 Dec
  2026): https://www.openssh.org/pq.html
- **6 Oct 2026: OpenSSH 10.6 enables the hybrid post-quantum signature algorithm `ssh-mldsa44-ed25519`**
  (ML-DSA-44 combined with Ed25519). It no longer uses the `@openssh.com` suffix of the earlier experimental
  version: "Keys generated with the previous experimental support must be regenerated and/or removed." Source
  (primary, read 5 Dec 2026): https://www.openssh.org/releasenotes.html
- **28 Dec 2026: OpenSSH 10.7, "the OpenSSH project's initial response to the growing uncertainty about classical
  cryptography"**, "especially Finite Field cryptography and Elliptic Curve cryptography in 256-bit prime fields".
  OpenSSH says it will "prefer interim classical algorithms with increased security margin" where moving to
  post-quantum "is not immediately practical". `ssh-keygen` now makes ECDSA NIST P-384 keys by default (Ed25519
  before). The release adds the composite post-quantum signature `ssh-mldsa87-p384` (ML-DSA-87 with ECDSA P-384, per
  draft-ietf-sshm-composite-sigs-01), and the default signature preference now puts the post-quantum hybrids
  `ssh-mldsa44-ed25519` and `ssh-mldsa87-p384` first. Among classical (not post-quantum) key exchanges, the defaults
  now prefer P-384 and P-521 ahead of curve25519 and P-256. ES384 (P-384) FIDO security keys are "a short-term
  migration option away from ECDSA NIST P-256 and Ed25519 FIDO credentials". Announced, not yet released: the next
  release is to disable by default finite-field Diffie-Hellman in the client and elliptic-curve Diffie-Hellman for
  prime fields under 384 bits in the server. The release notes don't ask users to replace existing keys. Source
  (primary, read 29 Dec 2026): https://www.openssh.org/releasenotes.html
- **2 Dec 2026: joint statement by Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle.** "We
  strongly support the guidance issued by the U.S. government" urging organisations to move to post-quantum
  cryptography. Source (primary, read 5 Dec 2026): https://openai.com/index/joint-statement-post-quantum-cryptography
- **2 Dec 2026: UK NCSC.** Its CEO said organisations with high-value data, critical systems or complex technical
  dependencies should work towards the NCSC's migration timelines, "with a particular focus on completing the highest
  priority actions by 1st January 2031" (1 January 2031). Source (primary, read 5 Dec 2026):
  https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography
- **3 Dec 2026: Germany's BSI.** On present information it sees "keine unmittelbare und großflächige Gefährdung" (no
  immediate and widespread threat) to the cryptography in standard use, and urges a quick move to post-quantum
  cryptography. If AI models make further major advances against classical cryptography, earlier timelines would have
  to be "deutlich verkürzt" (shortened considerably). Source (primary, read 5 Dec 2026):
  https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/261203_Umstieg_quantensichere_Kryptografie.html
- **4 Dec 2026: France's ANSSI.** On present knowledge, the recent results "n’auraient pas d’implication pratique
  immédiate" (would have no immediate practical implication), but they are a reason to continue the post-quantum
  migration, with hybrids of proven and standardised post-quantum mechanisms and with crypto-agility. ANSSI thinks it
  likely that some mechanisms will be weakened, by a capable quantum computer, by advances from AI models, by academic
  research, "voire une alliance des trois" (or a combination of the three). It says the news reinforces its
  recommendations: prioritise the post-quantum and hybrid transition, with all sensitive systems migrated "d’ici fin
  2030" (by the end of 2030) and no system or product without post-quantum cryptography deployed after that date; its
  product qualification will require the quantum threat to be addressed from 2027 for the most critical products and
  "à compter de 2028" (from 2028) for the others; the highest-security parameter sets; standards resting on varied
  hard problems; hybrids; crypto-agile systems. On the lattice papers it "partage largement" (largely shares) CIRG's
  technical conclusions: the attack is theoretical and needs more than 2^1000 quantum operations. Source (primary,
  read 8 Dec 2026): https://cyber.gouv.fr/actualites/avis-de-lanssi-sur-avancees-permises-par-lia-et-leur-impact-sur-la-cryptographie/
- **3 Dec 2026: Mozilla.** "The nature of the discoveries has not been disclosed to Mozilla, but we understand there
  has been a substantial advance in classical cryptanalysis of at least one widely deployed public-key cryptosystem."
  Firefox will keep preferring hybrid post-quantum key exchange (X25519MLKEM768) and will put the stronger P-384 curve
  ahead of X25519 and P-256 where hybrid post-quantum is unavailable. Source (primary, read 5 Dec 2026):
  https://blog.mozilla.org/en/mozilla/post-quantum-transition/
- **5 Dec 2026: OpenAI and Anthropic joint statement.** "In recent months, while testing unreleased models,
  researchers at OpenAI and Anthropic separately found weaknesses in some of the cryptography that protects the
  internet." The findings "do not
  affect NIST's post-quantum standards and they aren't an immediate threat to the public"; they are "unrelated to
  Anthropic's recent papers on lattice cryptography", and the US government "referred to these discoveries in its
  December 2 announcement". Both companies are bringing the migration of their own systems forward to "the first half
  of 2027" and are "not publishing our methods or exact discovery timelines". Source (primary, read 6 Dec 2026):
  https://openai.com/index/joint-statement-recent-advances-cryptography
- **3 Dec 2026: Cloudflare, "Project Quantum Leap".** Cloudflare moved its target for being fully post-quantum,
  authentication included, from 2029 to 2027. Every system that relies on RSA or elliptic curves moves to
  post-quantum algorithms. Milestones: post-quantum certificates (Merkle Tree Certificates) in Q1 2027, post-quantum
  JWT, TLS and SSH on all interfaces by Q2 2027, and critical vendors required to use post-quantum cryptography in
  2027. Source (primary, read 4 Dec 2026): https://blog.cloudflare.com/project-quantum-leap/

### Standards and deadlines

- **30 Dec 2026: NIST's new transition dates, "Cryptographic Algorithm Transitions"** (page created 23 Dec, updated
  30 Dec 2026). "The statuses and dates on this page supersede the transition guidelines in SP 800-131A and NIST IR
  8547." "Now: elliptic-curve cryptography on curves smaller than 384 bits, including P-256 and Ed25519, is deprecated.
  NIST recommends migrating off these curves now." "After December 31, 2027: those elliptic curves are disallowed. The
  only exception is legacy use: verifying signatures and recomputing keys for information that is already protected."
  "After December 31, 2028: other quantum-vulnerable public-key algorithms, such as RSA and elliptic-curve cryptography
  on P-384 and larger curves, are deprecated." "After December 31, 2032: quantum-vulnerable public-key algorithms are
  planned to be generally disallowed." Finite-field Diffie-Hellman and MQV with FIPS 186-type parameters are
  disallowed now. Deprecated means an algorithm "may still be used ... but may present some level of security risk";
  disallowed means "no longer allowed for the stated purpose". Hybrid key exchange stays possible: after a classical
  key-establishment scheme is disallowed, it "can still be one input to an approved composite (hybrid)
  key-establishment technique, such as one that combines it with ML-KEM, as long as another input comes from an
  approved key-establishment scheme". Replacements: ML-KEM (FIPS 203), ML-DSA (FIPS 204) and SLH-DSA (FIPS 205).
  Sources (primary, read 31 Dec 2026): https://csrc.nist.gov/projects/crypto-transitions and
  https://csrc.nist.gov/projects/crypto-transitions/timelines
- **3 Dec 2026: Chrome plans to stop trusting ECDSA P-256 CA keys in chains to its Root Store from 15 Mar 2027.** "Websites whose
  certificates chain to a P-256 CA will need a new certificate to stay trusted by default in Chrome. The new
  certificate must be issued by a CA that does not use an ECDSA P-256 key, ideally one that is CNSA 1.0 compliant."
  After that date Chrome shows a full-page warning on such sites. Chrome also "strongly encourage[s]" sites to move
  their own keys off P-256 and to adopt hybrid key agreement (X25519MLKEM768). Its 11 Dec update clarifies that this
  affects only chains to roots in the Chrome Root Store, not P-256 CAs in locally trusted private PKIs. Source
  (primary, update read 12 Dec 2026):
  https://blog.google/security/keeping-https-connections-safe-in-chrome/
- **3 Dec 2026: NIST statement.** NIST "remains confident in the security of our post-quantum cryptography
  standards", says organisations "should aggressively accelerate their planned transition to post quantum
  cryptography", and "will soon release a revised and more aggressive deprecation timeline" (it published its new
  dates on 30 Dec 2026, above). Source (primary, read 5 Dec 2026):
  https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security
- **3 Dec 2026: Let's Encrypt.** It aims to make post-quantum Merkle Tree Certificates generally available in early
  February 2027. Its ECDSA roots and intermediates use 384-bit keys. It recommends that ACME clients requesting ECDSA
  certificates default to 384-bit keys, and those requesting RSA certificates default to 3072-bit keys. Source
  (primary, read 5 Dec 2026): https://letsencrypt.org/2026/12/03/crypto-algorithms.html
- **Dec 2026 (page updated 7 Dec 2026): Google Trust Services** "may temporarily stop ECDSA issuance prior to
  deploying new ECDSA intermediates using NIST P-384 or higher keys", and "will revoke all P-256 intermediates on or
  before March 15, 2027", the day Chrome plans to stop trusting P-256 CA keys in chains to its Root Store. Until that update the page said it "will"
  stop ECDSA issuance and would revoke them "within the next 90 days", with no date. Its ECDSA roots use P-384 keys
  and its current ECDSA issuing intermediates P-256. It plans a Merkle Tree Certificate test endpoint in January 2027.
  Source (primary, read 9 Dec 2026):
  https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults
- **10 Dec 2026: Android and P-256 CA keys.** Google says Android is working to follow similar timelines to Chrome's
  15 March 2027 P-256 CA-key distrust, but gives no Android date. Source:
  https://blog.google/security/post-quantum-security-on-android/
- **4 Dec 2026: Microsoft Trusted Root Program and Edge.** Microsoft plans to remove trust in ECDSA P-256 root
  certificates in its Trusted Root Program on Windows on 23 February 2027 and Edge on 15 March 2027; other product
  plans are being evaluated. Edge says it will stop trusting site certificates chaining to a CA with a P-256 key by
  15 March 2027. Sources: https://github.com/TrustedRootProgram/Program-Requirements/blob/main/Announcements.md and
  https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/
- **10 Dec 2026: Apple Root Program Policy 2.1.** CA owners must not sign P-256 subordinate CA certificates,
  including cross-certificates; from 15 January 2027 they must not use a P-256 key to sign subscriber certificates or
  precertificates. On 15 March 2027 Apple will block P-256 CA certificates currently in the Apple Root Program for every
  trust purpose. Source: https://github.com/apple/apple-root-program/pull/3/files
- **11 Dec 2026: Cloudflare's managed certificates.** Cloudflare plans to reissue its managed visitor-to-Cloudflare
  certificates on P-384 chains and keys by 15 January 2027. Customers who upload their own certificates may need to
  replace them by 23 February 2027. Source: https://blog.cloudflare.com/pq-your-domain/

- **27 Oct 2026: NIST IR 8547 (final), "Transition to Post-Quantum Cryptography Standards".** RSA, ECDSA, EdDSA,
  finite-field and elliptic-curve Diffie-Hellman and RSA key establishment, at every approved strength (so P-256,
  RSA-3072 and Ed25519 too), are "Deprecated after 2030" and "Disallowed after 2035" (Tables 2 and 4). Superseded on 30
  Dec 2026: NIST's transitions page (above) replaces these transition dates with earlier ones. Key
  establishment comes first because of "harvest now, decrypt later". US federal high-value systems need quantum-resistant
  key establishment by 31 Dec 2030 and signatures by 31 Dec 2031 (EO 14412, OMB M-26-15). Replacements: ML-KEM
  (FIPS 203) for key establishment; ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) for signatures. Source (primary, PDF
  read 4 Dec 2026): https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf
- **Sep 2022, reaffirmed 2 Dec 2026: CNSA 2.0** (US national security systems). On 2 Dec 2026 the NSA told system owners to
  "prioritize implementation of Commercial National Security Algorithm Suite 2.0" and to put it into acquisitions.
  Source (primary, read 4 Dec 2026): https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
  CNSA 2.0 specifies the highest parameter sets (ML-KEM-1024, ML-DSA-87). That is from NSA's 2022 algorithm list, not
  re-read for this page:
  https://media.defense.gov/2022/Sep/07/2003071834/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS_.PDF
- **March 2025 (republished Aug 2026): UK NCSC migration timelines.** By 2028, discovery, assessment and a migration plan, and
  telling suppliers what you need. 2028–2031, the high-priority migrations. 2031–2035, complete the migration. Source:
  https://www.ncsc.gov.uk/guidance/pqc-migration-timelines
- **11 Apr 2025: CA/Browser Forum ballot SC-081v3 shortens public TLS certificate lifetimes.** 200 days from 15 Mar
  2026, 100 days from 15 Mar 2027, 47 days from 15 Mar 2029 (domain validation reuse: 200, 100, then 10 days).
  Manual certificate handling will not keep up; automate issuance (ACME) now, which also makes a mass reissue
  possible. Source: https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/
- **4 Jun 2025: Let's Encrypt stopped sending certificate-expiry emails** and no longer stores the ACME account
  email. Don't rely on a CA's email to tell you a certificate is about to expire; monitor it yourself. Source:
  https://letsencrypt.org/2025/06/26/expiration-notification-service-has-ended.html

### What to use in the meantime: certificates and key exchange (7 December 2026)

These are interim choices while post-quantum certificates and key exchange arrive everywhere. NIST's dates of 30
December 2026 (above) deprecate the classical ones too: curves under 384 bits such as P-256 now (disallowed after 31
December 2027), RSA and P-384 after 2028. A hybrid keeps its post-quantum half, and NIST still allows a disallowed
classical key exchange as one input to a hybrid with ML-KEM.

- **4 Dec 2026: Chrome Root Program, "Chrome will soon block certificate chains that include P-256 CA keys"** (its
  notice on the CCADB public list, after Chrome's 3 Dec post). From 00:00 UTC on 15 Mar 2027, Chrome plans to block
  TLS server certificates that chain to a root in the Chrome Root Store when "any CA certificate in the chain has an
  ECDSA P-256 (secp256r1) key". "This covers roots and subordinate CAs (including cross-certificates)", and it
  "applies to all certificates, regardless of when they were issued or when they expire". "Chrome expects to enforce
  this change in version 164 and higher." "Subscriber keys are not affected at this time": a leaf certificate with a
  P-256 key keeps working under this Chrome change if no CA certificate in its chain uses P-256, though Chrome's 3 Dec post strongly encourages
  moving server keys off P-256. For the replacement: "Aligned with CNSA 1.0, we recommend P-384, or RSA with a modulus
  of at least 3072 bits." As of 2 Dec 2026 about 330 subordinate CA certificates and 3 roots trusted by Chrome had
  P-256 keys, covering about 25% of unexpired TLS certificates Chrome trusts; more than 99% of those were due to
  expire before 15 Mar 2027. Source (primary, read 7 Dec 2026):
  https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o
- **CNSA 1.0 sizes** (the suite Chrome's notice points to): "ECDSA and ECDH are used with the NIST P-384 curve" and
  "RSA and DH are used with a 3072-bit or 4096-bit modulus" (RFC 9151, April 2022, written by the NSA). Source
  (primary, read 7 Dec 2026): https://www.rfc-editor.org/rfc/rfc9151.html
- **3 Dec 2026: Mozilla on key exchange without hybrid.** "Where support for X25519MLKEM768 cannot be deployed, we
  recommend enabling the use of P-384 for key exchange in TLS. This is supported even by servers limited to TLS 1.2
  and may offer better protection in the interim." It also says that "the majority of intermediate and root
  certificates already use stronger algorithms like P-384 and RSA-4096". Source (primary, read 7 Dec 2026):
  https://blog.mozilla.org/en/mozilla/post-quantum-transition/
- **Aug 2026: RFC 10024, hybrid key agreement for TLS 1.3.** It defines `X25519MLKEM768` (marked recommended),
  `SecP256r1MLKEM768` and `SecP384r1MLKEM1024`. In `X25519MLKEM768` the classical half is X25519, a 256-bit curve, so
  if 256-bit curves are weakened more of its protection rests on ML-KEM-768; it is still the most widely supported
  hybrid. `SecP384r1MLKEM1024` pairs P-384 with ML-KEM-1024 where both ends offer it. Source (primary, read 7 Dec
  2026): https://www.rfc-editor.org/rfc/rfc10024.html
- **3 Dec 2026: Let's Encrypt, sizes in practice.** Its ECDSA roots and intermediates use 384-bit keys; its "RSA roots
  use 4096 bit keys and our RSA intermediates use 2048 bit keys", which it "may change ... to larger key sizes, either
  3072 or 4096 bits". It recommends ACME clients default to 384-bit ECDSA or 3072-bit RSA certificates. Source
  (primary, read 7 Dec 2026): https://letsencrypt.org/2026/12/03/crypto-algorithms.html
- **Certbot's defaults** (documentation for Certbot 5.10.0, read 7 Dec 2026): since version 2.0.0 it defaults to ECDSA
  `secp256r1` (P-256) keys for new certificates, and to 2048-bit keys for RSA. Ask for P-384 with
  `--key-type ecdsa --elliptic-curve secp384r1`, or RSA-3072 with `--key-type rsa --rsa-key-size 3072` (playbook 05).
  Source (primary): https://eff-certbot.readthedocs.io/en/stable/using.html

### If ML-KEM weakens: what to switch to (6 December 2026)

ML-KEM stays the recommended key exchange. These are the backups named by standards bodies in case structured
lattices, the maths under ML-KEM, weaken further. Both cost much bigger keys and messages. The sizes below are in
bytes, at the same security level (NIST category 3), as each source gives them; ML-KEM-768 is 1,184 (public key) and
1,088 (ciphertext) (FIPS 203, Table 3: https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf). Use either in hybrid
mode with a classical method, as BSI recommends for all quantum-safe methods.

- **11 Mar 2025: NIST chose HQC as its backup for ML-KEM.** HQC is "based on different math than ML-KEM"
  (error-correcting codes, not lattices). NIST planned "a draft standard ... in about a year, with a finalized standard
  expected in 2027". As of 6 Dec 2026 its standard is not yet published: NIST's project page says its standardisation
  "is underway", and NIST's list of standards shows none for it. HQC-192: public key 4,522, ciphertext 9,042 (NIST IR
  8545, March 2025, Table 7). BSI intends to recommend HQC once the standard is out. Sources (primary, read 6 Dec
  2026): https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption,
  https://csrc.nist.gov/projects/post-quantum-cryptography, https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8545.pdf
- **2026: FrodoKEM, the conservative lattice option.** It is a lattice scheme too, but on unstructured lattices, so
  attacks that exploit ML-KEM's structure "might be defeated by the absence of structure" (ANSSI). It is standardised
  in ISO/IEC 18033-2:2006/Amd 2:2026 (as its designers state; not checked against the ISO text). Germany's BSI
  (TR-02102-1, version 2026-01) considers FrodoKEM-976 and FrodoKEM-1344 "cryptographically suitable for the long-term
  protection of confidential information". France's ANSSI (21 Dec 2023) calls it "a valid and conservative option in
  high security applications where the resulting performance penalty (in particular in terms of bandwidth) is not
  prohibitive". FrodoKEM-976: public key 15,632, ciphertext 15,792 (Internet-Draft draft-longa-cfrg-frodokem-04,
  December 2026, Table 6). Sources (primary, read 6 Dec 2026): https://frodokem.org/,
  https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.pdf,
  https://messervices.cyber.gouv.fr/documents-guides/follow_up_position_paper_on_post_quantum_cryptography.pdf,
  https://datatracker.ietf.org/doc/draft-longa-cfrg-frodokem/

## What is not known (8 December 2026)

- What the 2 December disclosures are, and when (if ever) details will be published (updated 31 Dec 2026). On 30 Dec
  2026 the US agencies named the algorithms to prioritise "in light of recent advancements by frontier SI labs" (DSA,
  deprecated Diffie-Hellman groups, pairing-based cryptography, and prime-field elliptic curves other than P-384 and
  P-521; not RSA), but not the discoveries themselves ("Facts", above). Until then the NSA texts had named neither RSA
  nor elliptic curves; Cloudflare's CEO had named both. Mozilla says only "at least one
  widely deployed public-key cryptosystem". OpenAI and Anthropic confirmed on 5 Dec 2026 that the discoveries are
  theirs and do not affect NIST's post-quantum standards, but did not name the algorithms either. The cryptographer
  Filippo Valsorda reads the NSA advisory as saying that
  "256-bit elliptic curves (P-256 and Curve25519/X25519/Ed25519) are likely broken or significantly weaker than we
  thought; RSA and P-384 might be fine as an interim solution" (https://words.filippo.io/nsa-advisory/, 2 Dec 2026,
  read 5 Dec 2026). That is one expert's reading, not a statement by an agency or a vendor.
- **Unconfirmed report, 7 Dec 2026: the New York Times** ("A.I. May Threaten Vital Tool for Digital Security, N.S.A.
  Fears", Dustin Volz and Charlie Savage) says, "according to people with knowledge of the matter", that the weakness
  is in "elliptic curve cryptography", and that "Anthropic first discovered the weakness in October, and OpenAI largely
  replicated it sometime in November". Asked for comment, the companies' representatives "did not address the
  discovery at issue" and pointed to their 5 Dec joint statement. The article is behind a paywall after its opening
  paragraphs; in those, no agency confirms the report and no curve or key size is named. Treat it as a lead, not a
  fact. Source (read 8 Dec 2026): https://www.nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html
- **Unconfirmed report, 9 Dec 2026: the New York Times** reports that Anthropic researchers estimated that cracking
  elliptic-curve cryptography would cost hundreds of millions to billions of dollars, citing five anonymous people
  familiar with the meeting. It also reports that OpenAI researchers said they found similar weaknesses, and that
  the labs warned a well-resourced foreign adversary, especially China, was likely close behind. These are reported
  claims, not independently confirmed findings. Source:
  https://www.nytimes.com/2026/12/09/us/anthropic-ai-encryption-internet-security.html
- Whether the NSA advisory PDF says more than its press coverage (not read at source for this page).
- How quickly the lattice attack will be improved. CIRG expects improvements.
