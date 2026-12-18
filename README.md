# openc

A tiny wrapper for [opencode](https://opencode.ai) that validates your
configuration before launching, so a malformed JSON file never turns into a
mysterious startup failure.

## What it does

1. **Checks your working directory.** `openc` must be started from your home
   directory (`~`) so session history stays easy to follow.
2. **Validates every `*.json` file** under `~/.config/opencode` (or
   `$XDG_CONFIG_HOME/opencode`) using `jq`. Subdirectories like `node_modules`
   and `.git` are skipped. Validation errors are reported with the offending
   file and `jq`'s message, but never the file contents — some config files
   (e.g. `service.json`) contain secrets.
3. **Launches `opencode`** — but only if everything is valid. If any JSON file
   is malformed, it prints a summary and exits with a non-zero status without
   launching.

All arguments are passed through to `opencode` unchanged.

## Requirements

- bash
- [jq](https://jqlang.github.io/jq/)
- [opencode](https://opencode.ai), installed and on your `PATH`

## Install

```sh
git clone https://github.com/gregben1/openc.git
cd openc
install -Dm755 openc ~/.local/bin/openc   # or copy it anywhere in your PATH
```

Make sure that directory is on your `PATH`, then run:

```sh
cd ~
openc
```

## Notes

- If `~/.config/opencode` doesn't exist yet, `openc` prints a warning and
  still launches `opencode` (first-run friendly).

## License

MIT — see [LICENSE](LICENSE).
