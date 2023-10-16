# sifeng.fetcher

`sifeng.fetcher` is the base module for all data fetchers. It can be used to fetch stock data from the remote srever. Internally, the data are downloaded and stored as `.parquet` files, and queried with `duckdb` locally. The module supports the following kinds of data:

## stock data

The stock market data has three kinds of tables: cross-sectional tables, static tables, and stream tables.

The **cross-sectional tables** are the most frequently used table, they are stored as a panel, where each row is uniquely indexed by `(stock_code, trade_month)`, `(stock_code, trade_date)`, or `(stock_code, trade_time)` depending on the frequency of the data.

The **static tables** are static info about each stock, such as the list-date, delist-date, industry and so on. They remain static over a long period and thus is uniquely indexed by `stock_code` alone. By default, they will be updated on a daily basis, and your program will fetch them to update local cache if and only if the local cache timestamp is at least one day old.

The **stream tables** are data streams, most frequently along time. Raw text/news data for example is the simplest form of stream table, as they are ususally hard to be categorized into a specific stock. They will be uniquely indexed by `trade_month`, `trade_date`, or `trade_time` depending on the frequency of the data.

|Function Name|Table Type|Description|
|:--:|:--:|:--|
|[kline_day](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|cross-sectional|Chinese A-share stock market kline (HLOC), day frequency data.|
|[indicator_day](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|cross-sectional|Chinese A-share stock market indicators, day frequency data.|
|[baisc_info](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|static|The basic info of A-share stocks. eg. list-date, industry, name, etc.|

# sifeng.dl

# sifeng.bnn