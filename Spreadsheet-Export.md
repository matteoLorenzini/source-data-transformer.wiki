# Spreadsheet export

Stage 1 of `lynx run`: from Google Sheets, `.xlsx` or `.csv` to normalized XML.

Run from the repository root. Use `uv run lynx export --help` for all options.

Download a Google Sheet by share URL or file id:

```bash
uv run lynx export --url <GOOGLE_SHEETS_SHARE_URL>
uv run lynx export --file-id <GOOGLE_DRIVE_FILE_ID>
```

Process a downloaded `.xlsx` workbook without Google credentials or a network request:

```bash
uv run lynx export --file /path/to/US_Digitale_Rilevamento.xlsx --sheet-name US_data_SAS1 --output-dir /path/to/output --base-name Schede-Catalogo --stylesheet-map xslt/schede_us.xsl
```

Use `--file /path/to/data.csv` to process a local UTF-8 CSV through the same stylesheet exports.

Worksheet exports, including the sample XML and sample relations XML, are written under `<output-dir>/<base-name>/`. Omit `--sheet-name` to export every worksheet in the workbook.

## Stylesheet selection

For the US workbook, pass its stylesheet directly:

```bash
uv run lynx export --url <US_GOOGLE_SHEETS_SHARE_URL> --stylesheet-map xslt/schede_us.xsl
```

For automatic stylesheet selection by Google Drive file ID, save a JSON mapping such as `stylesheet-map.json`:

```json
{
	"CATALOG_FILE_ID": "xslt/default.xsl",
	"US_FILE_ID": "xslt/schede_us.xsl"
}
```

For the artwork inventory workbook, select `xslt/artwork.xsl`:

```bash
uv run lynx export --file /path/to/Artwork.xlsx --stylesheet-map xslt/artwork.xsl
```

The artwork stylesheet preserves the source columns as XML elements, skips wholly empty rows, and splits values in `Misure hxl` and `Misure con cornice` such as `8 x 23 cm` into `h`, `l`, and `unit` child elements. Values in those columns that do not contain a dimension separator are retained as text. It also writes a `person.xml` next to the main XML with one `<row>` per distinct `Autore`: the name before the parenthesis becomes `<Author>`, and a life span such as `(Livorno 1825 – Firenze 1908)` is split into `<Birth_place>`, `<Birth_date>`, `<Death_place>`, and `<Death_date>`. A segment holding only a year (for example `(Roma 1860 – 1932)`) leaves the place empty, and the `Autore` element of the main XML keeps only the author name. A stylesheet opts into this export by producing a `<persons>` root for the `persons` output mode.

In `lynx run artwork` a prepare step writes a copy of the main XML to `2_prepared/<sheet>/` before mapping it: `<Autore>` gets the person Unique_ID (`person_links`), `<Cronologia>` gets `begin` / `end` from the Italian dating (`dates`, module `lynx.ingest.dates`: "Terzo quarto del XIX secolo" → 1850-01-01 / 1875-12-31; unrecognized datings are reported), and each row gets one `<Immagine>` per file of the image folder whose name starts with `N._inv` (`images`, module `lynx.ingest.images`). `e22.yaml` maps them as `E52_Time-Span` P82a / P82b (`xsd:date`) and as `E36_Visual_Item` with `pico:preview` → `rs:EX_File` → `rs:PX_has_file_name` (as in `e18_immagini.rdf`; the files must be in the digilib image folder with the same names). Measurement values are `xsd:decimal` (`35,5` → `35.5`).

Paths in the JSON file are relative to the mapping file. The US stylesheet requires a `Unique_ID` column and resolves relation references against `US_ID`. Main XML fields follow the workbook column order; `Tipologia`, `excavation-event`, and `periodizzazione` group their corresponding fields at the position of the first source column in each group. Main and relation XML keep bare `Unique_ID` and `US_ID` values; relation references also use bare IDs. It removes trailing `.0` from integer-valued fields such as `Anno`, groups the category flags under `Tipologia`, splits the four multi-value fields, and processes relation columns by header name. Relation XML includes each source row and relation column; values in a relation column are emitted as nested `<value>` elements, split on commas, semicolons, or line breaks. Repeated relation headers are processed independently, and relation references are retained even if their target row is not in the workbook. Empty relation fields in the sample relations XML receive a `<value>0000</value>` placeholder; the full relations XML leaves them empty. Empty fields in the main XML and CSV exports are populated with `TEST`; the four dating fields are grouped under `periodizzazione`. Without `--stylesheet-map`, the script uses [xslt/default.xsl](https://github.com/matteoLorenzini/source-data-transformer/blob/main/xslt/default.xsl).

The stylesheet input is raw source XML. A custom stylesheet accepts `output_mode` values `csv`, `main`, and `relations` to produce the corresponding exports. Relation XML uses `*_Project_ID` elements and target `Project_ID` values for catalog relations, and `*_US_ID` elements and target `US_ID` values for US relations. Empty relation identifiers remain empty. Install `lxml` with the other dependencies to enable XSLT processing.
