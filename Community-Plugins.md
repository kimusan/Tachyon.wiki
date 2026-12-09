Plugins written and maintained by people outside the Tachyon project. They are not in the built-in extension list, are not reviewed or supported here, and may break with a new release. Report problems in the plugin's own repository, not in the Tachyon issue tracker.

To install one, copy its folder into `_data_/_default_/plugins/` inside your Tachyon data folder (see the [developer documentation](https://github.com/kimusan/Tachyon/wiki/Developer-Documentation#the-tachyon-extensions-system-plugins)), make sure the web server can read the files, then enable it under [Extensions](https://github.com/kimusan/Tachyon/wiki/Admin-Manual#menu-extensions-plugins) in the admin panel. Read a plugin's code before you install it: it runs inside Tachyon with full access to your users' mail.

## remmmi/tachyon-plugins

https://github.com/remmmi/tachyon-plugins, AGPL v3, by [@remmmi](https://github.com/remmmi). Used in production by a small team on one shared mailbox.

| Plugin | What it does | Needs |
|---|---|---|
| `external-search` | Answers the search box from Meilisearch instead of IMAP: every folder at once, typo tolerant, ranked, with optional hybrid search through embeddings. Falls back to the native IMAP search when Meilisearch is down or the query needs the mail server. Uses `MailClient::MessageListByTuples()` ([#140](https://github.com/kimusan/Tachyon/issues/140)) | A Meilisearch instance and an indexer; the repository has a Docker Compose kit for both |
| `attachment-preview` | Opens attachments full screen over the message, with arrows between the attachments. Images, PDF, audio, video and text work as they are; Office, OpenDocument, RTF and CSV files are converted to PDF | Optional: a [Gotenberg](https://gotenberg.dev) container for the Office conversion. It has no authentication, so keep it on an internal network |

## Adding a plugin to this page

Open a [discussion](https://github.com/kimusan/Tachyon/discussions) with a link to the repository, the license, and what the plugin needs besides Tachyon.
