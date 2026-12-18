---
title: Identity Management Help
description: B2B MFA User Flows
---

[&larr; back to Overview](/idm)

This page is part of [B2B MFA (Authenticator App)](index.md). Each flow says what the installer does, what the installer sees and what the result is. The screens shown are from the Vaillant login in QA. Other brands use the same screens with their own design and language. Where production behaves differently from QA, the flow says so.

**Applies to:** B2B installers (partners) only, and only in the countries/brands where MFA is switched on (see [Getting MFA for a country/brand](index.md#getting-mfa-for-a-countrybrand)).

## 1. Set up an authenticator

**Before you start:** the installer is logged in to the partner portal and MFA is available for the country/brand. The installer has a phone with an authenticator app, or installs one first (for example Microsoft Authenticator or Google Authenticator).

1. In the partner portal, open the security settings and choose to set up an authenticator.
2. The screen **Set up Authenticator App** opens.
3. Open the authenticator app on the phone.
4. Scan the QR code with the app. If scanning does not work, enter the shown key manually (**Copy** copies it).
5. Enter the 6-digit code shown by the app.
6. Give the app a name. The name helps to tell several apps apart later. The screen suggests a name that can be changed.
7. Click **Confirm**.

![Set up Authenticator App](/idm/mfa/img/mfa-setup.png "Set up Authenticator App")

**Result:** the authenticator is saved. From now on, every login asks for a code (flow 2).

The installer is signed out on all devices and logs in again with the password and a code.

**If it goes wrong:** a wrong code shows an error under the code field. The installer enters the current code from the app. **Cancel** or **Back** returns to the partner portal without saving anything.

## 2. Log in with an authenticator

1. The installer enters e-mail and password as usual.
2. The screen **Confirm login** appears.
3. The installer opens the app and enters the current 6-digit code.
4. The installer clicks **Confirm**.

![Confirm login](/idm/mfa/img/mfa-login.png "Confirm login")

**Result:** the installer is logged in.

Users without an authenticator never see this screen. They log in with the password only.

**If it goes wrong:**

- *Wrong code:* the message **Two-factor code verification failed. Please try again.** appears. The installer waits for the next code and tries again. A code that was just used for the setup may not work again; the installer waits for a new one. If the code is always rejected, the clock of the phone is often wrong: the phone should set the time automatically.

  ![Wrong code](/idm/mfa/img/mfa-login-wrong-code.png "Wrong code")

- *Too many wrong attempts (3):* the account is blocked for a short time, about 1 minute and growing up to 15 minutes. The block ends by itself. In QA (Vaillant Germany, Bulex) wrong codes are counted separately from wrong passwords, and the message says that the account is disabled because of an incorrect authenticator code. In production (Protherm Czech Republic) wrong passwords and wrong codes share one counter.
- *No access to the app:* see flow 6.

## 3. Several authenticator apps

An installer can set up more than one app, for example a new phone while keeping the old one. Each app is set up the same way as in flow 1.

**Maximum number of apps:** the number of apps per installer can be limited per country/brand. Where a limit is set, the installer who has reached it cannot set up another app, and the partner portal should not offer the setup. The installer removes an app that is no longer used (flow 4) and can then set up a new one. An installer who already has more apps than the limit keeps all of them, can log in with each and can remove them, but cannot add another.

At login each app is shown as a card with the name given at the setup. Apps without a name are shown as **Authenticator Application**.

1. The installer chooses the card of the app being used. The app used last is preselected.
2. The installer enters the code from that app.
3. The installer clicks **Confirm**.

![Several authenticator apps](/idm/mfa/img/mfa-login-several-apps.png "Several authenticator apps")

If the code is wrong, the hint says: **Check that the app selected above is the one you opened to get this code.**

## 4. Remove the authenticator (installer, in the partner portal)

1. In the partner portal, open the security settings and choose to remove the authenticator.
2. The screen **Remove Authenticator App?** opens.
   - If it is the last authenticator it says **You will only log in with your password afterwards.**
   - If other apps remain it says **Your other sign-in methods will remain available.**
3. The installer clicks **Remove** to confirm, or **Cancel** to keep it.

![Remove Authenticator App, other apps remain](/idm/mfa/img/mfa-remove-other-apps.png "Remove Authenticator App, other apps remain")

![Remove Authenticator App, last app](/idm/mfa/img/mfa-remove-last-app.png "Remove Authenticator App, last app")

The first picture shows the screen when other apps remain, the second one when it is the last app. The link at the top returns to the application the installer came from (here a demo application).

**Result:** nothing is removed until **Remove** is clicked. After the removal the installer logs in with the password only (or with the remaining apps). Setting up again is possible at any time.

The installer is signed out on all devices after the removal.

## 5. Forgot password when an authenticator is set up

1. On the login page the installer clicks **Reset password**, enters the e-mail address and opens the link in the e-mail. The link is valid for 2 days.
2. Because the account has an authenticator, the **code is asked first**. Without the right code the password cannot be changed. Access to the mailbox alone is not enough.
3. The installer enters the new password.

**Result:** **Your account has been updated.** The installer logs in with the new password and a code. The authenticator stays in place.

- All sessions end, so the installer logs in again.
- Without an authenticator the reset goes straight to the new password.
- A wrong code counts towards the block described in flow 2.
- If the installer has lost the app, the installer cannot reset the password alone and needs support, see flow 6.

## 6. No access to your app?

The installer has lost the phone or the app, or the phone is broken.

1. On the code screen the installer clicks **No access to your app?**.
2. A card **Partner Support** shows the contact of the country/brand, for example a phone number and the hours. The text says that for security reasons the installer cannot be logged in without a confirmed method.
3. The installer contacts Partner Support. Support follows the [support process](support-process.md) and removes the authenticator.
4. After the removal the installer logs in with the password only and can set up a new authenticator (flow 1).

![No access to your login methods](/idm/mfa/img/mfa-no-access.png "No access to your login methods")

The number shown in the picture is only an example.

The link and the card are shown only for countries/brands with a configured support phone number. The link to the support web page in the security e-mail is configured separately, in the same way as the phone number. A second view, **No access to your login methods?**, shows the same information as a page.

**Protherm Czech Republic (production):** there is no support phone number, so the installer does not see the link or the card. The installer reaches support through the support page that the [security e-mail](security-emails.md#protherm-czech-republic) links to. The e-mail is sent after a change of the password or the authenticator, not when the app is lost. An installer who never received it finds the contact form on the support page of the Protherm Pro website.

## 7. Where MFA is off

In countries/brands where MFA is not switched on, the installer is not offered an authenticator and logs in with the password only. Nothing else changes.
