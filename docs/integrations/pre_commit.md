# Pre-commit

To run `dotenv-linter` as part of a [pre-commit](https://pre-commit.com/) workflow, add the hook to the `repos` list in `.pre-commit-config.yaml`:

```yaml
# .pre-commit-config.yaml

repos:
  - repo: https://github.com/dotenv-linter/dotenv-linter
    rev: v4.0.0
    hooks:
      - id: dotenv-linter
        entry: /dotenv-linter check
```

The `entry` override is required for `v4.0.0`, where the hook does not pass the `check` subcommand yet.

The hook uses the `language: docker` environment, so Docker must be installed. It runs `dotenv-linter check` against the files staged for the commit.
