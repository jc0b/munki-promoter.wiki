You can configure the behaviour of munki-promoter with a YAML-formatted configuration file. By default, munki-promoter will look for a configuration file named `config.yml` in the current working directory. If that file doesn't exist, munki-promoter will load the [default configuration](Example-Configurations#Basic-Configuration).

## Top-level keys
|	Name	| Type | Required | Description	|
|-----------|------|----------------|-------------|
| `promotions` | dict | yes | A dictionary of promotions to run. |
| `default_days_in_catalog` | int | no | The default number of days an item should be in a catalog, expressed as an integer. Will be used if unset in any of the promotions. |
| `selections` | list | no | A list of selections each specifying items to be excluded or included from promotion. Applied iteratively; for a Munki item to be promoted it must meet all inclusion selections and fail all exclusion selections.  |


## `promotions`
Promotions configure the promotion of software items from one set of catalogs, to another. Each promotion is a dictionary. If the `promote_from` key is not set, the *name* of the promotion should match the source catalog for a promotion.
|	Key	| Type | Required |  Description	|
|-------|------|----------------|-------------|
| `promote_from` | list (of strings) | no | A list of catalogs to use to select items for promotion. Items must be in only the specified catalogs to be eligible for this promotion. If this key is omitted, the *name* of the promotion will be used as the source catalog. |
| `promote_to` | list (of strings) | yes | Specifies the list of catalogs that an item will be moved to at the end of a promotion. |
| `custom_items` | dict | no | Specifies any customisations to this promotion. Useful if e.g. an app should be promoted out of a catalog a little faster or slower than other items. Structure is documented in [custom_items](#custom_items). |
| `days_in_catalog` | int | no | Specifies the number of days an item should be in a catalog, expressed as an integer. |

## `custom_items`
Use these for setting exemptions. Each top-level key (the *name* of each `custom_item`) within `custom_items` should match the `name` field in the items Munki pkginfo.
| Key | Type | Required |  Description  |
|-------|------|----------------|-------------|
| `promote_from` | list (of strings) | no | A list of catalogs to use to select items for promotion. Items must be in only the specified catalogs to be eligible for this promotion. If this key is omitted, the *name* of the promotion will be used as the source catalog. |
| `promote_to` | list (of strings) | no | Specifies the list of catalogs that the item will be moved to at the end of a promotion. |
| `days_in_catalog` | int | no | Specifies the number of days an item should be in a catalog, expressed as an integer. |

## `selections`
Each `selection` in the list is a dictionary, which functions as an allowlist/denylist of apps to update automatically. This is for if you want to only allow certain apps to be selected for promotion, or if you want to explicitly prevent apps from being promoted. 

> [!WARNING]
> When running `munki-promoter` (versions 2.0 and later) for the first time, you will notice that the first run against your repo may attempt to promote things that shouldn't be eligible for promotion yet.
> This is due to `munki-promoter` not "knowing" how long an item has been in a catalog beyond its initial import date.
> You can work around this by using one of the following provided [Command-line Arguments](Command-line-Arguments):
> `--reset-edit-date`, `--set-unknown-edit-date`, `--days-before-current-catalog`
> The smoothest option if you have static promotion rules is to use `--days-before-current-catalog`. If you know items get promoted to staging 7 days after creation, this command can infer that items in staging have been "last edited" 7 days after creation.
> Please note that if you are using `selections`, the above command-line arguments will only affect Munki items that are captured as part of your `selections`. If you expand your `selections` in the future, the default behaviour will be exhibited again for newly-included items.

| Key | Type | Required |  Description  |
|-------|------|----------------|-------------|
| `type` | string | no | The type of selection you are making. Possible values are: `inclusion` or `exclusion`. Setting to `inclusion` will mean that this setting specifies a list of apps to include in promotions. Setting to `exclusion` will mean that this setting specifies a list of apps to exclude from promotions. Defaults to `inclusion`. |
| `key` | string | no | The name of a pkginfo key in the Munki item you are evaluating. Must be a top level key in the Munki item, or contained in the `_metadata` dictionary. Defaults to `name`. |
| `values` | list | no | The list of values for `key` that you want to use as selection criteria. This key is not required: if omitted for the `exclusion` selection type, all items will be promoted. If omitted for the `inclusion` selection type, no items will be promoted. |

For example, this selection promotes only Munki items where the `name` key is equivalent to "1Password" or "GoogleChrome":
```
type: "inclusion"
key: "name"
values: 
  - "1Password"
  - "GoogleChrome"
```

Additionally, this selection promotes only Munki items that were not `created_by` "test_builder":
```
type: "exclusion"
key: "created_by"
values: 
  - "test_builder"
```

