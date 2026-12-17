# Running the pipeline

How to run the `lynx` command, what each stage does, and where the results are written. For settings and registries, see [Configuration and registries](https://github.com/matteoLorenzini/source-data-transformer/wiki/Configuration-and-Registries).

## Everyday work

Three commands cover the everyday work, for every dataset:

```bash
uv run lynx aggiorna      # redo what changed, with what follows from it
uv run lynx stato         # what is up to date and what is not, data warnings
uv run lynx pubblica      # files and instructions to load into ResearchSpace
```

**`lynx aggiorna`** goes through the datasets of `lynx.yaml`, in order, and runs a dataset only if its inputs changed since its last run: its sources, stylesheet, mappings and dataset file, and the datasets it uses (places for the person timeline, person for the artwork authors). A change upstream therefore re-runs what depends on it. For each dataset it also runs what the dataset file asks for:

| Key | What `lynx aggiorna` does |
|---|---|
| `workbook:` | converts the Excel of the Schede US (one sheet per trench) into the CSV of `sources` when it changes, keeping the Unique_IDs and generating new ones |
| `after: matrix: true` | rebuilds the Harris Matrix after the RDF ([Excavation data](https://github.com/matteoLorenzini/source-data-transformer/wiki/Excavation-Data)) |
| `after: documentation:` | rebuilds the excavation documentation (web images, documents, RDF), also when only its folders changed |

If anything ran, the reconciliation (`lynx reconcile`) and the SHACL check (`lynx validate`) follow, then a summary with the data warnings of each dataset. `lynx aggiorna person` limits the run to some datasets, `--tutto` runs everything even if nothing changed, `--offline` uses no web services. What ran is recorded in `<output_dir>/.lynx-stato.json`; the first run, or the first after changing `output_dir`, runs everything.

**`lynx stato`** shows the configuration in use, the data and results folders, and for each dataset whether it is up to date or what changed.

**`lynx pubblica`** writes `<output_dir>/pubblica/`. The upload into ResearchSpace stays by hand, in three steps written in `LEGGIMI.txt`:

1. `1-svuota.rq` in the SPARQL editor: removes what the previous upload of these files put there (the graphs `file://<name>.rdf-<date>` created by the upload page);
2. upload all the `.rdf` files of the folder (latest runs of the datasets, `matrix.rdf`, `documentazione.rdf`, `reconciliation.rdf`), whose names do not change between runs;
3. `3-dopo-il-caricamento.rq`: the sets opened by the knowledge maps of Thinking Frames.

When the excavation documentation changed, `LEGGIMI.txt` also gives the `rsync` commands that copy the web images and documents to the server (`server:` in `lynx.yaml`).

The rest of this page describes what runs inside `lynx aggiorna` and the commands to run the stages one by one.

## Overview

Everything runs through one command, `lynx` (see [Everyday work](https://github.com/matteoLorenzini/source-data-transformer/wiki/Running-the-Pipeline#everyday-work) and [Quick start](https://github.com/matteoLorenzini/source-data-transformer/wiki/Running-the-Pipeline#quick-start-advanced-commands)): `lynx run <dataset>` runs all the stages of a dataset in a fixed order, and each stage is also available on its own (`lynx export`, `lynx persons ...`, `lynx map`, `lynx places`). The stages:

1. **Spreadsheet export**: download a Google Sheet (or read a local `.xlsx`) and export each worksheet to CSV and XML, normalizing multi-value fields into repeated sub-elements. See [Workflow 1](https://github.com/matteoLorenzini/source-data-transformer/wiki/Spreadsheet-Export).
2. **Entity extraction integration** (optional): consume the entities found in free text by the separate [entity-extraction project](https://github.com/matteoLorenzini/entity-extraction), reconcile them, and derive person/place lists. See [Workflow 2](https://github.com/matteoLorenzini/source-data-transformer/wiki/Entity-Extraction).
3. **XML to CIDOC-CRM RDF**: map the XML exports to RDF with YAML mapping files. See [Workflow 3](https://github.com/matteoLorenzini/source-data-transformer/wiki/RDF-Mapping).
4. **Places**: reconcile the places of the texts with the RDF or add them, with English/Italian names and GeoNames coordinates; the person timeline uses the resulting URIs. See [Workflow 4](https://github.com/matteoLorenzini/source-data-transformer/wiki/Places).

Input is read from Google Sheets (public or authenticated access), local `.xlsx` workbooks, or UTF-8 `.csv` files. Default output directory: `output_data/` (git-ignored; `output_dir` in `config/lynx.yaml`).

## Quick start (advanced commands)

A step-by-step tutorial (in Italian), from the spreadsheet to the RDF with entity extraction and reconciliation, is in [docs/tutorial.md](https://github.com/matteoLorenzini/source-data-transformer/blob/main/docs/tutorial.md).

```bash
uv sync                                 # once: environment and the lynx command
uv run lynx list                        # datasets, sources, stages, mappings
uv run lynx run person                  # one dataset end to end
uv run lynx run --all                   # every dataset, in the order of lynx.yaml
uv run lynx run person --extract        # invoke the separate entity-extraction project first
uv run lynx run person --offline        # no GND/Wikidata requests (registry and cache only)
uv run lynx run stratigraphic_unit --source "~/lynx/US.xlsx::US_data_SAS2"   # another source, one worksheet
uv run lynx run --all --dry-run         # show the stages without running them
uv run lynx reconcile                   # persons and places -> Wikidata, GND, VIAF, ULAN, GeoNames
uv run lynx validate                    # SHACL checks of the latest runs
uv run lynx matrix                      # Harris Matrix of the excavations
uv run lynx documentation <folders>     # excavation documentation -> web images, documents, RDF
```

Without installing, `PYTHONPATH=src python -m lynx ...` works the same.

## Stages and results

`lynx run` takes each dataset through fixed stages; a stage runs when the dataset file configures it:

| Stage | What | Configured by |
|---|---|---|
| 1 sources | spreadsheet (`.xlsx`, `.csv`, Google Sheets URL) -> XML with the stylesheet; optional invocation of the separate entity-extraction project (`--extract`) | `sources`, `stylesheet`, `entities` |
| 2 persons | timeline reconciliation with the place URIs of the places run, persons of the texts, merge of the person lists with a Unique_ID for every person (`person_uris.yaml`), GND/Wikidata enrichment; in other datasets, person elements linked to those Unique_IDs | `entities`, `persons`, `person_links` |
| 3 rdf | the mappings | `mappings` |
| 4 places | all places in one E53 file: places of the texts (entity timeline of `person`) and place names of other records (`places.names`: birth / death places of the person sheet, of the artwork authors, of the latest person run) reconciled with the E53 or added from GeoNames (stable URIs in `place_ids.yaml`, one URI for one place named twice); `place_uris.yaml`, used by the person timeline and birth / death places | `places` |
| 5 publish | copy of the RDF to a folder (e.g. a new `lynx_dataset/processed_data/.../vX.Y`) | `publish` or `--publish` |

Each run writes `<output_dir>/<dataset>/<date_time>/` with `1_xml/`, `2_persons/`, `3_rdf/`, `4_places/` (one sub-folder per worksheet) and a `report.md` with the results, the files, what to review (candidates, conflicts) and the warnings; `<output_dir>/<dataset>/latest` points to the last run. `--output-dir DIR` changes the output folder for one run. A failing stage stops the dataset with the error; `--all` stops at the first failing dataset.

After a run, inspect `report.md` and the candidate and conflict files it identifies. Confirm ambiguous matches in the relevant registries and rerun the affected datasets; review the resulting XML and RDF before publishing. See [Person reconciliation](https://github.com/matteoLorenzini/source-data-transformer/wiki/Persons#person-reconciliation), [GND and Wikidata](https://github.com/matteoLorenzini/source-data-transformer/wiki/Persons#filling-missing-person-data-from-the-gnd-and-wikidata), and [Places](https://github.com/matteoLorenzini/source-data-transformer/wiki/Places) for the corresponding decisions and files.

## Single stages

| Command | Package | Section |
|---|---|---|
| `lynx export ...` | `lynx.ingest` | [Workflow 1](https://github.com/matteoLorenzini/source-data-transformer/wiki/Spreadsheet-Export) |
| `lynx persons reconcile ...` | `lynx.persons` | [Person reconciliation](https://github.com/matteoLorenzini/source-data-transformer/wiki/Persons#person-reconciliation) |
| `lynx persons merge ...` | `lynx.persons` | [Merging the person lists](https://github.com/matteoLorenzini/source-data-transformer/wiki/Persons#merging-the-person-lists) |
| `lynx persons enrich ...` | `lynx.persons` | [GND and Wikidata](https://github.com/matteoLorenzini/source-data-transformer/wiki/Persons#filling-missing-person-data-from-the-gnd-and-wikidata) |
| `lynx map ...` | `lynx.rdf` | [Workflow 3](https://github.com/matteoLorenzini/source-data-transformer/wiki/RDF-Mapping) |
| `lynx places ...` | `lynx.places` | [Workflow 4](https://github.com/matteoLorenzini/source-data-transformer/wiki/Places) |
| `lynx us-workbook ...` | `lynx.ingest` | [Excavation data](https://github.com/matteoLorenzini/source-data-transformer/wiki/Excavation-Data) |

`lynx <stage> --help` lists the options of a stage. They replace the former scripts of `script/` (`download_drive_excel.py`, `reconcile_persons.py`, `merge_persons.py`, `enrich_persons.py`, `xml_to_rdf.py`, `add_missing_places.py`, `run_pipeline.sh`) with the same options.
