You can configure the behaviour of munki-promoter with a YAML-formatted configuration file. By default, munki-promoter will look for a configuration file named `config.yml` in the current working directory. If that file doesn't exist, munki-promoter will load the [default configuration](Example-Configurations#Basic-Configuration).

## Top-level keys
|	Name	| Type | Required | Description	|
|-----------|------|----------------|-------------|
| `promotions` | dict | yes | A dictionary of promotions to run. |
| `default_days_in_catalog` | int | no | The default number of days an item should be in a catalog, expressed as an integer. Will be used if unset in any of the promotions. |

## `promotions`
Promotions configure the promotion of software items from one set of catalogs, to another. Each promotion in the list is a dictionary. If the `promote_from` key is not set, the *name* of the promotion should match the source catalog for a promotion.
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