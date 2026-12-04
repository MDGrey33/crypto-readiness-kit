# News watch: <organisation>

Written with Claude (the `news-watch` skill) in `my-readiness/news-watch.md`. Keep it private, with the inventory.
Each check reads this file, so edit it whenever your systems, providers or interests change.

## Topics: what to listen for

- **Our systems and versions:** <e.g. "ExampleVPN Gateway 9.1", "nginx 1.26", "OpenSSL 3.x in our product">
- **Algorithms we depend on:** <e.g. RSA-2048 (VPN, SSO signing), ECDSA P-256 (web certificate)>
- **Our providers:** <CA, cloud, identity provider, SaaS>
- **The wider story:** the items in the kit's `reference/current-facts.md` (post-quantum moves, AI-assisted
  cryptanalysis, deadlines)

## Channels: where to listen

- **From the kit's list** (`reference/news-sources.md`): <all, or the ones kept>
- **Our providers' advisories:** <provider → advisory page, feed or mailing list>
- **People and accounts we follow:** <e.g. a vendor's CEO on X; read through news coverage when X can't be read>
- **Other feeds our team reads:** <...>

## How often and how we are told

- **Interval:** <e.g. daily>, and a check at once when news breaks.
- **Report:** only what needs action, with systems, deadline and playbook; <"plus one line when nothing is new", or
  "nothing when nothing is new">.

## The loop

- **Started:** <date and time>, in <which machine and session>.
- **Loop ID and next run:** <id> / <time>.
- **Expires:** <start + 30 days; + 7 days before Claude Code 2.1.330>. **Recreate by:** <a day before>.
- **Durable alternative** (Desktop or cloud scheduled task): <none / which, set up when>.
