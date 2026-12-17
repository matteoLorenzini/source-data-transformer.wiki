# Source data transformer

source-data-transformer turns the cultural heritage spreadsheets of the Lynx Research Unit (IMT School for Advanced Studies Lucca) into a linked CIDOC-CRM knowledge graph for ResearchSpace. The navigation on the right lists every page.

## Understand

1. **[Problem and methodology](https://github.com/matteoLorenzini/source-data-transformer/wiki/Problem-and-Methodology)** explains the data harmonization problem, the approach, and the role of reconciliation and human review.
2. **[Purpose of the pipeline](https://github.com/matteoLorenzini/source-data-transformer/wiki/Purpose-of-the-Pipeline)** explains why the pipeline exists, what it delivers, which datasets it covers, and where it fits between the data repository and ResearchSpace.
3. **[Worked example](https://github.com/matteoLorenzini/source-data-transformer/wiki/Worked-Example)** follows one artwork from its spreadsheet row to the RDF graph. Start here to see the whole process at once.

## Use

- **[Installation](https://github.com/matteoLorenzini/source-data-transformer/wiki/Installation)**: requirements, setup, and access to private Google Sheets.
- **[Running the pipeline](https://github.com/matteoLorenzini/source-data-transformer/wiki/Running-the-Pipeline)**: everyday work with `lynx aggiorna`, `lynx stato` and `lynx pubblica`, the stages, and the results of a run.
- **[Configuration and registries](https://github.com/matteoLorenzini/source-data-transformer/wiki/Configuration-and-Registries)**: where raw data, results and sources are set, project and dataset settings, and the files that keep identities stable.
- **[Excavation data](https://github.com/matteoLorenzini/source-data-transformer/wiki/Excavation-Data)**: the Excel of the Schede US, the Harris Matrix, the excavation documentation.
- Stages in detail: [Spreadsheet export](https://github.com/matteoLorenzini/source-data-transformer/wiki/Spreadsheet-Export), [Entity extraction](https://github.com/matteoLorenzini/source-data-transformer/wiki/Entity-Extraction), [Persons](https://github.com/matteoLorenzini/source-data-transformer/wiki/Persons), [XML to CIDOC-CRM RDF](https://github.com/matteoLorenzini/source-data-transformer/wiki/RDF-Mapping), [Places](https://github.com/matteoLorenzini/source-data-transformer/wiki/Places).

## Develop

- **[Code and tests](https://github.com/matteoLorenzini/source-data-transformer/wiki/Code-and-Tests)**: repository and package layout, tests.

For a step-by-step guide, see the [tutorial](https://github.com/matteoLorenzini/source-data-transformer/blob/main/docs/tutorial.md).
