# larder-releases

Downloads for the Larder app, a personal nutrition tracker for Android. The app reads `latest.json` to find
out what is new, and checks each download against the SHA-256 checksum listed there.

## Packaged foods database

`files/packaged-foods-….db.gz` holds a compressed SQLite database of about 860,000 packaged foods sold in the
United States. It combines:

- [Open Food Facts](https://world.openfoodfacts.org), © Open Food Facts contributors, available under the
  [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/) (ODbL). Individual contents are
  available under the [Database Contents License](https://opendatacommons.org/licenses/dbcl/1-0/).
- [USDA FoodData Central](https://fdc.nal.usda.gov), Branded Foods, from the U.S. Department of Agriculture,
  Agricultural Research Service. Public domain.

The combined database is itself made available under the
[Open Database License](https://opendatacommons.org/licenses/odbl/1-0/). Where both sources list a product, the
USDA record is used, unless it wrongly states 0 calories. Amounts that Open Food Facts estimated are left out.

The data comes from product labels and volunteers and can be wrong. Neither source endorses this app.
