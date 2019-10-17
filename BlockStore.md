
# 基本介绍
区块的存储分为两个表:
- "block":  blockHash --> Block 数据库：可以根据 hash 直接查找区块数据
- "index":  区块高度 --> List<BlockInfo> 数据库，用于存储有可能分叉的区块链

    @Bean
    public BlockStore blockStore(){
        commonConfig.fastSyncCleanUp();
        IndexedBlockStore indexedBlockStore = new IndexedBlockStore();
        Source<byte[], byte[]> block = commonConfig.cachedDbSource("block");
        Source<byte[], byte[]> index = commonConfig.cachedDbSource("index");
        indexedBlockStore.init(index, block);

        return indexedBlockStore;
    }


## IndexedBlockStore

## 集成结构
- BlockStore: 接口
- AbstractBlockstore: 
- IndexedBlockStore: 实现类