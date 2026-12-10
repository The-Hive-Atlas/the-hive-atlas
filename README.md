# The Hive Atlas

**Global honey bee health data, open and mapped.** Live at [thehiveatlas.com](https://thehiveatlas.com).

The Hive Atlas brings public data on honey bee colony losses, disease, and colony monitoring into one place, on interactive maps of the world and the United States. Click a country or state to see its numbers, compare it with the wider view, and see how things have changed over time.

## What's on the site

| Page | What it shows | Source |
|---|---|---|
| **Colony Losses** | Quarterly colony losses, renovations, and self-reported stressors by state, 2015 to now | USDA National Agricultural Statistics Service (NASS), *Honey Bee Colonies* reports |
| **Disease Surveillance** | Varroa, Nosema, tracheal mite, American and European foulbrood, and AFB resistance to tetracycline and tylosin from about 82,500 adult bee and brood samples from 38 countries, by continent, country, state or province, climate region, year, and month, 1984 to 2022 (mite and spore counts 2015 on; antibiotic resistance tests 1996 on). In the menu: Disease, USDA-ARS Bee Disease Diagnostic Database | USDA ARS Bee Disease Diagnostic Laboratory, Beltsville, Maryland |
| **USDA-APHIS National Honey bee Survey** | Empty for now (`disease-survey.html`) | To be added |
| **Colony Monitoring** | Repeated colony inspections by climate region, plus a personal report for your own records | Currently **simulated demonstration data** |
| **Genetic Diversity** | Mitochondrial lineages (A, M, C), haplotypes, and haplotype diversity of honey bee colonies by country and area, from 8,642 colonies in 25 countries (1,111 in the United States) | Genetic_Database2026 (mitochondrial DNA genotyping, worldwide) |
| **Genomic Data** | Empty for now (`genetics-genomic.html`), under the Genetics menu next to mtDNA Data | To be added |

Each map page has an **About this map** tab with definitions, methods, and limits. Methods for the whole site are on the [Data & Methods](https://thehiveatlas.com/methods.html) page.

## Data and privacy

- Only summarized data is published: counts and rates by state, region, year, and month. No apiary locations, zip codes, sample numbers, or beekeeper details.
- Files uploaded on the Colony Monitoring page stay in the visitor's browser. They are never sent to a server.
- Summary tables can be downloaded from each map page and from the [`data`](data) folder.

## Citing The Hive Atlas

> The Hive Atlas (2026). *Open, mapped data on honey bee health worldwide.* https://thehiveatlas.com

Please also cite the original sources:

- USDA National Agricultural Statistics Service. *Honey Bee Colonies.* https://esmis.nal.usda.gov/publication/honey-bee-colonies
- Abban, S. K., Alburaki, M., et al. (2024). *Scientific Reports* 14: 1726. https://doi.org/10.1038/s41598-024-51514-9
- Alburaki, M., et al. (2025). A thirty-two-year (1984–2015) longitudinal analysis of honey bee disease. *Apidologie*.
- Alburaki, M., Abban, S. K., Evans, J. D., and Chen, Y. P. (2024). *Journal of Apicultural Research* 63(4): 701–710. https://doi.org/10.1080/00218839.2024.2329854

## How the site is built

A static website: plain HTML, CSS, and JavaScript, with no server or database, hosted on GitHub Pages.

```
*.html        the pages
css/          shared styles
js/           map and page code
data/         summarized data the maps read, plus downloadable CSV files
pipeline/     Python scripts that turn the source data into the files in data/
```

To update the NASS colony loss data each August:

```
python3 pipeline/import_nass_release.py UNZIPPED_RELEASE_FOLDER data/nass-colony-losses.csv RELEASE_DATE SOURCE_NAME
python3 pipeline/build_losses.py data/nass-colony-losses.csv data/colony-losses.js
```

The U.S. Trends tabs on the two NASS pages use series NASS publishes only for the whole country (pollination and other hive-product income, honey prices by color, price as a share of parity, sudden colony loss, and operations with fewer than five colonies). Rebuild them from a Quick Stats export for Commodity = HONEY, after the files above are current:

```
python3 pipeline/build_nass_national.py QUICKSTATS_HONEY_EXPORT.csv data/honey-production.js data/nass-national.js data/nass-national.csv
```

To update the genetic diversity data from a new version of the genetic database spreadsheet (keep the spreadsheet itself out of this repository, since it has one row per colony):

```
python3 pipeline/build_genetics.py Genetic_Database2026.xlsx data/genetics.js data/genetics-state-year.csv
python3 pipeline/build_country_shapes.py ne_10m_admin_0_countries.geojson data/genetics.js data/country-shapes.js
python3 pipeline/build_world_shapes.py ne_50m_admin_0_countries.geojson data/genetics.js data/world-shapes.js
```

The second and third commands rebuild the country outlines and the world map used by the "Worldwide" choice in the Country menu (only needed when a country is added); `ne_10m_admin_0_countries.geojson` and `ne_50m_admin_0_countries.geojson` are in the `geojson` folder of https://github.com/nvkelso/natural-earth-vector.

The script reads the spreadsheet's `All populations` sheet. It publishes counts by country, area (U.S. state, or the region named in the spreadsheet), and year only; rows with no Country are left out. A new country must be added to the `COUNTRIES` list in the script (display name and ISO numeric code, used to draw its outline). The genetics page draws the United States with state shapes and other countries as a Natural Earth outline (`data/country-shapes.js`, stored in the site so nothing loads from outside) with one dot per area. Haplotype diversity is calculated on the page from the haplotype counts. All years are shown pooled.

To rebuild the disease data from the workbook (sheets `ADULTS`, `BROOD`, and `ANTIBIOTICS`, every country, 1984 to 2022; keep the workbook out of this repository):

```
python3 pipeline/build_disease_world.py BRL_1984_2026_PUBLISHED_cleaned.xlsx data/disease.js data/bddl-state-year.csv ne_50m_admin_0_countries.geojson ne_10m_admin_1_states_provinces.geojson data/disease-shapes.js
```

The two Natural Earth files are in the `geojson` folder of https://github.com/nvkelso/natural-earth-vector. If no country is new, put `-` in place of each of them to keep the current outlines. A new country in the workbook must be added to the `COUNTRY` list in the script. Then rebuild the references listed under the map (from the workbook's Reference and DOI columns):

```
python3 pipeline/build_disease_refs.py BRL_1984_2026_PUBLISHED_cleaned.xlsx data/disease.js data/disease-refs.js
```

**Note (December 2026):** the 2023 to 2026 disease data was taken off the site. The workbook still holds those years and the scripts above do not drop them, so after a rebuild remove every row with a year of 2023 or later from `data/disease.js`, `data/disease-refs.js`, `data/bddl-state-year.csv`, and `data/bddl-adult-state-year.csv`, and set `last` and `bookLast` in `data/disease.js` to 2022, before publishing.

The Disease page has Continent and Country menus like the Genetics page: the United States is drawn with state shapes, another country as its outline with one dot per province or area, and a continent or the whole world with each country colored.

The older pipeline below builds U.S. data for 1984 on from the lab spreadsheets (run the command above with `--keep-newer` afterwards to add the other countries back):

```
python3 pipeline/clean_bddl.py Adult_BDDL.xlsx Adult_BDDL_cleaned.xlsx
python3 pipeline/clean_brood.py Brood.xlsx Brood_cleaned.xlsx
python3 pipeline/build_disease.py Adult_BDDL_cleaned.xlsx data/disease.js data/bddl-state-year.csv Brood_cleaned.xlsx
```

## Contributing data

Researchers, apiary programs, and beekeepers anywhere in the world can share data with full credit. See the [Contribute](https://thehiveatlas.com/contribute.html) page.

## Contact

Email **contact@thehiveatlas.com**.

## Disclaimer

The Hive Atlas is an independent project. It is not affiliated with, endorsed by, or operated by the U.S. Department of Agriculture (USDA) or any other government agency. The views expressed are those of its founders and do not necessarily represent the views or policies of USDA or the United States Government.
