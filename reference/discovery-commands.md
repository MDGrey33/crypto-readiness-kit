# Discovery commands (read-only)

Run only on systems the user allowed, and say what you will run first, and note each run in the inventory's discovery
log. None of these change anything, but they run as whoever is logged in: use a read-only identity (AWS
`SecurityAudit` or `ViewOnlyAccess`, Google Cloud Viewer, Azure Reader, a database role with `pg_monitor`), not an
administrator.

Active scans (`testssl.sh`, `nmap`, `ssh-audit`) send many connections and can trip intrusion alerts: scan only hosts
your organisation owns, under your scanning policy, and tell your security operations team first; scan
provider-run endpoints only where the provider's terms allow it. Install tools from your approved package source at a
pinned version. Several need tools the user may not have installed; say so rather than guessing their output.

## TLS endpoints

```sh
# Certificate details of a server (issuer, subject, key, validity)
openssl s_client -connect HOST:443 -servername HOST </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -enddate -text | grep -E "Subject:|Issuer:|Not After|Public Key Algorithm|Public-Key"

# Does it accept hybrid post-quantum key exchange? (needs OpenSSL 3.5 or newer locally)
openssl s_client -connect HOST:443 -servername HOST -groups X25519MLKEM768 </dev/null 2>&1 | grep -E "Negotiated|Server Temp Key|Protocol"

# Without hybrid: which group does a client offering X25519, P-256 and P-384 get? secp384r1 is P-384, the fallback
# playbook 01 recommends; X25519 or prime256v1 means it gets that group instead.
# It doesn't show that the server still accepts X25519 or P-256: repeat with -groups X25519, then -groups prime256v1
# (a failed handshake means those clients can't connect). Add -tls1_2 to check TLS 1.2 clients too
openssl s_client -connect HOST:443 -servername HOST -groups X25519:prime256v1:secp384r1 </dev/null 2>&1 | grep -E "Temp Key|Protocol"

# Key of every certificate the server sends, yours first: secp384r1 is P-384, prime256v1 is P-256, RSA shows its size.
# A first look only: the root is often not sent; playbook 05 ("Before you start") says what this does and doesn't show
openssl s_client -connect HOST:443 -servername HOST -showcerts </dev/null 2>/dev/null | openssl storeutl -noout -text -certs /dev/stdin 2>/dev/null | grep -E 'Subject:|Public-Key:|ASN1 OID'

# Full scan of protocols, ciphers and groups
testssl.sh --protocols --server-defaults --fs HOST:443     # https://testssl.sh ; --fs reports key exchange groups (older versions may not know post-quantum ones; the openssl line above checks those)
nmap --script ssl-enum-ciphers -p 443 HOST

# Certificates issued for your domains, including ones you did not know about (Certificate Transparency);
# this sends your domain name to crt.sh, a third party (the certificates themselves are public)
curl -s "https://crt.sh/?q=%25.example.org&output=json" | python3 -m json.tool | grep -E '"common_name"|"not_after"|"issuer_name"' | head -50
```

## SSH

```sh
ssh -Q kex                                  # key exchange algorithms your client supports
ssh -vv HOST exit 2>&1 | grep -E "kex: algorithm|host key algorithm"   # what was negotiated; this logs in, so only where a login is agreed
ssh-keyscan -t rsa,ecdsa,ed25519 HOST       # a server's host key types
ssh-audit HOST                              # https://github.com/jtesta/ssh-audit
for f in ~/.ssh/*.pub; do ssh-keygen -lf "$f"; done                    # your own key types and sizes
```

## Code and dependencies

```sh
# Crypto libraries and versions in a project (CycloneDX CBOM with cdxgen, https://github.com/CycloneDX/cdxgen)
# cdxgen may run the project's build tool (and so its code): run it in CI or a container
cdxgen -t <language> --include-crypto -o cbom.json .

# Hard-coded algorithm names (review hits by reading them, a match isn't a finding by itself);
# -o prints only the matched name, not the whole line, so a secret on the same line stays out of the output
grep -rIonE "RSA|ECDSA|secp256|P-256|prime256v1|Ed25519|X25519|RS256|ES256|PKCS1|ECDH" --exclude-dir=.git --exclude-dir=node_modules --exclude-dir=vendor .

openssl version -a                         # OpenSSL on a host
```

## Cloud and identity (examples)

```sh
aws acm list-certificates --includes keyTypes=RSA_1024,RSA_2048,RSA_3072,RSA_4096,EC_prime256v1,EC_secp384r1,EC_secp521r1   # all AWS certificates with their key types (ACM lists only RSA_2048 by default)
aws kms list-keys; aws kms describe-key --key-id <id>                   # KMS key specs
gcloud kms keys list --keyring <ring> --location <loc>
az keyvault certificate list --vault-name <vault>
```

## Common stacks

```sh
# nginx: protocols, key exchange groups and certificates it is configured with
nginx -T 2>/dev/null | grep -E "ssl_protocols|ssl_ecdh_curve|ssl_conf_command|ssl_certificate |listen .*ssl"

# PostgreSQL: TLS and password storage (psql as a role with pg_monitor)
psql -c "SHOW ssl;" -c "SHOW ssl_min_protocol_version;" -c "SHOW password_encryption;"
psql -c "SELECT ssl, version, cipher, count(*) FROM pg_stat_ssl GROUP BY 1,2,3;"   # what connected clients use
grep -vE "^\s*(#|$)" "$(psql -Atc 'SHOW hba_file;')"                               # hostssl vs host, scram-sha-256 vs md5

# AWS load balancers, CloudFront and RDS
aws elbv2 describe-load-balancers --query 'LoadBalancers[].LoadBalancerArn' --output text
aws elbv2 describe-listeners --load-balancer-arn <arn> --query 'Listeners[].[Port,Protocol,SslPolicy]'
aws elbv2 describe-ssl-policies --names <policy> --query 'SslPolicies[].[Name,SslProtocols]'
aws cloudfront get-distribution-config --id <id> --query 'DistributionConfig.ViewerCertificate'
aws rds describe-db-instances --query 'DBInstances[].[DBInstanceIdentifier,CACertificateIdentifier]'

# Okta (or any OIDC provider): public signing keys and their algorithms
curl -s https://<your-org>.okta.com/oauth2/v1/keys | python3 -m json.tool | grep -E '"(kty|alg|kid)"'
curl -s https://<your-org>.okta.com/.well-known/openid-configuration | python3 -m json.tool | grep -A3 signing_alg
```

## Secrets in plain view (locations only)

```sh
gitleaks detect --no-banner --redact     # https://github.com/gitleaks/gitleaks ; --redact keeps values out of output
```

Record what each command showed in the inventory: algorithm, size, where, date checked. Never paste a secret value.
