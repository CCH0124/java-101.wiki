
## Fork/Join
繼層 `ExecutorService`，設計於資料並行(Data Parallelism)。`ExecutorService` 設計於任務並行。

### 資料並行
給定其中的任務接著被遞歸分割成子任務單元，它達到最小可能的大小並並行執行這些任務。

![](https://media.geeksforgeeks.org/wp-content/uploads/20210404122934/forkjoin.png)

1. 將任務拆分為子任務
2. 並行解決子任務
- 子任務可以在不同的核心上並行運行
- 子任務也可以在單一核心上的不同執行緒中並發運行
3. 等待他們完成 
- `join()` 等待子任務完成 
4. 合併結果。 
- 任務使用對 `join()` 的呼叫將子任務結果合併在一起

下圖為計算 0 到 100000 的合

![](https://miro.medium.com/v2/resize:fit:828/format:webp/0*jGcubtoSrD2zWZfr.png) 

From https://medium.com/@cs.vivekgupta/overview-of-fork-join-framework-core-of-parallelism-in-java-35f4a4cc8c3b