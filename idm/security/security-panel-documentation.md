---
title: Identity Management Help
description: Security Admin Panel Documentation
---

[&larr; back to Overview](../index.md)

## Security Admin Panel

Security Admin Panel was created to enable taking active actions against impacts of cyberattacks and data breaches that would otherwise affect the IDM end users.
The panel provides means to block the users affected, so that a potential attack can be prevented.

## Temporary User Blockage

To temporarily block the user, so that the login is possible only after resetting credentials follow the steps below:
1. Search for the user concerned using the Block User section of the [Identity Management Dashboard](https://dashboards.dsp.vaillant-group.cloud/):

    ![Search for the user concerned using the IDM dashboard.](/idm/security/user-search.png "User Search")
2. Wait for the search results to be displayed - the list would be shortly filled with per-realm results for the email provided:

    ![Search results at the Security Admin Panel.](/idm/security/user-search-results.png "User Search Results")
3. Click the "Block" button, and then provide the reason for the blockage, or any other information sufficient to make the blockage transparent to all parties involved:

   ![Provide the reason for the blockage.](/idm/security/modifying-blockage-reason.png "Modifying Blockage Reason")
4. Click the "Block User" button - that's it! :)

The Temporary User Blockage logic works as follows:
* The current user credentials are shuffled, in other words the user password is set to a random value,
* All current user sessions are invalidated, in other words the user is logged out from all associated IDM clients (apps),
* An email containing a password reset link is sent out to the users inbox, so that the user can reset the password and log back in.

If the password was changed but the e-mail could not be sent, the button changes to **Password blocked; reset email not sent. Retry**. Click it again to send the e-mail. The user stays blocked in the meantime. If it keeps failing, contact the IDM team.

## How does the Security Panel triggered reset password email look like?

As for today, we're using a default Keycloak generated email message, which looks like this:

![Security Admin Reset Password Email Example.](/idm/security/reset-password-email.png "Reset Password Email")

If the user is a B2B user with an authenticator app (see [B2B MFA](../mfa/index.md)), the link first asks for a current code from the app and only then for the new password. A user who has lost the phone cannot finish the reset and needs the [removal of the authenticator by support](../mfa/support-process.md) first.

## Get Access To The Security Admin Panel

If you'd want to be given access to the Panel, please request it here: [DSC Service Desk](https://service.dsp.vaillant-group.com) 
