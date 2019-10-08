# 1 AccountState
每一个账户由4个变量组成：
| 编号 | 变量名 | 介绍 |
| ---: | ---: | ---: |
| 1. | nonce | 交易流水号 |
| 2. | balance | ETH 余额 |
| 3. | stateRoot | 状态 merkle root |
| 4. | rlpEncoded | 合约代码 hash |


## 1.1 成员变量
    /* A value equal to the number of transactions sent
     * from this address, or, in the case of contract accounts,
     * the number of contract-creations made by this account */
    private final BigInteger nonce;

    /* A scalar value equal to the number of Wei owned by this address */
    private final BigInteger balance;

    /* A 256-bit hash of the root node of a trie structure
     * that encodes the storage contents of the contract,
     * itself a simple mapping between byte arrays of size 32.
     * The hash is formally denoted σ[a] s .
     *
     * Since I typically wish to refer not to the trie’s root hash
     * but to the underlying set of key/value pairs stored within,
     * I define a convenient equivalence TRIE (σ[a] s ) ≡ σ[a] s .
     * It shall be understood that σ[a] s is not a ‘physical’ member
     * of the account and does not contribute to its later serialisation */
    private final byte[] stateRoot;

    /* The hash of the EVM code of this contract—this is the code
     * that gets executed should this address receive a message call;
     * it is immutable and thus, unlike all other fields, cannot be changed
     * after construction. All such code fragments are contained in
     * the state database under their corresponding hashes for later
     * retrieval */
    private final byte[] codeHash;

    private byte[] rlpEncoded;

## 1.2 构造函数

    public AccountState(BigInteger nonce, BigInteger balance, byte[] stateRoot, byte[] codeHash)

    /* 根据编码后的数据构造 */
    public AccountState(byte[] rlpData)

# 2 Transaction Class
## 2.1 成员变量

    /* SHA3 hash of the RLP encoded transaction */
    private byte[] hash;

    /* a counter used to make sure each transaction can only be processed once */
    private byte[] nonce;

    /* the amount of ether to transfer (calculated as wei) */
    private byte[] value;

    /* the address of the destination account
     * In creation transaction the receive address is - 0 */
    private byte[] receiveAddress;

    /* the amount of ether to pay as a transaction fee
     * to the miner for each unit of gas */
    private byte[] gasPrice;

    /* the amount of "gas" to allow for the computation.
     * Gas is the fuel of the computational engine;
     * every computational step taken and every byte added
     * to the state or transaction list consumes some gas. */
    private byte[] gasLimit;

    /* An unlimited size byte array specifying
     * input [data] of the message call or
     * Initialization code for a new contract */
    private byte[] data;

    /**
     * Since EIP-155, we could encode chainId in V
     */
    private Integer chainId = null;

    /* the elliptic curve signature
     * (including public key recovery bits) */
    private ECDSASignature signature;

    /* 发送者的地址，通过签名反向计算 */
    protected byte[] sendAddress;

    /* Tx in encoded form */
    protected byte[] rlpEncoded;
    private byte[] rawHash;

## 2.2 构造函数

    /* 基本构造函数 - 解码后 */
    public Transaction(byte[] nonce, byte[] gasPrice, byte[] gasLimit, byte[] receiveAddress, byte[] value, byte[] data,
                       byte[] r, byte[] s, byte v, Integer chainId);

    /* 基本构造函数 - 编码后 */
    public Transaction(byte[] rawData)


## 2.3 基本函数
- rlpParse() 解码
- getEncoded() 编码并且计算sha3
- getEncodedRaw() 非签名编码
- verify()/validate() 交易数据合法校验
- sign() 签名
- getContractAddress() 如果是 deploy 指令，预先计算合约地址
- transactionCost() 估算 Gas 成本


# 3 TransactionReceipt Class
TransactionReceipt 类包括 Transaction，交易后状态，交易日志，bloom 过滤器，以及Gas费用等

## 3.1 成员变量

    private Transaction transaction;

    private byte[] postTxState ;
    private byte[] cumulativeGas ;

    private Bloom bloomFilter;
    private List<LogInfo> logInfoList = new ArrayList<>();

    private byte[] gasUsed ;
    private byte[] executionResult ;
    private String error = "";

    /* Tx Receipt in encoded form */
    private byte[] rlpEncoded;

## 3.2 构造函数
    // 解码并且构造
    public TransactionReceipt(final RLPList rlpList)

## 3.3 基本函数
    // RLP 编码
    public byte[] getEncoded(boolean receiptTrie) {

# 4 TransactionInfo Class
交易处理相关信息，包括TransactionReceipt, 以及二元组<blockhash, index>

当交易被确认之后，<blockhash, index> 表示所在区块hash，以及对应的index

当交易还在 pending 状态的时候, parentBlockHash 代表当前挖矿过程中的父区块 hash。

## 4.1 成员变量

    TransactionReceipt receipt;

    byte[] parentBlockHash; // 当 pending 状态

    byte[] blockHash;       // 当 confirmed 状态
    int index;

## 4.2 构造函数
    // 解码并且构造
    public TransactionInfo(byte[] rlp)

## 4.3 基本函数

    // RLP 编码
    public byte[] getEncoded()

# 5 BlockHeader Class

header 的变量分为几类: 
1. hash
   - parentHash 
   - unclesHash
   - stateRoot
   - txTrieRoot
   - receiptTrieRoot
   - mixHash 
2. address 
   - coinbase 
3. Integer
   - difficulty
   - number: 区块高度
   - gasLimit
   - gasUsed
   - nonce
4. BloomFilter 
   - logsBloom
5. Time
   - timestamp
6. data
   - extraData

## 5.2 构造函数

     public BlockHeader(byte[] encoded)
     public BlockHeader(byte[] parentHash, byte[] unclesHash, byte[] coinbase,
                 byte[] logsBloom, byte[] difficulty, long number,
                 byte[] gasLimit, long gasUsed, long timestamp,
                 byte[] extraData, byte[] mixHash, byte[] nonce)


## 5.3 基本函数
    // RLP 编码
    public byte[] getEncoded(boolean withNonce)



# 6 Block Class
一个区块包括区块头，一个叔块列表，一个交易列表。注意：并不直接包括 TransactionReceipt 列表

## 6.1 成员变量

    private BlockHeader header;

    /* Transactions */
    private List<Transaction> transactionsList = new CopyOnWriteArrayList<>();

    /* Uncles */
    private List<BlockHeader> uncleList = new CopyOnWriteArrayList<>();

    /* Private */
    private byte[] rlpEncoded;
    private boolean parsed = false;

## 6.2 构造函数

    public Block(byte[] rawData);
    public Block(byte[] parentHash, byte[] unclesHash, 
                 byte[] coinbase, byte[] logsBloom,
                 byte[] difficulty, long number, byte[] gasLimit,
                 long gasUsed, long timestamp,
                 byte[] extraData, byte[] mixHash, byte[] nonce,
                 List<Transaction> transactionsList, List<BlockHeader> uncleList) {


## 6.3 基本函数

    private synchronized void parseRLP() // 
    public BigInteger getCumulativeDifficulty() // 

# 7 BlockchainImpl Class
 The block validation algorithm in Ethereum is as follows:
 
 1. Check if the previous block referenced exists and is valid.
 2. Check that the timestamp of the block is greater than that of the referenced previous block and less than 15 minutes into the future
 3. Check that the block number, difficulty, transaction root, uncle root and gas limit (various low-level Ethereum-specific concepts) are valid.
 4. Check that the proof of work on the block is valid.
 5. Let S[0] be the STATE_ROOT of the previous block.
    Let TX be the block's transaction list, with n transactions.

    For all in in 0...n-1, set S[i+1] = APPLY(S[i],TX[i]).

    If any applications returns an error, or if the total gas consumed in the block
    up until this point exceeds the GASLIMIT, return an error.
1. Let S_FINAL be S[n], but adding the block reward paid to the miner.

2. Check if S_FINAL is the same as the STATE_ROOT. If it is, the block is valid; otherwise, it is not valid.

## 7.1 成员变量
1. 系统环境
   - SystemProperties config = SystemProperties.getDefault();
   - @Autowired CommonConfig commonConfig;
2. 数据层
   - @Autowired @Qualifier("defaultRepository") Repository repository; // [database]/blockchain
   - @Autowired BlockStore blockStore;
   - HeaderStore headerStore = null;
   - @Autowired TransactionStore transactionStore;
   - @Autowired StateSource stateDataSource;
3. 账本状态模型
   - Block bestBlock;
   - BigInteger totalDifficulty = ZERO;
   - @Autowired PendingState pendingState;
   - @Autowired DependentBlockHeaderRule parentHeaderValidator;
4. 模块间通信
   - @Autowired EthereumListener listener;
   - @Autowired ProgramInvokeFactory programInvokeFactory;
   - @Autowired VMHook vmHook;
5. 管理
   - @Autowired AdminInfo adminInfo;
   - @Autowired EventDispatchThread eventDispatchThread;
   - @Autowired SyncManager syncManager;
   - @Autowired PruneManager pruneManager;
   - @Autowired DbFlushManager dbFlushManager;






@Autowired
private VMHook vmHook;
## 7.2 构造函数

## 7.3 基本函数

# 8 BlockChain Class

## 7.1 成员变量

## 7.2 构造函数

## 7.3 基本函数

