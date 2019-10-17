# Repository 类组织结构
Repository 代表 world state 数据库的访问接口，可以对账户的余额、代码、存储数据、等进行读写操作。

有些 Repository 实现内部有缓存，写操作暂时由缓存管理。
如果写入成功，那么flash到底层 Repository，如果失败，通过丢弃缓存实现回滚的效果，不影响底层 Repository 的数据。
这样多个 Repository 就构成一个缓存的单向链条。

parent --> current

类的层级结构如下

- facade.Repository 
  
  在某个特定的snapshot 基础上，定义 account 数据的 read 接口: 
  - get balance, 
  - get nonce, 
  - get code, 
  - get storage

- core.Repository 
  
  在某个特定的snapshot 基础上，定义 account 数据的 write 接口: 
    - create/delete account, 
    - update balance, nonce, code, storage
    - commit, rollback, 
    - create cache, flush cache
    - clone, change to new snapshot

- db.RepositoryRoot
    
    RepositoryImpl 是缓存层，RepositoryRoot 是底层的数据层。
    在底层数据层 stateDS 的基础上，RepositoryRoot 的缓存结构是这样的

                                  stateDS
                                  /      \    
                           trieCache     codeCache
                           (WriteCache)  (WriteCache)
                           /       \
                   stateTrie      composingSrc
                (SecureTrie)      (SourceCodec)
                        /             \
          accountStateCodec          storageTrie
          (SourceCodec)              (SecureTrie)
                    /                    \
         accountStateCache             SourceCodec
         (ReadWriteCache)                  \
                                           StorageCache
                                           (ReadWriteCache)

    - codeCache: 用于保存二进制Code，由于 Code 是静态不可变的，不需要使用 Trie 结构
    - trieCache: 在 stateDS 基础上包装一层 WriteCache
      - stateTrie: 在 trieCache 基础上包装一层 Trie 结构，用于管理 AccountState
        - accountStateCodec: 通过序列化器，适配 byte[] 与 AccountState，SourceCodec 引进序列化器，适配 AccountState 的对象访问接口。
        - accountStateCache: 在 accountStateCodec 的基础上增加 Read、Write Cache。
      - composingSrc: StorageTrie 是 StateTrie 的子树，需要对 Key 进行渲染，增加StateKey为前缀。
        - storageTrie: 在 composingSrc 的基础上构建 Trie 结构
        - StorageCache: 通过序列化器，适配 byte[] 与 StorageKey 与 StorageValue

    最终得到的3个子缓存：accountStateCache，StorageCache，codeCache，分别负责管理AccountState，AccountStorage，Code

- db.RepositoryImpl

    代表对 account 数据库的写操作缓存，相对于下一层的Repository，所有操作写入一下3个缓存：
    - accountCache: 账户缓存 
    - codeCache: 代码缓存
    - storageCache: 账户存储缓存

- vm.program.Storage
    
    针对某一个 Repository 中的某一个 address，访问并管理对应 Account State

- db.RepositoryWrapper

- db.RepositoryWrapper：封装了 BlockchainImpl, 对账本数据的访问转发给 BlockchainImpl.getRepository()


# RepositoryRoot 介绍
代表一个 merkle root 对应的一个 world state snapshot。

Ethereum 一共有4个MPT：transaction list MPT，transaction receipt MPT，world state MPT，account storage MPT。

## 数据结构
### 输入变量
- Source<byte[], byte[]> stateDS ：KV 数据源
- byte[] root：merkle root hash

### 内部数据结构
- Trie<byte[]> stateTrie: Merkle Patricia tree of world states.

## 功能函数