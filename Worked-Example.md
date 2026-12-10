# Worked example: one artwork from the sheet to the graph

This page follows a single record through the whole pipeline: the painting **d29** of the Ansaldi collection, *Paesaggio con carretto e asino* by Giovanni Fattori. Every snippet below was produced by `lynx run person artwork` on the data in [lynx_dataset](https://github.com/matteoLorenzini/lynx_dataset); only the parts relevant to d29 are shown.

```mermaid
flowchart LR
    A["artwork.xlsx<br/>one row per artwork"] --> B["1_xml<br/>Foglio1.xml + person.xml"]
    B --> C["person run<br/>one Unique_ID per author"]
    C --> D["2_prepared<br/>author id, dating begin/end"]
    B --> D
    D --> E["3_rdf<br/>e22.rdf"]
    C --> F["3_rdf<br/>e21_persons.rdf"]
    E --> G["ResearchSpace"]
    F --> G
```

## 1. The source row

The record starts as a row of `raw_data/artwork_ansaldi/csv/artwork.xlsx`, written by the people who catalogue the collection:

| Column | Value |
|---|---|
| N. inv | `d29` |
| Autore | `Giovanni Fattori (Livorno 1825 – Firenze 1908)` |
| Soggetto | `Paesaggio con carretto e asino` |
| Tecnica | `Olio su tavola` |
| Cronologia | `Terzo quarto del XIX secolo` |
| Misure hxl | `8 x 23 cm` |
| Misure con cornice | `21 x 35,5 cm` |
| Fotografia opera | `#VALUE!` |

The cell values mix several kinds of information: a name and a life span in one cell, a dating in words, two measures and a unit in one string, a decimal comma, an Excel error. None of this can go into the graph as it is.

## 2. Export to XML (stage 1)

`xslt/artwork.xsl` turns the row into XML and starts the normalization. The measures are split into height, length and unit; the author's life span is moved out of `Autore` into a separate list of persons.

`1_xml/artwork/Foglio1.xml`:

```xml
<row index="2">
  <N._inv>d29</N._inv>
  <Fotografia_opera>#VALUE!</Fotografia_opera>
  <Autore>Giovanni Fattori</Autore>
  <Soggetto>Paesaggio con carretto e asino</Soggetto>
  <Tecnica>Olio su tavola</Tecnica>
  <Cronologia>Terzo quarto del XIX secolo</Cronologia>
  <Misure_hxl><h>8</h><l>23</l><unit>cm</unit></Misure_hxl>
  <Misure_con_cornice><h>21</h><l>35,5</l><unit>cm</unit></Misure_con_cornice>
  ...
</row>
```

`1_xml/artwork/person.xml`, one row per distinct author:

```xml
<row>
  <Author>Giovanni Fattori</Author>
  <Birth_place>Livorno</Birth_place>
  <Birth_date>1825</Birth_date>
  <Death_place>Firenze</Death_place>
  <Death_date>1908</Death_date>
</row>
```

## 3. One identity for the author (stage 2, person run)

Fattori is not a row of the Sperlonga person sheet, but he must still be a person in the graph, with the same URI wherever he appears. The `person` run reads the artwork authors (`persons.lists` in `person.yaml`), merges them with the other person lists and gives every person a `Unique_ID`.

Since Fattori is not in the sheet, his id is generated the first time he is seen and stored in the registry, so it never changes in later runs:

```yaml
# lynx_dataset/registries/person_ids.yaml
giovanni-fattori: 'b6fba18eeb63'
```

The merged record keeps track of where each value came from:

```xml
<person uri="b6fba18eeb63" match="artwork">
  <unique_id assigned="true">b6fba18eeb63</unique_id>
  <name>Giovanni Fattori</name>
  <birth_place source="artwork">Livorno</birth_place>
  <birth_date source="artwork">1825</birth_date>
  <death_place source="artwork">Firenze</death_place>
  <death_date source="artwork">1908</death_date>
  <source type="artwork" file="person.xml" ref="1" />
</person>
```

The authority registry already links this id to the GND and Wikidata, so when the run has network access (no `--offline`) the person also gets those identifiers and `owl:sameAs` links:

```yaml
# lynx_dataset/registries/person_authorities.yaml
'b6fba18eeb63': {gnd: '118686208', wikidata: 'Q710089'}
```

The run writes `2_persons/Person/person_uris.yaml`, the table that other datasets use to find a person's id by name.

## 4. Preparing the artwork (stage 2, artwork run)

Before mapping, the artwork run writes a prepared copy of the XML in `2_prepared/Foglio1/Foglio1.xml`. Two attributes are added to the d29 row:

```xml
<Autore unique_id="b6fba18eeb63">Giovanni Fattori</Autore>
<Cronologia begin="1850-01-01" end="1875-12-31">Terzo quarto del XIX secolo</Cronologia>
```

- `unique_id` comes from `person_uris.yaml` (`person_links` in `artwork.yaml`): the author is now the same entity as the person of step 3.
- `begin` / `end` come from the Italian dating parser (`lynx.ingest.dates`): "Terzo quarto del XIX secolo" becomes a machine-readable interval.

The image step looks for files whose name starts with `d29`. None were found in this run, so the report lists d29 among the records without images, and the `#VALUE!` in `Fotografia opera` is ignored.

## 5. Mapping to CIDOC-CRM (stage 3)

`mappings/e22.yaml` turns the prepared row into RDF. An excerpt of `3_rdf/Foglio1/e22.rdf`, in Turtle for readability:

```turtle
@base <http://www.lynx.com/resource/> .
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<artwork/d29> a crm:E22_Human-Made_Object ;
    crm:P1_is_identified_by <artwork/d29/identifier/d29>, <artwork/d29/title> ;
    crm:P108i_was_produced_by <artwork/d29/production> ;
    crm:P39i_was_measured_by <artwork/d29/measurement> ;
    crm:P53_has_former_or_current_location <location/Lato%20finestra> .

<artwork/d29/title> a crm:E33_E41_Linguistic_Appellation ;
    skos:prefLabel "Paesaggio con carretto e asino" .

<artwork/d29/production> a crm:E12_Production ;
    crm:P14_carried_out_by <person/b6fba18eeb63> ;
    crm:P32_used_general_technique <technique/Olio%20su%20tavola> ;
    crm:P10_falls_within <period/Terzo%20quarto%20del%20XIX%20secolo> .

<period/Terzo%20quarto%20del%20XIX%20secolo/time-span> a crm:E52_Time-Span ;
    crm:P82a_begin_of_the_begin "1850-01-01"^^xsd:date ;
    crm:P82b_end_of_the_end "1875-12-31"^^xsd:date .

<artwork/d29/dimension/length-with-frame> a crm:E54_Dimension ;
    crm:P90_has_value 35.5 ;
    crm:P91_has_unit <unit/cm> .
```

What changed along the way:

- the author is a link to `person/b6fba18eeb63`, not a string;
- the dating has a time-span that can be searched and placed on a timeline;
- `35,5` is the number `35.5`, with its unit;
- the `#VALUE!` placeholder produced no triple.

The person run maps the author with `mappings/e21_persons.yaml` to the same URI, in `3_rdf/Person/e21_persons.rdf`:

```turtle
@base <http://www.lynx.com/resource/> .
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<person/b6fba18eeb63> a crm:E21_Person ;
    rdfs:label "Giovanni Fattori" ;
    crm:P98i_was_born <person/b6fba18eeb63/birth-event> ;
    crm:P100i_died_in <person/b6fba18eeb63/death-event> .

<person/b6fba18eeb63/birth-event> a crm:E67_Birth ;
    crm:P4_has_time-span <person/b6fba18eeb63/1825> ;
    crm:P7_took_place_at <place/Livorno> .
```

This example was run without the `places` stage, so Livorno is a plain `place/Livorno`. In a full run (`lynx run --all`) the birth and death places point to the E53 places produced by the `places` run, so Livorno is the same place for every person and record that mentions it.

## 6. In ResearchSpace

Once `e22.rdf` and `e21_persons.rdf` are loaded, the two files meet on `person/b6fba18eeb63`. The artwork page can show its author as a link, and the author's page can list his life events and, through the inverse of `P14_carried_out_by`, every artwork he produced in any loaded dataset. What is shown depends on the fields and templates configured in ResearchSpace.

## 7. What a reviewer checks

The run's `report.md` summarizes what happened to the record and what needs attention:

```text
- Person ids [Foglio1]: 2 Autore linked to person/{Unique_ID}
- Dates [Foglio1]: 2 converted to begin / end
- Images [Foglio1]: 0 files for 0 records
- RDF [Foglio1] e22.rdf: 163 triples

## Warnings
- 2 records without images (d29, b48)
```

Here the reviewer would add the photographs of d29 to the image folder and run again. An author that could not be linked, a dating the parser did not recognise or a doubtful GND match would also appear here, and are corrected in the source sheet or the registries, never in the RDF.

## Read next

- [Spreadsheet export](https://github.com/matteoLorenzini/source-data-transformer/wiki/Spreadsheet-Export), [Persons](https://github.com/matteoLorenzini/source-data-transformer/wiki/Persons) and [XML to CIDOC-CRM RDF](https://github.com/matteoLorenzini/source-data-transformer/wiki/RDF-Mapping) describe each stage in detail.
- [Configuration and registries](https://github.com/matteoLorenzini/source-data-transformer/wiki/Configuration-and-Registries) explains the registries used in steps 3 and 4.
