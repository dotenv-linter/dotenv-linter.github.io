# ⚙️ Config

`dotenv-linter` reads project settings from an optional `dotenv-linter.toml` file in the current directory. Generate it with the [`init`](/usage/init) command and edit the options you need.

The file must start with `version = 1`.

#### Config lookup

The config is loaded in the following order:

1. the path passed with `--config PATH`
2. the `DOTENV_LINTER_CONFIG` environment variable
3. `dotenv-linter.toml` in the current directory

#### Allow extra characters in keys

By default, keys may contain only alphanumerics and `_`. To allow additional characters, list them in `extra-chars`. For example, dots let you use keys such as `Logging__Console__LogLevel__Microsoft.Hosting.Lifetime`:

```toml
version = 1

[checks.incorrect-delimiter]
extra-chars = ["."]
```

#### Ignore checks

`checks.ignore` disables the listed checks. It is combined with `--ignore-checks` and `DOTENV_LINTER_IGNORE_CHECKS`:

```toml
version = 1

[checks]
ignore = ["LowercaseKey", "UnorderedKey"]
```

#### Exclude files from diff

`diff.exclude` accepts glob patterns. Matching files are skipped by the `diff` command. Patterns are resolved relative to the config file:

```toml
version = 1

[diff]
exclude = [".env.local", "environments/**/.env"]
```

Files passed with `diff --exclude PATH` are merged with this list.

#### Ignore keys in diff

`diff.exclude-keys` ignores keys in files matched by `path`. The `path` glob is resolved relative to the config file. The `keys` list contains regular expressions matched against the whole key:

```toml
version = 1

[[diff.exclude-keys]]
path = ".env.staging"
keys = ["MOCK_API", "^EXCLUDED_.*$"]
```

#### Full example

See [`default_config.toml`](https://github.com/dotenv-linter/dotenv-linter/blob/master/dotenv-cli/src/default_config.toml) for the generated file with comments describing every option.
