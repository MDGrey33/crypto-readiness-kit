# News sources for the news check

The `news-watch` skill reads these. Feeds and pages were checked readable on 4 December 2026, and the Google, NIST,
Mozilla and ePrint rows again on 5 December 2026; sources move, so the skill notes any it can't read. The user's own
channels (their providers' advisory pages, people they follow) go in their watch, `my-readiness/news-watch.md`,
outside the kit, not here.

## Government and standards

| Source | Where | Kind |
|---|---|---|
| CISA cybersecurity advisories (US) | https://www.cisa.gov/cybersecurity-advisories/all.xml | RSS feed |
| CISA news (US) | https://www.cisa.gov/news.xml | RSS feed |
| NSA cybersecurity advisories and press releases (US) | https://www.nsa.gov/Cybersecurity/Cybersecurity-Advisories-Guidance/ and https://www.nsa.gov/Press-Room/ | web pages; on 4 Dec 2026 nsa.gov refused plain scripted requests, so search the web for "NSA cybersecurity advisory" with the date if fetching fails |
| NIST news (US), including post-quantum standards | https://www.nist.gov/news-events/news/rss.xml and https://www.nist.gov/pqc | RSS feed, plus a web page: NIST's post-quantum statements are published under https://www.nist.gov/pqc and are not in the news feed (the 3 Dec 2026 statement wasn't), so read that page as well |
| NCSC (UK) | https://www.ncsc.gov.uk/api/1/services/v1/all-rss-feed.xml | RSS feed |
| BSI press (Germany) | https://www.bsi.bund.de/SiteGlobals/Functions/RSSFeed/RSSNewsfeed/RSSNewsfeed_Presse_Veranstaltungen.xml | RSS feed |
| Cryptography Incident Review Group statements | https://cirg.org/ (statements under https://cirg.org/statements/) | web page; read each statement, since they can be revised in place |

## Research

| Source | Where | Kind |
|---|---|---|
| IACR ePrint (new cryptography papers) | https://eprint.iacr.org/rss/rss.xml and https://eprint.iacr.org/days/7 | RSS feed; many papers a day, so look for cryptanalysis of RSA, elliptic curves, ML-KEM, ML-DSA, SLH-DSA or of algorithms in the inventory. The feed can lag (on 5 Dec 2026 its newest entry was 1 Dec), so read the last-7-days page as well |
| Anthropic formal-math repository (the 30 Nov 2026 lattice papers) | https://github.com/anthropics/formal-math/commits/main.atom | Atom feed |
| Scott Aaronson (quantum computing commentary) | https://scottaaronson.blog/?feed=rss2 | RSS feed |

## Vendors and infrastructure

| Source | Where | Kind |
|---|---|---|
| Cloudflare blog, post-quantum | https://blog.cloudflare.com/tag/post-quantum/rss | RSS feed |
| Google security posts (including Chrome's) | https://blog.google/security/rss/ | RSS feed; it carries the 3 Dec 2026 Chrome post, while the older Google Security Blog feed's newest entry is from April 2026 |
| Mozilla blog | https://blog.mozilla.org/feed/ | RSS feed; Firefox's cryptography plans |
| Let's Encrypt | https://letsencrypt.org/feed.xml | RSS feed |
| OpenSSL news and security advisories | https://openssl-library.org/news/index.xml | RSS feed |

## Without a feed: search

- **Posts on X** by vendors and their leaders. The 2–3 Dec 2026 posts by Cloudflare's CEO Matthew Prince
  (@eastdakota) are an example. On 4 Dec 2026 x.com could not be read without signing in, so search the web for
  news coverage that quotes such posts, and say that it is second-hand.
- **Follow-ups to the story in `reference/current-facts.md`**: the 30 Nov 2026 lattice papers and the 2 Dec 2026 US
  guidance. Search for statements by NIST, NSA, CISA, NCSC, BSI, ANSSI, CIRG and the large vendors since the date of
  the last check.
- **The user's providers**: each provider in `my-readiness/providers.md`, for its security advisories and its
  post-quantum plan.
