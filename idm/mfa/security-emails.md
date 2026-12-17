---
title: Identity Management Help
description: B2B MFA Security E-mails
---

[&larr; back to Overview](/idm)

This page is part of [B2B MFA (Authenticator App)](index.md). It lists the e-mails that an installer can receive around MFA.

## Overview

| E-mail | When | Who gets it | Content |
|---|---|---|---|
| Security settings changed | The password is changed, or an authenticator is added or removed (by the installer, or by support) | The installer, in countries/brands where it is switched on (see below) | Time. IP address (only for changes made by the installer). "Was that you? Then there is nothing more to do." / "Was that not you? Your account may be at risk. Please contact partner support immediately." A button to the security settings, if one is configured for the country/brand. No passwords or codes. It cannot be unsubscribed |
| Password reset | The installer clicks **Reset password** | The installer | A link to set a new password, valid for 2 days. With an authenticator the code is asked first |
| "Block User" | A support engineer blocks the account in the [Security Admin Panel](../security/security-panel-documentation.md) | The installer | A link to set a new password. With an authenticator the code is asked first. An installer without the device needs support, see [lost authenticator](support-process.md) |

## Security settings changed

**Subject:** "Security settings of your *application name* account were changed."

**Triggers:**

- password changed (change password, forgot password, "Block User" link, or a reset by an administrator). Account activation does not send it,
- authenticator added (by the installer),
- authenticator removed (by the installer, or by support in the IDM Dashboard).

Failed changes do not send an e-mail.

**Where it is switched on:**

| Country / brand | QA | Production |
|---|---|---|
| Vaillant Germany | On | Off |
| Protherm Czech Republic | On | On |
| Bulex (Belgium) | Off | Off |
| All other B2B countries/brands | Off | Off |

Example after the installer has added an authenticator (with the IP address):

![Security e-mail after a change by the installer](/idm/mfa/img/mail-security-changed-by-installer.png "Security e-mail after a change by the installer")

Example after a removal by support (no IP address):

![Security e-mail after a change by support](/idm/mfa/img/mail-security-changed-by-support.png "Security e-mail after a change by support")

The e-mail is sent in the language of the installer. The time is shown in a time zone selected from the country of the realm (not necessarily the installer's own time zone). The e-mail shows the IP address only for changes made by the installer, and never for changes made by support or an administrator.

The button to the security settings goes to a page that depends on the country/brand:

- Vaillant Germany (QA): the security settings in the partner portal.
- Protherm Czech Republic: see below.

### Protherm Czech Republic

For the Czech realm the e-mail has no support phone number and no support e-mail address. It says that the installer should contact partner support immediately, and the button **Zkontrolovat bezpečnostní nastavení** ("Check security settings") opens the support contact form of the Protherm Pro website. This button is the support route for Czech installers.

The button label is the same text for every country/brand (here "Check security settings"), whichever page the link opens. The link is configured per country/brand and environment, like the support phone number on the code screen.

## Password reset and "Block User" e-mails

Both e-mails contain a link to a page where the installer chooses a new password. The password reset e-mail looks like this:

![Password reset e-mail](/idm/mfa/img/mail-password-reset.png "Password reset e-mail")


- An installer **without** an authenticator goes straight to the new password.
- An installer **with** an authenticator enters a current code first. Without the right code the password cannot be changed, so access to the mailbox alone is not enough. A wrong code counts towards the temporary block described in [flow 2](user-flows.md#2-log-in-with-an-authenticator).
- After the password was changed, the installer receives the **Security settings changed** e-mail in countries/brands where it is switched on.

The "Block User" e-mail is a standard Keycloak message that asks the installer to update the account by following a link.
