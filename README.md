# US CBP CROSS Customs Rulings - 2,456 decisions

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/us-cbp-customs-rulings) ![Licence](https://img.shields.io/badge/licence-Public_domain-blue) ![Records](https://img.shields.io/badge/records-2%2C456-green)

Search 2,456 US CBP CROSS tariff classification rulings by HS heading, HTS code, date or subject text. Embedded public-domain data, pay per record.

## What you get
- **2,456 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [US CBP CROSS Customs Rulings - 2,456 decisions on Apify](https://apify.com/phonic_lily/us-cbp-customs-rulings).

## One record
```json
{
  "hs4": "0102",
  "ruling_number": "E89063",
  "ruling_date": "2000-01-27",
  "subject": "The tariff classification of livestock from Canada.",
  "ruling_office": "ny",
  "hts_codes": [
    "0102.90.4028",
    "0102.90.4084"
  ]
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/us-cbp-customs-rulings').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~us-cbp-customs-rulings/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `hs4` | HS heading the ruling was collected under. |
| `ruling_number` | Ruling number. |
| `ruling_date` | Ruling date (YYYY-MM-DD). |
| `subject` | Ruling subject. |
| `ruling_office` | ny = New York, hq = Headquarters. |
| `hts_codes` | HTS codes cited. |

## Data, licence and attribution
CBP CROSS rulings (rulings.cbp.gov), works of the US Government in the public domain (17 USC 105). Coverage is a sample: for each 4-digit heading, the most recent rulings (first result page) whose cited HTS codes were verified locally to start with that heading; it is not every CBP ruling. Informational only. Null means the source gives no value; it is never 0.

**Licence:** Public domain (US Government work, 17 USC 105)

**Attribution:** Source: U.S. Customs and Border Protection, CROSS rulings (US Government work, public domain).

Snapshot date: 2026-07-27. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/us-cbp-customs-rulings.html](https://adminglobalcostdata.github.io/datasets/us-cbp-customs-rulings.html).

Same theme:
- [EU TARIC Tariff Measures - 162k duties by HS code](https://github.com/adminglobalcostdata/eu-taric-tariff-measures)
- [UK Tariff Quotas 2026 - 779 quotas with volumes](https://github.com/adminglobalcostdata/uk-trade-tariff-quotas)
- [US HTS Tariff - 14,300 codes with duty rates](https://github.com/adminglobalcostdata/us-hts-tariff)
- [Canada Customs Tariff: 12,463 Items & Rates](https://github.com/adminglobalcostdata/ca-customs-tariff)
- [Australia Working Tariff: 5,735 Codes & Rates](https://github.com/adminglobalcostdata/au-working-tariff)
- [HS Code Concordance - US, EU, Canada, Australia](https://github.com/adminglobalcostdata/customs-hs-code-concordance)
