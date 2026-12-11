# ⚙️ Init

The `init` command generates a `dotenv-linter.toml` file with project settings in the current directory:

```bash
$ dotenv-linter init
Created /project/dotenv-linter.toml
```

If the file already exists, `init` does not overwrite it. Pass `--force` to replace it:

```bash
$ dotenv-linter init --force
```

For more details about the config, see the [Config](/usage/config) page.
