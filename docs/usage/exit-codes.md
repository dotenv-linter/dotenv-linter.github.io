# 🚦 Exit codes

`dotenv-linter` returns one of the following exit codes:

| Code | Meaning |
| :--: | ------- |
| `0`  | No problems found, no differences found, all warnings fixed, or the command completed successfully |
| `1`  | Warnings found, differences found, warnings left unfixed, or a runtime error |
| `2`  | Invalid command-line arguments |

Non-zero exit codes make it easy to use `dotenv-linter` in CI, where a failed command stops the job.

#### Per command

* `check` returns `1` when at least one warning is found;
* `fix` returns `1` when some warnings could not be fixed;
* `diff` returns `1` when the compared files have different key sets;
* `init` returns `1` when the config already exists and `--force` is not passed, or when the file cannot be written.
