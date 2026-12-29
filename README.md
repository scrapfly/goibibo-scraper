<p align="center">
  <a href="https://scrapfly.io/scrapers/goibibo"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Goibibo Scraper for Python. Flights and hotel search." width="100%">
  </picture></a>
</p>

# Goibibo Scraper for Python

Use `scrape_flight_search` to compare flight options between airports. Search for accommodation separately with `scrape_hotel_search`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-goibibo-hotel-and-flight-prices) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/goibibo-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [goibibo.py](goibibo.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_flight_search` | `origin`, `destination`, `departure_date` | `adults`, `children`, `infants`, `return_date` |
| `scrape_hotel_search` | `search_text`, `locus_id`, `checkin`, `checkout` | `adults`, `children`, `rooms`, `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_flight_search '{"origin": "ORIGIN", "destination": "DESTINATION", "departure_date": "DEPARTURE_DATE"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_flight_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "flight_number": {"type": ["string", "null"]},
      "airline_name": {"type": ["string", "null"]},
      "origin_code": {"type": ["string", "null"]},
      "destination_code": {"type": ["string", "null"]},
      "fare": {"type": ["number", "null"]},
      "legs": {"type": "array", "items": {"type": "object"}}
    }
  }
}
```

<details>
<summary><code>scrape_hotel_search</code> · id, name, sold_out, images</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": ["string", "null"]},
      "name": {"type": ["string", "null"]},
      "sold_out": {"type": "boolean"},
      "images": {"type": "array", "items": {"type": "string"}},
      "amenities": {"type": "array", "items": {"type": "string"}}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/goibibo-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
