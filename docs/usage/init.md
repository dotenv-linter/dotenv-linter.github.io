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

See [Config](/usage/config) for the config lookup order and examples.
