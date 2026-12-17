# Configuration and registries

The project and dataset settings, and the registries that keep identities stable between runs.

## Configuration

### Where things are set

| What | Where | Default |
|---|---|---|
| raw data (the data repository) | `paths: lynx_dataset:` in `lynx.yaml`, used as `${lynx_dataset}` | `../lynx_dataset` |
| results | `output_dir:` in `lynx.yaml` | `output_data` (relative to the repository; absolute and `~/...` paths work) |
| registries | `registries:` in `lynx.yaml` | `${lynx_dataset}/registries` |
| server paths for images and documents (`lynx pubblica`) | `server: ssh / images / documents` in `lynx.yaml` | |
| datasets and their order | `datasets:` in `lynx.yaml` | |
| sources of a dataset | `sources:` (spreadsheets) and `xml_sources:` in `config/datasets/<dataset>.yaml` | |
| Excel of the Schede US | `workbook:` in `config/datasets/stratigraphic_unit.yaml` | `${lynx_dataset}/raw_data/Sabaudia_Project/xlsx/US_Digitale_Rilevamento.xlsx` |
| excavation documentation | `after: documentation: folders / site / max_size` in `config/datasets/stratigraphic_unit.yaml` | |

`lynx list` shows every path resolved for the current machine; `lynx stato` shows the configuration file, the data and the results folder in use.

The results are written in `<output_dir>/<dataset>/<date_time>/` (`latest` points to the last run), `<output_dir>/matrix/`, `documentation/`, `reconcile/` and `<output_dir>/pubblica/`. Changing `output_dir` makes the next `lynx aggiorna` run everything once: the state of the previous runs and the results other datasets read (`${output_dir}/.../latest`) stay in the old folder.

### Project and dataset files

`config/lynx.yaml` holds the settings shared by all the datasets: `paths` (the other repositories, usable as `${lynx_dataset}` and `${entity_extraction}`), `output_dir`, `registries`, `geonames`, `wikidata_contact`, `server` and `datasets` (the order of `--all` and of `lynx aggiorna`). Each `config/datasets/<name>.yaml` describes a dataset; [person.yaml](https://github.com/matteoLorenzini/source-data-transformer/blob/main/config/datasets/person.yaml) shows every section:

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

Two more keys are used by `lynx aggiorna` ([stratigraphic_unit.yaml](https://github.com/matteoLorenzini/source-data-transformer/blob/main/config/datasets/stratigraphic_unit.yaml)):

```yaml
workbook: ${lynx_dataset}/raw_data/Sabaudia_Project/xlsx/US_Digitale_Rilevamento.xlsx   # Excel -> the CSV of sources
after:
  matrix: true                  # Harris Matrix after the RDF
  documentation:                # excavation documentation (photos, records)
    folders: [~/Scavo/Documentazione_SDMZ_2026, "~/Scavo/Documentazione_SDMZ_2026 (1)"]
    site: site/2
```

Relative paths are relative to the repository root; `~` is the home directory. Unknown keys and unknown `${...}` variables are errors, so a typo does not silently skip a stage. Inside `[ ]` a value with `${...}` must be quoted, or the list written one item per line. To add a dataset, copy a dataset file and add its name to `datasets` in `lynx.yaml`; to add a mapping, add a line under `mappings`.

### Local configuration

To keep machine-specific paths and dataset files outside tracked configuration, create local copies once:

```bash
mkdir -p config/local
cp config/lynx.yaml config/local/lynx.yaml
cp -R config/datasets config/local/datasets
```

In the copied `config/local/lynx.yaml`, set `paths.lynx_dataset` and, if needed, `paths.entity_extraction` and `output_dir` to your own locations. If you also copied the dataset files, add `datasets_dir: config/local/datasets`; keep the remaining settings in the copied file. Edit files in `config/local/datasets/` to change individual sources or add datasets, and add their names to the local `datasets` list for `--all`. Cross-dataset references use the same local dataset directory. The directory is ignored by Git; do not repeat the copy commands over edited files.

When `config/local/lynx.yaml` exists, every `lynx` command uses it without options; `--config` chooses another file:

```bash
uv run lynx stato                                   # config/local/lynx.yaml if it exists, else config/lynx.yaml
uv run lynx --config config/lynx.yaml stato         # the shipped configuration
```

Copy new settings of `config/lynx.yaml` into your copy when they appear (e.g. `server:`). Relative configuration paths, including `datasets_dir`, resolve from the repository root; `--source` paths resolve from the current directory. A missing `datasets_dir` is an error.

## Registries

The files that decide identities and links are data, versioned in `lynx_dataset/registries/` (`registries` in `lynx.yaml`): `person_ids.yaml` (Unique_IDs given to persons outside the spreadsheet), `person_authorities.yaml` (GND / Wikidata ids), `person_reconciliation.yaml` and `place_reconciliation.yaml` (manual matches), `place_ids.yaml` (URIs of the places added from GeoNames). `lynx registries` shows where they are. `lynx run` refuses to start while a registry is only at its former place (`script/config/`, before the move), since running would create new ids; `lynx registries --move` copies it without overwriting anything.

In `lynx_dataset` each folder has one writer: `raw_data/` is edited by people, `registries/` is updated by `lynx run` and checked by people (candidates, conflicts), `processed_data/` is written only by `lynx run --publish`.
