# Data Import

TraitDB loads data in from CSV files.  There are some high-level requirements to the structure of the CSV files, but most of the import is controlled by writing one or more [Import Configs](#Import_Configs).


## High-level requirements

### File Encoding

CSV files should be [UTF-8](http://en.wikipedia.org/wiki/UTF-8) encoded.  A common workflow is to use Microsoft Excel to build up a spreadsheet and save as CSV.  Sometimes, these files are not UTF-8 encoded, but you can use a free application like [TextWrangler](http://www.barebones.com/products/textwrangler/) or [gedit](https://wiki.gnome.org/Apps/Gedit/) to open a CSV file and save in UTF-8 format.

### Layout / Formatting

TraitDB expects CSV files to be laid out as follows:

1. The first row must be a header row - to provide column names.
2. Column names must be unique
3. Any row after the first row must be a data row.

Example CSV file

| Family   | Genus  | Species    | Chromosome Number | source: Chromosome Number | Karyotype | source: Karyotype    | Comments             | Other |
|----------|--------|------------|-------------------|---------------------------|-----------|----------------------|----------------------|-------|
| Rutaceae | Citrus |	xlimon     | 36                | doi:10.9999/abc123        | ZW        | http://karyotypes.io | Fascinating!         | abc   |
| Rutaceae | Citrus |	cavaleriei | 40                | doi:10.9999/xyz456        | ZW        | http://karyotypes.io | Not so fascinating   | xyz   |

### Columns

There are three types of columns that are imported by TraitDB: Taxonomy, Traits, and Metadata.  The taxonomy is a series of ordered names used to identify an operational unit, to which trait observations can be recorded.  Traits are categorical or continuous values that have been observed of the taxonomic unit.  Each trait column can have associated source/reference columns as well as free-text note columns.  Metadata is used to capture any other data that should be recorded for the unit, but is not necessarily a trait.  An [Import Config](Import_config) instructs the TraitDB importer which columns are which.  Columns not configured are ignored.

#### 1. Taxonomy

As described earlier, the taxonomy columns are used to identify an operational taxonomic unit (OTU).

| Family   | Genus  | Species    |
|----------|--------|------------|
| Rutaceae | Citrus |	xlimon     |
| Rutaceae | Citrus |	cavaleriei |

In this example we have two OTUs.  Rutaceae-Citrus-xlimon and Rutaceae-Citrus-cavaleriei.  Taxonomy is hierarchical, so these OTUs will share the same Family (Rutaceae) and Genus (Citrus).

For best results, the taxonomy in the dataset should not have any empty cells.  TraitDB treats each row as an independent piece of data, so each row should contain every level of the taxonomy known, to ensure the taxonomic hierarchy is consistent.

TraitDB has an internal registry of taxonomic level names.  Any taxonomy columns in your dataset must be mapped to an internal name by the [Import Config](Import_config).

| Name           | Level |
|----------------|-------|
| kingdom        |  100  |
| htg            |  200  |
| order          |  300  |
| family         |  400  |
| genus          |  500  |
| species        |  600  |
| species_author |  700  |
| infraspecific  |  800  |

In our example, the mapping would be 

* family -> Family
* genus -> Genus
* species -> Species

The names are case sensitive.  The registry exists in the database and can be altered after installation.

#### 2. Traits

Traits are recorded observations of an OTU.  A trait column can either be continuous (numeric) or categorical (discrete values).  Free-text traits are not supported.

| Chromosome Number | source: Chromosome Number | Karyotype | source: Karyotype    |
|-------------------|---------------------------|-----------|----------------------|
| 36                | doi:10.9999/abc123        | ZW        | http://karyotypes.io |
| 40                | doi:10.9999/xyz456        | ZW        | http://karyotypes.io |

In this case, Chromosome Number is a continuous trait and Karyotype is a categorical trait.

The continuous value type (floating point or integer) as well as the allowed categorical trait values are configured in the [Import Config](Import_config).  Categorical traits support multiple values, separated by a delimeter.  Continuous trait values are stored in the database as floating point values, but formatted on search/download.

If configured to require source information, your dataset should have a source column for each trait column.  In our example, data in the **source: Karyotype** column corresponds to values in the **Karyotype** column.  Source information is recorded as text.  If the cell contains a URI or DOI, they will be hyperlinked when browsing results.

The TraitDB import process will report an error for a row if it includes source information for a trait but no trait value.

In addition to trait-specific source columns, TraitDB supports trait-specific notes columns.  In this case, we could add a column called **notes: Karyotype**, and include notes specific to the Karyotype trait for an OTU.

If an OTU is not coded for a given trait, the cell for that trait should be empty in the CSV file.  Additionally, the source and notes cells for that trait/OTU should be empty.

The import process is extremely aggressive in validating data sets for valid trait values.  Whitespace will be trimmed around values, but non-numeric values in continuous traits or non-matching categorical trait values will cause the entire row to be skipped at upload.

#### 3. Metadata

Metadata values in TraitDB represent non-trait data that describe an OTU.  They are freeform text, so they can be used for notes or additional annotations.  Metadata column names must be identified in the [Import Config](Import_config).

| Comments             |
|----------------------|
| Fascinating!         |
| Not so fascinating   |

Like taxonomy, the [Import Config](Import_config) maps column names in your CSV file to an internal name in the database.  This allows you two map columns in different datasets to the same metadata field.  For example, one CSV file may have a "notes" column, and another may have "comments".  By mapping both notes and comments to the same internal name, you can store this data in the same field without altering your CSV file.  Unlike taxonomy, the mapping targets aren't predefined.

In our example, we would map

* comments -> Comments

#### 4. Ignored

Any columns in your spreadsheet that are not covered by one of the above categories/behaviors will be ignored.  This is a design decision that allows you to specify exactly which columns get imported into TraitDB.  A side effect of this decision is that columns that contain important data but have typos or case-mismatches in their names will be missed.

| Other |
|-------|
| abc   |
| xyz   |

If the **Other** column is not identified as taxonomy, trait, or metadata, it will be skipped entirely.

## Import Configs

In order for TraitDB to import your datasets, it needs some information about their formatting and conventions.  This is accomplished by writing a [YAML](http://yaml.org) that describes your dataset and uploading it to the project.  Import configs can be uploaded to TraitDB by administrators.

### Simple Example

Below is a simple example of an Import Config:

```yaml
traitdb_spreadsheet_template:
  template_name: Sample Config
  # All taxonomy columns specified here are required
  taxonomy_columns: # keys refer to internal TraitDB identifiers.  Values are the column names in CSV
    family: Family
    genus: Genus
    species: species
  metadata_columns: # keys again are the internal TraitDB identifiers.
    comments: Comments
  trait_options:
    source_prefix: "source: " # include the space after the colon
    require_source: true # source rules for formatting?
    notes_prefix: "notes: " #include the space after the colon
    value_separator: "|" # what separates multiple values in an entry
  categorical_trait_columns:
    -
      name: Karyotype
      values:
        - ZO
        - ZW
        - XY
      name: Hybrid
      values:
        - yes
        - no
  continuous_trait_columns:
    -
      name: Chromosome Number
      format: integer # formats are only for display
    -
      name: Avg Mass
      format: float

```

#### Basic structure

```yaml
traitdb_spreadsheet_template:
  template_name: Sample Config
```

The [YAML](http://yaml.org) file containing your config shall have a root key `traitdb_spreasheet_template`.  The value for this key should be additional key/value pairs (`template_name`,`taxonomy_columns`, etc).

#### Taxonomy Columns

```yaml
  taxonomy_columns: # keys refer to internal TraitDB identifiers.  Values are the column names in CSV
    family: Family
    genus: Genus
    species: species
```

The taxonomy columns should contain a set of key-value pairs, where the keys are names of `IcznGroup` objects in the database, and the values are the names of columns in your CSV files.  The default `IcznGroup` names are below:

| IcznGroup Name |
|----------------|
| kingdom        |
| htg            |
| order          |
| family         |
| genus          |
| species        |
| species_author |
| infraspecific  |

This allows flexibility in the CSV datasets, while maintaining consistency within TraitDB.  Your CSV files can use different names than TraitDB's internal identifiers.  CSV files can use any subset of these levels, and can map different names to the same `IcznGroup`.  For example, you may have one class of datasets that uses `Taxa Group` and another that uses `Higher Taxonomic Group`.  Both columns refer to the same concept, so both would be mapped to `htg` in their respective configs.

# Leaving off here

#### Metadata Columns

#### Trait Options

#### Categorical Trait Columns

#### Continuous Trait Columns



### Testing with ruby tools

### Advanced features

* Trait Options
* Trait Groups
* Trait Sets (Nesting)

The templates specify the mapping of column names in the CSV file to pre-defined names in the database.

As an example, there are two templates included in the repository for NESCent sponsored science projects: [SocialTraits.yml] (/NESCent/TraitDB/blob/master/lib/traitdb_import/SocialTraits.yml) and [TreeOfSex.yml](https://github.com/NESCent/TraitDB/blob/master/lib/traitdb_import/TreeOfSex.yml)



### Writing an import config

### Getting a template for your data

### Importing data

* The templates dictate the allowable values in each cell.  If a cell value does not meet the requirements (e.g. text data in a numeric field), the row will be ignored.  The import process will warn and provide specific feedback on these errors.


## Tips/strategies/Assumptions/limitations

* Sources for the entire OTU
* duplicates
- one row per OTU
- data is siloed within a project.  so the taxonomy follows this.  Within a project it's best to keep the same taxonomy
- typos?  no data no warning

TraitDB is designed to load data from CSV files.  The format of the CSV files shall be defined by a YAML template.  There are some additional rules to the CSV data.
