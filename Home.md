Tachyon is a fast, modern and secure web based email client. It is written in PHP with a JavaScript frontend, speaks IMAP and SMTP, and is built to stay small and to keep your users' data to itself.

It is a fork of [SnappyMail](https://github.com/the-djmaze/snappymail), which itself forked [RainLoop Webmail](https://github.com/RainLoop/rainloop-webmail). Existing SnappyMail installations upgrade in place: the data directory and the configuration are unchanged, and plugins written against the `RainLoop\` or `SnappyMail\` namespaces keep working through compatibility shims.

What it gives you:

* IMAP and SMTP only, no POP3, with support for the modern IMAP extensions your server offers. See [IMAP capabilities](https://github.com/kimusan/Tachyon/wiki/IMAP-capabilities)
* End to end encryption with OpenPGP in the browser, GnuPG on the server, and S/MIME
* Contacts with CardDAV synchronisation and contact groups
* A [Sieve](https://github.com/kimusan/Tachyon/wiki/Filters---Sieve) filter editor for server side rules
* Themes, including a light and dark mode
* Runs standalone, or as a [Nextcloud app](https://apps.nextcloud.com/apps/tachyon)
* No trackers, no third party calls, no phoning home

Requires PHP 8.2 or newer with the mbstring extension.

# Installation

For a detailed overview on installing Tachyon, please see the [installation instructions](https://github.com/kimusan/Tachyon/wiki/Installation-instructions).

Tachyon is also available as a **Nextcloud app** on the [Nextcloud App Store](https://apps.nextcloud.com/apps/tachyon).

Administrators should also read the [admin manual](https://github.com/kimusan/Tachyon/wiki/Admin-Manual), which documents every setting.

# Development

To learn how to contribute code to Tachyon, please see the [contributing instructions](https://github.com/kimusan/Tachyon/blob/master/CONTRIBUTING.md).

# What Tachyon adds

_Changes made since the fork from SnappyMail:_

* **Contact groups**, using the standard vCard `CATEGORIES` field, so they survive a CardDAV round trip. Contacts can be filtered by group, and typing a group name while composing inserts a chip that expands to its members only when the mail is sent
* **Subfolder search**, searching a whole folder subtree at once. Uses IMAP MULTISEARCH where the server has it, and otherwise falls back to searching each folder in turn. Results are grouped by folder
* **Dracula theme**, with the Alucard light variant and a dark/light toggle that applies without reloading the page
* **Nextcloud integration brought up to date**, supporting Nextcloud 26 through 34, published on the Nextcloud App Store, and migrating an existing SnappyMail install in place
* **S/MIME signing fixed** for identities whose private key is not passphrase protected
* **Backup and restore** produce ordinary ZIP files and download directly rather than through base64 in JSON
* **PHP 8.2 as the baseline**, with the Nextcloud integration modernised to match

# Inherited from SnappyMail

_These changes came from SnappyMail and set it apart from RainLoop, and Tachyon keeps them:_

* **Privacy/GDPR friendly** (removed Sentry, Gravatar, Facebook, Google, Twitter, DropBox, OwnCloud and X-Mailer links/inclusion)
* **More secure admin hashing algorithm** (uses password_hash/password_verify)
* **Added features/functionality:**
  * Auth failed attempts written to syslog (for fail2ban and others)
  * Option to remove background/font colors from messages for real "dark mode"
  * Modified [Squire](https://github.com/kimusan/Squire/tree/tachyon) HTML editor as replacement for CKEditor
  * Better memory garbage collection management
  * Advanced Sieve filter scripts editor
  * No user-agent detection (use device width)
  * Split Admin specific JavaScript code from User code
* **More modern PHP approach:**
  * Replaced pclZip with PharData and ZipArchive
  * Prefer the yaml extension, fallback to the old Spyc
* **Removed features/functionality:**
  * Background video support
  * BackwardCapability (class \Tachyon\Account)
  * ChangePassword (re-implemented as plugin)
  * OAuth support
  * POP3 support (this fork supports only IMAP)
* **Ongoing removal of old JavaScript code**
* **Dropped gulp-uglify in favor of gulp-terser**
* **Replaced webpack with rollup**

# Removal of old JavaScript

This fork uses downsized/simplified versions of scripts and has no support for Internet Explorer, resulting in increased performance and a smaller pageload, which benefits mobile devices. Things might work in Edge 15-18, Firefox 47-62 and Chrome 54-68 due to one polyfill for array.flat().

* Removed pikaday
* Removed underscore
* Removed polyfills
* Removed Modernizr
* Removed nanoscroll
* Removed lightgallery
* Removed jQuery
* Removed matchmedia-polyfill
* Removed momentjs (use Intl)
* Removed opentip (use CSS)

## Size comparison

Bytes, measured on Tachyon 3.2.5. The RainLoop column is version 1.15 for reference.

### JavaScript

| File | RainLoop | Tachyon | Tachyon min | min + gzip | min + brotli |
|---|---:|---:|---:|---:|---:|
| `admin.js` | 2.170.153 | 85.668 | 42.127 | 14.123 | 12.672 |
| `app.js` | 4.207.787 | 465.225 | 209.727 | 71.016 | 60.384 |
| `boot.js` | 868.735 | 4.477 | 2.273 | 1.283 | 1.089 |
| `libs.js` | 658.812 | 233.546 | 110.179 | 39.335 | 35.098 |
| `sieve.js` | 0 | 91.415 | 45.377 | 11.103 | 9.906 |
| `serviceworker.js` | 0 | 285 | 223 | 171 | 130 |
| `polyfills.js` | 334.608 | 0 | 0 | 0 | 0 |

What a user actually downloads is `boot`, `libs` and `app`, so roughly 322 KB minified, or about 112 KB over gzip. The equivalent in RainLoop 1.15 was around 1.2 MB minified. The Sieve editor is only loaded when the filters screen is opened.

### CSS

| File | RainLoop | Tachyon | Tachyon min | min + gzip | min + brotli |
|---|---:|---:|---:|---:|---:|
| `app.css` | 340.331 | 85.933 | 68.997 | 15.788 | 13.782 |
| `boot.css` | | 2.427 | 2.137 | 899 | 785 |
| `admin.css` | | 31.071 | 25.127 | 6.405 | 5.659 |

## Replaced CKEditor with Squire

The [Squire](https://github.com/kimusan/Squire/tree/tachyon) implementation shows the overhead CKEditor carried.

| | normal | min | min gzip |
|---|---:|---:|---:|
| squire | 115.520 | 52.360 | 15.998 |
| ckeditor | ? | 520.035 | 155.916 |

Bidirectional text is supported, through the left to right and right to left buttons in the editor toolbar.

Still missing:

* Table support. The editor cannot create or edit tables, so a table pasted into a message can be sent but not modified
