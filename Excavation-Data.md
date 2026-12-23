# Excavation data

The excavation records (Schede US) of the `stratigraphic_unit` dataset have three steps of their own, all run by `lynx aggiorna` when their inputs change: the Excel of the records becomes the CSV of the dataset, the Harris Matrix is built from the sequence relations, and the excavation documentation (photos, records, diaries) becomes web images, documents and RDF. The settings are in [stratigraphic_unit.yaml](https://github.com/matteoLorenzini/source-data-transformer/blob/main/config/datasets/stratigraphic_unit.yaml) ([Configuration](https://github.com/matteoLorenzini/source-data-transformer/wiki/Configuration-and-Registries)).

## The Excel of the Schede US (`workbook:`)

The records are kept in one Excel file with one sheet per trench (`US_data_SAS1`, `US_data_SAS3`, ...). When it changes, `lynx aggiorna` writes one `US_data_<trench>.csv` per sheet next to the CSV of `sources` (`lynx us-workbook` by hand):

- `Unique_ID` first: kept for the US already in the CSV files, the next free numbers for new ones;
- date cells that Excel read as month/day are written back as day/month;
- "X" in *Naturale / Artificiale / Positiva / Negativa* becomes the word, as in the CSV;
- the lists of US of the relations are tidied ("1090. 1077" -> "1090, 1077", "- 1058" -> "-1058");
- sheets whose name does not start with `US_` (e.g. `Valori_predefiniti`) are skipped.

The RDF has one file per trench and mapping, named after the trench: `a8_a2_SAS3.rdf`, `a8_a2_relations_SAS3.rdf`. Every US is named "US <number>" (primary appellation). The places of a US (area, saggio, ambiente, posizione, settore, quadrato) are places of its excavation (`P7_took_place_at`), inside the site (`P89_falls_within`).

## Harris Matrix (`after: matrix: true`, `lynx matrix`)

One Matrix per trench of each site, from the relations *posteriore a / anteriore a* of the records: transitive reduction, cycles reported as conflicts, phase bands, orthogonal lines. `matrix.rdf` holds the positions read by the page `lynx:matrix-scavo` of ResearchSpace, the sequence of every US (the US up to three relations above and below it, laid out on its own for the US page), and for every trench the set of its US, opened as a knowledge map by Thinking Frames. Relations between trenches are only listed in the report.

## Excavation documentation (`after: documentation:`, `lynx documentation`)

```yaml
after:
  documentation:
    folders: [~/Scavo/Documentazione_SDMZ_2026, "~/Scavo/Documentazione_SDMZ_2026 (1)"]
    site: site/2
```

Every file of the folders is linked to its US by its path: the US folder of a photograph (`Foto UUSS/1041/`, `1081-1082/`), the name of the diary photographs (`3008_25_09_2026.jpg`, which gives the date) and of the records (`Scheda_US_1041.pdf`); the finds `Materiali/RPT/<n>/` go to the US whose *Riferimenti materiali* list `RPT <n>`. What has no US goes to the site. Copies of the folder are merged; RAW files, `.hmcx`, `.xlsx` and a `.docx` with its PDF are skipped.

The output, in `<output_dir>/documentation/latest/`: `immagini/` (reduced JPEG copies for digilib), `documenti/` (PDF/DOCX), `documentazione.rdf` (E36 images, also `rs:EX_Digital_Image` for the thumbnails, with the US photo as `rs:PX_has_main_representation`; E31 documents), `manifest.csv` and `report.md`. `lynx pubblica` gives the `rsync` commands that copy images and documents to the server.

## WebGIS layers (`after: gis:`, `lynx gis`)

The WebGIS of the excavation (ResearchSpace page *WebGIS dello scavo*, app `assets/webgis` of lynx-app) shows the US
of a site with the trenches, the US polygons, the points and the orthophotos. The layers are listed once in
`config/datasets/stratigraphic_unit.yaml` (a commented example is there):

```yaml
after:
  gis:
    site: site/2
    crs: EPSG:3004                 # Monte Mario / Italy zone 2 (also 3003, 32632, 32633, 25833, 6708, 7792, 4326; others with proj4:)
    layers:
      - {name: Saggi, file: ${lynx_dataset}/raw_data/Sabaudia_Project/gis/saggi.shp, kind: saggi, field: SAGGIO}
      - {name: Unità stratigrafiche, file: ${lynx_dataset}/raw_data/Sabaudia_Project/gis/us.shp, kind: us, field: US}
      - {name: Punti quotati, file: ${lynx_dataset}/raw_data/Sabaudia_Project/gis/punti.shp, kind: punti, field: US}
      - {name: Ortofoto, file: ${lynx_dataset}/raw_data/Sabaudia_Project/gis/ortofoto.tif, kind: raster}
```

- `kind`: `saggi` (field = trench name), `us` and `punti` (field = US number, as in the Schede US), `altro`, `raster`
  (GeoTIFF, better Cloud Optimized, or JPG/PNG with its world file).
- `transparent_white: 240` on a raster hides the pixels with red, green and blue all at 240 or more (the white
  background of drone mosaics and scanned drawings; 205 also hides the grey of the paper of a drawing).
- `lynx aggiorna` runs `lynx gis` when a file (or its .dbf, .prj, world file) changes and writes
  `output_data/gis/site-2/` (`layers.json` and one GeoJSON per vector layer, coordinates left in `crs`).
- `lynx pubblica` prints the `rsync` command that copies the folder to `server: gis:` (`runtime-data/assets/gis/`).
- Files: shapefile, GeoPackage (`.gpkg`: vector layers, and raster tiles for orthophotos) or GeoJSON. A GeoPackage
  with more layers needs `layer:` (its name as in QGIS) and carries its own reference system.
- `lynx gis --mostra scavo.gpkg` lists layers, reference system and fields with an example value.
- No GIS library is needed: the readers are built in. A wrong `field` makes `lynx gis` list the fields of the layer.
