# Installation

How to install the pipeline, its dependencies, and the access to private Google Sheets.

## Before running

Install [uv](https://docs.astral.sh/uv/) and Python 3.12 or newer, then clone and install this repository:

```bash
git clone https://github.com/matteoLorenzini/source-data-transformer.git
cd source-data-transformer
uv sync
```

By default, [config/lynx.yaml](https://github.com/matteoLorenzini/source-data-transformer/blob/main/config/lynx.yaml) expects `lynx_dataset` next to this repository. Supply the configured source data and registries, or use [local configuration](https://github.com/matteoLorenzini/source-data-transformer/wiki/Configuration-and-Registries#local-configuration) to choose your own paths and dataset files. For `--extract`, also install the separate [entity-extraction project](https://github.com/matteoLorenzini/entity-extraction) and set `paths.entity_extraction`. Private Google Sheets need credentials; the places stage can use a local GeoNames dump for coordinates.

## Dependencies

The project is managed with [uv](https://docs.astral.sh/uv/) and Python 3.12 (see `.python-version`). From the repository root, create the environment and install the locked dependencies from `pyproject.toml` and `uv.lock`:

```bash
uv sync
```

`uv sync` also installs the `lynx` command into the environment: run it with `uv run lynx ...` (or `PYTHONPATH=src python -m lynx ...`).

Entity extraction has separate dependencies and setup; see the [entity-extraction project](https://github.com/matteoLorenzini/entity-extraction). It is normally kept as a sibling checkout next to this repository, for example `../entity-extraction`, and must contain `extract_entities.py`. The default `paths.entity_extraction` in `config/lynx.yaml` points to that location. `uv sync` in this repository does not install or run the entity-extraction environment.
## Authentication options

For private Google Sheets, the script supports:

- OAuth access token;
- service account JSON key;
- environment variable GOOGLE_ACCESS_TOKEN.

For public Google Sheets, no authentication argument is required.
