# Finding Your Token

EraseCord needs your Discord user token. The token gives full access to your account, so never share it.
Changing your Discord password makes it invalid.

1. Open [discord.com/app](https://discord.com/app) in your browser and log in.
2. Open the developer tools: press <kbd>F12</kbd>, or <kbd>⌥</kbd><kbd>⌘</kbd><kbd>I</kbd> on macOS.
   Switch to the **Network** tab.
3. Type `api` into the filter box, then click on any channel so that requests appear.
4. Select one of the requests. Under **Request Headers**, the value of `authorization` is your token.

The token is only sent to discord.com. For the command line tool, the token is asked for without showing it
when the `DISCORD_TOKEN` environment variable is not set. Prefer the prompt: a token typed on the command line
ends up in your shell history.

See also [[FAQ and Troubleshooting]].
