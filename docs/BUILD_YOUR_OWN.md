# Build your own: a forecast-then-decide project in one afternoon

*Kal Kitna took weeks. The idea inside it fits in about 100 lines. Here they are.*

I built Kal Kitna to answer one question: how much should a small shop order tomorrow? Under the app, the trick is simple. **Forecast first, then decide.** A forecast tells you what will probably sell. A decision tells you what to do about it, given that leftovers and missed sales do not cost the same.

This guide rebuilds that idea in one small file you can run on your laptop, with pretend data and no downloads. It is a toy, not the real project. But every step is the real thing in miniature, and by the end you will have a project of your own to point at.

## What you will have at the end

- A forecasting model that beats the "same as last week" rule on days it never saw.
- An ordering rule that cuts wasted stock.
- A replay that counts the rupees, so you can show the result and not only claim it.

On my run, with the numbers below, the model made about 31% fewer wrong guesses than "same as last week" (22.4 units off per 100 sold, against 32.3), and the ordering rule cut waste by about 75%. Your numbers will differ a little. Pretend data, pretend prices: these show how the method behaves, not what a real shop would save.

## Before you start

You need Python 3.11 or newer and three packages.

```bash
pip install pandas numpy lightgbm
```

Put everything below in one file called `mini.py`, in order. Each step builds on the one before. The code here is the exact file I ran.

## The picture

```mermaid
flowchart LR
  A["Past sales"] --> B["Features<br/>what we knew yesterday"]
  B --> C["Forecast<br/>what will sell"]
  C --> D["Decision<br/>what to order"]
  D --> E["Replay<br/>what it would have cost"]
```

## Step 1: Make pretend sales

No data? Make some. It is a great way to learn, because you know the pattern hidden in it, so you can check whether the model finds it. This shop sells three items. Weekends sell more, paydays bump demand, festivals nearly double it, and no two days are alike.

```python
import lightgbm as lgb
import numpy as np
import pandas as pd

rng = np.random.default_rng(42)
ITEMS = {  # base units per day, cost and price in rupees
    "milk": {"base": 40, "cost": 50, "price": 60},
    "bread": {"base": 60, "cost": 30, "price": 40},
    "paneer": {"base": 15, "cost": 70, "price": 90},
}
WEEKDAY = np.array([0.9, 0.85, 0.9, 0.95, 1.1, 1.3, 1.2])  # Monday to Sunday
FESTIVALS = pd.to_datetime(["2023-11-12", "2024-03-25", "2024-11-01"])


def make_sales(days: int = 730) -> pd.DataFrame:
    dates = pd.date_range("2023-01-01", periods=days, freq="D")
    rows = []
    for item, spec in ITEMS.items():
        level = spec["base"] * WEEKDAY[dates.day_of_week]
        level = level * np.where((dates.day == 1) | (dates.day == 15), 1.15, 1.0)
        level = level * np.where(dates.isin(FESTIVALS), 1.8, 1.0)
        level = level * (1 + 0.1 * np.sin(2 * np.pi * dates.day_of_year / 365))
        sales = rng.poisson(level * rng.gamma(20, 1 / 20, size=days))  # lumpy days
        rows.append(pd.DataFrame({"date": dates, "item": item, "sales": sales}))
    return pd.concat(rows, ignore_index=True)
```

Real demand is lumpy, which is what the gamma and Poisson lines are for. A forecast that ignores that would look too good to be true.

## Step 2: Features that only look backwards

The model learns from clues: what sold one, seven and fourteen days ago, the average of the last seven days, the weekday, and whether it is payday or a festival.

The rule that matters most is **never let the model peek at the day it is predicting.** That is why the average uses `shift(1)`: it starts from yesterday. A model that sees today's sales while predicting today's sales will look brilliant and be useless.

```python
def add_features(df: pd.DataFrame) -> pd.DataFrame:
    df = df.sort_values(["item", "date"]).copy()
    g = df.groupby("item")["sales"]
    for lag in (1, 7, 14):
        df[f"lag_{lag}"] = g.shift(lag)
    df["mean_7"] = g.transform(lambda s: s.shift(1).rolling(7).mean())
    df["weekday"] = df["date"].dt.day_of_week
    df["is_payday"] = df["date"].dt.day.isin([1, 15]).astype(int)
    df["is_festival"] = df["date"].isin(FESTIVALS).astype(int)
    df["item"] = df["item"].astype("category")
    return df.dropna().reset_index(drop=True)
```

The festival column is allowed because a shop owner knows the calendar in advance.

## Step 3: Split by time, never at random

Train on the past, tune on a middle stretch, and test on the most recent days. A random split lets the model learn from tomorrow to predict yesterday, which flatters it.

```python
def split_by_time(df: pd.DataFrame, valid_start: str, test_start: str):
    train = df[df["date"] < valid_start]
    valid = df[(df["date"] >= valid_start) & (df["date"] < test_start)]
    test = df[df["date"] >= test_start]
    return train, valid, test
```

## Step 4: Score every guess the same way

WAPE is the total miss divided by total sold. If it says 0.22, the guesses were off by 22 units for every 100 sold. It is easy to explain to anyone, and it does not blow up on small numbers.

```python
def wape(actual, predicted) -> float:
    """Total miss divided by total sold. 0.10 means 10 units off per 100 sold."""
    actual, predicted = np.asarray(actual, float), np.asarray(predicted, float)
    return float(np.abs(actual - predicted).sum() / actual.sum())
```

Score the simple rules first. If your model cannot beat "same as last week", it has not earned its place.

## Step 5: The model

LightGBM is a good first pick for tables like this: fast, forgiving and strong. The `tweedie` objective suits sales counts that are never negative. Early stopping watches the middle stretch and stops training when it stops improving, so the model does not memorise.

```python
FEATURES = [
    "item",
    "lag_1",
    "lag_7",
    "lag_14",
    "mean_7",
    "weekday",
    "is_payday",
    "is_festival",
]


def train_model(train: pd.DataFrame, valid: pd.DataFrame) -> lgb.Booster:
    params = {
        "objective": "tweedie",
        "learning_rate": 0.05,
        "num_leaves": 15,
        "min_data_in_leaf": 30,
        "seed": 42,
        "verbose": -1,
    }
    dtrain = lgb.Dataset(train[FEATURES], train["sales"])
    dvalid = lgb.Dataset(valid[FEATURES], valid["sales"])
    return lgb.train(
        params,
        dtrain,
        num_boost_round=2000,
        valid_sets=[dvalid],
        callbacks=[lgb.early_stopping(100, verbose=False)],
    )
```

## Step 6: From forecast to order

This is the step most forecasting projects skip, and it is the point of this one.

Suppose milk costs ₹50 and sells at ₹60. Order one too many and it spoils: you lose ₹50. Order one too few and you lose the ₹10 profit, plus some goodwill from a customer who may not come back. The two mistakes are not the same size, so the best order is not the forecast. That is the **newsvendor rule**. It gives a "critical ratio": the share of days your order should cover all demand.

For perishables that ratio is usually below 0.5, so the smart order sits a little under the forecast. To turn the ratio into a number, look at the middle stretch: how often did real sales exceed the forecast, and by how much? Take the multiplier that covers demand exactly as often as the ratio says.

```python
def critical_ratio(cost: float, price: float, goodwill: float = 0.2) -> float:
    """Share of days the order should cover all demand."""
    underage = (price - cost) + goodwill * price  # a missed sale
    overage = cost  # a leftover that spoils
    return underage / (underage + overage)


def fit_multipliers(valid: pd.DataFrame) -> dict[str, float]:
    """Per item: the forecast multiplier that covers demand as often as the ratio says."""
    out = {}
    for item, spec in ITEMS.items():
        rows = valid[(valid["item"] == item) & (valid["forecast"] >= 1)]
        q = critical_ratio(spec["cost"], spec["price"])
        out[item] = float((rows["sales"] / rows["forecast"]).quantile(q))
    return out
```

## Step 7: Replay it with money

Pretend you had followed each plan on the test days and count what happened. Waste is the cost of leftovers. Mistakes are waste plus the cost of missed sales. Fill rate is the share of demand you could serve.

```python
def replay(df: pd.DataFrame, orders: pd.Series, goodwill: float = 0.2) -> dict:
    cost = df["item"].astype(str).map(lambda i: ITEMS[i]["cost"])
    price = df["item"].astype(str).map(lambda i: ITEMS[i]["price"])
    sold = np.minimum(orders, df["sales"])
    leftover = (orders - df["sales"]).clip(lower=0)
    missed = (df["sales"] - orders).clip(lower=0)
    waste = (leftover * cost).sum()
    stockout = (missed * ((price - cost) + goodwill * price)).sum()
    return {
        "profit": (sold * price - orders * cost).sum(),
        "waste": waste,
        "mistakes": waste + stockout,
        "fill_rate": sold.sum() / df["sales"].sum(),
    }
```

## Step 8: Put it together and run it

```python
def main() -> None:
    df = add_features(make_sales())
    train, valid, test = split_by_time(df, "2024-10-01", "2024-12-01")
    model = train_model(train, valid)
    valid = valid.assign(forecast=model.predict(valid[FEATURES]).clip(0))
    test = test.assign(forecast=model.predict(test[FEATURES]).clip(0))

    print("Average error, units off per 100 sold (lower is better)")
    print(f"  same as last week : {100 * wape(test['sales'], test['lag_7']):.1f}")
    print(f"  average 7 days    : {100 * wape(test['sales'], test['mean_7']):.1f}")
    print(f"  the model         : {100 * wape(test['sales'], test['forecast']):.1f}")

    multipliers = fit_multipliers(valid)
    mult = test["item"].astype(str).map(multipliers)
    plans = {
        "same as last week": test["lag_7"],
        "forecast only": test["forecast"],
        "forecast + newsvendor": test["forecast"] * mult,
    }
    print(f"\n{'plan':<24}{'waste Rs':>10}{'mistakes Rs':>13}{'fill rate':>11}")
    for name, orders in plans.items():
        r = replay(test, orders)
        print(
            f"{name:<24}{r['waste']:>10,.0f}{r['mistakes']:>13,.0f}{r['fill_rate']:>11.1%}"
        )


if __name__ == "__main__":
    main()
```

```bash
python mini.py
```

This is what I got:

```text
Average error, units off per 100 sold (lower is better)
  same as last week : 32.3
  average 7 days    : 29.7
  the model         : 22.4

plan                      waste Rs  mistakes Rs  fill rate
same as last week           24,420       37,624      83.0%
forecast only               18,436       27,328      88.2%
forecast + newsvendor        6,013       23,943      77.5%
```

Read it like a person, not a leaderboard:

- The model beats both simple rules. That is the forecast earning its place.
- "Forecast only" already helps, but the ordering rule is where most of the waste goes away. About two-thirds of the real project's gain came from the forecast, and one-third from this decision layer.
- The fill rate **drops**, from 83.0% to 77.5%. That is on purpose. Ordering a little less trades some missed sales for far less spoilage, and that trade is the whole idea. Say it out loud in an interview before someone asks.

### How much to trust this

The test window is only 30 days, so one run can be lucky. I changed the random seed and ran seeds 1 to 8 as well. The model beat "same as last week" every time. Waste fell by between 61% and 77%, and total mistakes by between 23% and 40%. A range like that is more honest than one number, so report it that way.

## What the real project adds

| In this guide | In Kal Kitna | Why it matters |
|---|---|---|
| Pretend sales | 727,488 rows of real grocery sales, 54 stores, 8 perishable families | Real data is messy |
| One shop, three items | Every store and product, scored separately | A model can win overall and lose somewhere |
| Fixed features | Lags 1, 7, 14, 28, rolling averages, holidays, payday | More signal |
| One run | Five tracked experiments, one change at a time | Shows which change helped |
| Script | A nine-step DVC pipeline, one command to rebuild | Anyone can reproduce your result |
| Prints | A FastAPI service, 51 tests, Docker, CI | Makes it a product |
| Terminal output | A phone and laptop app, in English and Hindi | People can use it |
| Nothing | A Lab page to try to beat the model | Evidence you can touch |

## Level it up, in this order

1. **Add a second model rule** and compare. Try a four-week average.
2. **Track your experiments.** Change one thing at a time and write down the score, as in the experiments table in [BUILD_LOG.md](BUILD_LOG.md).
3. **Cut fake zeros.** In real data, days before a product was first stocked are not demand. Trim them, and say how many you removed.
4. **Use real data.** Kaggle's Favorita grocery set is a good start, but check its licence before sharing any rows.
5. **Wrap it in an API** with FastAPI and validate every input.
6. **Write tests.** Use a fake model so tests check plumbing and maths, and prove accuracy with held-out days.
7. **Containerise it** and add CI.
8. **Make a screen for it.** A bar that says "run out, sweet spot, waste" beat any chart.
9. **Think about security** early. [SECURITY.md](SECURITY.md) shows how I would.

## Make it yours

The same shape fits anything that spoils, expires or sells out:

- A college canteen deciding how many thalis to cook.
- A bakery deciding how many loaves to bake.
- A florist before a festival.
- A pharmacy with short-dated stock.
- A cloud kitchen with a daily menu.
- A cafe with one batch of cold brew a day.

Pick one you actually care about. The best portfolio projects have a person in them. Mine started with a shop owner's gut feeling.

## Mistakes worth avoiding

- **Peeking.** Any feature that uses the day you are predicting makes your score a lie.
- **Random splits.** Split by time.
- **Judging only on accuracy.** A forecast is a means. The decision is the point.
- **Hiding the trade-off.** If your fill rate drops, say so and explain why.
- **Calling pretend results real.** Say plainly what is simulated. Honest labelling made Kal Kitna stronger, not weaker.
- **Checking only the headline.** Look at each store and product too.

## Honest notes

- The data here is made up, so it cannot say anything about real shops.
- Prices are assumptions. A real shop would enter its own.
- One shop and three items is a toy. The real project had to survive real data.
- This guide covers tomorrow only, not items that last several days.
