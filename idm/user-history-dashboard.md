---
title: Identity Management Help
description: User History Dashboard
---

[&larr; back to Overview](/idm)

The User History Dashboard shows the user's events for the last 30 days. This includes the activation as well as errors while logging in or resetting the password etc.
A message is displayed for each event, which can be used to find out or narrow down the reason in the event of an error.

[User History Dashboard](https://dashboards.dsp.vaillant-group.cloud)

For login to the dashboard you can simply use your AD password (Windows password). The search accepts the user's email address, the BrandDetailsContact ID or the Support ID (the customer finds it at the bottom of the login page, see [Login Issues](login-issues.md)).

## Events for B2B MFA

The following events help to follow the authenticator app of an installer (see [B2B MFA](mfa/index.md)):

| Type | Message | Meaning |
|---|---|---|
| `INVALID_OTP` | User entered an invalid authenticator code | A wrong code at login, in the password reset or on a "Block User" link |
| `OTP_TEMPORARY_LOCKOUT` | The user account was temporarily locked because of too many invalid one-time password (TOTP) codes | Account blocked for a short time after wrong codes (only where wrong codes are counted separately) |
| `TEMPORARY_LOCKOUT` | The user account was temporarily locked for security reasons. Another login attempt possible after 15 minutes. | Account blocked for a short time after wrong attempts |
| `REMOVE_MFA_METHOD_INITIATED` | Removal of MFA method initiated for user | The installer started the removal of an authenticator in the partner portal |
| `REMOVE_MFA_METHOD` | MFA method removed for user | The installer confirmed the removal |
| `SUPPORT_REMOVE_MFA_METHOD_REQUEST` | Support removal of MFA method requested for user | A support engineer started the removal in the Dashboard (shows the agent and the reason) |
| `SUPPORT_REMOVE_MFA_METHOD` | MFA method removed by support for user | The removal by support succeeded |
| `SUPPORT_REMOVE_MFA_METHOD_ERROR` | Support removal of MFA method failed for user | The removal by support failed |

## Get Access To The Dashboard

If you like to have access to the dashbaord, please create a ticket in our [DSC service desk](https://service.dsp.vaillant-group.com).
