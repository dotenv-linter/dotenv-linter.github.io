# 🔧 Environment variables

Some settings can be controlled with environment variables. They are equivalent to the corresponding command-line arguments, so a flag passed explicitly always takes precedence.

#### Config path

`DOTENV_LINTER_CONFIG` sets the path to the config file, just like `--config PATH`:

```bash
$ DOTENV_LINTER_CONFIG=./ci/dotenv-linter.toml dotenv-linter check .
```

For more details about the config, see the [Config](/usage/config) page.

#### Ignore checks

`DOTENV_LINTER_IGNORE_CHECKS` disables the listed checks, just like `--ignore-checks`. Separate multiple checks with commas:

```bash
$ DOTENV_LINTER_IGNORE_CHECKS=QuoteCharacter,UnorderedKey dotenv-linter check .
```

#### Skip update checks

`DOTENV_LINTER_SKIP_UPDATES` disables checking for new releases, just like `--skip-updates`:

```bash
$ DOTENV_LINTER_SKIP_UPDATES=true dotenv-linter check .
```
