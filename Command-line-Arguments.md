munki-promoter supports the following command-line arguments:

|	Argument	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `--promotion`, `-p` | Defaults to promoting all catalogs | Optional flag. Specifies the catalog to promote items from, if items should only be promoted from one catalog. If not set, promotions will be run against all catalogs. |
| `--list`, `-l` | n/a | Optional flag. Lists the available promotions. |
| `--munki`, `-m` | `/Users/Shared/munki-repo/pkgsinfo` | Optional flag. Specifies the path to the pkgsinfo folder for your Munki repo. |
| `--yaml`, `-y` | `config.yml` | Optional flag. The path to a yaml-formatted file containing the configuration for munki-promoter. If no config file is specified, munki-promoter will attempt to load `config.yml` from the working directory. If *that* file doesn't exist, munki-promoter will run with the [default configuration](Example-Configurations#Basic-Configuration). |
| `--slack`, `-s` | n/a | Optional flag. Specifies a Slack webhook URL, to which summaries of promotions should be sent. Can also be set via the `SLACK_WEBHOOK` [environment variable](Environment-Variables). |
|`--markdown` | n/a | Optional flag. Specifies the path to a markdown file that munki-promoter will write the results of a run to. This can be useful for e.g. a CI workflow where you want to create merge/pull requests with the created changes, in which case the contents of the markdown file can be used as a MR/PR description. |
| `--auto`, `-a` | False | Optional flag. Runs munki-promoter non-interactively. Useful for CI/CD environments. If unset, confirmation is required to write changes to the Munki repo. |