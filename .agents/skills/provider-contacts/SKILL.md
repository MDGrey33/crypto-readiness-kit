---
name: provider-contacts
description: Make sure every provider the user depends on (CAs, cloud, identity, DNS and registrar, SaaS, software and hardware vendors) knows which email address to notify when action is needed - list the providers, set the security or technical contact in each account where one exists, draft a message giving that address where it doesn't, and keep a register of what was set where. Use after the inventory, when adding a provider, or when asked "will we even hear about it".
---

# Provider contacts

When an advisory says "reissue now" or "rotate within 24 hours", the provider's email must reach someone who will act.
Often it goes to whoever opened the account years ago. This skill fixes that. **You prepare each setting and message;
the user decides who carries it out.** By default they do. When they have asked you to set the contacts or send the
messages and you have the access (their console or CLI session, their mail or ticket tool), that request is the
approval: do it. Ask only for what is genuinely missing, such as the address to give, which providers, or access you
don't have. Then tell them what you set or sent, where and when, and record it in the register.

## 1. Choose the address

Agree with the user on the address providers should notify, recorded at the top of `providers.md`:

- a monitored shared mailbox or group (for example `security@` or `it-alerts@` on their domain), not one person;
- with at least two people who read it, and a rule for out-of-hours notices;
- optionally a second address for technical or operational notices, if they want those kept apart.

## 2. List the providers

From the inventory's provider column, and by asking: certificate authorities; cloud providers; identity and login
(SSO, MFA, directory); DNS host and domain registrar; CDN and DDoS protection; email sending; payment; code hosting and
CI; VPN, firewall and SASE; HSM or key management; device and firmware vendors; SaaS that holds their data; vendors of
software they ship (libraries, SDKs) and their security mailing lists.

## 3. For each provider, set or send

1. **If the account has a security or technical contact setting**, walk the user through setting it to the agreed
   address, or set it yourself if they ask you to and you have the access. Record the field's previous value before
   changing it, so the change can be undone, and read it back after. Steps for common providers, with links and the date they were checked, are in
   `reference/provider-notification-settings.md`. Check the provider's own documentation if the page has changed.
2. **If it doesn't**, or if the provider is a vendor without an account console, draft the message from
   `templates/provider-contact-message.md`. It gives them the address to notify for security and action-needed
   notices (certificate revocations, key or algorithm changes, required migrations, incidents), and asks them to
   confirm, and also asks for their post-quantum plan and dates. It goes through the provider's support or
   account-manager channel: the user sends it, or you do if they ask and you have the access.
3. **Subscribe** the agreed address to the provider's security advisories (mailing list, RSS, status page) where they
   offer it, and add its advisory page to the channels in `my-readiness/news-watch.md`.
4. **Record** in `providers.md`: provider, what they provide, account or contract id (no secrets), contact field
   set (yes/no, where, its previous value, who asked, the change reference where they use one), message sent (date, channel), confirmation received (date), advisory feed subscribed, their
   post-quantum plan and date, next review date.

## 4. Check it works

Where a provider offers a test notification (some do for alert destinations), ask the user to send one. Otherwise
confirm the setting by reading it back in the console or CLI and note the date. Review the register every six months
and whenever staff change.
