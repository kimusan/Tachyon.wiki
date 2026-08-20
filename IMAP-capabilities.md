# IMAP Capabilities Documentation

When you click on a domain at `?admin#/domains`, you can disable capabilities on the IMAP tab.
You can also do this at `data/_data_/_default_/domains/*.json`.
This allows you to prevent errors in the IMAP server or [improve speed](https://github.com/kimusan/Tachyon/wiki/Improve-performance#disable-capabilities).

![image](https://raw.githubusercontent.com/wiki/kimusan/Tachyon/images/imap-capabilities-admin.png)

By default a few capabilities are shown. If you want all capabilities that the server supports, you must hit the `[Test]` button WITH login credentials.

Below you will find info about each capability. Disabling one that Tachyon uses makes it fall back to a slower or simpler code path, it does not break the client.

# Used by Tachyon

## ACL / RIGHTS=
Allows a user to see which access permissions a certain folder/mailbox has.
In the future this also allows the user to add/edit/delete the access for others.
![image](https://raw.githubusercontent.com/wiki/kimusan/Tachyon/images/imap-capabilities-acl.png)

## APPENDLIMIT
This provides the ability to advertise a maximum upload size allowed by the IMAP server, so that we know the size limitation.

## AUTH=*
Which type of login methods are allowed to use.
Can be things like: LOGIN, PLAIN, SCRAM, etc.
See also [LOGINDISABLED](#logindisabled) and [SASL-IR](#sasl-ir).

## BINARY
This lets the server perform content-type decoding prior to transmitting message data.
When disabled, Tachyon has to decode the data itself through PHP (in the future maybe through JavaScript).
If the server fails in decoding, it is best to disable this capability.

## COMPRESS=DEFLATE
Compresses the whole IMAP connection. Saves bandwidth on slow links at the cost of some CPU on both ends.

## CONDSTORE
This is a very important capability that allows for better cache handling by fetching the HIGHESTMODSEQ of the folder/mailbox.
Also read [QRESYNC](#qresync)

## ENABLE
This enables features on the server. Currently 2 are used:
1. `IMAP4rev1` to tell IMAP4rev2 server to use v1
2. `UTF8=ACCEPT` to tell the server we want to communicate in UTF-8 mode

## ESEARCH
Extended SEARCH results (RFC 4731). The server answers with an `ESEARCH` response instead of a plain `SEARCH` one, which can return counts and ranges rather than every single number.
Tachyon requires this for [MULTISEARCH](#multisearch), because searching across folders is an `ESEARCH` command. Disabling it disables subfolder search on servers that would otherwise support it.

## IMAP4rev2
Tachyon detects an IMAP4rev2 server and uses [ENABLE](#enable) to ask it to speak IMAP4rev1 instead, since not every rev2 change is handled yet.

## LIST-EXTENDED
Allows to instantly fetch more folder/mailbox info with the LIST command.
Like:
* [CHILDREN](#children)
* [SPECIAL-USE](#special-use)
* SUBSCRIBED

Disabling this feature allows faster loading of the folders list.
Tachyon will then ask the status of each folder later in a queue.

## LIST-STATUS
Allows to instantly fetch more folder/mailbox info with the LIST command.
Like:
* STATUS
* MESSAGES
* UNSEEN
* UIDNEXT
* UIDVALIDITY
* HIGHESTMODSEQ _(requires capability [CONDSTORE](#condstore) or [QRESYNC](#qresync))_
* [APPENDLIMIT](#appendlimit)
* SIZE _(requires capability [STATUS=SIZE](#statussize))_
* MAILBOXID _(requires capability [OBJECTID](#objectid))_

## LITERAL+
Allows sending a literal (a length prefixed block of data, used for anything that cannot be a simple quoted string) without waiting for the server to say "go ahead" first.
Saves a round trip on non-ASCII searches and on message upload.

## LOGINDISABLED
Advertised by the server to say plain `LOGIN` is refused, normally until STARTTLS has run.
Tachyon honours it and will not offer `LOGIN` as an authentication mechanism.

## METADATA
This is used to get more information about the folders.
Like: comments, special-use and kolab folder type.

## METADATA-SERVER
The server only variant of [METADATA](#metadata). Tachyon accepts either, so a server advertising just this one still works.

## MOVE
Moves messages in one command. Without it Tachyon has to COPY, flag the originals `\Deleted`, and EXPUNGE, which is slower and leaves more room for a half finished move.

## MULTISEARCH
Searching several folders/mailboxes with one command (RFC 7377).
This is what makes the "subfolders" option in Advanced Search available, letting one search cover a whole folder subtree.
Requires [ESEARCH](#esearch), since the command is an `ESEARCH ... IN (subtree ...)`.

Support is rare. Cyrus has it, Dovecot only from 2.4. When the server does not advertise it, Tachyon can emulate the same result by searching each folder of the subtree in turn, controlled by `search_subtree_fallback` in the `imap` section of the admin Config.

## NAMESPACE
Asks the server where the personal, shared and other-users folders live. Without it Tachyon assumes a single personal namespace with no prefix.

## OBJECTID
Is used to fetch the MAILBOXID of each folder/mailbox.

Cyrus mail server has a [bug](https://github.com/the-djmaze/snappymail/issues/1640) that crashes with this capability.
In this case disable it.

## PREVIEW
Lets the server generate the short text snippet shown under each message in the list, so Tachyon does not have to fetch and strip the body itself.

## QRESYNC
When [CONDSTORE](#condstore) is not available (disabled), this is used for better cache handling of the folder/mailbox.

## QUOTA
Reads the mailbox quota so the used and available space can be shown.

## REPLACE
Replaces a message in one command (RFC 8508), used when saving a draft over its previous version. Without it Tachyon appends the new copy and deletes the old one.

## SASL-IR
When enabled, this makes the login process faster.

## SEARCH=FUZZY
Lets the server do approximate matching (RFC 6203) rather than exact substring matching. Only used when a fuzzy search is asked for.

## SORT
Lets the server sort the message list. Without it Tachyon can only fall back to the order the server returns.

## SORT=DISPLAY
Adds `DISPLAYFROM` and `DISPLAYTO` sort keys, which sort on the display name rather than the raw address.

## SPECIAL-USE
Allows to know which folders/mailboxes are default for sent, archive, trash, etc.

## STATUS=SIZE
Allows to show how much bytes the folders/mailboxes contains.

## THREAD
Allows to show message threads

## THREAD=REFS / THREAD=REFERENCES / THREAD=ORDEREDSUBJECT
The individual threading algorithms a server offers. Tachyon prefers `REFS`, then `REFERENCES`, then `ORDEREDSUBJECT`.
`REFS` and `REFERENCES` follow the reply headers. `ORDEREDSUBJECT` only groups by subject and date, so it is the least accurate.

## UIDPLUS
Tells Tachyon the UID a message got when it was appended or copied, and allows expunging only selected messages (`UID EXPUNGE`) instead of every `\Deleted` message in the folder.

## UNSELECT
Leaves a folder without expunging its `\Deleted` messages. Without it Tachyon has to select a different folder to get the same effect.

## UTF8=ACCEPT / UTF8=ONLY
The server accepts UTF-8 directly (RFC 6855), so folder names and search terms need no modified UTF-7 encoding.
Tachyon turns this on through [ENABLE](#enable).

## WITHIN
Adds the `OLDER` and `YOUNGER` search keys, used for relative date searches such as "newer than 7 days". Without it Tachyon falls back to an absolute `SINCE` or `BEFORE` date.

## X-DOVECOT
Dovecot specific. Recognised so Dovecot specific behaviour can be applied.

## X-GM-EXT-1
Gmail specific extension. Used to fetch the Gmail message and thread IDs (`X-GM-MSGID`, `X-GM-THRID`) in place of [OBJECTID](#objectid).

# Currently not used

These are recognised or reserved but nothing in Tachyon acts on them today. Disabling them changes nothing.

## CATENATE
Would let a message be assembled server side from parts that are already on the server, instead of uploading the whole thing.

## CHILDREN
Returns the `\haschildren` or `\hasnochildren` flag on folders/mailboxes.
This is handy to know if a certain folder/mailbox has children, but currently not used by because the complete mailbox hierarchy is loaded.

## CONTEXT=SEARCH / CONTEXT=SORT
Would allow partial and updating search results (RFC 5267), so a long search could return the first page immediately.
Tachyon only checks for these before sending `PARTIAL`, `UPDATE` or `CONTEXT` return options, and it never asks for them.

## ESORT
The sorting counterpart of [ESEARCH](#esearch).
`\MailSo\Imap\ImapClient::MessageESort()` exists but nothing calls it, the message list uses a plain `SORT`.

## I18NLEVEL=1
Language dependent search and comparison (RFC 5255).

## ID
Exchanging client and server name and version (RFC 2971).
`\MailSo\Imap\ImapClient::ServerID()` exists but nothing calls it.

## IDLE
Would let the server push a notification when something changes, instead of Tachyon polling for new mail.

## LOGIN-REFERRALS
Would let the server redirect a login to another server holding the mailbox.

## MULTIAPPEND
Would allow uploading several messages in one APPEND command.

## NOTIFY
A more selective successor to [IDLE](#idle) (RFC 5465), able to report events for folders that are not selected.

## SAVEDATE
The date a message was saved into the mailbox, as opposed to its INTERNALDATE.

## SEARCHRES
Would let a search result be referenced as `$` in a following command, avoiding sending the whole UID list back.

## URL-PARTIAL
Byte ranges in IMAP URLs, used together with [CATENATE](#catenate).
