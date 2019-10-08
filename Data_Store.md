# Repository 接口
账本数据库的访问接口，类的层级结构如下

- interface facade.Repository
  - interface core.Repository
    - vm.program.Storage
    - db.RepositoryWrapper
    - db.RepositoryImpl
      - db.RepositoryRoot
- facade.Repository： 账本数据库 readable 接口
- core.Repository:    账本数据库 writable 接口，a snapshot of the repository
- vm.program.Storage: 更新账本数据库的时候，调用 Listener，通知相关模块
- db.RepositoryWrapper：封装了 BlockchainImpl, 对账本数据的访问转发给 BlockchainImpl.getRepository()
- db.RepositoryImpl: 

    保存临时的数据操作，分别存储 accout state, code, account storage。
    Repository parent 代表已经固定的snapshot，所有的改动在本缓存中记录。
- db.RepositoryRoot：代表账本的一个 snapshot 

# Source 接口
Source 代表一个 key-value 数据源，提供ket, set, delete操作。
同时多个 Source 可以级联，提供 flush() 函数将本层的数据冲到底层 Source。

Interface 层次结构:
- Source (org.ethereum.datasource)

    这是根Interface
  - BatchSource (org.ethereum.datasource)

    支持同时更新多个 key-value

    - DbSource (org.ethereum.datasource) 

        增加数据库相关的操作

  - CachedSource (org.ethereum.datasource)

    在底层 Source 上增加一个 Cache 层

    - BytesKey in CachedSource (org.ethereum.datasource)
  - Trie (org.ethereum.trie)

    Trie 类型的 key-value 存储

  - HashedKeySource (org.ethereum.datasource)

# 数据库类 DbSource

- HashMapDBSimple : 基于内存单线程的的Source
- HashMapDB :       基于内存支持多线程的的Source
- LevelDbDataSource : 基于 LevelDb 的Source
- RocksDbDataSource : 基于 RocksDb 的Source


## AbstractChainedSource 层次结构
  - AbstractChainedSource (org.ethereum.datasource)

    级联 Source，每一个AbstractChainedSource 都有一个 parent Resource

    - AbstractCachedSource (org.ethereum.datasource)

        可以跟踪 Key-Value Cashe 的大小.
        
      - ReadCache (org.ethereum.datasource)
        - BytesKey in ReadCache (org.ethereum.datasource)
      - WriteCache (org.ethereum.datasource)
        - BytesKey in WriteCache (org.ethereum.datasource)
      - AsyncWriteCache (org.ethereum.datasource)
        - Anonymous in cachedDbSource() in CommonConfig (org.ethereum.config)
        - Anonymous in StateSource() in StateSource (org.ethereum.db)
    - BloomedSource (org.ethereum.datasource)
    - SourceChainBox (org.ethereum.datasource)
      - StateSource (org.ethereum.db)
      - ReadWriteCache (org.ethereum.datasource)
        - StorageCache in RepositoryRoot (org.ethereum.db)
        - BytesKey in ReadWriteCache (org.ethereum.datasource)
          - MultiCache (org.ethereum.datasource)
            - MultiStorageCache in RepositoryRoot (org.ethereum.db)
            - Anonymous in startTracking() in RepositoryImpl (org.ethereum.db)
      - ObjectDataSource (org.ethereum.datasource)
        - TransactionStore (org.ethereum.db)
    - CountingBytesSource (org.ethereum.datasource)
    - JournalSource (org.ethereum.datasource)
    - XorDataSource (org.ethereum.datasource)
    - SourceCodec (org.ethereum.datasource)
    - KeyOnly in SourceCodec (org.ethereum.datasource)
    - ValueOnly in SourceCodec (org.ethereum.datasource)
    - BytesKey in SourceCodec (org.ethereum.datasource)

## Trie 类型 key-value 数据源
  - Trie (org.ethereum.trie)
    - TrieImpl (org.ethereum.trie)
      - SecureTrie (org.ethereum.trie)

AbstractCachedSource

DbSource

# LevelDB Database Instance

## Level 0: File System
在配置 $database.dir 指定的目录中有以下3个 LevelDb 数据库

- blockchain
- peers 
- headers

## Level 1: DAO of LevelDB Storage
- blockchain

    @Bean
    public DbSource<byte[]> blockchainDB() {
        DbSettings settings = DbSettings.newInstance()
                .withMaxOpenFiles(systemProperties().getConfig().getInt("database.maxOpenFiles"))
                .withMaxThreads(Math.max(1, Runtime.getRuntime().availableProcessors() / 2));

        return keyValueDataSource("blockchain", settings);
    }

  - repository chain:
  
    RocksDbDataSource

- headers

    @Bean
    @Lazy
    public DbSource<byte[]> headerSource() {
        return keyValueDataSource("headers");
    }

- peers

    @Bean
    @Lazy
    public PeerSource peerSource() {
        DbSource<byte[]> dbSource = keyValueDataSource("peers");
        dbSources.add(dbSource);
        return new PeerSource(dbSource);
    }

## Level 2: Repository Cache
- blockchainDbCache

    @Bean
    public AbstractCachedSource<byte[], byte[]> blockchainDbCache() {
        WriteCache.BytesKey<byte[]> ret = new WriteCache.BytesKey<>(
                new BatchSourceWriter<>(blockchainDB()), WriteCache.CacheType.SIMPLE);
        ret.setFlushSource(true);
        return ret;
    }
  - repository chain:

    WriteCache.BytesKey --> BatchSourceWriter --> RocksDbDataSource

- trieNodeSource

    @Bean
    public Source<byte[], byte[]> trieNodeSource() {
        DbSource<byte[]> db = blockchainDB();
        Source<byte[], byte[]> src = new PrefixLookupSource<>(db, NodeKeyCompositor.PREFIX_BYTES);
        return new XorDataSource<>(src, HashUtil.sha3("state".getBytes()));
    }

## Level 3: Spring Beans
- CommonConfig
**底层数据库框架**
  - RocksDB 
  - @Scope("prototype") RocksDbDataSource : 目录、锁、备份、读写、生命周期管理、前缀查询、单例模式
  - @Scope("prototype") @Primary DbSource<byte[]> keyValueDataSource()：识别 DB类型(Mem, LevelDb, RocksDb)
  - DbSource<byte[]> blockchainDB()：DB配置、
  - PeerSource peerSource()
  - DbSource<byte[]> headerSource()

| 层级 | Beans| 功能描述 |
| ----: | ----: | :---- |
| 0 | RocksDB | LevelDb 驱动类 |
| 1 | RocksDbDataSource | 封装 DB 目录，锁、备份、读写、生命周期管理、前缀查询、单例模式等功能 |
| 2 | keyValueDataSource() | 识别 DB类型： Mem, LevelDb, RocksDb |
| 3 | blockchainDB() | 设置db name = “blockchain”， 设置 LevelDb 配置属性 |
| 3 | headerSource() | 设置db name = “headers”，设置 LevelDb 配置属性 |
| 3 | peerSource() | 设置db name = “peers”，设置 LevelDb 配置属性 |

**基于 Source 的缓存、批处理、掩码等功能层框架**
  - AbstractChainedSource()
  - BatchSourceWriter()

| 层级 | Parent Class | Class Name | 功能描述 |
| ----: | ----: | :---- | :----|
| 1 | Object | AbstractChainedSource | 管理是否级联 flash 请求的开关 |
| 2 | AbstractChainedSource | BatchSourceWriter | 定义写缓存区，读请求访问底层 source |
| 2 | AbstractChainedSource | AbstractCachedSource  | 管理缓存的大小 |
| 2 | AbstractChainedSource | XorDataSource  | 定义key的掩码 |
| 2 | AbstractChainedSource | SourceChainBox  | 缓冲区列表，只对最后一个缓冲区执行读写操作; 反向顺序执行 flash 操作 |
| 3 | SourceChainBox | StateSource  |  |
| 3 | AbstractCachedSource | WriteCache | 定义同步线程安全写缓存，当 flash 的时候，同步到底层 source。 |
| 3 | AbstractCachedSource | AsyncWriteCache | 定义异步线程安全写缓存，当 flash 的时候，同步到底层 source。 有两个交替使用的 WriteCache |
| 4 | WriteCache | WriteCache.BytesKey<> | 以 byte[] 为 key 的 WriteCache |

- AbstractChainedSource | 管理是否级联 flash 请求的开关
  - BatchSourceWriter | 定义写缓存区，支持批处理 flash 缓存
  - XorDataSource  | 定义key的掩码 
  - JournalSource | 分期缓存，
  - SourceChainBox  | 缓冲区列表，只对最后一个缓冲区执行读写操作; 反向顺序执行 flash 操作 |
    - StateSource 
  - AbstractCachedSource  | 管理缓存的大小 
    - ReadCache | 线程安全的读缓存 |
      - ReadCache.BytesKey<> | 以 byte[] 为 key 的 ReadCache |
    - WriteCache | 定义同步线程安全写缓存，当 flash 的时候，同步到底层 source。 |
      - WriteCache.BytesKey<> | 以 byte[] 为 key 的 WriteCache |
    - AsyncWriteCache | 定义异步线程安全写缓存，flash 缓存到底层 source。 有两个交替使用的 WriteCache |
 

**基于 blockchainDB() 与缓存层的组合**
  - AbstractCachedSource<byte[], byte[]> blockchainDbCache()
  - @Scope("prototype") Source<byte[], byte[]> blockchainSource(String name)
  - @Scope("prototype") Source<byte[], byte[]> cachedDbSource(String name)
  - DbFlushManager dbFlushManager()

|  DB Source | 缓存封装 | Bean name | 功能描述 |
| ----: | :---- | :----| :--- |
|  blockchainDB() | BatchSourceWriter --> WriteCache.BytesKey | blockchainDbCache | "blockchain" 封装两层写缓存  |
|  blockchainDB() | BatchSourceWriter --> WriteCache.BytesKey --> XorDataSource | blockchainSource(mask) | "blockchain" 封装两层写缓存，并且指定掩码 |
|  blockchainDB() | BatchSourceWriter --> WriteCache.BytesKey --> XorDataSource --> AsyncWriteCache | cachedDbSource(mask) | "blockchain" 封装三层写缓存，支持批处理、线程安全、异步处理、指定掩码mask | 

**面向模型的DAO**
- state： 账本数据
  - Bean trieNodeSource(): 
    - DB Source : blockchainDB
    - 缓存封装: PrefixLookupSource --> XorDataSource("state")
    - 解释：无缓存、支持前缀+掩码访问，

  - Bean stateSource(): 

  - Source<byte[], ProgramPrecompile> precompileSource()

  - StateSource stateSource()

        StateSource stateSource = new StateSource(blockchainSource("state"),
                systemProperties().databasePruneDepth() >= 0);

        StateSource --> XorDataSource("state") --> WriteCache.BytesKey --> BatchSourceWriter<> --> blockchainDB()
- header:
  - headerSource | keyValueDataSource("headers")
  - HeaderStore headerStore()


  - BlockStore blockStore()

        IndexedBlockStore indexedBlockStore = new IndexedBlockStore();
        Source<byte[], byte[]> block = commonConfig.cachedDbSource("block");
        Source<byte[], byte[]> index = commonConfig.cachedDbSource("index");
        indexedBlockStore.init(index, block);
  - TransactionStore transactionStore()
        commonConfig.cachedDbSource("transactions");







- DefaultConfig 定义的 Bean
  - PruneManager pruneManager()

- Component
  - RepositoryWrapper
  - TransactionStore = cachedDbSource("transactions")




