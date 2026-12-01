# Kal Kitna: what it is and why

*"Kal kitna?" means "how much tomorrow?"*

## The problem
Every evening, small grocery shops guess how much perishable stock to order for tomorrow. Guess too high and the milk, paneer and bread go in the bin. Guess too low and customers walk to the next shop. The guess is usually gut feeling plus "same as last week", and nobody sees what the wrong guesses cost.

## Who it's for
The owner, or whoever places tomorrow's order, at a small shop or a small chain.

## What it does
It predicts tomorrow's demand for each product, then recommends how much to order. The recommendation weighs what spoilage costs against what a missed sale costs, using the shop's own prices. In the app, the answer shows up as a simple bar: run out, sweet spot, or waste.

## Why I care
Wasted perishables aren't only a problem for small shops, but the loss there is big. It isn't just the food that goes bad because of a simple miscalculation. It's also real money lost.

One person can only do so much by being more aware. For an organisation, whether it's a kirana shop or a supermarket, measuring things is what makes the difference. I wanted to build something that puts numbers on the problem, so that the ordering decision stops being a guess.

## How I check that it works
| What I wanted | What happened |
|---|---|
| Beat the "same day last week" rule on weeks the model had never seen | Yes. Error dropped from 13.4 to 8.9 per 100 units sold, about 33.5% lower |
| Cut simulated waste without causing lots of empty shelves | Yes. Waste fell 65.5% and total cost of mistakes fell 41.5%. Shelves were slightly emptier (fill rate 94.1% to 93.4%), on purpose |
| Answer quickly | Yes. Median 24.9 ms, 95% of requests under 29.2 ms (measured on a laptop, without network time) |
| Warn when the data starts to drift, for example around festivals | Designed (a drift score per feature plus a retraining rule), but not switched on yet |

## What we assume
The training data is real grocery sales from Ecuador (Corporación Favorita, via Kaggle). The cost and price of each item are assumptions that the shop can change. Festivals disrupt demand everywhere, so the method carries over to India, but the exact numbers wouldn't.

## What it doesn't try to do (version 1)
- Connect to a live shop's systems
- Place orders automatically
- Plan several days ahead for items that keep longer
