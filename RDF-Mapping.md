# XML to CIDOC-CRM RDF

Stage 3 of `lynx run`: YAML mapping files turn the XML exports into CIDOC-CRM RDF.

The XML to CIDOC-CRM step runs in Python (`rdflib`) from YAML mapping files, replacing the 3M/X3ML tool and its generator policy. A mapping file bundles the namespaces, the URI generators (the former generator policy), and the rules (the former X3ML). The mappings migrated from 3M are in `mappings/`: `e18.yaml` (catalog objects), `e21.yaml` (persons), `e53.yaml` (places and sites), `a8_a2.yaml` (stratigraphic units), and the `*_relations.yaml` files for the relation exports. `e22.yaml` maps the artwork export of `xslt/artwork.xsl` to `crm:E22_Human-Made_Object` records following the artwork reference template paths (identifiers with types, title as `E33_E41`, production with creator/technique/period, `E16` measurements with typed `E54` dimensions, locations, and `E33` descriptions for inscriptions, exhibitions, inventories, conservation, and bibliography); text values are kept as `rdfs:label`, and empty fields and `#VALUE!` placeholders are skipped. The key `source` (`main`, `relations`, or `entities`) selects which export a mapping reads. The header of `src/lynx/rdf/mapper.py` documents the format.

Run a mapping as a pipeline step; the RDF is written next to the XML as `<export>_<mapping>.ttl`:

```powershell
uv run lynx export --file \path\to\Person.xlsx --stylesheet-map xslt\person.xsl --rdf-mapping mappings\e21.yaml
```

`--rdf-mapping` can be repeated, and `--rdf-format` selects `turtle` (default), `xml` (also `rdf` or `rdfxml`: nested RDF/XML with typed nodes and all mapping namespaces declared, written as `.rdf`, like the 3M output), `nt`, `nquads`, or `trig`. To transform an existing XML file on its own:

```powershell
uv run lynx map --mapping mappings\e53.yaml --xml places_and_sites.xml --out places.ttl
```

- URIs follow the generator patterns; arguments are trimmed and percent-encoded (a space becomes `%20`, `/` is kept). `uuid` generators give deterministic `urn:uuid:` URIs (derived from the source file name and node position), so re-running gives the same URIs. `uri_or_uuid` keeps an absolute URI as is and otherwise derives a `urn:uuid:` from the text.
- Labels: `label` writes `rdfs:label` (3M `Literal` label generator) and `pref_label` writes `skos:prefLabel` (3M `prefLabel`).
- Typed literals: a literal entity (`types: [rdfs:Literal]`) can set `datatype` (`xsd:decimal`, `xsd:integer`, `xsd:date`, `xsd:gYear`, ...). Numbers accept a decimal comma (`35,5` → `"35.5"^^xsd:decimal`); dates must already be ISO. A value that does not fit stays a plain literal and is logged.
- An entity (and the link that needs it) is skipped when one of its generator arguments is empty.
- `tools/x3ml_to_yaml.py <mapping.x3ml> <generator-policy.xml> <out.yaml> [--source relations]` migrates further 3M mappings. Review the result: the engine rejects unknown generators and namespace prefixes when loading.
- Tests: `uv run python -m unittest discover -s tests` checks the engine (conditions, intermediate entities, deterministic UUIDs, validation) and that every mapping in `mappings/` loads.
