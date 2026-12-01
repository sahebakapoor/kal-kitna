# Kal Kitna

**How much stock should a small shop order tomorrow?**

*"Kal kitna?" is Hindi for "how much tomorrow?"*

**Try it live:** https://kal-kitna.onrender.com
(It runs on a free plan, so the first visit after a quiet spell can take about a minute to wake up.)

**Pitch deck:** [docs/deck/kal-kitna-pitch-deck.pdf](docs/deck/kal-kitna-pitch-deck.pdf)

[![CI](https://github.com/sahebakapoor/kal-kitna/actions/workflows/ci.yml/badge.svg)](https://github.com/sahebakapoor/kal-kitna/actions/workflows/ci.yml)

---

## The problem

Every evening, a shop owner has to decide how much milk, bread, eggs and vegetables to order for tomorrow. Order too much and the extra spoils. Order too little and customers walk out empty-handed. Most of the time this decision is made from memory and gut feeling, usually "the same as last week", and nobody sees what the wrong guesses cost.

Kal Kitna tries to make that decision easier and less of a guess. It predicts tomorrow's demand for each product, then works out how much to actually order, using what the shop pays for the item and what it sells it for.

## What it found

We tested it on four weeks of real sales that the model had never seen (54 stores, 8 perishable product types).

| Way of guessing | Average error |
|---|---|
| Average of the last four weeks | 20.5 units off per 100 sold |
| Same day last week (the usual rule of thumb) | 13.4 units off per 100 sold |
| **Kal Kitna** | **8.9 units off per 100 sold** |

That is about **a third fewer wrong guesses** than the rule of thumb (33.5% lower error).

Turning those forecasts into orders helped too. In a simulated replay with illustrative prices, ordering the Kal Kitna way instead of "same as last week" produced:

- **65.5% less spoiled stock**
- **41.5% lower total cost of mistakes** (spoilage plus missed sales)
- about **26% more profit**

There is a trade-off, and it is on purpose. Kal Kitna orders a little *less* than the forecast, because a spoiled item costs you what you paid for it, while a missed sale only costs you the profit. So the share of customers who find what they want dips slightly, from 94.1% to 93.4%, in exchange for far less waste.

The prices in this simulation are assumptions, so please read the percentages as "how the method behaves", not as real savings for a real shop.

## How it works

1. **Data.** Real grocery sales from a large chain in Ecuador (the Corporación Favorita dataset on Kaggle), narrowed to eight perishable types: bread, dairy, deli, eggs, meat, poultry, produce and seafood. That is 727,488 rows. Stretches of zero sales before a product was first stocked are not real demand, so they are removed (about 9% of the rows).
2. **Features.** For each store, product and day, the model sees what sold 1, 7, 14 and 28 days ago, recent averages, and calendar clues such as weekday, payday and holidays. Everything it looks at comes from *before* the day being predicted, so it can't peek at the answer.
3. **Model.** A LightGBM model, trained on older dates and tested on newer ones, never on a random mix. We compared it against two simple rules to make sure it earns its place, and tried five variations along the way.
4. **Decision.** The "newsvendor" rule from operations research. It balances the cost of leftovers against the cost of running out, and gives an order quantity for each product.
5. **App.** A FastAPI service behind a phone-friendly Kirana App (plan tomorrow's order, keep a khata, send each supplier their items on WhatsApp, in English or Hindi) and a Lab page that shows the evidence and lets you try to beat the model yourself.

Behind that sit a nine-step pipeline you can rebuild with one command, 51 automated tests, a Docker image, and automatic checks and deployment every time code is pushed.

## About the public demo

The dataset's licence doesn't allow it to be shared. So the live site runs the **real trained model on made-up stores**, and the Lab shares only summary scores, never the underlying sales rows. The model and the results are real. Only the demo shops are pretend.

## Run it yourself

You'll need [uv](https://docs.astral.sh/uv/) installed.

```
uv sync
uv run dvc repro        # rebuilds everything; needs the Kaggle files in data/raw
uv run uvicorn kal_kitna.api:create_app --factory --reload
```

Then open http://127.0.0.1:8000. To run only the licence-safe demo data, set `KAL_KITNA_BUNDLE=models/demo` before starting the server. Run the tests with `uv run pytest`.

More detail is in [docs/PRODUCT.md](docs/PRODUCT.md) (why this exists), [docs/API.md](docs/API.md) (how to call it), [docs/BUILD_LOG.md](docs/BUILD_LOG.md) (how it was built, step by step), [docs/SECURITY.md](docs/SECURITY.md) (how it would be kept secure) and [docs/BUILD_YOUR_OWN.md](docs/BUILD_YOUR_OWN.md) (build a mini version yourself in an afternoon).

## What it can't do yet

- It learned from Ecuadorian grocery data. No public daily sales data exists for Indian kirana shops, so a real rollout would retrain on a shop's own records.
- Prices in the app are placeholders. Each shop would enter its own.
- It only plans for a day or two ahead, so it isn't built for items that last several days or longer.
- Drift monitoring (spotting when new data stops looking like the training data) is designed but not switched on yet.
- No accounts: plans are saved on your own device.
