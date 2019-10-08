# 交易处理

- **TransactionExecutor** 

- **VM**
- **Program**
- **ProgramInvoke**

## 交易处理主逻辑

## 合约处理主逻辑
    VM.play() {
        onHookEvent("start play");
        while(!program.isStopped()){
            VM.step();
        }
        onHookEvent("stop play");
    } 
