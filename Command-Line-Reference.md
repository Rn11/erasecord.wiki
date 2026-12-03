# Command Line Reference

The command line tool is called `erasecord`. Run `erasecord help <command>` for all options of a command.

```
erasecord list                                    # your servers and DMs with their IDs
erasecord preview --all-servers --before 30d      # count, delete nothing
erasecord delete --all-dms --before 1y --dry-run  # list what would be deleted
erasecord delete -t 81384788765712384 --after 2023-01-01 --before 2024-01-01 --skip-pinned
erasecord channels 81384788765712384              # the channels of a server, for --channel
erasecord delete -c 81384788765712390 --contains "party tonight" --without image,video
erasecord list --friends                          # also friends whose DM is closed, for --dm-with
erasecord delete --package package.zip --all-dms --has link --overwrite
erasecord delete --all-servers --before 1y --dry-run --export old-messages.csv
erasecord delete --all-dms --has file --backup ~/discord-backup --state run.json
erasecord resume run.json                         # continue a clean-up that was stopped
erasecord open-backup ~/discord-backup/erasecord-backup-*.tar.age --to ~/restored
erasecord stats package.zip --section words --from 2024-01-01 --to 2024-12-31
erasecord search package.zip party tonight        # your messages with both words
erasecord inspect-package package.zip             # its structure only, safe to share
```

## Commands

| Command | What it does | Needs a token |
|---------|--------------|---------------|
| `list` | Lists your servers and DMs with their IDs. `--friends` adds friends with closed DMs. | Yes, unless `--package` |
| `channels <SERVER_ID>` | Lists the channels of a server, for `--channel`. | Yes |
| `preview` | Counts matching messages. Deletes nothing. | Yes, unless `--package` |
| `delete` | Deletes matching messages. Asks for confirmation unless `--yes`. | Yes |
| `resume <FILE>` | Continues a stopped clean-up saved with `--state`. | Yes |
| `open-backup <PATH> --to <DIR>` | Decrypts a backup, a `.parts` folder or an export. | No |
| `stats <PACKAGE>` | Statistics about your data package. | No |
| `search <PACKAGE> <WORDS>…` | Lists your messages in the package that contain all the words. | No |
| `inspect-package <PACKAGE>` | Shows only the structure of a package. No messages, names, IDs or dates. Safe to share. | No |
| `anonymize-package <PACKAGE> <OUT.zip>` | Writes a copy of a package with every value replaced, for bug reports and tests. | No |

## Choosing targets

- `--target` or `-t <ID>`: a server or DM. Repeatable.
- `--channel` or `-c <ID>`: narrows a server down to these channels.
- `--dm-with <USER_ID>`: reopens a closed DM with this user.
- `--all-servers` and `--all-dms`: everything of that kind.

## Filtering content

- `--contains <WORDS>`: messages with all these words, in any case.
- `--pattern <REGEX>`: a case-insensitive regular expression.
- `--has <KINDS>` and `--without <KINDS>`: kinds are `link`, `file`, `image`, `video`, `sound`, `embed` and
  `sticker`, separated by commas.
- `--before`, `--after`: `--after` is inclusive, `--before` is exclusive.

## Dates

Dates can be given as `YYYY-MM-DD` (local midnight), as an RFC 3339 timestamp, or as an age:
`30d` (days), `12w` (weeks), `6m` (months) or `1y` (years).

## Deleting

- `--dry-run`: lists every message that would be deleted, and deletes nothing.
- `--yes`: skips the confirmation question.
- `--skip-pinned`: keeps pinned messages.
- `--overwrite[=TEXT]`: edits each message to TEXT (random letters if you leave it out) and removes its
  attachments before deleting it. This takes about twice as long.
- `--delete-delay <MS>` and `--search-delay <MS>`: pauses. Shorter pauses make rate limits and attention from
  Discord more likely. See [[FAQ and Troubleshooting]].
- Ctrl+C stops after the current request. Press it twice to quit at once.

## Data packages

- `--package <PATH>`: takes the messages from your data package (`.zip` or an extracted folder) instead of
  searching. See [[Export and Insights]].
- `list --package` and `preview --package` work without a token.

## Exports and backups

- `--export FILE`: saves every deleted message with its text and attachment links. JSON for `.json`, JSON Lines
  for `.jsonl`, CSV otherwise. Encrypted as `FILE.age` unless you pass `--no-encrypt`. The file is written while
  deleting, so it is complete even if you stop early. With `--dry-run` it holds the messages that would be deleted.
- `--backup DIR`: saves the attachments of each message before deleting it, into one encrypted archive
  `DIR/erasecord-backup-<time>.tar.age`, together with the list of messages. A message whose files cannot be
  downloaded is kept. While the run is going, the backup is written as encrypted parts (`….parts/`). The parts
  are combined at the end.
- `--backup-others` (with `--backup`): also saves the attachments others sent in the chosen time range, in DMs
  and group DMs only (never on servers). Their messages are not touched. The list marks them as
  `saved_from_others` with their author.
- `--passphrase-file FILE`: reads the passphrase from the first line of FILE. Without it, you are asked for a
  passphrase. Press Enter for twelve generated words.
- `--no-encrypt`: turns encryption off for exports and backups.
- The archives also open with [age](https://age-encryption.org): `age -d FILE | tar x`.

## Progress

- `--state FILE`: records progress while deleting. If a run is stopped or cut short, `erasecord resume FILE`
  continues it with the same targets and conditions. The file is removed when the run finishes.

## Token

The token is asked for when `DISCORD_TOKEN` is not set. Prefer the prompt. A token typed on the command line
ends up in your shell history. If *Remember on this device* was ticked in the app, the command line tool takes the
token from the system's credential store. See [[Export and Insights]] for scheduling.

## Statistics

`stats <PACKAGE>` prints statistics about your data package.

- `--section`: `overview` (default), `time`, `places`, `words`, `links` or `info`.
- `--from` and `--to`: days, inclusive.
- `--place <ID>`: one server or DM only.
- `--json`: JSON output.
