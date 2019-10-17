## 区块存储
- BlockSummary add(Repository repo, final Block block)

    一个区块被确认之后，将 Block 写入本地存储，同时计算矿工奖励、收集交易回执，更新挖矿难度等等

- void storeBlock(Block block, List<TransactionReceipt> receipts)

    存储区块头和交易回执

- 