# 简介

TransactionStore 用于存储 Transaction 和 TransactionReceipt

## TransactionStore class 继承结构
- AbstractChainedSource

- SourceChainBox

- ObjectDataSource

- TransactionStore


## 数据源
使用 "transactions" 为掩码：commonConfig.cachedDbSource("transactions")

