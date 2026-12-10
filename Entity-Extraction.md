# Entity extraction (optional)

How the output of the separate entity-extraction project enters the pipeline.

Free-text entity extraction is managed by the separate [entity-extraction project](https://github.com/matteoLorenzini/entity-extraction); this repository does not implement or install the NLP extraction models. It invokes the external project, then reads the resulting cache and timeline XML. `lynx run person --extract` runs extraction on the source spreadsheet (a CSV source is first copied into a one-sheet workbook of the run, `1_xml/<name>/<name>_for_extraction.xlsx`) and updates the two files of `entities` in `person.yaml`: the JSON cache (`Person_entities.json`, one entry per text cell, so later runs only extract new or changed cells) and the timeline XML (`Person_entities_timeline.xml`). Without `--extract` both files are only read.

The external project therefore owns:

- running GLiNER/PyTorch extraction;
- the extraction prompt and model configuration;
- the JSON cache and timeline XML contract.

This repository owns:

- invoking the external project with `--extract`;
- attaching cached entities to exported XML;
- grouping entities into tables;
- deriving person/place lists;
- reconciliation, URI assignment, and RDF mapping.

Run the two projects by hand, with the same workbook and headers for both steps:

```bash
# In entity-extraction:
uv run python extract_entities.py --file /path/to/Person.xlsx --fields Biography Role Contribution \
  --output ../lynx_dataset/raw_data/Sperlonga_Project/xml/Person/Person_entities.json \
  --xml-output ../lynx_dataset/raw_data/Sperlonga_Project/xml/Person/Person_entities_timeline.xml

# In source-data-transformer:
uv run lynx export --file /path/to/Person.xlsx --stylesheet-map xslt/person.xsl \
  --entities ../lynx_dataset/raw_data/Sperlonga_Project/xml/Person/Person_entities.json
```

From the timeline, `lynx run` lists in each run the persons and the places found in the texts, once each (module `lynx.entities.lists`): `2_persons/<sheet>/persons.xml` is an input of the person merge, `4_places/<unit>/places.xml` the input of the places step, so both always match the extraction. The README of entity-extraction describes installation, options, the JSON contract, and the timeline XML. The timeline is mapped in [Workflow 3](https://github.com/matteoLorenzini/source-data-transformer/wiki/RDF-Mapping) with `e21_timeline.yaml`.
- With `--entities`, `<name>.xml` keeps only the spreadsheet fields and the entities are written to `<name>_entities.xml`, grouped by spreadsheet row: each `<row index="...">` holds the row's `<Unique_ID>` followed by `<Persons>` (other people mentioned), `<Places>`, `<Organizations>`, `<Roles>`, `<Events>`, and `<Works>`; empty groups are skipped. Each `<Person>`, `<Place>`, `<Organization>` and `<Work>` has a `<Relation>` (for example `teacher`, `place of study`, `employer`, or `author`) when the text states how it relates to the row's subject. Records have an `id` such as `place-sperlonga` (the same place gets the same id in every row) or `role-3` (numbered across the file). Places and organizations appear once per row with all their `<Source>` mentions (the verbatim sentence, its `row`, and its `field`) and list the roles and events that refer to them (`<Role ref="role-4">` with its `<Title>`, `<From>`, and `<To>`). Roles and events have a `<Title>` or `<Label>`, optional `<From>` / `<To>`, and `<Organization ref="..."/>` / `<Place ref="..."/>` references; events also have a `<Person ref="..."/>` for each other person involved, and those persons list the event back (`<Event ref="event-1">`). Identical roles found in several columns of a row are merged into one record with several sources. This is the input for the later RDF step. The CSV export is unchanged.
