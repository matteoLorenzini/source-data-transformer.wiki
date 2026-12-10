# Code and tests

How the code is organized across repositories and packages, and how to run the tests.

## Repository layout

The work is split across three repositories, each with one role:

```text
lynx_dataset (data)              source-data-transformer (code, this one)    entity-extraction (NLP)
  raw_data/  ──────────────────►  1 ingest ──► 2a entities ◄────────────────  GLiNER: JSON cache, timeline
  registries/ ◄────────────────►  2b persons (Unique_IDs, GND/Wikidata links)
  processed_data/ ◄─────────────  3 rdf ──► 4 places ──► 5 publish
```

Entity extraction itself is managed by the separate `entity-extraction` repository. It owns the NLP models and extraction runs. This repository invokes it when requested with `--extract`, consumes its JSON cache and timeline XML, and performs reconciliation and downstream RDF transformations. `entity-extraction` is separate because of its heavy dependencies (GLiNER, PyTorch) and long runs; `lynx_dataset` holds data, not code.

```text
src/lynx/                   the lynx package (installed as the `lynx` command by `uv sync`)
  cli.py                    the lynx command
  paths.py                  the folders below, in one place
  pipeline/                 configuration (project.py) and the stages of `lynx run` (run.py)
  ingest/                   1  spreadsheets (.xlsx, .csv, Google Sheets) -> XML: export, google_drive,
                               source_xml, xslt_runner
  entities/                 2a entity-extraction JSON -> XML integration and person/place lists
  persons/                  2b reconciliation, ids (Unique_IDs), merge, enrich (GND / Wikidata)
  rdf/                      3  the mapping engine (mapper)
  places/                   4  missing places from GeoNames (missing)
config/                     lynx.yaml (project) and datasets/*.yaml (one per dataset)
mappings/                   YAML XML -> CIDOC-CRM mappings
xslt/                       XSLT stylesheets of the export
tests/                      unit tests, one file per area
tools/                      one-time maintenance tools (3M/X3ML migration)
output_data/                default output folder (git-ignored)
```

Each package uses only the ones before it in the workflow; `pipeline/` coordinates them. A package that becomes useful to other projects (for example `persons/`) can then be moved to a library of its own without changes.

## Code layout

See [Repository layout](https://github.com/matteoLorenzini/source-data-transformer/wiki/Code-and-Tests#repository-layout). `lynx.cli` parses the command; `lynx.pipeline.project` reads `config/lynx.yaml` and the dataset files, and `lynx.pipeline.run` runs the stages by calling the functions of the stage packages directly: `lynx.ingest` (`export`: options and orchestration of the export, `google_drive`: downloads and authentication, `source_xml`: worksheet to source XML, `xslt_runner`: stylesheets and exports), `lynx.entities` (`integration`: entity JSON, `tables`: per-domain entity files, `lists`: persons and places of the timeline), `lynx.persons` (`reconciliation`, `ids`, `merge`, `enrich`), `lynx.rdf` (`mapper`: the mapping engine) and `lynx.places` (`missing`, `ids`). `lynx.paths` holds the repository folders.

## Tests

From the repository root:

```bash
uv run python -m unittest discover -s tests
```
