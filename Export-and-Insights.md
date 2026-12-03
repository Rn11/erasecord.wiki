# Export and Insights

EraseCord can keep a record of your messages, and it can show statistics about everything you wrote. Both
work with Discord's data package, which lists every message you ever sent.

## Getting your data package

1. In Discord, open *User Settings → Data & Privacy* and request your data (*Request all of my data* in the phone app).
   *Messages* is needed. *Servers* and *Account* are recommended.
2. Discord needs up to 30 days to prepare it. The download link in the e-mail works for 30 days.
3. The app shows these steps under *How do I get my data package?*.

Discord's search only finds what Discord has indexed, and only in places you can still see. The data package
lists every message, including those in closed DMs and in servers you have left.

## Using a data package to clean up

1. In EraseCord, click **Import data package…** above the server list, and pick the `.zip` file (or **(folder)**
   for an extracted one). You can also drop the file onto the window. **Open the last package** opens it again
   next time.
2. The list shows every server and DM in the package, with the number of your messages. This includes closed DMs
   and servers you have left, which are marked *left*. Discord no longer lets you delete in servers you left.
3. Continue as usual. Counts are exact and need no searching. **Back to live search** switches back.

With a data package, EraseCord takes the message IDs from the package, checks each channel once, and deletes the
matching messages directly. A deleted channel or a server you left costs one request, not one per message.

Limits with a data package:

- The package does not say which messages have embeds or stickers, so the *embed* and *sticker* filters are not available.
- Images, videos and audio are recognized by their attachments. *Keep messages with images/videos* also keeps messages
  with links, to be safe.

On the command line: `erasecord delete --package package.zip --all-dms --has link --overwrite`. See [[Command Line Reference]].

## Insights

The **Insights** tab shows what is in your data package:

- an overview with streaks and your first message,
- time charts: a calendar heatmap of every day, messages per month or week by server, and a weekday-by-hour heatmap,
- your busiest servers and DMs,
- words and emoji, and a word cloud,
- the people you mention most,
- links, attachments, and a search.

Insights works without logging in. Choose *Open Insights without logging in* on the login screen. A package
imported in *Clean up* is already there.

The filters at the top (period, servers and DMs) apply to everything. Clicking a year, month, day, server or word
narrows the view down. **Clean up…** next to a server or search result opens *Clean up* with it filled in, so you
can count and check before anything is deleted.

One million messages open in about a second.

### A picture of your year

With one calendar year selected (click it under *Messages per year*), **Save … as a picture** draws a card to share.
It shows that year's numbers, your three busiest servers and favourite emoji. It never shows DMs.

### Privacy

The package stays on your computer. It is only read, never uploaded. A package of another account is refused.
Messages you deleted after requesting the package are still in it, so they are counted as deleted again.
The package knows the people in a DM only by their ID. DMs and group DMs you still have open are shown with their current names.

On the command line, `erasecord stats <PACKAGE>` prints the same statistics, and `erasecord search <PACKAGE> <WORDS>…`
lists matching messages. Both need no token. `erasecord inspect-package <PACKAGE>` shows only the structure of a
package, which is safe to share in a bug report.

## Exporting your messages

**Save the messages as a list** (under *Save and export* in the app) writes every deleted message into a new CSV or JSON
file while deleting. The file contains the text, the date and the attachment links. Encrypt it if you like.

- Opens in any spreadsheet program when it is CSV. CSV cells cannot start a formula in Excel.
- Choose JSON or JSON Lines for programs.
- If nothing was exported while the run was going, **Export deleted messages…** still saves every message of the run.
- A dry run with an export saves the messages that would be deleted, and deletes nothing.

On the command line, use `--export FILE`. See [[Command Line Reference]].

## Backups

**Download the attachments** saves images, files and the list of messages into one encrypted archive before deleting.
Encrypted backups are protected by one passphrase, which you must keep. Without it, the backup cannot be opened.
Use **Open a backup…** in the app, or `erasecord open-backup` on the command line, to unpack a backup again.
