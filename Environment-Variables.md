munki-promoter supports the following environment variables:

|	Environment Variable	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `SLACK_WEBHOOK` | n/a | Optional. Specifies a Slack webhook URL, to which summaries of promotions should be sent. Can also be set via the `--slack` or `-s` [command-line arguments](Command-line-Arguments). If both are set, the command-line argument takes precedence. |