# Contributing

This kit is meant to be an industry effort: the more teams add what they learn, the better everyone is prepared when
a cryptography advisory lands. Contributions are welcome from anyone.

## What is most useful

- **Playbooks for specific products:** how to move a particular VPN, load balancer, identity provider, HSM, database
  or library to post-quantum cryptography, or how to answer an advisory for it. Use the playbook headings: Triggers,
  Before you start, Steps, Verification, Rollback.
- **Provider advisory pages and notification settings:** where a provider publishes security advisories, and how to
  set the security contact in its console. Add them to `reference/provider-notification-settings.md` or
  `reference/news-sources.md`, with the date you checked.
- **Corrections and new facts:** a date that moved, a standard that changed, a vendor plan. Every fact needs its date
  and a link to the source; prefer primary sources (the standard, the agency, the vendor).
- **News sources** that stay readable and matter for this issue.
- **Clearer instructions** for the skills in `.agents/skills/`.

## How

1. Fork the repository and make your change on a branch. In Codex, the `contribute` skill (`$contribute`) helps: it
   turns what you learned into a contribution in the kit's format, helps you take out your organisation's details and
   secrets, and drafts the pull request text. It can miss things, so read the whole change yourself for anything private
   before you open the pull request: once it is public, it stays in the history.
2. Open a pull request saying what changed, why, and your sources.
3. Questions, ideas and news that isn't a change yet: use GitHub Discussions.

## Rules

- **Instructions only:** Markdown that AI coding assistants (Codex first) and people read. No scripts. If you build a
  script for your own systems from these instructions, keep it in your own repository.
- **Nothing from your own environment:** no secrets, host names, customer names or anything from your `my-readiness/`
  folder.
- **Licence:** contributions are accepted under the MIT licence (`LICENSE`).
- **Review:** the repository owner is asked to review every pull request. The branch rule requires a code owner's
  approving review before merging, but the owner, as the repository's administrator, can merge without one.
