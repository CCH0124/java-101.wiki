並發(Concurrency)同一時間是兩個或多個任務可以同時運行的概念。在 java 中是使用 `thread` 來實作。可以是一個或多個核心來做。

![image](https://github.com/CCH0124/thread-101/assets/17800738/e2729851-9f74-4e73-8364-57e617825986)

在多核環境下，同一時間每個 Core 都可以執行不同的執行續內容，這就是 `Parallel`。由多個核心來做。

![image](https://github.com/CCH0124/thread-101/assets/17800738/08bc69f1-4455-41f3-8c89-7e433570a06a)

`Parallel` 主要會涉及以下
- 解偶問題，讓其變成子問題
- 依序執行這些子問題
- 將這些單獨子問題的結果合併為一個結果

整個過程也稱為 **Fork/Join**

>**Concurrent 是同一時間應對多件事情的能力 Parallel 是同一時間動手做多件事情的能力**





從方法調用角度看，如果

- 需要等待返回結果，才能繼續運行就是同步
- 不需要等待返回結果，就能繼續運行就是異步

在真實應用程式中，`Thread` 正常需要相互交互
- 分享物件或是訊息佇列
相對的會存在一些問題，
- Race Condition
- DeadLock 等