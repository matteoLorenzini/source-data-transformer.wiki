# Problem and methodology

## The problem

Cultural heritage records curated by the Lynx Research Unit at IMT are maintained in spreadsheets. They combine structured fields with free text, and can describe related people, places, objects, and events across different datasets. Spreadsheet values are convenient for data entry, but differences in names, formats, and identifiers make it difficult to connect records and represent them consistently.

The project addresses this by transforming source records into structured XML and mapping them to RDF using CIDOC-CRM. The goal is to make the relationships in the source data usable in a shared semantic representation, while retaining material for review when a match or interpretation is uncertain.

## Methodology

The workflow combines data normalization, external entity extraction, reconciliation, and semantic mapping:

1. **Ingest and normalize.** Read Google Sheets, Excel, CSV, or already-exported XML. Spreadsheet data are exported using dataset-specific XSLT stylesheets, including the normalization of multi-value fields into XML elements.
2. **Integrate information from text.** The separate [entity-extraction project](https://github.com/matteoLorenzini/entity-extraction) identifies entities in free-text fields and produces a JSON cache and timeline XML. When configured, this repository reads those results and derives entity, person, and place inputs for later stages. Extraction is optional and is not implemented here.
3. **Reconcile identities.** People and places appearing in different sources need consistent identities. Person records are merged and linked to identifiers; places are matched to existing places or added. Registries record identifiers and reviewed decisions so subsequent runs can reuse them.
4. **Enrich where appropriate.** Configured person records can be supplemented with GND and Wikidata information; places can use GeoNames coordinates. Person enrichment fills missing values rather than overwriting source values. External services and local data are optional according to the dataset configuration.
5. **Map to CIDOC-CRM RDF.** YAML mappings describe how XML fields and relationships become RDF resources, properties, and literals. The result can be published separately from the input data.

The exact stages depend on the dataset configuration. In the configured `--all` order, `places` runs before `person` so the person timeline can reuse place URIs; `person` runs before `artwork` so artwork authors can reuse person identifiers.

## Review and limitations

Automatic processing does not establish that every extracted entity or match is correct. Ambiguous person matches are reported as candidates rather than linked automatically; conflicts, missing links, and other warnings are reported for review. Reviewers can record decisions in the reconciliation and authority registries, then run the pipeline again.

Results depend on the input records, configured mappings, extraction output, registries, and available authority data. Registries should be maintained with the dataset: changing or losing identity decisions can affect links and identifiers. The reports and intermediate XML help inspect the transformation, but they do not replace domain review of the source data and the resulting RDF.

## Responsibilities

- **[lynx_dataset](https://github.com/matteoLorenzini/lynx_dataset):** source data, identity registries, and published data.
- **[source-data-transformer](https://github.com/matteoLorenzini/source-data-transformer):** export, integration, reconciliation, enrichment, and RDF mapping.
- **[entity-extraction](https://github.com/matteoLorenzini/entity-extraction):** extraction from free text and its JSON and timeline outputs.

For setup, commands, outputs, and detailed stage behavior, continue to [Running the transformation pipeline](https://github.com/matteoLorenzini/source-data-transformer/wiki/Transformation-Reference).
