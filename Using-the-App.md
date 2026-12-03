# Using the App

## Clean up messages

1. Paste your token and confirm that you understand the risk. See [[Finding Your Token]].
2. Tick the servers and DMs to clean up, and choose the time range.
   - **Channels** next to a server lets you pick single channels.
   - In the DM tab, **Find friends without an open DM** reaches closed conversations. EraseCord reopens them for you.
   - Under **Content** you can narrow it down to messages with certain words, links, attachments and so on.
3. Click **Count messages**. EraseCord counts first, then reads the messages and shows statistics as it goes.
   **Stop reading** keeps what has been read so far. A line below says what will be saved, with a link back
   to the settings.
4. Click **Delete**, or first **List them first (dry run)** and then **Delete these messages now**.
   Watch the progress. The status line says what is happening. You can pause or stop at any time.

A dry run lists every message that would be deleted and deletes nothing. **Delete these messages now** then
deletes exactly those messages.

Messages are searched for only once. The dry run and the clean-up reuse what counting found.

## Choosing what to delete

- **Where:** any of your servers, or single channels of them. DMs and group DMs, including closed DMs.
- **When:** messages older than N days, weeks, months or years, messages sent between two dates, or everything.
- **What:** messages containing certain words, or matching a regular expression. Only messages with links,
  attachments, images, videos or audio. Or everything except those, for example to keep your photos.
- **Pinned messages:** keep them, if you like.
- **Overwrite:** replace each message with random text before deleting it.

Limits:

- You can only delete messages in servers you are still a member of.
- System messages (joins, calls, pins) and messages in locked or archived threads cannot be deleted and are skipped.
- Without a data package, EraseCord can only delete what Discord's search finds. See [[Export and Insights]]
  for the data package.

## Saving before deleting

Under **Save and export**, two options keep a copy:

- **Save the messages as a list** writes every deleted message (text, date and attachment links) into a CSV or
  JSON file while deleting.
- **Download the attachments** saves images, files and the list of messages into one encrypted archive, before
  anything is deleted. A message whose files cannot be saved is kept.

Both use one passphrase. You can have EraseCord generate twelve words (you confirm them by typing three of
them), type your own, or use a passphrase file. Keep the passphrase: without it the backup cannot be opened.
**Open a backup…** decrypts and unpacks it again.

With **Also save what the others sent**, the backup also includes the images and files that others sent, in the
chosen time range, only in the selected DMs and group chats (never on servers). Their messages are not touched.

A dry run with either option only saves and deletes nothing. It is the one place to set up exports.

## Pausing, stopping and continuing

You can pause, resume or stop at any time. A clean-up that was stopped or cut short (crash, lost connection)
**continues where it left off**, without searching or counting anything twice.

If a clean-up is stopped or the app is closed in the middle, the setup screen offers to **Continue** it later,
with the same servers, DMs and conditions. If the backup has a passphrase, EraseCord asks for it.

## Presets

The app remembers your last settings. Under **Save as preset…** above the time range you can keep the current
settings and the selected servers and DMs under a name.

## Language

The language menu on the login screen and in the top bar switches the language. *System language* follows your
computer's setting. Available: English, German, Spanish, Swedish and Ukrainian.

## Speed and pauses

EraseCord deliberately works slowly to stay away from Discord's rate limits. The pauses can be changed under
*Speed*. See [[FAQ and Troubleshooting]] for what that means for your account.
