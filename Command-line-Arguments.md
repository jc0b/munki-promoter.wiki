munki-promoter supports the following command-line arguments:

|	Argument	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `--promotion`, `-p` | n/a | Optional flag. Specifies the name of the promotion to run. If not set, all promotions in the configuration will be run. |
| `--list`, `-l` | n/a | Optional flag. Lists the available promotions from the provided configuration, and exits. If no configuration is provided, lists the available promotions from the default configuration. |
| `--munki`, `-m` | `/Users/Shared/munki-repo/pkgsinfo` | Optional flag. Specifies the path to the pkgsinfo folder for your Munki repo. |
| `--yaml`, `-y` | `config.yml` | Optional flag. The path to a yaml-formatted file containing the configuration for munki-promoter. If no config file is specified, munki-promoter will attempt to load `config.yml` from the working directory. If *that* file doesn't exist, munki-promoter will run with the [default configuration](Example-Configurations#Basic-Configuration). |
| `--slack`, `-s` | n/a | Optional flag. Specifies a Slack webhook URL, to which summaries of promotions should be sent. Can also be set via the `SLACK_WEBHOOK` [environment variable](Environment-Variables). If both are set, this flag overrides the environment variable. |
|`--markdown` | n/a | Optional flag. Specifies the path to a markdown file that munki-promoter will write the results of a run to. This can be useful for e.g. a CI workflow where you want to create merge/pull requests with the created changes, in which case the contents of the markdown file can be used as a MR/PR description. |
| `--auto`, `-a` | False | Optional flag. Runs munki-promoter non-interactively. Useful for CI/CD environments. If unset, confirmation is required to write changes to the Munki repo. |