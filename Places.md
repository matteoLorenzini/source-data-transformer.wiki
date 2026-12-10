# Places

Stage 4 of `lynx run`: one E53 place per real place, with stable URIs and GeoNames coordinates.

Places are built in two steps. First map the places and sites XML to CIDOC-CRM with `e53.yaml`, then add the places from the source XML that the RDF does not yet contain. For each missing place, `lynx places` adds English and Italian appellations (translated with `Helsinki-NLP/opus-mt-en-it`) and coordinates from a local GeoNames dump, written as `POINT(lon lat)`.

1. Map the places and sites to RDF/XML (the same format as the 3M output):

```bash
uv run lynx map --mapping mappings/e53.yaml --xml /path/to/places_and_sites.xml \
  --format xml --out /path/to/E53_new.rdf
```

2. Download the GeoNames dump once and keep it outside the repository. `allCountries.zip` is about 400 MB and unzips to a 1.8 GB `allCountries.txt`:

```bash
mkdir -p ~/.cache/geonames && cd ~/.cache/geonames
curl -O https://download.geonames.org/export/dump/allCountries.zip
unzip allCountries.zip
```

3. Make sure the translation dependencies are installed. `transformers`, `torch` and `sentencepiece` are declared in `pyproject.toml`, so `uv sync` (see [Installation](https://github.com/matteoLorenzini/source-data-transformer/wiki/Installation#dependencies)) installs them. The first run downloads the translation model (cached in `~/.cache/huggingface`).

4. Add the missing places:

```bash
uv run lynx places \
  --rdf /path/to/e53.rdf \
  --places /path/to/places.xml \
  --geonames ~/.cache/geonames/allCountries.txt \
  --reconcile ../lynx_dataset/registries/place_reconciliation.yaml \
  --ids ../lynx_dataset/registries/place_ids.yaml \
  --out /path/to/e53_with_places.rdf --uris-out /path/to/place_uris.yaml
```

The input RDF is not modified; the result is written to `--out`. Add `-v` for detailed logging.

- `--uris-out` writes the URI of every source place (`place id: URI`): the person timeline takes its place URIs from it (see Person reconciliation), so the timeline needs no second, normalized file.
- `--geonames` is optional: without it the added places get no coordinates (a warning says so).
- `--timeline /path/to/timeline.rdf --timeline-out /path/to/timeline_normalized.rdf` still rewrites the place IRIs of an existing timeline RDF (for a timeline mapped without `place_uris.yaml`). Both options are required together.
- `--reconcile` points to `place_reconciliation.yaml` in the registries folder. Its `reconcile:` section maps a source place id to an existing entity URI, so that place adds its missing names to that entity instead of creating a new one (for example, `tiberius-s-villa-in-sperlonga` → `site/1`). Places that are not listed are also matched by their English or Italian label against existing labels.
- Its `geonames:` section pins a source place to a GeoNames id when the name is ambiguous (for example, `italy` → `3175395` and `marburg` → `2873759`). Add an entry there when a place resolves to the wrong location.
- New places get `place/N`, continuing after the highest number. With `--ids` the URI is stored in `place_ids.yaml` under the source place id and reused on later runs, so a place keeps its URI when places are added before it in the texts; commit the registry with the data.
- In `lynx run places` the places are those of the entity timeline of the dataset `texts` in `places.yaml` (`person`) and the values of the fields of `places.names` (`dataset` exported into the run, its main XML or `file`; or a `path`, globs allowed, `optional`), written once each to `4_places/<unit>/places.xml` (or `places_xml` in `places.yaml`). A field value is keyed in `place_uris.yaml` by `place_key` (`"Graz (Austria)"` → `graz-austria`) and resolved by its name without the parenthesis; `lang: it` names keep their Italian label, get the GeoNames name as English label and prefer places in Italy. A place matching a place added earlier in the same run, by label or GeoNames id, gets the same URI (also recorded in `place_ids.yaml`). The registries are those of `lynx.yaml`. `places` runs before `person` in `lynx.yaml`.
- `lynx run person` sets `uri` on the timeline places and on `birth_place` / `death_place` of the persons from that table; `e21_timeline.yaml` and `e21_persons.yaml` map them to the E53 URI without adding labels.
- The script is idempotent: running it again on its own output adds nothing new.
- `--translation-model` selects another Hugging Face translation model.

Tests for this step: `uv run python -m unittest discover -s tests`.
