# Purpose of the pipeline

## Why it exists

The Lynx Research Unit at IMT School for Advanced Studies Lucca collects cultural heritage data in spreadsheets: catalogue records of archaeological finds, stratigraphic units from excavations, artworks, archival units, people and places. Each project has its own sheets, column names and conventions, and much of the knowledge sits in free-text fields (biographies, descriptions, notes).

Spreadsheets are the right tool for data entry, but they cannot express that the author of an artwork is the same person described in a biography, that two spellings name the same place, or that a find belongs to a stratigraphic unit. **source-data-transformer turns these heterogeneous records into one linked, CIDOC-CRM-based knowledge graph** that can be loaded into [ResearchSpace](https://researchspace.org/), searched, and reused.

## What it delivers

| Input | Output |
|---|---|
| Google Sheets, Excel or CSV files kept in [lynx_dataset](https://github.com/matteoLorenzini/lynx_dataset) | Normalized XML for each dataset, useful for inspection and as the mapping schema |
| Free-text fields processed by [entity-extraction](https://github.com/matteoLorenzini/entity-extraction) | People, places and dated events integrated into the person records and timelines |
| Persons and places from several sources | One identity per person and per place, with stable URIs kept in versioned registries |
| YAML mapping files | CIDOC-CRM RDF ready to load into ResearchSpace |
| — | A `report.md` per run listing warnings, candidate matches and missing links to review |

## Datasets currently covered

| Dataset | Project / collection | Main CIDOC-CRM classes |
|---|---|---|
| `places` | Places and sites, plus places named in the texts | `E53_Place` (GeoNames coordinates) |
| `person` | Sperlonga persons, persons found in biographies, artwork authors | `E21_Person`, timeline of events |
| `artwork` | Ansaldi collection | `E22_Human-Made_Object`, `E36_Visual_Item` for photographs |
| `scheda_catalogo` | Sperlonga catalogue records | `E18_Physical_Thing` and relations |
| `us_sabaudia` | Sabaudia stratigraphic units (schede US) | `A8` stratigraphic units (CRMarchaeo) and relations |
| `archival_magnani` | Archivio Storico Magnani | `E78_Curated_Holding` units and `E22` components, following the SARI archival unit model |

New datasets are added with a configuration file in `config/datasets/`, an XSLT stylesheet and a YAML mapping; see [Running the transformation pipeline](https://github.com/matteoLorenzini/source-data-transformer/wiki/Transformation-Reference).

## Design goals

- **Linked across datasets.** The same person or place gets the same URI wherever it appears, so an artwork author, a person in the Sperlonga sheet and a person found in a biography resolve to one `E21_Person`. This is why `places` runs before `person`, and `person` before `artwork`.
- **Reproducible.** One command (`uv run lynx run --all`) rebuilds every output from the source data. Each run is saved in a dated folder with its intermediate files, so results can be compared and traced back.
- **Reviewable, not just automatic.** Uncertain matches are reported as candidates instead of being linked silently. Decisions taken by a reviewer are written to the registries and reused in later runs.
- **Stable identifiers.** URIs are built from identifiers recorded in registries, not from labels that may change. The registries are versioned with the data in `lynx_dataset`.
- **Transparent, editable mappings.** Mappings are plain YAML files read by a Python engine. They replaced the 3M/X3ML tool and its Java engine: they can be edited in any text editor, reviewed in Git and tested automatically. `tools/x3ml_to_yaml.py` migrates older X3ML mappings.
- **Enriched, never overwritten.** GND, Wikidata and GeoNames fill in missing values; they never replace what the source records state. Network lookups are optional (`--offline`).

## Where it fits

```
lynx_dataset (spreadsheets, registries)
        │
        ▼
entity-extraction (optional: entities and timelines from free text)
        │
        ▼
source-data-transformer
  export → XML → reconcile persons & places → enrich → map with YAML → RDF
        │
        ▼
ResearchSpace (search, fields, timelines, images)
```

## What it does not do

- It does not extract entities from text: that is the job of the [entity-extraction](https://github.com/matteoLorenzini/entity-extraction) project.
- It does not store the source data or the published RDF: those live in [lynx_dataset](https://github.com/matteoLorenzini/lynx_dataset).
- It does not configure ResearchSpace (fields, templates, image server); it produces the data that ResearchSpace displays.
- It does not replace domain review: reports and intermediate XML support checking the results, they do not certify them.

## Read next

- [Problem and methodology](https://github.com/matteoLorenzini/source-data-transformer/wiki/Problem-and-Methodology): the harmonization problem, reconciliation and human review in detail.
- [Running the transformation pipeline](https://github.com/matteoLorenzini/source-data-transformer/wiki/Transformation-Reference): setup, commands, outputs and stages.
- [Italian tutorial](https://github.com/matteoLorenzini/source-data-transformer/blob/main/docs/tutorial.md): step-by-step guide.
