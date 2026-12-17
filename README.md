# Nasdaq-100 Historical Constituents

Daily Nasdaq-100 membership from 2007-02-01 to 2026-12-17, using the ticker each company had at the time. So Priceline is PCLN until 2018-02-26 and BKNG after that, and Kraft is KFT before it became MDLZ.

I put this together for backtesting without survivorship bias. On any date you get the companies that were actually in the index, including ones that later dropped out.

## Files

- `nasdaq100_historical_components.csv`: one row each time the member list changed (`date, count, tickers`). To get the members on a given day, use the last row on or before that date.
- `nasdaq100_ticker_start_end.csv`: the start and end date of each ticker in the index. A blank end date means it's still in. The end date is the first day it was out.
- `nasdaq100_changes.csv`: every addition, removal and ticker change.
- `nasdaq100_current.csv`: today's members with company names.

## Example

```python
import csv

with open("nasdaq100_historical_components.csv") as f:
    rows = list(csv.DictReader(f))

def members_on(day):
    return [r for r in rows if r["date"] <= day][-1]["tickers"].split(",")

print(len(members_on("2012-08-01")), "KFT" in members_on("2012-08-01"))  # 100 True
```

## Some numbers

- 274 different tickers have been in the index since 2007.
- 208 additions, 208 removals and 6 ticker changes.
- The busiest years were 2008 and 2015, with 15 additions each.
- There are 101 members today: 100 companies, with Alphabet in twice (GOOGL and GOOG).

The index is made up of 100 companies, but some of them have two share classes in it (Alphabet, Fox, Liberty Global and Discovery at various times), so the number of tickers is often above 100. Across every day in the data:

```
mean   101.1
min    99
max    106   (2016-04-18)
```

## Sources

- Current members: Nasdaq's own Nasdaq-100 list.
- History: worked backwards from that list using Wikipedia's Nasdaq-100 change log.
- Ticker changes: [unliftedq/index-constitution](https://github.com/unliftedq/index-constitution).

## Limitations

- Nothing before February 2007, because that's where Wikipedia's change log starts.
- Wikipedia lists two additions with no matching removal: NWSA (2009-01-20) and KHC (2015-07-02). I skipped them, so counts around those dates may be off by one.
- Nasdaq's temporary fifth-letter symbols aren't included.
- `entity_id` is just an internal id, not a CIK.

## License

[CC BY-SA 4.0](LICENSE), because part of the data comes from Wikipedia. Not affiliated with Nasdaq, and no guarantees. Check against a paid data provider before trading on a backtest.
