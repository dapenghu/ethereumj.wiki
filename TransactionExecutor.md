# 数据结构
## 系统环境变量

| 类型 | 变量 | 说明 |
| ---: | ---: |  ---: | 
| SystemProperties | config | 系统配置参数 |
| CommonConfig | commonConfig | DB Source, Repository 等 Bean
| EthereumListener | listener | 生命周期事件监听 | 

## 区块链环境变量
| 类型 | 变量 | 说明 |
| ---: | ---: |  ---: | 
| BlockchainConfig | blockchainConfig | 区块链配置和处理逻辑
| Block | currentBlock | 当前区块数据
| byte[] | coinbase | 矿工地址
| Repository | track | 当前 world state 
| Repository | cacheTrack | account state 缓存
| BlockStore | blockStore | block DAO

## EVM 环境变量
| 类型 | 变量 | 说明 |
| ---: | ---: |  ---: | 
| VM | vm | 虚拟机
| Program | program | 代码执行环境
| ProgramInvokeFactory | programInvokeFactory | 

## 输入输出

| 类型 | 变量 | 说明 |
| ---: | ---: |  ---: | 
| Transaction | tx | 待处理交易
| long | gasUsedInTheBlock | 
| boolean | readyToExecute | 
| String | execError | 
| TransactionReceipt | receipt | 交易回执
| ProgramResult | result | 交易结果

# Transaction 处理流程
处理模式：

- 本地模拟模式 localCall
- 线上运行模式

## init()
在交易运行之前做基本的合法性检查，包括

- 区块的 Gas 额度是否充足
- 交易的 Gas 是否充足
- nonce 是否正确
- sender 余额是否充足
- 交易签名是否正确

如果检查通过，那么 readyToExecute = true。
另外，在localCall 模式下，默认是都通过的。

## execute()/create()/call()

- 增加 nonce
- 预支 gas 费
- 判断是否为合约创建消息，根据情况调用 create() 或者 call()

## create()
- 生成合约地址，并且检查是否可用
- 
## call()
不论是合约调用还是单纯的transfer，都先完成交易转账
- 普通转账
- 系统合约调用
- 用户合约调用

    构建ProgramInvoke，VM，和 Program，准备执行职能合约。

## go()

## finalization()
