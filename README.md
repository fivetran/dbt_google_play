<!--section="google-play_transformation_model"-->
# Google Play dbt Package

This dbt package transforms data from Fivetran's Google Play connector into analytics-ready tables.

## Resources

- Number of materialized models¹: 40
- Connector documentation
  - [Google Play connector documentation](https://fivetran.com/docs/connectors/applications/google-play)
  - [Google Play ERD](https://fivetran.com/docs/connectors/applications/google-play#schemainformation)
- dbt package documentation
  - [GitHub repository](https://github.com/fivetran/dbt_google_play)
  - [dbt Docs](https://fivetran.github.io/dbt_google_play/#!/overview)
  - [DAG](https://fivetran.github.io/dbt_google_play/#!/overview?g_v=1)
  - [Changelog](https://github.com/fivetran/dbt_google_play/blob/main/CHANGELOG.md)
- dbt Core™ supported versions
  - `>=1.10.0, <3.0.0`

## What does this dbt package do?
This package enables you to better understand your Google Play app performance metrics at different granularities and aggregate all relevant application metrics. It creates enriched models with metrics focused on App Version, OS Version, Device Type, Country, Overview, and Product (Subscription + In-App Purchase) reporting levels.

### Output schema
Final output tables are generated in the following target schema:

```
<your_database>.<connector/schema_name>_google_play
```

### Final output tables

By default, this package materializes the following final tables:

| Table | Description |
| :---- | :---- |
| [google_play__app_version_report](https://fivetran.github.io/dbt_google_play/#!/model/model.google_play.google_play__app_version_report) | Tracks daily installs, crashes, and user ratings by app version to monitor version stability, adoption rates, and quality. <br></br>**Example Analytics Questions:**<ul><li>Which app versions have the highest crash rates affecting user experience?</li><li>How do install volumes and user ratings differ across app versions?</li><li>Are newer app versions showing improved stability compared to previous releases?</li></ul>|
| [google_play__country_report](https://fivetran.github.io/dbt_google_play/#!/model/model.google_play.google_play__country_report) | Analyzes daily app installs, ratings, and store visibility by country to understand geographic market performance and optimize regional app store strategies. <br></br>**Example Analytics Questions:**<ul><li>Which countries drive the most app installs and have the highest user ratings?</li><li>How do store performance metrics (visitors, conversions) vary across different markets?</li><li>What countries show the strongest growth potential based on install trends?</li></ul>|
| [google_play__device_report](https://fivetran.github.io/dbt_google_play/#!/model/model.google_play.google_play__device_report) | Monitors daily installs and user ratings by device model to identify popular devices among users and optimize for device-specific compatibility. <br></br>**Example Analytics Questions:**<ul><li>Which device models have the most app installs and highest user satisfaction ratings?</li><li>Are there device-specific rating patterns that indicate compatibility issues?</li><li>Do frequent device updates correlate to increased satisfaction?</li></ul>|
| [google_play__os_version_report](https://fivetran.github.io/dbt_google_play/#!/model/model.google_play.google_play__os_version_report) | Analyzes daily installs, crashes, and ratings by Android OS version to prioritize OS support, identify version-specific stability issues, and understand OS adoption among users. <br></br>**Example Analytics Questions:**<ul><li>Which Android OS versions have the most users and highest crash rates?</li><li>How do user ratings and app stability vary across different OS versions?</li><li>What percentage of users are on OS versions that require minimum support?</li></ul>|
| [google_play__overview_report](https://fivetran.github.io/dbt_google_play/#!/model/model.google_play.google_play__overview_report) | Provides a comprehensive daily overview of app performance including installs, crashes, store metrics, and ratings to monitor overall app health and user satisfaction. <br></br>**Example Analytics Questions:**<ul><li>What are the daily trends in app installs, uninstalls, crashes, and user ratings?</li><li>How do overall app stability metrics (crash-free rate) trend over time?</li><li>What is the relationship between store visibility metrics and daily install volumes?</li></ul>|
| [google_play__finance_report](https://fivetran.github.io/dbt_google_play/#!/model/model.google_play.google_play__finance_report) | Tracks daily subscription revenue, in-app purchases, and financial performance by product and country to analyze monetization effectiveness and revenue trends. <br></br>**Example Analytics Questions:**<ul><li>Which products and countries generate the most subscription and purchase revenue?</li><li>What is the mix of subscription versus one-time purchase revenue by market?</li><li>How do refund rates and net revenue vary across different products and regions?</li></ul>|

¹ Each Quickstart transformation job run materializes these models if all components of this data model are enabled. This count includes all staging, intermediate, and final models materialized as `view`, `table`, or `incremental`.

---

## Prerequisites
To use this dbt package, you must have the following:

- At least one Fivetran Google Play connection syncing data into your destination.
- A **BigQuery**, **Snowflake**, **Redshift**, **PostgreSQL**, **Databricks**, or **DuckDB** destination, or a Fivetran **Managed Data Lake Service (MDLS)** destination with [Lake Compute](https://docs.getdbt.com/docs/lake-compute) enabled (requires dbt v2).

## How do I use the dbt package?
You can either add this dbt package in the Fivetran dashboard or import it into your dbt project:

- To add the package in the Fivetran dashboard, follow our [Quickstart guide](https://fivetran.com/docs/transformations/data-models/quickstart-management#quickstartmanagement).
- To add the package to your dbt project, follow the setup instructions in the dbt package's [README file](https://github.com/fivetran/dbt_google_play/blob/main/README.md#how-do-i-use-the-dbt-package) to use this package.

<!--section-end-->

### Install the package (skip if also using the `app_reporting` transformation package)
Include the following Google Play package version in your `packages.yml` file:
> TIP: Check [dbt Hub](https://hub.getdbt.com/) for the latest installation instructions or [read the dbt docs](https://docs.getdbt.com/docs/package-management) for more information on installing packages.
```yaml
packages:
  - package: fivetran/google_play
    version: [">=1.6.0", "<1.7.0"] # we recommend using ranges to capture non-breaking changes automatically
```

> All required sources and staging models are now bundled into this transformation package. Do not include `fivetran/google_play_source` in your `packages.yml` since this package has been deprecated.

### Define database and schema variables
#### Option A: Single connection
By default, this package runs using your destination and the `google_play` schema. If this is not where your Google Play data is (for example, if your Google Play schema is named `google_play_fivetran`), add the following configuration to your root `dbt_project.yml` file:

```yml
vars:
    google_play_database: your_destination_name
    google_play_schema: your_schema_name
```

#### Option B: Union multiple connections
If you have multiple Google Play connections in Fivetran and would like to use this package on all of them simultaneously, we have provided functionality to do so. For each source table, the package will union all of the data together and pass the unioned table into the transformations. The `source_relation` column in each model indicates the origin of each record.

To use this functionality, you will need to set the `google_play_sources` variable in your root `dbt_project.yml` file:

```yml
# dbt_project.yml

vars:
  google_play:
    google_play_sources:
      - database: connection_1_destination_name # Required
        schema: connection_1_schema_name # Required
        name: connection_1_source_name # Required only if following the step in the following subsection

      - database: connection_2_destination_name
        schema: connection_2_schema_name
        name: connection_2_source_name
```

> Previous versions of this package employed two separate, mutually exclusive variables for unioning: `google_play_union_schemas` and `google_play_union_databases`. While these variables are still supported, `google_play_sources` is the recommended variable to configure.

#### Optional: Incorporate unioned sources into DAG

If you use [Fivetran Transformations for dbt Core™](https://fivetran.com/docs/transformations/dbt#transformationsfordbtcore) and are unioning multiple Google Play connections, you can define your sources in a property `.yml` file, [using this as a template](https://github.com/fivetran/dbt_google_play/blob/main/models/staging/src_google_play.yml). Set the variable `has_defined_sources: true` under the Google Play namespace in your `dbt_project.yml`. Otherwise, your Google Play connections won't appear in your DAG. See the `union_connections` macro [documentation](https://github.com/fivetran/dbt_fivetran_utils/tree/releases/v0.4.latest#optional-union-connections-defined-sources-configuration) for full configuration details.

### Disable or enable source tables
Your Google Play connection might not sync every table that this package expects. If you have financial and/or subscriptions data, namely the `earnings` and `financial_stats_subscriptions_country` tables, add the following variable(s) to your `dbt_project.yml` file:

```yml
vars:
    google_play__using_earnings: true # by default this is assumed to be FALSE
    google_play__using_subscriptions: true # by default this is assumed to be FALSE
```

### Seed `country_codes` mapping table (once)

In order to map longform territory names to their ISO country codes, we have adapted the CSV from [lukes/ISO-3166-Countries-with-Regional-Codes](https://github.com/lukes/ISO-3166-Countries-with-Regional-Codes) to align Google and [Apple's](https://developer.apple.com/help/app-store-connect/reference/app-store-localizations/) country name formats for the [App Reporting](https://github.com/fivetran/dbt_app_reporting) combo package.

You will need to `dbt seed` the `google_play__country_codes` [file](https://github.com/fivetran/dbt_google_play/blob/main/seeds/google_play__country_codes.csv) just once.

### (Optional) Additional configurations
<details open><summary>Expand/collapse configurations</summary>

#### Change the build schema
By default, this package builds the Google Play staging models within a schema titled (`<target_schema>` + `_google_play_source`) and your Google Play modeling models within a schema titled (`<target_schema>` + `_google_play`) in your destination. If this is not where you would like your Google Play data to be written to, add the following configuration to your root `dbt_project.yml` file:

```yml
models:
    google_play:
      +schema: my_new_schema_name # Leave +schema: blank to use the default target_schema.
      staging:
        +schema: my_new_schema_name # Leave +schema: blank to use the default target_schema.
```
    
#### Change the source table references
If an individual source table has a different name than the package expects, add the table name as it appears in your destination to the respective variable:

> IMPORTANT: See this project's [`dbt_project.yml`](https://github.com/fivetran/dbt_google_play/blob/main/dbt_project.yml) variable declarations to see the expected names.

```yml
vars:
    google_play_<default_source_table_name>_identifier: your_table_name 
```

#### Source casing for case-sensitive destinations
By default, the package applies case-insensitive comparisons when resolving `source_relation` values. If your destination is case-sensitive and you want downstream transformations to respect the exact casing of your source database and schema names, set the following variable:

```yml
vars:
    fivetran_using_source_casing: true
```
</details>

<br>

### (Optional) Orchestrate your models with Fivetran Transformations for dbt Core™
<details><summary>Expand for details</summary>
<br>
    
Fivetran offers the ability for you to orchestrate your dbt project through [Fivetran Transformations for dbt Core™](https://fivetran.com/docs/transformations/dbt#transformationsfordbtcore). Learn how to set up your project for orchestration through Fivetran in our [Transformations for dbt Core™ setup guides](https://fivetran.com/docs/transformations/dbt/setup-guide#transformationsfordbtcoresetupguide).
</details>
<br>
    
## Does this package have dependencies?
This dbt package is dependent on the following dbt packages. These dependencies are installed by default within this package. For more information on the following packages, refer to the [dbt hub](https://hub.getdbt.com/) site.
> IMPORTANT: If you have any of these dependent packages in your own `packages.yml` file, we highly recommend that you remove them from your root `packages.yml` to avoid package version conflicts.
    
```yml
packages:
    - package: fivetran/fivetran_utils
      version: [">=0.4.0", "<0.5.0"]

    - package: dbt-labs/dbt_utils
      version: [">=1.0.0", "<2.0.0"]

    - package: dbt-labs/spark_utils
      version: [">=0.3.0", "<0.4.0"]
```

<!--section="google-play_maintenance"-->
## How is this package maintained and can I contribute?

### Package Maintenance
The Fivetran team maintaining this package only maintains the [latest version](https://hub.getdbt.com/fivetran/google_play/latest/) of the package. We highly recommend you stay consistent with the latest version of the package and refer to the [CHANGELOG](https://github.com/fivetran/dbt_google_play/blob/main/CHANGELOG.md) and release notes for more information on changes across versions.

### Contributions
A small team of analytics engineers at Fivetran develops these dbt packages. However, the packages are made better by community contributions.

We highly encourage and welcome contributions to this package. Learn how to contribute to a package by reading the guidelines in our [CONTRIBUTING.md](https://github.com/fivetran/dbt_google_play/blob/main/CONTRIBUTING.md) document.

<!--section-end-->

## Are there any resources available?
- If you have questions or want to reach out for help, see the [GitHub Issue](https://github.com/fivetran/dbt_google_play/issues/new/choose) section to find the right avenue of support for you.
- If you would like to provide feedback to the dbt package team at Fivetran or would like to request a new dbt package, fill out our [Feedback Form](https://www.surveymonkey.com/r/DQ7K7WW).