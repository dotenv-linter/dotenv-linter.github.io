# 🤲 Diff

`dotenv-linter` can compare `.env` files with each other and output the difference between them with the `diff` command:

```bash
$ dotenv-linter diff .env .env.example
Comparing .env
Comparing .env.example
.env is missing keys: BAR
.env.example is missing keys: FOO
```

Only key sets are compared; values are ignored.

#### Exclude files

Use `--exclude PATH` (or its short version `-e`) to skip exact files or directories. The option can be repeated:

```bash
$ dotenv-linter diff .env .env.example --exclude .env.local
```

Paths passed with `--exclude` are merged with the `diff.exclude` option from the [config](/usage/config) file.

#### Verbose output

Use `--verbose` (or its short version `-v`) to also print keys ignored by `diff.exclude-keys` from the config file:

```bash
$ dotenv-linter diff --verbose .env .env.example
Ignored 1 key in .env.staging: MOCK_API
```

`--verbose` cannot be combined with `--quiet`.

#### Result

If the key sets match, `diff` prints `No difference found` and exits with code `0`. If any key is missing, it prints the differences and exits with code `1`.

At least two files are required. Otherwise `diff` prints `Nothing to compare` and exits with code `0`. Standard input (`-`) is not supported.

#### Additional arguments

In addition, the `diff` command supports the following list of arguments:
* [--quiet](/usage/check?id=quiet-mode)
* [--plain](/usage/check?id=disable-colored-output)
