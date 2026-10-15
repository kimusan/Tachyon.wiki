The Frequently Asked Questions area should help you to find solutions for common problems.

# Admin login fails
This is mostly due to the wrong login name or passphrase.
Open application.ini and modify the admin name and pass there.
Keep the passphrase setting empty and Tachyon will create one (just like at install).
For further issues check the logs.

# How do I enable logging?
Logs help the developer a lot to identify and fix problems. Logs are enabled in the `application.ini` file, that can be found in the directory `…/data/_data_/_default_/configs` of your Tachyon installation. There are different types of logs:
* Server side log (PHP)
  * Under [logs] OR [debug], set `enable = On`.
  * Get your log from `…/data/_data_/_default_/logs`.
  * Under [logs] you can also change `level = 4` to show/hide some messages from the logs. (when [debug] enabled it logs everything)
* Client side log (Javascript)
  * Under [debug], set `javascript = On`.
  * Click F12 to open the console in your browser and get the log from there.

# When I click on 'Display external images', nothing happens.
This is a security feature. You can enable it the following way:
* Login to the admin UI.
* Go to settings.
* Enable 'Use local proxy for external images'.

See also https://github.com/kimusan/Tachyon/wiki/Admin-Manual#menu-security

# Enable Filters
Tachyon requires Sieve for managing filters.
Sieve must be installed on the IMAP server and integrated in the IMAP daemon.
Currently there is no other way to manage filters.
When the IMAP supports Sieve, you can enable this in the Admin Panel of Tachyon (?admin) at Domains => "YOUR DOMAIN" => SIEVE.
There you have to check "Allow sieve scripts" and enter the data of your server (normally your IMAP server).

After enabling filters in the Admin Panel, the users can enter in their settings and should see a new menu "Filters" where for example a vacation message can be activated.

# [105] Missing tachyon/v/x.x.x/include.php
When you upgrade, a lot of files are replaced.
If `/tachyon/v/x.x.x/` exists, open `/index.php` and check the value of `APP_VERSION`.
When they are the same, your PHP OPcache does not reload the files and has the old file in cache and uses that.
Reload your PHP-FPM or FastCGI to get this solved.

# [111] CryptKeyError, and Contacts or Calendar have disappeared

The Contacts button is gone, address autocompletion does nothing, a contact cannot be saved, or the calendar is missing. With [logging](#how-do-i-enable-logging) on at `level = 5` the log says:

```
AddressBook[ERROR]: CryptKeyError[111]
```

Each user has a key file at `…/data/_data_/_default_/storage/<domain>/<user>/.cryptkey`, sealed with that user's mail password. Tachyon uses it to encrypt the things it stores on your behalf, so when it cannot be opened every feature that depends on it switches itself off. Nothing says so in the interface, which is why the log is the only place this shows up.

Two things make it unreadable.

**The mail password changed outside Tachyon.** Changing it through Tachyon reseals the key with the new password. Changing it on the mail server, or through another panel, does not, and the old seal cannot be opened afterwards.

**The installation predates 4.4.0.** On hosts with neither the sodium extension nor a usable OpenSSL cipher, the key was sealed with XXTEA. 4.4.0 closed a hole where such a token could be forged by anyone, because the salt stored inside it was the entire key and the server secret never took part. The repair changed how that key is derived, so a key written before 4.4.0 cannot be read after it. There is no way to recover one without reopening the hole.

**The fix** in both cases is to delete that user's `.cryptkey` and log in again. A fresh one is written at the next login. It is per user, so only the affected account needs it.

What you lose is whatever was encrypted with the old key: a stored CardDAV or CalDAV password and any OAuth token have to be entered again. Your contacts and calendar entries themselves are not encrypted with this key and are untouched, which is why the address book comes back in full once the key is replaced.

# Nextcloud "App with id tachyon has invalid signature"
Sometimes a new version of the release is uploaded due to "built release" mistakes.<br>
But apps.nextcloud.com doesn't allow you to do anything (remove, revoke, special version numbers, etc.).<br>
So the result is that you can only overwrite an existing release and wait a few hours.<br>
Then Nextcloud updates to the signature and invalid becomes valid.<br>
It would have been good if NextCloud allowed version numbers like '3.0.12.0' and '3.0.12.1' but it marks them as "Unstable"

# 2FA
Everyone loves it, so we support TOTP.
Hardware keys are not supported yet, but with WebAuthn this could be possible.

# OAuth2 / OAUTHBEARER
This login mechanism is used by Gmail, Outlook and some others. Three extensions
provide it: **login-gmail**, **login-o365**, and **login-oauth2** for anything
else. Each needs a client ID and secret you register with the provider.

From 4.3.0 an *additional* account can use OAuth2 as well, not only the account
you log in with. Previously a second Gmail account had to fall back to a
password, which for Gmail means an app password, and an app password means
switching on 2-step verification to obtain one. See **Adding a second account**
below.

Caveats worth knowing before you start:
1. You must register your Tachyon instance (and domain name) at the OAuth provider (try it, and find the horror process)
2. Access and refresh tokens expire on the provider's schedule, and a revoked one fails at the next connection rather than at a convenient moment
3. You leave the site to authorize and come back, which is inherent to OAuth rather than something Tachyon can smooth over
4. There's no guarantee that the login response contains a valid email address to use
5. OpenID Connect (OIDC) is better, but not perfect yet.

# Gmail
For App Passwords, read: https://support.google.com/mail/answer/185833

Enable the **login-gmail** extension, then:
1. Go to https://console.cloud.google.com/apis/dashboard
2. Create a project
 ![create](https://raw.githubusercontent.com/wiki/kimusan/Tachyon/images/faq-1.png)
3. Create OAuth credentials 
 ![credentials](https://raw.githubusercontent.com/wiki/kimusan/Tachyon/images/faq-2.png)
 ![credentials-clients](https://raw.githubusercontent.com/wiki/kimusan/Tachyon/images/faq-3.png)
4. Set the authorized redirect URI to `https://YOUR-DOMAIN/?LoginGMail`
5. Setup the credentials in the Tachyon extension
 ![afbeelding](https://raw.githubusercontent.com/wiki/kimusan/Tachyon/images/faq-4.png)

# Office 365 / Outlook

Enable the **login-o365** extension.

This is one registration for the whole instance, done once by whoever runs the
server, not something each user has to do. Everyone who signs in afterwards uses
the client ID and secret from the extension's settings.

1. Register an application in the Azure portal. Registering outside a directory
   is no longer possible, so you need a tenant. A free Azure account comes with
   Entra ID Free and is enough; neither a paid subscription nor the Microsoft 365
   Developer Programme is required. Signing up does ask for a card to verify
   identity, with nothing to pay.
2. Under **Supported account types**, include personal Microsoft accounts. An
   `outlook.com`, `hotmail.com` or `live.com` mailbox cannot sign in to a
   registration that admits only organizational accounts.
3. Add a client secret
4. Add the redirect URI. The **Use "/?LoginO365" redirect URI** setting in the
   extension picks the form, and the two are **not** interchangeable:
   * `https://YOUR-DOMAIN/LoginO365` (path form, the default)
   * `https://YOUR-DOMAIN/?LoginO365` (query form)

   Microsoft permits a query parameter in a redirect URI only for registrations
   that sign in work or school accounts, so if yours admits personal accounts,
   leave that setting off and register the path form. See
   [query parameter support in redirect URIs](https://learn.microsoft.com/en-us/entra/identity-platform/reply-url#query-parameter-support-in-redirect-uris).
5. Grant these API permissions:
   * `https://outlook.office.com/IMAP.AccessAsUser.All`
   * `https://outlook.office.com/SMTP.Send`
   * `openid`, `offline_access`, `email`, `profile`
6. Put the client ID and secret into the extension's settings

**Tenant** selects which accounts may sign in: `common` for both, `consumers` for
personal accounts, `organizations` for work and school ones. By default only
`outlook.com`, `hotmail.com` and `live.com` addresses use OAuth; switch on
**Allow any domain** for a custom domain on Microsoft 365.

Behind nginx you may need:

```
location = /LoginO365 {
    return 302 /?LoginO365&$args;
}
```

# Any other provider

Enable the **login-oauth2** extension. It has no provider built in, so it works
with anything that supports RFC 7628 (XOAUTH2 or OAUTHBEARER on IMAP and SMTP)
and can report which address was authorized.

| Setting | What it is |
| --- | --- |
| Client ID / Client Secret | What you registered with the provider |
| Authorization endpoint | Where the user is sent to approve |
| Token endpoint | Where the code is exchanged for tokens |
| Userinfo endpoint | Queried with the token to learn the authorized address |
| Scopes | Space separated. Must cover mail access, plus whatever userinfo needs |
| Email domains | Space separated. Only these addresses use OAuth2; everything else logs in normally. **Leave empty and it applies to every address** |

The redirect URI to register is `https://YOUR-DOMAIN/?LoginOAuth2`.

The userinfo response is read for the first of `email`, `preferred_username`,
`upn`, `mail` or `username` that looks like an address, so most OIDC providers
work without further configuration.

# Adding a second account with OAuth2

With the matching extension enabled and configured:

1. **Settings → Accounts → Add account**
2. Type the address
3. Press the provider button beside **Add account** rather than Add account itself
4. Approve at the provider

You are returned to the accounts screen and the account appears. No app password
is involved, so there is no need to enable 2-step verification to obtain one.

If the button does not appear, the extension is either disabled or has no client
ID, and for **login-oauth2** the address must fall inside its configured domains.

