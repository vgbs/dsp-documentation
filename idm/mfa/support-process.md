---
title: Identity Management Help
description: B2B MFA Lost Authenticator (Support Process)
---

[&larr; back to Overview](/idm)

This page is part of [B2B MFA (Authenticator App)](index.md). It explains what a support engineer does when an installer has lost the phone or the authenticator app, and what the installer receives afterwards.

**Applies to:** B2B installers only. Consumers (B2C) do not appear in the search of the **MFA Support** page.

## The situation

An installer who has an authenticator cannot log in without a code. If the phone is lost or broken, the installer:

- sees **No access to your app?** on the code screen and is directed to Partner Support (see [flow 6](user-flows.md#6-no-access-to-your-app)), and
- cannot finish a password reset or a "Block User" link either, because both ask for the code first.

Self-service recovery does not exist and there are no recovery codes. The authenticator is removed by a support engineer in the [IDM Dashboard](../user-history-dashboard.md). Afterwards the installer logs in with the password only and can set up a new authenticator.

## Who can do it

Support engineers who have been given access to the Dashboard page **MFA Support**. If the card **MFA Support** is not on your Dashboard home page, you do not have the access. Create a ticket in the [DSC service desk](https://service.dsp.vaillant-group.com) to request it.

## Before you remove anything

Check who is calling, following the agreed identity check for support requests. Removing the authenticator lowers the protection of the account, so:

- Never remove an authenticator only because of an e-mail request. The mailbox may be the thing that is compromised.
- Every removal is logged with your name and the reason you enter.

## The MFA Support panel

The page **MFA Support** of the [IDM Dashboard](../user-history-dashboard.md) lets a support engineer look up a B2B installer, **see** which MFA methods the installer has, and **remove** them. It works for all B2B countries/brands, also where MFA was switched off again later. It does not need the installer to be logged in and it never shows the secret of an authenticator.

| What | How it behaves |
|---|---|
| Who can open it | Only users with the access described above. Without it the card is not shown and the page is blocked |
| Which users | B2B installers of **all** B2B countries/brands. The search goes through every B2B country/brand, so it can take a while. Consumers (B2C) are never found |
| Environment | **PROD** for real installers, **QA** for tests. The selection is next to the search field and **PROD is preselected**, so check it before you search |
| Search | By e-mail address only. A wrong e-mail format is refused before anything is searched |
| What is listed | The **password** (always shown, never removable) and each **authenticator app (TOTP)** with its name and the date it was set up. If other MFA types such as passkeys ever exist they are listed and can be removed the same way |
| What can be done | **View** the methods, **Refresh methods**, **Remove** one method with a reason. Nothing changes until the removal is confirmed |
| Safeguards | A reason is mandatory (up to 1000 characters). Only MFA methods can be removed, never the password. The removal is logged with your name and the reason |

## Steps in the IDM Dashboard

1. Open the [IDM Dashboard](https://dashboards.dsp.vaillant-group.cloud/). On the home page find the card **MFA Support**, select the environment, enter the installer's **e-mail address** and search. (You can also use the fields on the **MFA Support** page itself.)

   ![MFA Support card on the Dashboard home page](/idm/mfa/img/dashboard-mfa-support-card.png "MFA Support card")
2. The page **MFA Support** opens with a warning that the content may take some time to load. Check the environment next to the search field (**PROD** for real installers, **QA** for tests) and wait until the table shows a result.
3. The result table shows one row per country/brand where the e-mail address exists, with the columns **Realm**, **User ID** and **Brand Detail Contact ID**. Choose the row of the country/brand the installer is calling about. If no row is found, check the e-mail address and the environment, and try again once. A realm that does not answer is skipped, so an empty result does not always prove that the installer does not exist.
   ![MFA Support: search result](/idm/mfa/img/dashboard-mfa-search-result.png "MFA Support: search result")

4. In the row click **Manage MFA**.
5. The window **Two-factor authentication** opens, with the e-mail address and the country/brand in the subtitle. It lists the **password** ("Managed via password change flows (not removable here)") and each **Authenticator app (TOTP)** with its name and the date it was set up. If there is none, it says **No MFA methods configured. The user logs in with the password only.** Nothing is changed by opening the window.

   ![Two-factor authentication window](/idm/mfa/img/dashboard-mfa-methods.png "Two-factor authentication window")
6. Click **Remove** at the authenticator the installer lost. The card turns into a form.
7. Enter the **Reason for removal** (required). Enter an incident or ticket number, as the hint says. Do **not** enter personal data. The button **Remove MFA method** stays disabled until a reason is entered. **Cancel** closes the form without changes.

   ![Reason for removal](/idm/mfa/img/dashboard-mfa-remove-reason.png "Reason for removal")
8. Click **Remove MFA method**. The message **MFA method removed** appears and the list reloads. If more authenticators remain, remove the others the same way, but only if the installer also lost those. When none remain, a green message says: **No MFA methods left. This user now logs in with the password only.**

   ![No MFA methods left](/idm/mfa/img/dashboard-mfa-none-left.png "No MFA methods left")

**Good to know**

- Only authenticators (and other MFA methods) can be removed, never the password.
- Where a maximum number of authenticator apps is set, a removal gives the installer room for a new app again. If an installer says "I cannot add another app", check the number of apps in the list first: the installer may have reached the limit and needs to remove an old app until they are under the limit.
- Possible messages: **You do not have permission to remove MFA methods**; **The user or the MFA method does not exist any more. Refresh the methods.** (click **Refresh methods**); **A reason is required**; **Could not remove the MFA method** (try again, then contact the IDM team); **The MFA methods could not be loaded. Use "Refresh methods" to try again.**
- Every attempt is saved in the Dashboard's [User History](../user-history-dashboard.md). Search the e-mail address and look for the events **Support removal of MFA method requested** (shown as a warning) and **MFA method removed by support** (shown as a warning). They show your name and the reason. A failed removal is logged as **Support removal of MFA method failed** (shown as an error).

## What the installer experiences afterwards

- **Sessions:** the installer is signed out on all devices and apps shortly after the removal.
- **Next login:** password only, no code screen.
- **Setting up again:** possible at any time in the partner portal, see [flow 1](user-flows.md#1-set-up-an-authenticator).
- **Security e-mail:** sent where it is switched on for the country/brand.

About the security e-mail (see [Security e-mails](security-emails.md)):

- It says that the security settings of the account were changed, gives the time and asks **Was that not you?** with the instruction to contact partner support immediately.
- For a change made by support it shows **no IP address**, as in this example of the e-mail after a removal by support:

  ![Security e-mail after a removal by support](/idm/mfa/img/mail-security-changed-by-support.png "Security e-mail after a removal by support")

- It contains no passwords or codes, and **not the reason** you entered.
- Nothing else is sent to the installer.

You can tell the installer to set up a new authenticator in the partner portal.

## Protherm Czech Republic

The Czech realm has no Partner Support phone number. The installer reaches support through the support page that the security e-mail links to (a contact form). Treat a request that arrives this way like any other request: check the identity first, then follow the steps above.

## Related: "Block User"

When an account is blocked in the [Security Admin Panel](../security/security-panel-documentation.md), the installer receives a link to set a new password. If the installer has an authenticator, the installer must enter a code **before** the new password. An installer without the device needs the removal described on this page first.

## Troubleshooting

| The installer says | Likely reason | What to do |
|---|---|---|
| "My code is rejected" | The code was already used (for example from the setup), the clock of the phone is wrong, or the wrong app card is selected | Wait for a new code, check that the phone sets the time automatically, check the selected app |
| "Account temporarily disabled" | 3 wrong attempts | Wait 1 to 15 minutes, the block ends by itself |
| "I got a new phone" | The old app is gone | Remove the authenticator as above. The installer sets up the new phone afterwards |
| "I did not set up MFA but I am asked for a code" | Should not happen: the code is asked only when an authenticator exists | Open **Manage MFA** for the user and check the list. Escalate to the IDM team if no authenticator is listed |
| "I get no MFA option" | MFA is not switched on for the country/brand | See [Getting MFA for a country/brand](index.md#getting-mfa-for-a-countrybrand) |
| "I cannot find a phone number for Partner Support" (Czech Republic) | The Czech realm has no phone number | Use the contact form on the support page linked in the security e-mail |
