# Getting started with Sifeng

Sifeng is a python package that is publically available on [PyPI](https://pypi.org/project/sifeng/), to get started, you can easily install it with
```cmd
pip install sifeng
```

# Fetch data

For example, you can fetch kline (HLOC) data from remote server with the `sifeng.fetcher.kline_day` function.
```python
from sifeng.fetcher import kline_day
df = kline_day(fields=["trade_date", "stock_code", "close", "adj_factor"],
               begin_date="2023-01-01",
               end_date="2023-01-31")
```
to fetch the close prices of the Chinese A-share stocks between `2023-01-01` and `2023-01-31`, along with the adjusting factor.