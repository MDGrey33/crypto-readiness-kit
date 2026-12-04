# Where to set the notification address at common providers

Each entry: where the setting is, what it receives, the provider's documentation, and when this page checked it.
Consoles change. If a step no longer matches, follow the linked documentation and update this page. Entries were
checked on **4 December 2026** from the providers' documentation (through search results summarising it). They were not
tried in a live account.

| Provider | Setting | What goes there | Documentation |
|---|---|---|---|
| **AWS** | Account > Contact info > Alternate contacts > **Security contact** (one per account). CLI: `aws account put-alternate-contact --alternate-contact-type SECURITY --email-address <address> --name <name> --phone-number <phone> --title <title>`; read back with `get-alternate-contact`. For an AWS Organization, enable the Account Management integration and set it per member account (`--account-id`). | AWS sends security notifications to the primary account contact and to the security alternate contact. | https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-update-contact-alternate.html |
| **Google Cloud** | IAM & Admin > **Essential Contacts**: add the address for the **Security** category (organisation level if one team handles security) and **Technical** (folder or project level: high volume). Without them, security notices go to organisation admins and technical ones to project owners. | Security bulletins, vulnerability alerts, incidents (Security); operational and technical events, maintenance (Technical). | https://docs.cloud.google.com/resource-manager/docs/managing-notification-contacts |
| **Microsoft Entra ID / Microsoft 365** | Entra admin center > Identity > Overview > **Properties**: *Technical contact* and *Global privacy contact* (needs at least Billing Administrator). Microsoft 365 admin center > Settings > Org settings > Organization profile. | Tenant-wide security notices go to Global Admins, Technical Contacts and Security Admins; the privacy contact is who Microsoft contacts about a data breach. | https://learn.microsoft.com/entra/fundamentals/properties-area |
| **Microsoft Azure (Defender for Cloud)** | Defender for Cloud > Environment settings > subscription > **Email notifications**: add the address under additional email addresses. Also set Azure Service Health alerts for security advisories. | Security alerts for your Azure resources (by default only subscription owners get high-severity ones). | https://learn.microsoft.com/azure/defender-for-cloud/configure-email-notifications |
| **Okta** | Admin Console > Settings > Account: contacts and **Admin email notifications**. The **primary security contact** for security and privacy incidents is kept in the **Okta Support Center**, not the Admin Console. | Okta contacts the security & privacy contact(s) in a significant security event. | https://help.okta.com/en-us/Content/Topics/Settings/settings-account-contacts.htm and https://support.okta.com/help/s/article/okta-contact-definitions |
| **DigiCert CertCentral** | Settings > Notifications > Notification settings > Account and emergency contacts > **Send all emergency notifications to**. Also set organisation technical contacts. | Emergency notices: urgent security concerns, **required certificate revocations**, changes to industry rules. Without it they go to the primary organisation contact. | https://docs.digicert.com/manage-account/account-notifications/add-emergency-contact-email-addresses-your-account |
| **Let's Encrypt** | None to set. Since 4 June 2025 Let's Encrypt sends no expiry emails and keeps no ACME account email. Monitor expiry yourself; announcements via its blog/feed and the opt-in list. | — | https://letsencrypt.org/2025/06/26/expiration-notification-service-has-ended.html |
| **Cloudflare** | Dashboard > **Notifications**: add the address as an email destination on the alerts you need. Status-page incidents are a separate subscription (cloudflarestatus.com). | Alerts you subscribe to (certificates, security events, and so on). | https://developers.cloudflare.com/notifications/ |
| **GitHub** | Per person: Settings > Notifications (Dependabot alerts by email). Organisation owners can turn on Dependabot alerts for all repositories. GitHub has no single "security contact" for an organisation; use a team or shared address that has access. | Dependabot / security alerts for repositories you can access. | https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/manage-your-dependency-security/configuring-notifications-for-dependabot-alerts |

## Providers not listed

Look for, in this order: a **security contact** or **emergency contact** field in account settings; **technical contact**
or **notification preferences**; the provider's **security advisories** page, mailing list or RSS (subscribe the agreed
address, and add its advisory page to the channels in `my-readiness/news-watch.md`); otherwise send `templates/provider-contact-message.md` through support or
your account manager and keep their confirmation.

For software you depend on without an account (open-source libraries), subscribe to their announcement lists, for
example `openssl-announce`, the OpenSSH announcement list, your distribution's security list, and `oss-security`.
