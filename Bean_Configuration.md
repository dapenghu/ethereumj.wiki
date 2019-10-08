# 1 CommonConfig 定义的 Beans
CommonConfig 的 Bean 大部分是关于存储、配置、数据校验类。
所有的 DBSource 保存在 Set dbSources 中，包括"header", "blockchain", "peers"

## 1.1 配置类
- SystemProperties

SystemProperties.getSpringDefault();

## 1.2 Repository 类 Bean
- @Primary Repository

    new RepositoryWrapper();
- Repository defaultRepository()

    new RepositoryRoot(stateSource(), null)
- @Scope("prototype") Repository repository(byte[] stateRoot)

    new RepositoryRoot(stateSource(), stateRoot)

## 1.3 Source 类 Bean
- Source<byte[], byte[]> trieNodeSource()

- StateSource stateSource()

- @Scope("prototype") Source<byte[], byte[]> cachedDbSource(String name)

- @Scope("prototype") Source<byte[], byte[]> blockchainSource(String name)

- AbstractCachedSource<byte[], byte[]> blockchainDbCache()

- @Scope("prototype") @Primary DbSource<byte[]> keyValueDataSource()

    底层数据源：inmem，leveldb，或者 rocksdb

- @Scope("prototype") LevelDbDataSource levelDbDataSource()

- @Scope("prototype") RocksDbDataSource rocksDbDataSource()

- DbSource<byte[]> headerSource()

- HeaderStore headerStore()

- Source<byte[], ProgramPrecompile> precompileSource()

- DbSource<byte[]> blockchainDB()

- PeerSource peerSource()

## 1.4 数据管理Bean
- DbFlushManager dbFlushManager()
- BlockHeaderValidator headerValidator()
- ParentBlockHeaderValidator parentHeaderValidator()

## 1.5 Listener Bean
- CompositeEthereumListener ethereumListener()

# 2 DefaultConfig 定义的 Bean

- BlockStore blockStore()
- TransactionStore transactionStore()
- PruneManager pruneManager()

# 3 @Component 定义的 Beans

## 3.1 Package cli
- CLIInterface

## 3.2 Package core
- BlockchainImpl
- EventDispatchThread
- PendingStateImpl

## 3.3 Package db
- RepositoryWrapper
- TransactionStore

## 3.4 Package facade
- EthereumFactory
- EthereumImpl

## 3.5 Package manager
- AdminInfo
- BlockLoader
- WorldManager

## 3.6 Package mine
- BlockMiner

## 3.7 Package net
- @Scope("prototype") MessageQueue

### 3.7.1 Package net.client
- ConfigCapabilities
- PeerClient

### 3.7.2 Package net.eth.handler
- @Scope("prototype") Eth62
- @Scope("prototype") Eth63
- EthHandlerFactoryImpl

### 3.7.3 Package net.message
- StaticMessages

### 3.7.4 Package net.p2p
- @Scope("prototype") P2pHandler

### 3.7.5 Package net.rlpx
- @Scope("prototype") HandshakeHandler
- @Scope("prototype") MessageCodec

### 3.7.6 Package net.rlpx.discover
- NodeManager
- PeerConnectionTester
- UDPListener

### 3.7.7 Package net.server
- @Scope("prototype") Channel
- ChannelManager
- @Scope("prototype") EthereumChannelInitializer
- PeerServer
- WireTrafficStats

### 3.7.8 Package net.ssh
- @Scope("prototype") ShhHandler
- WhisperImpl

### 3.7.9 Package net.bzz
- @Scope("prototype") BzzHandler

### 3.7.10 Package net.swarm
- NetStore

## 3.8 Package solidity.compiler
- SolidityCompiler

## 3.9 Package syc
- @Scope("prototype") BlockBodiesDownloader
- @Scope("prototype") FastSyncDownloader
- FastSyncManager
- HeadersDownloader
- @Scope("prototype") ReceiptsDownloader
- SyncManager
- SyncPool

## 3.10 Package vm
### 3.10.1 Package vm.hook
- RootVmHook

### 3.10.2 Package vm.program.invoke
- ProgramInvokeFactoryImpl

