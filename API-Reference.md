# sifeng.fetcher

`sifeng.fetcher` is the base module for all data fetchers. It can be used to fetch stock data from the remote srever. Internally, the data are downloaded and stored as `.parquet` files, and queried with `duckdb` locally. The module supports the following kinds of data:

## stock data

The stock market data has three kinds of tables: cross-sectional tables, static tables, and stream tables.

The **cross-sectional tables** are the most frequently used table, they are stored as a panel, where each row is uniquely indexed by `(stock_code, trade_month)`, `(stock_code, trade_date)`, or `(stock_code, trade_time)` depending on the frequency of the data.

The **static tables** are static info about each stock, such as the list-date, delist-date, industry and so on. They remain static over a long period and thus is uniquely indexed by `stock_code` alone. By default, they will be updated on a daily basis, and your program will fetch them to update local cache if and only if the local cache timestamp is at least one day old.

The **stream tables** are data streams, most frequently along time. Raw text/news data for example is the simplest form of stream table, as they are ususally hard to be categorized into a specific stock. They will be uniquely indexed by `trade_month`, `trade_date`, or `trade_time` depending on the frequency of the data.

|Function Name|Table Type|Description|
|:--:|:--:|:--|
|[kline_day](https://github.com/zty200489/sifeng/wiki/sifeng.fetcher.kline_day)|cross-sectional|Chinese A-share stock market kline (HLOC), day frequency data.|
|[indicator_day](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|cross-sectional|Chinese A-share stock market indicators, day frequency data.|
|[baisc_info](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|static|The basic info of A-share stocks. eg. list-date, industry, name, etc.|

# sifeng.dl
## sifeng.dl.utils

The `utils` module provides some useful pre-configured tools for speeding up your research speed.

### Classes

|Name|Description|
|:--:|:--|
|[VerboseBase](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|The base class for all verbosers. A class that allow you to output intermediate log information when training.|
|[dl_trainer](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|The dl module trainer class.|
|[dl_evaluator](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|The dl module evaluator class.|

### Functions

|Name|Description|
|:--:|:--|
|[stat](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|Outputs information about the model, namely, its parameters, mem-useage and so on.|

## sifeng.dl.modules

Some custom made deep-learning modules.

### Transformers

|Name|Description|
|:--:|:--|
|[FeedForwardLayer](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|The feed-forward layer is simply a MLP layer, which consists of a non-linear function sandwiched between two linear layers.|
|[MultiheadedSelfAttentionModule](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|The multi-headed attention mentioned in [Attention Is All You Need](http://arxiv.org/abs/1706.03762).|
|[TransformerEncoderBlock](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|A full transformer encoder blocks, which consists of multiple self-attention module stacked together.|

### Positional Encodings

|Name|Description|
|:--:|:--|
|[AbsoluteSinusoidalPE](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|Absolute sinusoidal positional encoding. As is used in the origional paper [Attention Is All You Need](http://arxiv.org/abs/1706.03762)|
|[AbsoluteLearnablePE](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|The learnable parameter positional encoding, proposed by [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale](http://arxiv.org/abs/2010.11929)|

### Sparse Models

|Name|Description|
|:--:|:--|
|[MixtureOfExpertsBlock](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|Mixture of experts block, an inventive sparse model.|

# sifeng.bnn

## Bayesian Modules

[Bayesian neural networks](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS), unlike normal neural networks that calcuates specific values, calculates the distribution of the result. This makes it more robust against uneven data distributions or noise. You can find further information in [Weight Uncertainty in Neural Networks](http://arxiv.org/abs/1505.05424).

### Container

|Name|Description|
|:--:|:--|
|[Sequential](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|A sequential container, similar to `torch.nn.Sequential`.|

### Linear

|Name|Description|
|:--:|:--|
|[Linear](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|The bayesian linear transformation.|

## Losses

|Name|Description|
|:--:|:--|
|[BayesianLoss](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|The Bayesian loss compares the prior and posterior distribution of the parameters in the model to help bayesian models diffuse when faced with OOS data.|
|[ContinuousELBOLoss](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|The ELBO loss for regression (Continuous) tasks.|
|[DiscreteELBOLoss](https://github.com/zty200489/sifeng/wiki/WORK-IN-PROGRESS)|The ELBO loss for classification (Discrete) tasks.|
