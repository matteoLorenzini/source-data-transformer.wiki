# Persons

Stage 2 of `lynx run person`: one identity per person across the sheet, the texts and the artwork authors.

## Person reconciliation

Persons mentioned in free text are separate from the spreadsheet persons: without reconciliation the timeline mapping gives them `person/by-name/{id}` URIs, so a person who is both a spreadsheet row and a mention in another biography becomes two nodes. `lynx persons reconcile` links each mentioned person to a spreadsheet `Unique_ID` (matched on `Name_Surname`) by adding `unique_id` and `match` attributes; `e21_timeline.yaml` then uses `person/{unique_id}`, the same URI as `e21.yaml`.

Run it on the timeline XML before mapping it:

```bash
uv run lynx persons reconcile --main /path/to/Person.xml --xml /path/to/Person_entities_timeline.xml \
  --reconcile ../lynx_dataset/registries/person_reconciliation.yaml --out /path/to/Person_entities_timeline_reconciled.xml
uv run lynx map --mapping mappings/e21_timeline.yaml --xml /path/to/Person_entities_timeline_reconciled.xml --out person_timeline.ttl
```

Places of the timeline: a `<place id="...">` with a `uri` attribute is mapped to that URI, otherwise to `place/{id}`. `lynx run person` sets `uri` from `place_uris.yaml` of the latest places run (`entities.place_uris` in `person.yaml`), so `e21_timeline.rdf` uses the same E53 places as `e53_with_places.rdf` and there is a single timeline file. Places missing from that table (a new extraction after the places run) keep `place/{id}` and are reported: run `lynx run places person` again.

To reconcile `<name>_entities.xml` within workflow 1, add `--reconcile-persons` (optionally followed by a YAML path) to the `lynx export --entities` command; the file is updated in place.

- `match` is `config` (listed in the reconciliation file), `exact` (normalized name equals exactly one spreadsheet name; case, accents, punctuation and `Surname, Name` order are ignored, and two-token names also match in swapped order), `self` (the row's own subject), `candidate`, or `none`. Only `config`, `exact` and `self` set `unique_id`.
- Candidates (initials such as `G. Rossi`, fuzzy matches above `--fuzzy-threshold`, default 0.88, and names shared by several spreadsheet rows) are never linked automatically. They are written to `<out>_person_candidates.csv`; confirm them by adding the extracted id or name to the `reconcile:` section of `person_reconciliation.yaml` in the registries folder, and list homonyms that must stay separate under `distinct:`.
- The step is deterministic and can be re-run: previous `unique_id` / `match` attributes are replaced.

## Merging the person lists

Persons come from several lists: the spreadsheet rows (`Person.xml`), every person the entity extraction finds in the texts (`persons.xml`, written from the timeline: `<person id="..."><name>`, `subject="true"` for the subject of a biography) and other lists such as the artwork authors written by `xslt/artwork.xsl` (`person.xml`: `<persons><row><Author>`). `lynx persons merge` merges them into one XML, mapped by `mappings/e21_persons.yaml`:

```bash
uv run lynx persons merge --sheet /path/to/Person.xml \
  --persons /path/to/persons.xml --persons /path/to/artwork/person.xml \
  --reconcile ../lynx_dataset/registries/person_reconciliation.yaml --ids ../lynx_dataset/registries/person_ids.yaml --out persons_merged.xml
uv run lynx map --mapping mappings/e21_persons.yaml --xml persons_merged.xml --out persons.rdf
```

- The same person in several lists becomes one `<person>`, matched with the person reconciliation rules above (the `reconcile:` and `distinct:` sections apply; initials and similar names only go to `<out>_person_candidates.csv`). Names that match no spreadsheet row are merged with each other when their normalized names are equal.
- Every person gets a `<unique_id>` and the URI `person/{Unique_ID}`: the spreadsheet Unique_ID, or, for persons that are not in the spreadsheet, a random id (`<unique_id assigned="true">`) generated the first time the person is seen and stored in the id registry `person_ids.yaml` in the registries folder (`--ids`), keyed by the normalized name. Later runs reuse it, so the URIs do not change: commit the registry with the data. `lynx persons reconcile --ids` gives the timeline participants the same ids, so `e21_persons.yaml` and `e21_timeline.yaml` describe the same nodes. When a person is later added to the spreadsheet, its sheet Unique_ID is used instead. Without `--ids` the persons outside the spreadsheet keep `person/by-name/{id}`.
- Each field keeps the value of the first list that has it (spreadsheet, then the `--persons` files in order) and records it in `@source`; differing values go to `<out>_conflicts.csv`. Every input is listed as a `<source type="sheet|text|artwork|list" file="..." ref="..."/>`.
- `e21_persons.yaml` maps the person, identifier, appellations, birth and death (date and place, when either is known), biography and contribution (`E73`), role and occupations (`type/occupation/{id}`, as in the timeline). It gives the spreadsheet persons the same URIs as `e21.yaml`, which it replaces in the person pipeline.

In `lynx run person` the merge runs on each exported sheet with the persons of the texts, then the `persons.lists` of `person.yaml` (a file, globs allowed, or `{dataset: artwork, file: person.xml}`: the sources of that dataset are exported into the person run and the file written by its stylesheet is read, so the artwork authors always match the artwork workbook), and the `person_ids.yaml` registry (the timeline reconciliation uses it too); mappings read the result with the input `persons`.

The person run also writes `2_persons/<sheet>/person_uris.yaml` (module `lynx.persons.uris`): the Unique_ID of every person by normalized name and name variant (names shared by two persons are left out). A dataset with `person_links` (`artwork.yaml`: `file` = that table of the latest person run, `elements: [Autore]`) copies its main XML into `2_persons/` with `unique_id` set on those elements, and `e22.yaml` maps a linked `<Autore>` to `person/{Unique_ID}`, the same IRI as `e21_persons.yaml` (unlinked authors stay `actor/{name}` and are reported). `person` therefore runs before `artwork` in `lynx.yaml`.

## Filling missing person data from the GND and Wikidata

`lynx persons enrich` looks up the merged persons in the GND (lobid-gnd API) and in Wikidata and fills their empty fields: birth and death dates and places, name variants and occupations. It never replaces a value: different values go to `<out>_conflicts.csv`.

```bash
uv run lynx persons enrich --xml persons_merged.xml --out persons_enriched.xml \
  --authorities ../lynx_dataset/registries/person_authorities.yaml --cache authority_cache.json
```

- A person is looked up by name; a record is accepted automatically only when it is the single one with the same name (preferred name or a variant) and compatible life years. GND undifferentiated names are ignored. The GND record leads to its Wikidata item (sameAs) and a Wikidata item to its GND record (P227), so a match in one resolves homonyms in the other. Every other candidate goes to `<out>_authority_candidates.csv`.
- Accepted ids are stored in `person_authorities.yaml` in the registries folder, keyed by Unique_ID (`'1000': {gnd: '...', wikidata: 'Q...'}`): later runs use them without searching. To review: open `<out>_authority_candidates.csv` (`uri` is the person's Unique_ID, `candidate_id` the GND id or Wikidata QID, with name, years, description and the reason it was not accepted; check it at `https://d-nb.info/gnd/<id>` or `https://www.wikidata.org/wiki/<QID>`), then write the right id in the registry, e.g. `'88156b803a97': {gnd: '118579061'}`, and run again: the other source follows through the links, and the candidates of that person disappear. Correct a wrong automatic match the same way, write `{wikidata: none}` to exclude one source, or `'<Unique_ID>': none` to never enrich a person. Commit the file with the data.
- Filled values have `source="wikidata"` or `source="gnd"`; places also keep their ids (`wikidata="Q..."`, `gnd="..."`). Wikidata labels follow `--languages` (default `it,en,de`, occupations in English first, as the extracted ones); GND labels are German, so Wikidata is used first. Each accepted id is written as `<authority type="gnd|wikidata" id="..."/>`, which `e21_persons.yaml` maps to an `E42_Identifier` and `owl:sameAs`; places with ids also get `owl:sameAs`.
- HTTP answers are cached (`--cache`, saved every 20 answers too); `--offline` makes no requests and uses only the registry and the cache. Requests to the same host are spaced (Wikidata 1 s, lobid 0.3 s); on HTTP 429 or 5xx the step waits as the server asks (`Retry-After`) or 5, 10, 20, 40, 80 s, then skips the request with a warning. Failed requests are not cached: run again to retry only those. The User-Agent carries a contact, as the Wikimedia policy asks: `--contact` (or `wikidata_contact` in `lynx.yaml`, or `$PERSON_ENRICH_CONTACT`), by default this repository's URL.

In `lynx run person` the step runs after the merge when `persons.enrich` is set in `person.yaml` (`[gnd, wikidata]`); the registry is `person_authorities.yaml` in the registries folder, the cache is `<output_dir>/person/cache/authorities.json`, and `lynx run person --offline` skips the network.
