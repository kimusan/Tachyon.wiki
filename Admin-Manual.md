# What Tachyon is and what not
Tachyon is a web-based email client you can use to access your mails on an IMAP server and send mails using an SMTP server. You can also filter your mails using SIEVE rules (for example an automatic vacation responder) if the mail server you use supports this. \
As you can see Tachyon relies on mail servers to work; it does not bring an own IMAP/SMTP server with it nor will it be able to cache your mails.\
By configuring multiple domains in the admin panel you can enable the users of Tachyon to retrieve their mails directly from different IMAP servers inside one web-based mail client.

Tachyon has **no user management** where you can manage the users of Tachyon. Because Tachyon only acts as a mail client, the users need valid login credentials to authenticate against the IMAP server of their mail domain (like @example.com). If a user was able to authenticate, Tachyon will show his mails inside its user interface.\
While this is fine when you're using your own (or a company) mail server, this would maybe create problems when you configure Tachyon to connect to IMAP servers for mail addresses like `*@gmail.com` because everyone could use your Tachyon installation to retrieve his mails from Gmail. Therefore, in the configuration of Tachyon you can whitelist only some mail addresses to retrieve their mails through Tachyon.

If you experience **slow performance** inside of Tachyon, keep in mind that Tachyon only interacts with the servers you defined inside the "Domain" configuration. Specially on large mailboxes, the speed of the IMAP server is important and if it uses good indexes. \
As you can see, very often performance problems lay on the server side, but you can fine tune Tachyon with various settings to disable specific capabilities that cause slowdowns on some servers or set limits for the number of mails that gets fetched. We will see these options in the following menus.

Tachyon **does not store your login credentials to use it for automation** and also does not have **scheduled processes** running on the server. This means you can't for example schedule to send mails on a specific time. Tachyon will also not fetch automatically your mails from the IMAP servers when you're not logged in.

# Structure of the data directory
TBD: description of folders and files inside the data directory of Tachyon.

# The Tachyon Admin Panel
## How to access the Admin Panel
After installing Tachyon you can use the URL `https://example.com/?admin` to access the Admin Panel of Tachyon.

## Menu "General"
In this menu you can preset some settings for all Tachyon users and can also choose if the user will be able to change them.

💡 When accessing this menu, your installation will be automatically checked if the `data` folder is accessible from the internet. If this is true, a warning will displayed with [instructions](https://github.com/kimusan/Tachyon/wiki/Installation-instructions#secure-data-folder) how this problem can be solved. \
Also, if your admin password is too weak, a warning will be displayed. You can choose a better password and activate two factor authentication in [Menu "Security"](#menu-security).

| Name of setting | Description |
|---        |---          |
| Language  | The predefined language of the Tachyon user interface. Users can (if you allow this in the following settings) change this to their preferences. Changing this setting in a second moment will change the interface language of all users that have not modified their language |
| Language (admin) | The language of the Tachyon admin panel |
| Theme     | The theme/skin to use when a user opens Tachyon. Users can (if you allow this in the following settings) change this to their preferences. Changing this setting in a second moment will change the interface theme of all users that have not modified their theme |
| Colour | Shown only for a theme that offers [colour palettes](https://github.com/kimusan/Tachyon/wiki/Custom-Themes#colour-palettes). The palette users get until they pick their own. Changing the theme resets it to that theme's default |
| Allow language selection on settings screen | Allow the user to choose his preferred interface language inside the settings dialog |
| Allow theme selection on settings screen | Allow the user to choose his preferred theme inside the settings dialog |
| Allow background selection on settings screen | Allow the user to choose his preferred background inside the settings dialog. For design and performance reasons, when the width of the screen is less then `1000px`, the background image is not loaded and a color is shown instead |
| Show thumbnails (attachments) | When active, Tachyon will generate a preview thumbnail for some attachment file types |
| Attachment size limit | Here you can configure the maximum size of attachments the user will be able to send. This value can't be bigger than the setting inside your PHP configuration `php.ini` |
| Allow additional accounts | Allow the user to add additional mail accounts to his main account he used to log in at Tachyon. A requirement for those additional mail accounts is a valid configuration of the domain inside [Menu "Domains"](#menu-domains) |
| Allow multiple identities | Allow the user to connect additional identities to his mail account. Identities can change the sender mail address, sender name and signature to be used when sending a mail |

## Menu "Domains"
When a user logs in with the username `firstname@domain.tld`, then Tachyon should know how to connect to the IMAP & SMTP server of domain.tld. In the "Domains" section you can setup this IMAP/SMTP/SIEVE settings to use for different domains.

![grafik](https://raw.githubusercontent.com/wiki/kimusan/Tachyon/images/admin-manual-1.png)

After opening this menu you will see a list of already configured domains and aliases. By clicking on the name of one entry you can open the configuration dialog for this domain. Beside the name of the domain you have also a garbage can symbol to delete a complete domain entry and a checkbox to disable domain settings temporarily. \
If you don't have any domain configured yet, you can click on `+ Add Domain` to create a new domain configuration.

### Add Domain
![grafik](https://raw.githubusercontent.com/wiki/kimusan/Tachyon/images/admin-manual-2.png)

In this dialog you first need to insert into the `Name` input box the domain-part of the mail addresses you're going to use for logging in at Tachyon. Inserting `example.com` here will allow every user with a mail address at `example.com` to check his mails (you can limit the list of allowed users afterwards).

The different options available will be described in the following sections. After configuring everything you can test the connection to the servers you defined by clicking on the `Test` Button. You will be asked for credentials that Tachyon should use when trying to connect to the IMAP, SMTP and SIEVE server you eventually defined. If everything works you can save your settings by clicking the `+ Add` Button.

#### IMAP settings
| Name of setting | Description |
|---        |---          |
| Server    | The hostname of your IMAP server e.g. `imap.example.com`|
| Secure    | Setting on how the connection to the server has to be secured e.g. `SSL/TLS`|
| Port      | The port to use to connect to your IMAP server e.g. `993`|
| Timeout   | Time to wait for a response from your IMAP server |
| Use short login | Let the user login for example with `bob@example.com` at Tachyon but use only `bob` as username to authenticate at the IMAP server. See also the important information in [Menu "Login"](#menu-login) when you need to use this setting |
| Require verification of SSL certificate | Verify the certificate used by the IMAP server |
| Allow self signed certificates | Normally a connection to a server with self signed certificates is not allowed; check this box if your server is using a self signed certificate |
| Disable capabilities | Tachyon uses various IMAP capabilities defined in various RFC (e.g. SORT, LIST...). In this section you can disable some IMAP functions when you're expiring problems or slowdowns retrieving your mails from the IMAP server. This clearly has side effects on how Tachyon behaves but gives you more control. See also [this site for more information](https://github.com/kimusan/Tachyon/wiki/IMAP-capabilities) |
| Limits    | For speeding up loading very big mailboxes or other special situations you can define a limit of mails that gets loaded from the server. When the message count inside a folder is bigger than the value configured here, the system will not cache UID or use SORT for messages. Instead it will just fetch a range of messages based on index. This is faster but disables features like: threads, sort by date/size/subject |

#### SMTP settings

| Name of setting | Description |
|---        |---          |
| Server    | The hostname of your SMTP server e.g. `smtp.example.com`|
| Secure    | Setting on how the connection to the server has to be secured e.g. `SSL/TLS`|
| Port      | The port to use to connect to your SMTP server e.g. `587`|
| Timeout   | Time to wait for a response from your SMTP server |
| Use short login | Let the user login for example with `bob@example.com` at Tachyon but use only `bob` as username to authenticate at the SMTP server |
| Use authentication | Uncheck this box if your SMTP server doesn't ask for authentication when sending an email |
| Use login as sender | When checked the `Sender` header inside the mail will be set to the login of the Tachyon user also when the user sends a mail from an other identity (= `From` header). Example: Login as `john@example.com`. Send mail with identity `jane@example.com`. When this checkbox is checked `Sender: john@example.com` and `From: jane@example.com`. [More info](https://stackoverflow.com/questions/4367358/whats-the-difference-between-sender-from-and-return-path) |
| Require verification of SSL certificate | Verify the certificate used by the SMTP server |
| Allow self signed certificates | Normally a connection to a server with self signed certificates is not allowed; check this box if your server is using a self signed certificate |

#### SIEVE settings

SIEVE scripts enable you to filter incoming mails by different rules. One of the most common uses for this filters is the vacation auto responder. After activating and configuring this section, your users can define autonomously the filters they would like to enable in their preferences of Tachyon.
Your server has to support the "ManageSieve" protocol and must offer a service to manage the filters (for example at port 4190).

| Name of setting | Description |
|---        |---          |
| Allow sieve scripts | Check this box to enable the filtering of incoming mails |
| Server    | The hostname of your SIEVE server e.g. `imap.example.com`|
| Secure    | Setting on how the connection to the server has to be secured e.g. `SSL/TLS`|
| Port      | The port to use to connect to your SIEVE server e.g. `4190`|
| Timeout   | Time to wait for a response from your SIEVE server |

#### White List settings

When you have configured a domain inside the Tachyon Domains, everyone that can reach your server could use Tachyon using his credentials for that configured domain. Especially when you configure Tachyon to connect to a domain of a free email service provider (Microsoft, Google etc.), it's likely you would like to restrict the use of Tachyon to just some users. The list of users enabled to access their mails through Tachyon is configured inside the `White List` tab of the domain settings.

Simply insert a space delimited list of local parts of the email addresses you would like to enable to access. If for example you would like to allow the person behind user.name@example.com to access, just insert `user.name` in the text field.

### Add Alias
After creating a domain you can add aliases for this domain configuration. This enables the users of Tachyon to login with multiple mail addresses (the "main domain" and the alias). If you own two domains that share the same IMAP and SMTP configuration you don't need to reinsert the whole information twice.
The button `add alias` opens the following dialog:

![grafik](https://raw.githubusercontent.com/wiki/kimusan/Tachyon/images/admin-manual-3.png)

| Name of setting | Description |
|---        |---          |
| Alias | the domain you would like to use with the same settings as an already configured domain |
| Domain | A drop down with all already configured domains. Here you choose the domain the alias should be connected to |

### Testing your configuration
Underneath the list of configured domains you find a textbox that can be used to test your configuration. If you insert a username here, Tachyon will simulate what would happen if this user will try to login. Afterwards it will show you a message box with the domain that Tachyon identified to be connected with that username.\
This function is especially useful in situations where multiple domains are defined and users are going to login without a complete email address (e.g. when using an integration like the Nextcloud Tachyon integration with auto-login).

## Menu "Login"
### Default domain
You can setup one domain that is automatically added to the username when the user tries to login by using a incomplete mail address (e.g. `example.com`). If for example only the username `bob` is passed to Tachyon, it would autocomplete the username to `bob@example.com`.

💡 If your IMAP server only accepts usernames without a domain (for example the ldap username of your user), the automatic addition of the "default domain" would block your users from logging in to your IMAP server; but on the other side, it is needed by Tachyon to determine the server settings to use. In such a case you must configure Tachyon to strip off the domain part before sending the credentials to your IMAP server. This is done by entering to the Tachyon Admin Panel -> Domains -> clicking on your default domain -> flagging the checkbox "Use short login" under IMAP and SMTP.

### Additional settings

| Name of setting | Description |
|---        |---          |
| Try to determine user domain | When enabled **and** when the user does not use a complete mail address to login, Tachyon tries to determine the domain to use by looking up the `HTTP_HOST` the browser of the user has sent |
| Allow language selection on login screen | Enables or disables the manual language selection on the login page |
| Try to determine user language | When the manual language selection is active, try to determine the language of the user sent by his browser |

## Menu "Branding"
In this menu you can change some texts shown on the user interface.

| Name of setting | Description |
|---        |---          |
| Page Title | Overwrite the page title shown in the browser with your custom text |
| Loading Description | Overwrite the text shown in the loading page (shown when the user gets logged in) |
| Favicon   | An URL to a favicon to show in the browser instead of the default Tachyon logo |

💡 To add your personal or company logo to the Tachyon UI please see [this topic](https://github.com/kimusan/Tachyon/wiki/Custom-Themes#add-a-custom-image-to-the-login-page)

## Menu "Contacts"
With Tachyon your users can manage their contacts in an address book accessible by the symbol beside the "New message" button. \
![grafik](https://raw.githubusercontent.com/wiki/kimusan/Tachyon/images/admin-manual-4.png)

💡 The prerequisite to use the address book functionality of Tachyon is that on your server is installed a database driver (PDO extension) for one of the following databases:
- MySQL
- PostgreSQL
- SQLite. The use of SQLite is not recommended with a large number of active users. 

| Name of setting | Description |
|---              |---          |
| Enable contacts | Enables or disables the address book functionality for the users |
| Allow contacts sync (with external CardDAV server) | When active, the Tachyon user can setup a connection to an external CardDAV server inside his personal settings. Tachyon will then synchronize the Tachyon address book of the user with the address book on the CardDAV server (therefore the contacts from the external server will be imported into the local address book of Tachyon). |
| Suggestions limit | How many address suggestions are offered while composing. |
| Maximum recipients from a selection | A user can select contacts in the address book and open a message addressed to all of them. Above this many, Tachyon refuses and asks them to narrow the selection, rather than building an unusable recipient list. Default 100. |
| Recommend Bcc above this many recipients | Putting a crowd in `To` hands every address to every recipient. Past this number Tachyon offers to use `Bcc` instead. It is a question, not a rule, since a large `To` is legitimate for a team. Default 20. |

### Storage configuration

💡 The availability of the following settings depends on the database type. 

| Name of setting | Description |
|---              |---          |
| Type            | Choose the database type you would like to use to save the contacts |
| DSN             | `Data Source Name` of your database. This string tells Tachyon where the database to use for saving the address books is located. Example: `mysql:host=127.0.0.1;port=3306;dbname=tachyon` |
| User            | Username to use when connecting to the DB |
| Password        | Password to use when connecting to the DB |

After setting up everything you can check the correctness of your DB settings with the `Test` button.

💡 Inside the database, Tachyon connects the contact entries of a single user with his username. Keep this in mind when you're experimenting with different login extensions/plugins: if your users first log in with `user@example.com` and create some contacts, these addresses are connected to `user@example.com`. If you later change the username of the users to something like `user` (e.g. when using ldap authentication or Nextcloud autologin), the same user that now will login with `user` will not see his contacts saved before with username `user@example.com`. You will have to update the database tables in this case to substitute `user@example.com` with `user`.

## Menu "Security"

| Name of setting | Description |
|---              |---          |
| Use local proxy for external images | If enabled, the images inside an email will be downloaded by the server Tachyon is hosted on and therefore the server acts as a proxy. This way, when downloading images only the IP address of the Tachyon server will be visible to the remote server where the image is hosted. The IP of the Tachyon user is not communicated because the user downloads the images from the local proxy. If not activated, Tachyon will behave like configured inside the `application.ini`/[Menu Config](#menu-config) at `content_security_policy`. The server will, in this case, refuse to download external images because this Content Security Policy rules will eventually be violated |
| GnuPG | Allow GnuPG for signing, verifying, encrypting and decrypting mail. The checkbox is labelled with the GnuPG version that was detected, and is greyed out when the `gnupg` PHP extension is not installed. Saved as `security.gnupg` |
| OpenPGP.js | Allow the in browser OpenPGP implementation. It needs no server side extension and the private key never leaves the browser. Saved as `security.openpgp` |
| Auto verify signatures | Verify a signed message as soon as it is opened, rather than waiting for the user to ask for it. Saved as `security.auto_verify_signatures` |

Certificate verification for outgoing connections is not configured here. Those are the `verify_certificate` and `allow_self_signed` values in [Section "ssl"](#section-ssl), and each domain can override them on its own IMAP, SMTP and SIEVE tabs.

### Admin Panel Access Credentials
Here you change the login name and the password of the admin panel. Type the current password once and the new one twice, then save.

Underneath is an optional TOTP secret for two factor login. Press `[Generate]` to create one and scan the QR code that appears with an authenticator app. Once a secret is saved, the admin login asks for the six digit code in addition to the password. Empty the field and save again to switch two factor off.

## Menu "Extensions" (Plugins)
Plugins extend the functionality of Tachyon. Administrators can activate extensions by checking the checkbox "Enable extensions" inside this menu. For more details on how extensions work, please see the [developer documentation](https://github.com/kimusan/Tachyon/wiki/Developer-Documentation#the-tachyon-extensions-system-plugins).

After activating the extensions functionality you will see a list of available extensions inside the public Tachyon plugin repository and can install the different extensions by clicking on the download symbol (📥).

Once an extension is installed the new functionalities are available to the users. If the plugin lets you configure some settings, you can open a configuration dialog by clicking on the cogwheel symbol (⚙) beside the name of the installed plugin. An extension that connects for example to an LDAP will ask you for the server name and credentials to be used.

Tachyon automatically checks if newer versions of extensions are available inside the public repository. If true, it will offer you the possibility to update the installed plugin to the latest version.

Plugins written by others, outside the built-in list, are collected on the [community plugins](https://github.com/kimusan/Tachyon/wiki/Community-Plugins) page.

## Menu "Config"
A main part of the configuration of Tachyon is saved inside a file `application.ini`. When you edit settings inside the appropriate menus of the Admin Panel, these settings may be saved directly to this file. \
As there are some settings that only can be set directly in `application.ini`, the menu "Config" gives you the possibility to access the complete file with an experimental editor.

Every setting is listed below. The "Admin Panel" column names the menu where a setting can also be changed with a normal control, where one exists. Everything else is only reachable through this Config editor or by editing `application.ini` directly.

### Section "webmail"
General appearance and what users are allowed to add for themselves.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `title` | `Tachyon Webmail` | see [Menu Branding](#menu-branding) | Text displayed as page title |
| `loading_description` | `Tachyon` | see [Menu Branding](#menu-branding) | Text displayed on startup |
| `favicon_url` | *empty* | see [Menu Branding](#menu-branding) | URL of a favicon to use instead of the bundled one. |
| `logo_file` | *empty* |  | Filename of the logo shown on the login screen. Written by the upload in Branding, not meant to be typed by hand. |
| `app_path` | *empty* |  | Base URL path the app is served from. Left empty it is worked out from the request. The Nextcloud integration sets it explicitly. |
| `theme` | `Tachyon` | see [Menu General](#menu-general) | Theme used by default |
| `theme_accent` | *empty* | see [Menu General](#menu-general) | Palette of that theme used by default, for a theme that has palettes. Empty is the default the theme declares. |
| `allow_themes` | `On` | see [Menu General](#menu-general) | Allow theme selection on settings screen |
| `allow_user_background` | `Off` | see [Menu General](#menu-general) | Let users choose their own background image. |
| `language` | `en` | see [Menu General](#menu-general) | Language used by default |
| `allow_languages_on_settings` | `On` | see [Menu General](#menu-general) | Allow language selection on settings screen |
| `allow_additional_accounts` | `On` | see [Menu General](#menu-general) | Let users add further mail accounts beside their own. |
| `allow_additional_identities` | `On` | see [Menu General](#menu-general) | Let users add further sender identities. |
| `popup_identity` | `On` |  | When identity is not set yet, open identity popup after login |
| `messages_per_page` | `20` |  | Number of messages displayed on page by default |
| `message_read_delay` | `5` |  | Mark message read after N seconds |
| `min_refresh_interval` | `5` |  | Minimal check for new messages interval in minutes |
| `attachment_size_limit` | `2` | see [Menu General](#menu-general) | File size limit (MB) for file upload on compose screen<br>0 for unlimited. |
| `compress_output` | `Off` |  | brotli or gzip compress the output.<br>Warning: only enable when server does not do this, else double compression errors occur |

### Section "interface"
Small interface tweaks.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `show_attachment_thumbnail` | `On` | see [Menu General](#menu-general) | Show thumbnails for image attachments. Needs the gd, gmagick or imagick PHP extension. |

### Section "contacts"
The contacts backend and address suggestions.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `enable` | `Off` | see [Menu Contacts](#menu-contacts) | Enable contacts |
| `allow_sync` | `Off` | see [Menu Contacts](#menu-contacts) | Allow contacts to be synchronised with an external CardDAV server. |
| `sync_interval` | `20` |  | Minutes between CardDAV synchronisations. Clamped to between 20 and 320. |
| `type` | `sqlite` | see [Menu Contacts](#menu-contacts) | Storage backend for contacts: `sqlite`, `mysql` or `pgsql`. |
| `pdo_dsn` | `host=127.0.0.1;port=3306;dbname=tachyon` | see [Menu Contacts](#menu-contacts) | PDO connection string, used when the type is not sqlite. |
| `pdo_user` | `root` | see [Menu Contacts](#menu-contacts) | Database user for that connection. |
| `pdo_password` | *empty* | see [Menu Contacts](#menu-contacts) | Database password for that connection. |
| `mysql_ssl_ca` | *empty* | see [Menu Contacts](#menu-contacts) | PEM format certificate |
| `mysql_ssl_verify` | `On` | see [Menu Contacts](#menu-contacts) | Verify the MySQL server certificate. |
| `mysql_ssl_ciphers` | *empty* | see [Menu Contacts](#menu-contacts) | HIGH |
| `sqlite_global` | `Off` | see [Menu Contacts](#menu-contacts) | Use one shared SQLite database for everyone instead of one per user. |
| `suggestions_limit` | `20` | see [Menu Contacts](#menu-contacts) | Maximum number of address suggestions offered while composing. |
| `compose_recipients_limit` | `100` | see [Menu Contacts](#menu-contacts) | Most recipients a single selection may open a compose window with. |
| `bcc_recommend_limit` | `20` | see [Menu Contacts](#menu-contacts) | Above this many recipients, offer to put them in Bcc so addresses stay private. |

### Section "calendar"
The CalDAV calendar. Off by default, and it stores its own data separately from contacts.

There is no Calendar page in the Admin Panel, so these are set here in Config.

| Setting | Default | Description |
|---|---|---|
| `enable` | `Off` | Enable the calendar screen and its endpoints. With this off the calendar entry does not appear and the endpoints refuse. |
| `allow_sync` | `On` | Allow users to connect a CalDAV server from Settings, Calendar. |
| `sync_interval` | `20` | Minutes between automatic CalDAV synchronisations. |
| `type` | `sqlite` | Storage backend: `sqlite`, `mysql` or `pgsql`. |
| `pdo_dsn` | `host=127.0.0.1;port=3306;dbname=tachyon` | PDO connection string, used when the type is not sqlite. |
| `pdo_user` | `root` | Database user for that connection. |
| `pdo_password` | *empty* | Database password for that connection. |
| `mysql_ssl_ca` | *empty* | PEM format certificate. |
| `mysql_ssl_verify` | `On` | Verify the MySQL server certificate. |
| `mysql_ssl_ciphers` | *empty* | HIGH |
| `sqlite_global` | `Off` | Use one shared SQLite database for everyone instead of one per user. |
| `max_range_days` | `400` | Largest window a single event query may ask for. This bounds how far recurrence expansion can run, so a client cannot ask for a decade at once. |
| `max_occurrences` | `1000` | Occurrences expanded per recurring event before Tachyon gives up and logs it. Protects against a rule that repeats forever at a short interval. |

The two limits at the end are there because expanding a recurring event is
unbounded work in principle. A weekly event with no end date has infinitely
many occurrences, so both the window and the count per event have a ceiling.
Raising them costs memory and time on every calendar view.

💡 Storage is separate from contacts, so the calendar can use SQLite while
contacts use MySQL, or the reverse. The tables are created on first use.

### Section "security"
Admin credentials, HTTP hardening and the encryption features offered to users.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `custom_server_signature` | `Tachyon` |  | Value sent in the HTTP `Server` header. |
| `x_xss_protection_header` | `1; mode=block` |  | Value for the `X-XSS-Protection` header. Empty leaves the header off. |
| `gnupg` | `On` | see [Menu Security](#menu-security) | Allow GnuPG. Needs the gnupg PHP extension. |
| `openpgp` | `On` | see [Menu Security](#menu-security) | Allow the in browser OpenPGP.js implementation. |
| `auto_verify_signatures` | `Off` | see [Menu Security](#menu-security) | Verify message signatures on opening rather than only when asked. |
| `allow_admin_panel` | `On` |  | Access settings |
| `admin_login` | `admin` |  | Login and password for web admin panel |
| `admin_password` | *empty* |  | Hash of the admin panel password. Managed by the panel, do not edit by hand. |
| `admin_totp` | *empty* |  | Secret for admin two factor login. Managed by the panel, do not edit by hand. |
| `insecure_cryptkey` | `Off` |  | Use email address instead of login password for encrypting sensitive data (like account passwords) |
| `force_https` | `Off` |  | Redirect any plain HTTP request to HTTPS. |
| `hide_x_mailer_header` | `On` |  | Leave the `X-Mailer` header off outgoing mail. |
| `max_sys_getloadavg` | `0` |  | https://en.m.wikipedia.org/wiki/Load_(computing) |
| `content_security_policy` | *empty* |  | For example to allow all images use "img-src https:". More info at https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy#directives |
| `csp_report` | `Off` |  | Report CSP errors to PHP and/or Tachyon Log |
| `encrypt_cipher` | `aes-256-cbc-hmac-sha1` |  | A valid cipher method from https://php.net/openssl_get_cipher_methods |
| `cookie_samesite` | `Strict` |  | Strict, Lax or None |
| `secfetch_allow` | *empty* |  | Additional allowed Sec-Fetch combinations separated by ";".<br>For example:<br>* Allow iframe on same domain in any mode: dest=iframe,site=same-origin<br>* Allow navigate to iframe on same domain: mode=navigate,dest=iframe,site=same-origin<br>* Allow navigate to iframe on (sub)domain: mode=navigate,dest=iframe,site=same-site<br>* Allow navigate to iframe from any domain: mode=navigate,dest=iframe,site=cross-site<br><br>Default is "site=same-origin;site=none" |

### Section "admin_panel"
Where the admin panel lives and what it may do.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `host` | *empty* |  | Only serve the admin panel on this hostname. Empty allows any. |
| `key` | `admin` |  | Query string key that opens the admin panel, so `?admin` by default. Changing it makes the panel harder to find. |
| `allow_update` | `Off` |  | Allow Tachyon itself to be updated from the admin panel. |
| `language` | `en` | see [Menu General](#menu-general) | Admin Panel interface language |

### Section "ssl"
Certificate verification for outgoing TLS connections.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `verify_certificate` | `On` |  | Require verification of SSL certificate used. |
| `allow_self_signed` | `Off` |  | Allow self-signed certificates. Requires verify_certificate. |
| `security_level` | `1` |  | https://www.openssl.org/docs/man1.1.1/man3/SSL_CTX_set_security_level.html |
| `cafile` | *empty* |  | Location of Certificate Authority file on local filesystem (/etc/ssl/certs/ca-certificates.crt) |
| `capath` | *empty* |  | capath must be a correctly hashed certificate directory. (/etc/ssl/certs/) |
| `local_cert` | *empty* |  | Location of client certificate file (pem format with private key) on local filesystem |
| `disable_compression` | `On` |  | This can help mitigate the CRIME attack vector. |

### Section "capa"
Features that can be withdrawn from users.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `dangerous_actions` | `On` |  | Allow clear folder and delete messages without moving to trash |
| `attachments_actions` | `On` |  | Allow download attachments as Zip (and optionally others) |

### Section "login"
How users reach the login screen and which domain they land on.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `default_domain` | *empty* | see [Menu Login](#menu-login) | If someone logs in without "@domain.tld", this value will be used<br>When this value is HTTP_HOST, the $_SERVER["HTTP_HOST"] value is used.<br>When this value is SERVER_NAME, the $_SERVER["SERVER_NAME"] value is used.<br>When this value is gethostname, the gethostname() value is used. |
| `allow_languages_on_login` | `On` | see [Menu Login](#menu-login) | Allow language selection on webmail login screen |
| `determine_user_language` | `On` | see [Menu Login](#menu-login) | Detect language from browser header `Accept-Language` |
| `determine_user_domain` | `Off` | see [Menu Login](#menu-login) | Like default_domain but then HTTP_HOST/SERVER_NAME without www. |
| `sign_me_auto` | `DefaultOff` |  | This option allows webmail to remember the logged in user<br>once they closed the browser window.<br><br>Values:<br>  "DefaultOff" - can be used, disabled by default;<br>  "DefaultOn"  - can be used, enabled by default;<br>  "Unused"     - cannot be used |
| `fault_delay` | `5` |  | When login fails, wait N seconds before responding |

### Section "plugins"
The extensions system.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `enable` | `Off` | see [Menu Extensions](#menu-extensions-plugins) | Enable plugin support |
| `enabled_list` | *empty* |  | Comma-separated list of enabled plugins |

### Section "defaults"
Starting values for a new user account. Changing these does not affect existing users.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `view_editor_type` | `Html` |  | Editor mode used by default (Plain, Html) |
| `view_layout` | `1` |  | layout: 0 - no preview, 1 - side preview, 2 - bottom preview |
| `view_use_checkboxes` | `On` |  | Show checkboxes in the message list. |
| `view_show_next_message` | `On` |  | Show next message when (re)move current message |
| `autologout` | `30` |  | Minutes of inactivity before a user is logged out. |
| `view_html` | `On` |  | Show the HTML part of a message rather than the plain text one. |
| `show_images` | `Off` |  | Load external images automatically. |
| `view_images` | `ask` |  | View external images:<br>  "ask" - always ask<br>  "match" - whitelist or ask<br>  "always" - show always |
| `contacts_autosave` | `On` |  | Save new recipients to contacts automatically. |
| `mail_list_grouped` | `Off` |  | Group the message list by date or sender. |
| `mail_use_threads` | `Off` |  | Group messages into threads. |
| `allow_draft_autosave` | `On` |  | Save drafts automatically while composing. |
| `undo_send_delay` | `0` |  | Seconds to delay sending (0 = disabled, max 30). Lets users cancel a send. |
| `mail_reply_same_folder` | `Off` |  | Put a reply in the same folder as the message being replied to. |
| `msg_default_action` | `1` |  | 1 - reply, 2 - reply all |
| `collapse_blockquotes` | `On` |  | Collapse quoted text in a message. |
| `allow_spellcheck` | `Off` |  | Enable the browser spell checker in the composer. |

### Section "logs"
Application and failed login logging.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `enable` | `Off` |  | Enable logging |
| `path` | *empty* |  | Path where log files will be stored |
| `level` | `4` |  | Log messages of set RFC 5424 section 6.2.1 Severity level and higher (0 = highest, 7 = lowest).<br>0 = Emergency<br>1 = Alert<br>2 = Critical<br>3 = Error<br>4 = Warning<br>5 = Notice<br>6 = Informational<br>7 = Debug |
| `hide_passwords` | `On` |  | Required for development purposes only.<br>Disabling this option is not recommended. |
| `time_zone` | `UTC` |  | Time zone used for timestamps in the logs. Must be a valid PHP timezone identifier. |
| `filename` | `log-{date:Y-m-d}.txt` |  | Log filename.<br>For security reasons, some characters are removed from filename.<br>Allows for pattern-based folder creation (see examples below).<br><br>Patterns:<br>  {date:Y-m-d}  - Replaced by pattern-based date<br>                  Detailed info: http://www.php.net/manual/en/function.date.php<br>  {user:email}  - Replaced by user's email address<br>                  If user is not logged in, value is set to "unknown"<br>  {user:login}  - Replaced by user's login (the user part of an email)<br>                  If user is not logged in, value is set to "unknown"<br>  {user:domain} - Replaced by user's domain name (the domain part of an email)<br>                  If user is not logged in, value is set to "unknown"<br>  {user:uid}    - Replaced by user's UID regardless of account currently used<br><br>  {user:ip}<br>  {request:ip}  - Replaced by user's IP address<br><br>Others:<br>  {imap:login} {imap:host} {imap:port}<br>  {smtp:login} {smtp:host} {smtp:port}<br><br>Examples:<br>  filename = "log-{date:Y-m-d}.txt"<br>  filename = "{date:Y-m-d}/{user:domain}/{user:email}_{user:uid}.log"<br>  filename = "{user:email}-{date:Y-m-d}.txt"<br>  filename = "syslog"<br>  filename = "stderr" |
| `auth_logging` | `Off` |  | Enable auth logging in a separate file (for fail2ban) |
| `auth_logging_filename` | `fail2ban/auth-{date:Y-m-d}.txt` |  | Path of the failed login log, relative to the data directory. Supports `{date:...}` placeholders. |
| `auth_logging_format` | `[{date:Y-m-d H:i:s}] Auth failed: ip={request:ip} user={imap:login} host={imap:host} port={imap:port}` |  | Line format for that log. Supports `{date:...}`, `{request:...}` and `{imap:...}` placeholders. Intended for fail2ban. |
| `auth_syslog` | `Off` |  | Enable auth logging to syslog for fail2ban |
| `json_response_write_limit` | `300` |  | Truncate logged JSON responses to this many bytes. 0 logs them in full. |

### Section "debug"
Development aids. Leave these off in production.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `enable` | `Off` |  | Special option required for development purposes |
| `javascript` | `Off` |  | Serve unminified JavaScript. |
| `css` | `Off` |  | Serve unminified CSS. |

### Section "cache"
What is cached and where.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `enable` | `On` |  | The section controls caching of the entire application.<br><br>Enables caching in the system |
| `path` | *empty* |  | Path where cache files will be stored |
| `index` | `v1` |  | Additional caching key. If changed, cache is purged |
| `fast_cache_index` | `v1` |  | Additional caching key. If changed, fast cache is purged |
| `http` | `On` |  | Browser-level cache. If enabled, caching is maintainted without using files |
| `http_expires` | `3600` |  | Browser-level cache time (seconds, Expires header) |
| `server_uids` | `On` |  | Caching message UIDs when searching and sorting (threading) |
| `system_data` | `On` |  | Cache system data such as compiled templates and CSS. Turning this off slows every request. |

### Section "imap"
IMAP behaviour that applies to every domain. Per domain settings live in the Domains menu instead.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `use_force_selection` | `Off` |  | Always SELECT a folder rather than EXAMINE it. SELECT opens the folder read write, so the server may clear `\Recent`. |
| `use_expunge_all_on_delete` | `Off` |  | EXPUNGE the whole folder after a delete instead of only the affected messages. Needed on servers without [UIDPLUS](https://github.com/kimusan/Tachyon/wiki/IMAP-capabilities#uidplus). |
| `message_list_fast_simple_search` | `On` |  | A plain search looks only at From, To, Cc and Subject instead of the whole message text. Much faster on large mailboxes. |
| `message_list_permanent_filter` | *empty* |  | Extra IMAP search criteria added to every message list request. |
| `message_all_headers` | `Off` |  | Fetch every header of a message instead of only the ones Tachyon needs. Slower. |
| `show_login_alert` | `On` |  | Show the IMAP server error text to the user when a login fails. |
| `fetch_new_messages` | `On` |  | Check for new mail in the background. |
| `search_subtree_fallback` | `On` |  | Makes the "subfolders" option in Advanced Search available on servers that lack [MULTISEARCH](https://github.com/kimusan/Tachyon/wiki/IMAP-capabilities#multisearch), by searching each folder of the subtree in turn. That costs one IMAP search per folder, so it is slower on a deep hierarchy. Servers that do support MULTISEARCH always use that instead and ignore this setting. |

### Section "labs"
Assorted options, some experimental. Change these only if you know why.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `allow_message_append` | `Off` |  | Allow drag & drop .eml files from system into messages list |
| `smtp_show_server_errors` | `Off` |  | Show the raw SMTP error to the user when sending fails. |
| `mail_func_clear_headers` | `On` |  | PHP mail() remove To and Subject headers |
| `mail_func_additional_parameters` | `Off` |  | PHP mail() set -f emailaddress |
| `folders_spec_limit` | `50` |  | Above this many folders, only system and explicitly checked folders are polled for unread counts, to avoid flooding the server with requests. |
| `curl_proxy` | *empty* |  | Proxy for outgoing HTTP requests, such as fetching the extensions list. |
| `curl_proxy_auth` | *empty* |  | Credentials for that proxy, as `user:password`. |
| `custom_login_link` | *empty* |  | Send users here instead of showing the built in login screen. |
| `custom_logout_link` | *empty* |  | Send users here after they log out. |
| `http_client_ip_check_proxy` | `Off` |  | Trust proxy headers when working out the client IP. Only enable this behind a proxy you control, otherwise the IP can be spoofed. |
| `use_local_proxy_for_external_images` | `On` | see [Menu Security](#menu-security) | Fetch external images through the server, so the reader's IP address is not exposed to the sender. |
| `image_exif_auto_rotate` | `Off` |  | Rotate images according to their EXIF orientation. |
| `cookie_default_path` | *empty* |  | Path attribute for cookies. Empty derives it from the install path. |
| `cookie_default_secure` | `Off` |  | Mark cookies Secure so browsers only send them over HTTPS. |
| `replace_env_in_configuration` | *empty* |  | Comma separated list of `section.name` keys whose value may contain `$VARNAME` references. Those are substituted from `$_ENV` or `$_SERVER` when the value is read. |
| `boundary_prefix` | *empty* |  | Prefix for the MIME boundary strings in generated messages. |
| `dev_email` | *empty* |  | Prefills the login form during development. Leave empty in production. |
| `dev_password` | *empty* |  | Prefills the login password during development. Leave empty in production. |

### Section "version"
Written by Tachyon during upgrades. Do not edit.

| Setting | Default | Admin Panel | Description |
|---|---|---|---|
| `current` | *empty* |  | Version currently installed. Written by Tachyon, do not edit. |
| `saved` | *empty* |  | Version recorded at the last successful upgrade. Written by Tachyon, do not edit. |

## Menu "About"
This menu shows you some credits about Tachyon. \
You can also see the version you are using at the moment and if there exists a newer release of Tachyon that could be installed.
