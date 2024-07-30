Welcome to the munki-promoter wiki!

This wiki contains information about configuring munki-promoter, via both its command-line flags, environment variables, and configuration file.

## Getting started

> [!IMPORTANT]
> Below assumes you have a Munki repo at `/Users/Shared/munki-repo`, which contains a valid `pkgsinfo` directory (at `/Users/Shared/munki-repo/pkgsinfo` ).

The *absolute minimum* amount of work required to run this script is as follows:
* `python3 -m pip install -r requirements.txt`
* `./munki-promoter.py`

You can read more about the configuration options in:
* [Command-line Arguments](Command-line-Arguments)
* [Environment Variables](Environment-Variables)
* [Supported Configuration Keys](Supported-Configuration-Keys)