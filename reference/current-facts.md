# Where things stand (dated facts)

Checked 4 December 2026; updated 6 December 2026. This page ages fast: each fact carries its date and source. The
news check (the `news-watch` skill) proposes updates; update the page whenever a source changes the picture.

## The short version (4 December 2026, point 5 added 5 December)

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
5. **On 3 December browsers and certificate authorities started acting.** Chrome will stop trusting certificate
   authorities whose keys use the P-256 curve from 15 March 2027, so certificates that chain to one need replacing
   before then. Mozilla wrote that it understands there has been "a substantial advance in classical cryptanalysis" of
   at least one widely deployed public-key system. Certificate authorities are moving to larger keys, and NIST will
   bring its deprecation dates forward. If you run websites, check your certificate chains now (playbook 05).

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
- **2 Dec 2026: NSA advisory "Immediate Actions to Push Toward Post-Quantum"** (PP-26-4956). Its PDF refused this
  kit's author (HTTP 403), so the following is as reported, not read at source. Its priority actions are: inventory
  (TLS, IPsec, SSH, PKI, code signing), move TLS servers to TLS 1.3 with post-quantum or hybrid key exchange, stand
  up post-quantum certificate authorities, replace certificates and code-signing keys, update software and firmware,
  and isolate and monitor what cannot be fixed yet. PDF:
  https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF; reporting:
  https://thequantuminsider.com/2026/12/02/nsa-faster-post-quantum-cryptography-migration/
- **2 Dec 2026: joint statement by ONCD, NSA and CISA.** "Recently, American SI companies have disclosed discoveries
  that impact the security of some cryptography currently in use. Our current assessment ... is that recent SI
  advances do not present an immediate and widespread threat to that cryptography", and industry and government must
  "expeditiously upgrade our digital infrastructure". Source (primary, read 4 Dec 2026):
  https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/
- **2–3 Dec 2026: Cloudflare CEO Matthew Prince on X** (@eastdakota): "Yes, we were briefed on something. Yes, it's a
  big deal." Asked which systems are affected: "Assume anything that uses RSA or Elliptic Curve cryptography." Asked
  whether this was the lattice papers: "Two completely separate things." Later: "We're not doomed, the researchers
  have been responsible and we have time before any potential techniques are released", and he advised following the
  NSA guidance. X itself was not readable by this kit's author; the post texts and links are from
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

- **3 Dec 2026: Chrome will stop trusting CA keys that use ECDSA P-256 from 15 Mar 2027.** "Websites whose
  certificates chain to a P-256 CA will need a new certificate to stay trusted by default in Chrome. The new
  certificate must be issued by a CA that does not use an ECDSA P-256 key, ideally one that is CNSA 1.0 compliant."
  After that date Chrome shows a full-page warning on such sites. Chrome also "strongly encourage[s]" sites to move
  their own keys off P-256 and to adopt hybrid key agreement (X25519MLKEM768). Source (primary, read 5 Dec 2026):
  https://blog.google/security/keeping-https-connections-safe-in-chrome/
- **3 Dec 2026: NIST statement.** NIST "remains confident in the security of our post-quantum cryptography
  standards", says organisations "should aggressively accelerate their planned transition to post quantum
  cryptography", and "will soon release a revised and more aggressive deprecation timeline". Source (primary, read
  5 Dec 2026): https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security
- **3 Dec 2026: Let's Encrypt.** It aims to make post-quantum Merkle Tree Certificates generally available in early
  February 2027. Its ECDSA roots and intermediates use 384-bit keys. It recommends that ACME clients requesting ECDSA
  certificates default to 384-bit keys, and those requesting RSA certificates default to 3072-bit keys. Source
  (primary, read 5 Dec 2026): https://letsencrypt.org/2026/12/03/crypto-algorithms.html
- **Dec 2026 (page updated 5 Dec 2026): Google Trust Services** "will temporarily stop ECDSA issuance until new ECDSA
  intermediates using NIST P-384 or higher keys are deployed", and "will revoke all P-256 intermediates within the next
  90 days" (no date given; this sentence was added on 5 Dec). Its ECDSA roots use P-384 keys and its current ECDSA
  issuing intermediates P-256. It plans a Merkle Tree Certificate test endpoint in January 2027. Source (primary, read
  6 Dec 2026):
  https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults

- **27 Oct 2026: NIST IR 8547 (final), "Transition to Post-Quantum Cryptography Standards".** RSA, ECDSA, EdDSA,
  finite-field and elliptic-curve Diffie-Hellman and RSA key establishment, at every approved strength (so P-256,
  RSA-3072 and Ed25519 too), are "Deprecated after 2030" and "Disallowed after 2035" (Tables 2 and 4). Key
  establishment comes first because of "harvest now, decrypt later". US federal high-value systems need quantum-resistant
  key establishment by 31 Dec 2030 and signatures by 31 Dec 2031 (EO 14412, OMB M-26-15). Replacements: ML-KEM
  (FIPS 203) for key establishment; ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) for signatures. Source (primary, PDF
  read 4 Dec 2026): https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf
- **Sep 2022, reaffirmed 2 Dec 2026: CNSA 2.0** (US national security systems). On 2 Dec 2026 the NSA told system owners to
  "prioritize implementation of Commercial National Security Algorithm Suite 2.0" and to put it into acquisitions.
  Source (primary, read 4 Dec 2026): https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
  CNSA 2.0 specifies the highest parameter sets (ML-KEM-1024, ML-DSA-87). That is from NSA's 2022 algorithm list, not
  re-read for this page (its host refused this kit's author):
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
  in ISO/IEC 18033-2:2006/Amd 2:2026 (as its designers state; the ISO page wasn't readable here). Germany's BSI
  (TR-02102-1, version 2026-01) considers FrodoKEM-976 and FrodoKEM-1344 "cryptographically suitable for the long-term
  protection of confidential information". France's ANSSI (21 Dec 2023) calls it "a valid and conservative option in
  high security applications where the resulting performance penalty (in particular in terms of bandwidth) is not
  prohibitive". FrodoKEM-976: public key 15,632, ciphertext 15,792 (Internet-Draft draft-longa-cfrg-frodokem-04,
  December 2026, Table 6). Sources (primary, read 6 Dec 2026): https://frodokem.org/,
  https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.pdf,
  https://messervices.cyber.gouv.fr/documents-guides/follow_up_position_paper_on_post_quantum_cryptography.pdf,
  https://datatracker.ietf.org/doc/draft-longa-cfrg-frodokem/

## What is not known (6 December 2026)

- What the 2 December disclosures are, which algorithms or key sizes they affect, and when (if ever) details will be
  published. The NSA texts do not name RSA or elliptic curves; Cloudflare's CEO did. Mozilla says only "at least one
  widely deployed public-key cryptosystem". OpenAI and Anthropic confirmed on 5 Dec 2026 that the discoveries are
  theirs and do not affect NIST's post-quantum standards, but did not name the algorithms either. The cryptographer
  Filippo Valsorda reads the NSA advisory as saying that
  "256-bit elliptic curves (P-256 and Curve25519/X25519/Ed25519) are likely broken or significantly weaker than we
  thought; RSA and P-384 might be fine as an interim solution" (https://words.filippo.io/nsa-advisory/, 2 Dec 2026,
  read 5 Dec 2026). That is one expert's reading, not a statement by an agency or a vendor.
- Whether the NSA advisory PDF says more than its press coverage (not read at source here).
- How quickly the lattice attack will be improved. CIRG expects improvements.
