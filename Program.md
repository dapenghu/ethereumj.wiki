# 介绍
VM 是一个全局的 singleton, 是无状态的，负责管理 EVM 的通用逻辑：
- 校验并且解释指令集，
- 计算 Gas
- 堆栈内存检查
- 单步执行各个指令

Program 类似线程执行环境，是 request 级别的对象，针对每一个 transaction, 负责内存管理、计数器、代码数据段等

ProgramInvoke 保存 request 请求的相关数据

# 数据结构
## 系统环境变量
| 类型 | 变量 | 说明 |
| ---: | ---: |  ---: | 
| SystemProperties | config | 系统配置参数 |
| CommonConfig | commonConfig | DB Source, Repository 等 Bean
| EthereumListener | listener | 生命周期事件监听 | 

## 事件管理
| 类型 | 变量 | 说明 |
| ---: | ---: |  ---: | 
| VMHook vmHook | ||
| ProgramOutListener | listener | |
| ProgramTraceListener | traceListener | |
| ProgramStorageChangeListener | storageDiffListener |
| CompositeProgramListener | programListener |

## 区块链环境变量
| 类型 | 变量 | 说明 |
| ---: | ---: |  ---: | 
| BlockchainConfig | blockchainConfig | 区块链配置和处理逻辑
| Repository | originalRepo | 原有 world state
| Transaction | transaction | 交易

## 内存管理
| 类型 | 变量 | 说明 |
| ---: | ---: |  ---: | 
| Stack | stack | 栈内存
| Memory | memory | 堆内存
| Storage | storage | 持久存储
| byte[] | returnDataBuffer | 函数返回数据

## 任务处理
| 类型 | 变量 | 说明 |
| ---: | ---: |  ---: | 
| ProgramInvoke | invoke | 负责处理 opcode
| ProgramResult | result | 任务处理结果
| byte[] | ops | 
| byte[] | codeHash | |
| int | pc | 代码计数器，当前指令指针
| byte | lastOp |
| boolean | stopped | 停机标志
