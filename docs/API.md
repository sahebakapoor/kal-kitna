# Kal Kitna API guide

This page explains how to talk to the Kal Kitna server. If you only want to try the app, open https://kal-kitna.onrender.com and ignore this page.

## Start the server on your computer

From the project folder:

    uv run dvc repro
    uv run uvicorn kal_kitna.api:create_app --factory --reload

Then open http://127.0.0.1:8000 for the front page. The interactive, try-it-out version of this guide is at http://127.0.0.1:8000/docs.

Or use Docker (the image contains only the made-up demo shops, never the real data):

    docker build -t kal-kitna:dev .
    docker run -d --name kal-kitna -p 8000:8000 kal-kitna:dev

Then open http://127.0.0.1:8000. To stop it: `docker rm -f kal-kitna`.

## Good to know first

- Every answer comes back as JSON.
- Dates look like `2017-08-01` (year-month-day).
- Amounts are in units, or kilograms for products sold by weight.
- The numbers in the examples below are illustrative.

## Web pages

| Address | What you get |
|---|---|
| `/` | The front door: choose the Lab or the Kirana App |
| `/app` | The Kirana App, with a phone or laptop layout chosen for your screen |
| `/lab` | The Lab, where you can see the evidence and try to beat the model |
| `/docs` | Interactive API documentation |

Add `?view=mobile` or `?view=desktop` to `/app` or `/lab` to force a layout.

## Endpoints

### GET /health
Checks that the server is running.

    {"status": "ok", "model_trees": 1397}

### GET /options
Lists what you can ask about: the stores, the product types, the dates available, the default costs and prices, and whether the server is running on the made-up demo shops (`"demo": true`).

### GET /forecast
Tomorrow's forecast and a recommended order, using the default prices.

    GET /forecast?store_nbr=1&family=DAIRY&date=2017-08-01

    {
      "store_nbr": 1,
      "family": "DAIRY",
      "date": "2017-08-01",
      "forecast": 182.4,
      "critical_ratio": 0.306,
      "recommended_order": 165.0,
      "actual": 170.0
    }

- `forecast` is how much the model expects to sell.
- `critical_ratio` is how cautious the order is: the share of days the order should cover all demand. For perishables it is usually below 0.5, which is why the recommended order sits a little under the forecast.
- `recommended_order` is what to order.
- `actual` is what really sold. It is filled in because the demo uses past weeks where the answer is already known, and is `null` when unknown.

### POST /order
The same answer, but using the shop's own prices.

    {
      "store_nbr": 1,
      "family": "DAIRY",
      "date": "2017-08-01",
      "cost": 50,
      "price": 60,
      "goodwill_pct": 0.2
    }

- `cost` is what the shop pays per unit, `price` is what it sells for. The price must be higher than the cost.
- `goodwill_pct` is how much a missed sale hurts beyond the lost profit, as a share of the price (customers who may not come back). It is optional, defaults to 0.2, and can be anything from 0 to 2.

The reply has the same shape as `/forecast`.

### GET /series
Every available day for one store and one product, handy for drawing a chart.

    GET /series?store_nbr=1&family=DAIRY

    [
      {"date": "2017-08-01", "forecast": 182.4, "recommended_order": 165.0, "actual": 170.0},
      ...
    ]

### GET /lab/data
The summary numbers behind the Lab page: scores, daily totals and the money comparison. It never contains individual sales rows. If it says the report isn't there, run `uv run dvc repro` to create it.

## When something goes wrong

- **404**: the store, product or date isn't in the data the server has.
- **422**: something in your request is invalid, for example a cost that isn't lower than the price, or a badly written date. The reply says which field to fix.
