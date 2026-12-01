# How Kal Kitna was built

A plain-language record of each step: what we did, and what came out of it.

| Step | What we did | Result |
|---|---|---|
| 0. Setup | Set up the tools (uv, ruff, pytest) and wrote a one-page description of the product | Ready to build |
| 1. Data | Picked 8 perishable product types from real grocery sales and checked the data for problems | 727,488 rows, no duplicates, no negative sales |
| 2. Repeatable pipeline | Used DVC to track the raw data and settings so results can be rebuilt exactly | One command rebuilds everything |
| 3. Forecasting model | Set simple baseline rules, then trained a LightGBM model and compared five variations | Error on unseen weeks dropped from 0.134 to 0.089 (33.5% lower) |
| 4. Ordering rule | Added the newsvendor rule to turn forecasts into order quantities | In a simulated replay: waste down 65.5%, total cost of mistakes down 41.5%, profit up about 26% |
| 5. Web service | Built the FastAPI server with checked inputs and tests | Median reply 24.9 ms, 95% under 29.2 ms (on a laptop, without network time) |
| 6. Docker | Packaged the app so it runs the same everywhere | Runs as a non-root user with a health check; MLflow kept out of the image |
| 7. Automatic checks | Added pre-commit checks and GitHub Actions to lint, test and check the pipeline on every push | Checks run on every push |
| 8. Going live | Built the phone and laptop apps and the Lab, and deployed on Render | Live at https://kal-kitna.onrender.com |

Still to build: automatic drift monitoring (spotting when new data stops looking like the training data).

## The five model experiments

All compared on the validation weeks only. Lower is better.

| Run | What changed | Error | Trees |
|---|---|---|---|
| First model | Learning rate 0.05, lags 1, 7 and 14 | 0.0827 | 1,977 |
| tenor-knit | Allowed up to 5,000 trees | 0.0826 | 2,276 |
| dotal-nosh | Learning rate 0.1 | 0.0840 | 1,057 |
| **lunar-ossa (chosen)** | **Learning rate 0.1, added a 28-day lag** | **0.0817** | **1,397** |
| fuggy-farl | 28-day lag, learning rate 0.05 | 0.0823 | 2,691 |

**What we learned:** the 28-day lag only helped together with the faster learning rate. Changing one thing at a time is what showed that.

**A caution:** the gaps between runs are small and come from a single four-week window. The result to trust is the larger gap between the model and the simple rules.

## Honest notes

- The money results use assumed prices, so they show how the method behaves, not real savings.
- We have not yet checked how the ordering rule behaves at different "goodwill" settings (how much a missed sale hurts). That would be a good next step.
- By the end the project had 51 automated tests.
