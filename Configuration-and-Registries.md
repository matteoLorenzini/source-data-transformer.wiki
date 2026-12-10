# Configuration and registries

The project and dataset settings, and the registries that keep identities stable between runs.

## Configuration

`config/lynx.yaml` holds the settings shared by all the datasets: `paths` (the other repositories, usable as `${lynx_dataset}` and `${entity_extraction}`), `output_dir`, `registries`, `geonames`, `wikidata_contact` and `datasets` (the order of `--all`). Each `config/datasets/<name>.yaml` describes a dataset; [person.yaml](https://github.com/matteoLorenzini/source-data-transformer/blob/main/config/datasets/person.yaml) shows every section:

```yaml
sources:                        # spreadsheets; xml_sources: already exported XML (--from-xml)
  - ${lynx_dataset}/raw_data/Sperlonga_Project/csv/Person/Person.csv
stylesheet: xslt/person.xsl
entities: {fields: [...], json: ..., timeline: ...}           # entity extraction cache and timeline
persons: {lists: [...], enrich: [gnd, wikidata], languages: [it, en, de]}
mappings:                       # <file in mappings/>: main | relations | entities | timeline | persons
  e21_persons.yaml: persons
  e21_timeline.yaml: timeline
format: xml
publish:
```

Relative paths are relative to the repository root; `~` is the home directory. Unknown keys and unknown `${...}` variables are errors, so a typo does not silently skip a stage. Inside `[ ]` a value with `${...}` must be quoted, or the list written one item per line. To add a dataset, copy a dataset file and add its name to `datasets` in `lynx.yaml`; to add a mapping, add a line under `mappings`.

## Registries

The files that decide identities and links are data, versioned in `lynx_dataset/registries/` (`registries` in `lynx.yaml`): `person_ids.yaml` (Unique_IDs given to persons outside the spreadsheet), `person_authorities.yaml` (GND / Wikidata ids), `person_reconciliation.yaml` and `place_reconciliation.yaml` (manual matches), `place_ids.yaml` (URIs of the places added from GeoNames). `lynx registries` shows where they are. `lynx run` refuses to start while a registry is only at its former place (`script/config/`, before the move), since running would create new ids; `lynx registries --move` copies it without overwriting anything.

In `lynx_dataset` each folder has one writer: `raw_data/` is edited by people, `registries/` is updated by `lynx run` and checked by people (candidates, conflicts), `processed_data/` is written only by `lynx run --publish`.
