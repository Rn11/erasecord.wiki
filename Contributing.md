# Contributing

EraseCord is open source under the [MIT license](https://github.com/Rn11/erasecord/blob/main/LICENSE). Bug reports,
ideas and changes are welcome on [GitHub](https://github.com/Rn11/erasecord).

## Project layout

```
crates/core/      Discord client, rate limiting, search, deletion job (all logic, UI-independent)
crates/cli/       the `erasecord` command line tool
app/src-tauri/    desktop app backend: Tauri commands around the core
app/src/          desktop app UI (SvelteKit + TypeScript)
tools/            fake Discord API and a large made-up data package, for development
```

## Building from source

You need [Rust](https://rustup.rs) (stable), [Node.js](https://nodejs.org) (LTS) and the
[Tauri prerequisites](https://tauri.app/start/prerequisites/) for your system. On Debian and Ubuntu:

```
sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file libssl-dev libayatana-appindicator3-dev librsvg2-dev libxdo-dev
```

Then:

```
cargo test                                   # core and CLI tests
cargo build --release -p erasecord           # CLI → target/release/erasecord
cd app && npm ci && npm run tauri dev        # desktop app with hot reload
cd app && npm run tauri build                # installers → target/release/bundle/
```

## Developing without a Discord account

- **UI only:** run `cd app && npm run dev` and open http://localhost:1420 in a browser. A mock backend answers
  instead of Rust. Log in with any token (`bad` is rejected).
- **Everything against a fake Discord:** start `python3 tools/fake_discord.py`. Add `--write-package package.zip` to
  also write a matching data package. Then point a debug build at it:

  ```
  ERASECORD_API_BASE=http://127.0.0.1:8765/api/v9 npm run tauri dev            # in app/
  ERASECORD_API_BASE=http://127.0.0.1:8765/api/v9 cargo run -p erasecord -- list
  ```

  The fake server holds a few hundred messages, answers every endpoint EraseCord uses, and now and then replies
  with 429, so rate limiting can be watched. Release builds of the app ignore `ERASECORD_API_BASE`.
- **Insights with real numbers:** `python3 tools/big_package.py big.zip --messages 100000` writes a large made-up
  data package. Then `python3 tools/fake_discord.py --insights-package big.zip` answers the mock backend's Insights
  queries by running the CLI. Run `cargo build -p erasecord` first.

## Tests

Run `cargo test --workspace` for the Rust code. The frontend is checked with `npm run check` in `app/`.
The continuous integration workflow is in `.github/workflows/ci.yml`.

## Changes

- Keep Discord pacing conservative. Do not lower the default delays. See [[FAQ and Troubleshooting]].
- Every user-facing text must exist in all supported languages.
- Releases are described under [[Updates]].

## Roadmap

- Logging in with your Discord account instead of a token.
- Code-signed builds for macOS and Windows.
- Insights from the *Activity* part of the data package (time online, devices, voice), once its format can be
  checked against a real package. `erasecord inspect-package` output is welcome.
