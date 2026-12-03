# FAQ and Troubleshooting

## Is this allowed by Discord?

No. Automating a user account is against [Discord's Terms of Service](https://discord.com/terms). Discord could
limit or ban your account. EraseCord keeps the risk low: it only deletes, sends one request at a time and waits
whenever Discord asks it to. It cannot remove the risk. Use it at your own risk.

## Can deleted messages be restored?

No. Save a copy first with **Save the messages as a list** or **Download the attachments**. See [[Using the App]].

## Why is it so slow?

EraseCord works slowly on purpose. Discord allows about five deletions in five seconds. Tools that go close to
that limit get rate limited all the time. EraseCord stays below it:

- strictly one request at a time,
- 2.5 s between deletions and 3 s between searches, each varying randomly by ±25 %,
- a longer break (about 30 s) after every 100 deletions,
- attachments for a backup are downloaded one at a time, 1 s apart,
- when Discord rate limits it, EraseCord waits as long as Discord asks and makes every later pause 25 % longer
  (up to four times the setting) for the rest of the run,
- messages are searched for once, not again for the dry run and the clean-up.

That makes about 1,100 deletions an hour. A first run over years of messages can therefore take hours.
The pauses can be changed under *Speed* in the app, or with `--delete-delay` and `--search-delay` on the command line.
Shorter pauses make rate limits and attention from Discord more likely.

## Why does a message stay, although I selected it?

- It is a system message (join, call, pin) or it is in a locked or archived thread. Discord does not allow deleting these.
- It is pinned and *keep pinned messages* is on.
- It has a file or a link that you chose to keep.
- Its files could not be saved for the backup. A message whose files cannot be downloaded is kept on purpose.
- It was shown as *skipped: excluded by filter*. EraseCord checks every search result again before deleting it,
  so a fuzzy search result is never deleted by mistake.

## Why is a message missing from the search?

Discord's search only finds what Discord has indexed, and it can lag behind. EraseCord searches once more at the end
of a run for this reason. To find everything, including closed DMs and messages the search does not find, use a
data package. See [[Export and Insights]].

## Why can't I delete in a server?

You can only delete messages in servers you are still a member of. With a data package, servers you left are listed
as *left*, and EraseCord cannot delete there.

## My clean-up was stopped. What now?

Open the app again. The setup screen offers to **Continue** the clean-up, with the same servers, DMs and conditions.
On the command line, run `erasecord resume FILE`, where FILE is the `--state` file. A clean-up that was cut short
continues where it left off, without searching or counting anything twice.

## The app says the token is rejected

- Check that you copied the whole `authorization` value. See [[Finding Your Token]].
- Changing your Discord password makes the token invalid. Get a new one.
- A remembered token that is malformed is forgotten by the app, so you will be asked again.

## Where is my token stored?

Only sent to discord.com. Optionally, the app remembers it in your system's credential store: Keychain on macOS,
Windows Credential Manager on Windows, or Secret Service on Linux. A remembered token is removed when you log out.

## The macOS or Windows warning says the app is unsafe

The builds are not code-signed yet. See [[Installation]] for the steps to run the app anyway.

## Can I run it on a schedule?

Yes, with the command line tool and `--yes`. See *Cleaning up automatically* in the README and
[[Command Line Reference]]. Run the command once by hand first. On macOS, choose *Always Allow* when asked. On Linux,
cron cannot reach the credential store, so use a systemd user timer.

## Is my data sent anywhere?

Your token is only sent to discord.com. Data packages are read on your computer and never uploaded. Nothing is sent to
Discord in Insights.

## Something else went wrong

Please open an [issue on GitHub](https://github.com/Rn11/erasecord/issues). Include your version, your system and
the exact message. Do not include your token. For data-package problems, `erasecord inspect-package` shows the
structure of a package without messages, names or IDs, which is safe to share.
