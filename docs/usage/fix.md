# 🛠 Fix

`dotenv-linter` can also fix the found warnings with the `fix` command:

```bash
$ dotenv-linter fix .
Fixing .env
Original file was backed up to: ".env_1601378896.bak"

.env:2 DuplicatedKey: The BAR key is duplicated
.env:3 LowercaseKey: The foo key should be in uppercase

All warnings are fixed. Total: 2
```

#### Disable backup

By default, `fix` creates a backup next to the original file before modifying it. The backup name is `<file name>_<unix timestamp>.bak`, for example `.env_1601378896.bak`. A backup is only created when the file actually changes, and files ending with `.bak` are skipped by subsequent runs.

If you want to disable the backup function, use the argument `--no-backup`:

```bash
$ dotenv-linter fix --no-backup .
Fixing .env
.env:2 DuplicatedKey: The BAR key is duplicated
.env:3 LowercaseKey: The foo key should be in uppercase

All warnings are fixed. Total: 2
```

#### Dry run

If you want to run `fix` without modifying any files on disk, use the `--dry-run` flag.

```bash
$ dotenv-linter fix --dry-run .
Fixing .env
Dry run - not changing any files on disk.

BAR=bar_example_one
# BAR=bar_example_two
FOO=foo_example

.env:2 DuplicatedKey: The BAR key is duplicated
.env:3 LowercaseKey: The foo key should be in uppercase

All warnings are fixed. Total: 2
```

#### Standard input

`fix` also accepts `-` and writes the fixed content to `STDOUT`, while diagnostics go to `STDERR`. This makes it usable as a filter:

```bash
$ cat .env | dotenv-linter fix - > .env
```

No backup files are created when reading from standard input.

#### Fixable checks

`fix` runs the same checks as `check`, except schema validation: `--schema` is available only for `check`.

All warnings are fixed automatically except `InvisibleCharacter`. Such warnings remain in the file and make `fix` exit with code `1`.

#### Additional arguments

In addition, the `fix` command supports the following list of arguments:
* [--exclude](/usage/check?id=exclude-files)
* [--recursive](/usage/check?id=recursive-check)
* [--ignore-checks](/usage/check?id=ignore-checks)
* [--quiet](/usage/check?id=quiet-mode)
* [--plain](/usage/check?id=disable-colored-output)
