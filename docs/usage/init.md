# ⚙️ Init

The `init` command generates a `dotenv-linter.toml` file with project settings in the current directory:

```bash
$ dotenv-linter init
Created /project/dotenv-linter.toml
```

The generated file contains comments describing every option. Its source is available in [`default_config.toml`](https://github.com/dotenv-linter/dotenv-linter/blob/master/dotenv-cli/src/default_config.toml).

If the file already exists, `init` does not overwrite it. Pass `--force` to replace it:

```bash
$ dotenv-linter init --force
```

#### Config lookup

The config is loaded in the following order:

1. the path passed with `--config PATH`
2. the `DOTENV_LINTER_CONFIG` environment variable
3. `dotenv-linter.toml` in the current directory

#### Available options

The file must start with `version = 1`. The config supports the following options:

* `checks.incorrect-delimiter.extra-chars` — characters allowed in keys in addition to alphanumerics and `_`;
* `diff.exclude` — glob patterns for files to skip during `diff`;
* `diff.exclude-keys` — regular expressions for keys to ignore in files matched by `path`.

Files passed with `diff --exclude PATH` are merged with `diff.exclude`.
