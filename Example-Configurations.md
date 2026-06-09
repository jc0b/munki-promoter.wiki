## Basic Configuration

> [!NOTE]
> This is the default configuration for `munki-promoter` if no configuration file is specified, and `config.yml` is not present in the working directory.

This configuration:
* Moves items in the `autopkg` catalog to both the `autopkg` and `staging` catalogs after 7 days.
* Moves items that are in both the `autopkg` and `staging` catalogs to the `production` catalog after 7 days.

```yaml
---
promotions:
  autopkg:
    promote_to:
      - "autopkg"
      - "staging"
  staging:
    promote_from:
      - "autopkg"
      - "staging"
    promote_to:
      - "production"
default_days_in_catalog: 7

```

### Custom Promotion Names
In the above example, the *name* of the promotion is used to also select which catalog items are promoted from. This name is displayed in the script output (as well as Slack webhooks/Markdown output if enabled). If you want to use a custom name, you can do the following:

```yaml
---
promotions:
  autopkg to staging:
    promote_from:
      - "autopkg"
    promote_to:
      - "autopkg"
      - "staging"
  staging to production:
    promote_from:
      - "autopkg"
      - "staging"
    promote_to:
      - "production"
default_days_in_catalog: 7

```

Functionally, this has the exact same configuration as the basic example, but you will have custom names in output.

## Custom per-app promotion rules
In each `promotion`, the `custom_items` key allows you to specify custom behaviour per-app, if desired.

### Custom per-app promotion frequency
Some vendors provide very frequent updates to their apps. 
In these individual cases, you might want to promote these a little faster than other apps. 

In the below example, `GoogleChrome` will be promoted to staging after 3 days, and then promoted to production after another 3 days.
The *name* of this custom item must match the `name` attribute of the item in your Munki repo you want to apply custom settings to.

```yaml
---
promotions:
  autopkg to staging:
    promote_from:
      - "autopkg"
    promote_to:
      - "autopkg"
      - "staging"
    custom_items:
      GoogleChrome:
        days_in_catalog: 3
    days_in_catalog: 7
  staging to production:
    promote_from:
      - "autopkg"
      - "staging"
    promote_to:
      - "production"
    custom_items:
      GoogleChrome:
        days_in_catalog: 3
    days_in_catalog: 7

```

### Custom per-app source/destination catalogs
If you wanted to skip a catalog (e.g. `staging`) for an item completely, that's also possible.
You can specify a custom `promote_from` or `promote_to` catalog selection for an app, and that configuration will be applied only for that app.

In the example below, `GoogleChrome` is promoted directly from the `autopkg` catalog to the `production` catalog.

```yaml
---
promotions:
  autopkg to staging:
    promote_from:
      - "autopkg"
    promote_to:
      - "autopkg"
      - "staging"
    custom_items:
      GoogleChrome:
        promote_to:
          - "production"
        days_in_catalog: 3
    days_in_catalog: 7
  staging to production:
    promote_from:
      - "autopkg"
      - "staging"
    promote_to:
      - "production"
    custom_items:
      GoogleChrome:
        days_in_catalog: 3
    days_in_catalog: 7

```

## Selections
Selections can be used to create custom allowlists/denylists of apps to update automatically based on pkginfo keys in the Munki items.

In the example below, only Munki items where the `name` key is equivalent to "1Password" or "GoogleChrome" are auto-promoted:
```yaml
---
promotions:
  autopkg:
    promote_to:
      - "autopkg"
      - "staging"
  staging:
    promote_from:
      - "autopkg"
      - "staging"
    promote_to:
      - "production"
default_days_in_catalog: 7
selections:
  - type: "inclusion"
    key: "name"
    values: 
      - "1Password"
      - "GoogleChrome"
```

This also works for pkginfo keys in the `_metadata` dictionary. In this example, we exclude items `created_by` "test_builder" from auto-promotion:
```yaml
---
promotions:
  autopkg:
    promote_to:
      - "autopkg"
      - "staging"
  staging:
    promote_from:
      - "autopkg"
      - "staging"
    promote_to:
      - "production"
default_days_in_catalog: 7
selections:
  - type: "exclusion"
    key: "created_by"
    values: 
      - "test_builder"
```

Selections are applied iteratively one after another. For an item to be auto-promoted, it must meet all inclusion criteria, and not meet all exclusion criteria. In this example, we first exclude items `created_by` "test_builder" from auto-promotion, and also exclude specific items from auto-promotion based on their value for `name`: 
```yaml
---
promotions:
  autopkg:
    promote_to:
      - "autopkg"
      - "staging"
  staging:
    promote_from:
      - "autopkg"
      - "staging"
    promote_to:
      - "production"
default_days_in_catalog: 7
selections:
  - type: "exclusion"
    key: "created_by"
    values: 
      - "test_builder"
  - type: "exclusion"
    key: "name"
    values: 
      - "GoogleChrome"
      - "1Password"
```