---
name: contribute
description: Help someone turn what they learned into a contribution to this kit - a playbook for a specific product, a provider's advisory page or notification setting, a corrected or new dated fact, a news source, clearer instructions - generalised so it helps others, with help taking out their organisation's details and secrets, in the kit's format, with a drafted pull request. Use when someone says "I want to contribute", "add this to the kit", "we solved this for our VPN, can others use it?", or after an advisory response that taught something new.
---

# Contribute

The kit gets better when the people using it share what they learned. Your job is to turn their experience into
something another team can use, while helping them keep their own systems' details out of it.

## 1. Find what is worth sharing

Ask what they want to add, or offer it once an advisory response or a migration is closed and the affected systems
are fixed:

- **a playbook** for a specific product or kind of advisory (`playbooks/`);
- **a provider's advisory page or security-contact setting** (`reference/provider-notification-settings.md`,
  `reference/news-sources.md`);
- **a fact** that changed or is missing (`reference/current-facts.md`);
- **a news source** that stays readable;
- **clearer instructions** in a skill, when something confused them.

Check the kit first: if it already covers the point, improve that file rather than adding a new one.

## 2. Generalise and strip

Their notes are about their systems; the contribution must be about the product or the advisory.

- Remove everything from their environment: host names, IP addresses, account and tenant IDs, customer and staff
  names, internal URLs, ticket numbers, anything from `my-readiness/`. Replace with neutral examples
  (`vpn.example.org`, `example-tenant`).
- Never include a secret: no keys, passwords, tokens or connection strings, not even expired ones.
- Keep what others need: product names and versions, the exact settings, commands and the order of steps, what went
  wrong and how they noticed.
- No scripts. If they wrote one, describe what it does as steps; others build their own from the instructions.
- Leave out versions they still run, counts and dates of their own changes, and anything that shows what isn't fixed
  yet. Ask them to check their organisation's open-source contribution policy before publishing.

## 3. Put it in the kit's form

- **Playbooks** use the headings `## Triggers`, `## Before you start`, `## Steps`, `## Verification`, `## Rollback`, and
  are listed in `playbooks/README.md`.
- **Facts** carry the date and a link to the source; prefer primary sources (the standard, the agency, the vendor). Put
  "(checked <date>)" on settings that come from a provider's console.
- **Skills** keep the frontmatter (`name`, `description`) and say when to use them.
- Plain words, short sentences; no absolute rule where the situation decides.

## 4. Check it by reading

- Read the changed files as a stranger would: does it make sense without their context?
- Read it once more only for leaks: names, addresses, IDs, secrets.
- Tell them what you took out, and that your reading can miss things: ask them to read the whole change themselves
  for anything private before it goes anywhere public. Don't present your pass as a guarantee.
- Check every link opens and every date is there.

## 5. Prepare the pull request

Draft for them:

- a title saying what the change adds or fixes;
- a description: what changed, why, the sources with their dates, and how they tested it (for example "upgraded
  from 9.1 to 9.3 in a test environment, then in production");
- which files changed.

They fork the repository, put the change on a branch and open the pull request, or ask you to open it, which is
their go-ahead. Give them the final diff and the link when you do, so they see exactly what went public: publishing
can't be undone. Questions that aren't a change yet go to the repository's Discussions. Pull requests from
contributors: the repository owner is asked to review each one; the branch rule requires a code owner's approval
before merging, but the owner, as administrator, can merge without one. Contributions are under the MIT licence.
