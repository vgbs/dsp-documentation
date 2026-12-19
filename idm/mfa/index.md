---
title: Identity Management Help
description: B2B MFA (Authenticator App)
---

[&larr; back to Overview](/idm)

This section explains the authenticator app (a second step after the password) for B2B installers: what it is, where it is available, how installers use it and how support helps when an installer loses the phone.

| Page | For | Content |
|---|---|---|
| [User flows](user-flows.md) | Service Manager, support engineers | Set up, log in, several apps, remove, forgot password, "No access to your app?" |
| [Lost authenticator: support process](support-process.md) | Support engineers | Remove the authenticator in the IDM Dashboard and what the installer receives |
| [Security e-mails](security-emails.md) | Service Manager, support engineers | Which e-mails are sent, when and to whom |

## Summary

- B2B installers can protect their login with an **authenticator app**. The app shows a new 6-digit code every 30 seconds (also called TOTP). Any such app works, for example Microsoft Authenticator or Google Authenticator.
- It is **optional** for the installer and **off by default** for every country/brand. It is switched on per country/brand and environment on request (see [Getting MFA for a country/brand](#getting-mfa-for-a-countrybrand)).
- Without an authenticator the login is unchanged: password only.
- The number of authenticator apps per installer can be **limited per country/brand** (see [Several authenticator apps](user-flows.md#3-several-authenticator-apps)). The limit is not set by default and is switched on per country/brand and environment together with the partner portal. Support can raise or change it on request, but it cannot be bypassed for a single installer.
- Installers set up and remove the authenticator themselves in the partner portal. If an installer **loses the phone or the app**, a support engineer removes the authenticator in the IDM Dashboard. The installer then logs in with the password only and can set up a new authenticator.
- MFA is for **B2B users only**. Consumers (B2C) are not affected.

**Not available:** Passkeys, mandatory MFA, SMS or e-mail codes, recovery codes.

## Glossary

| Term | Meaning |
|---|---|
| Installer | A B2B user (heating partner) with a login for the partner portal |
| Authenticator app | A phone app that shows a new 6-digit code every 30 seconds, for example Microsoft Authenticator or Google Authenticator |
| Code | The 6-digit number shown by the app |
| Partner portal | The website where the installer manages the login settings, for example PartnerNET |
| IDM | Vaillant's central login system (Identity Management) |
| [IDM Dashboard](../user-history-dashboard.md) | Internal tool used by support to look up users and help them |
| Support engineer | Support colleague who may use the Dashboard page **MFA Support** |
| Partner Support | The support contact the installer can reach when they have no access to the app |

## Getting MFA for a country/brand

MFA is available only in the countries/brands and environments where it was switched on. Where it is off, nothing changes: no authenticator is offered and the login is password only.

MFA is requested through the helpdesk **DSPHD**. The request should contain at least:

- the country/brand and the environment (QA, production),
- that the installer app (partner portal) is allowed to offer MFA,
- whether the security e-mail should be sent to installers,
- the Partner Support contact for installers who have no access to the app: a **phone number** (shown on the code screen under "No access to your app?"), a **link to the support web page** (the button in the security e-mail), or both. The link is set per environment,
- that the support engineers who handle the country/brand have access to the Dashboard page **MFA Support**,
- optionally, the maximum number of authenticator apps per installer.

The IDM team switches MFA on in the realm configuration and releases it. After that, the installers of the country/brand see the authenticator option.

## More information

- [User History Dashboard](../user-history-dashboard.md): events of a user, including MFA events
- [Security Admin Panel](../security/security-panel-documentation.md): blocking a user
- [NSC Documentation](../nsc-documentation.md)
