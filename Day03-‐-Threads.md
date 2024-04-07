## 建立一個 Thread
1. 創建
```java
// 創建
        Thread t = new Thread("t1"){
            @Override
            public void run() {
                // TODO Auto-generated method stub
                // Create Task
                log.debug("Hello");
            }
        };
// 執行
        t.start();
// 2021-07-03 21:32:08 DEBUG [t1] c.ThreadTest - Hello  
// 2021-07-03 21:32:08 DEBUG [main] c.ThreadTest - Main Running
```

2. Runnable 和 Thread

將線程(Thread)和執行任務(Runnable)分開

```java
public class RunnableExample {
    public static void main(String[] args) {
        Runnable runnable = new Runnable(){
            @Override
            public void run() {
                log.info("Runnable...");
            }
        };

        Thread t = new Thread(runnable, "t1");

        t.start();

        log.info("Main ...");
    }
}

//[main] INFO c.RunnableTest - Main ...
//[t1] INFO c.RunnableTest - Runnable...
```

Thread 與 Runnable 關係

- Runnable 更容易和高等級 API 配合
- Runnable 脫離 Thread 繼層體系會更靈活

3. lambda

```java
public class LambdaExample {
    public static void main(String[] args) {
        Runnable r = () -> log.info("Lambda example 1...");
        Thread t = new Thread(r, "lambda01");
        t.start();

        Thread t2 = new Thread(() -> {log.info("Lambda example 2");}, "lambda02");
        t2.start();
    }
}
//[lambda01] INFO c.LambdaTest - Lambda example 1...
//[lambda02] INFO c.LambdaTest - Lambda example 2
```

4. FutureTask 配合 Thread

FutureTask 可以接收 Callable 類型參數，用來處裡有返回結果的情況。

```java
public class FutureTaskExample {
    public static void main(String[] args) throws InterruptedException, ExecutionException {
        FutureTask<Integer> task = new FutureTask<>(
                new Callable<Integer>() {

                    @Override
                    public Integer call() throws Exception {
                        // TODO Auto-generated method stub
                        log.info("running...");
                        Thread.sleep(1000);

                        return 100;
                    }
                }
        );
        Thread t = new Thread(task, "FutureTaskTest");
        t.start();
        log.info("Get: {}", task.get());
    }
}
//[FutureTaskTest] INFO c.FutureTaskTest - running...
//[main] INFO c.FutureTaskTest - Get: 100
```

## 原理之線程運行

### stack 與  stack frame 
`JVM` 由堆、棧、方法區所組成，其中線程就是儲存在棧中。每個線程啟動後，虛擬機就會分配一塊棧記憶體
- 每個 stack 由多個 `stack frame` 組成，對應著每次方法調用十所佔用內存
- 每個線程只能有一個活動 `stack frame`，對應著當前正在執行的那個方法
>每個線程都有自己的 `stack` 而互不干擾

### Thread Context Switch

可能因某種原因導致當前 CPU 步在執行當前的線程，轉而執行另一個線程。原因可能是
- 線程的 CPU 時間片使用完了
- 垃圾回收
- 有更高優先級的線程需要處裡
- 線程自行調用 `sleep`、`yield`、`wait`、`join`、`park`、`synchronized`、`lock` 等方法

只要觸發 `Context Switch`，作業系統就會保存當前的線程狀態，並透過 `Program Counter Register` 恢復要執行的線程狀態。該狀態會包含程式計數器、虛擬機中每個 `Stack Frame` 訊息（局部變量、返回地址等）。頻繁切換 `Context Switch` 會有性能的影響。

## Thread Pool

Thread Pool 是一組已建立且隨時可用的線程。好處有
- 不需要手動 create、start 或 join 執行緒
- 在應用程式中實現並發

下圖為一個示意圖，大小為 3 個執行緒，任務佇列為 5 個 Runnable 物件

![geeksforgeeks](https://media.geeksforgeeks.org/wp-content/uploads/Thread_Pool.jpg)

## ExecutorService

是一個非同步任務執行引擎。一般來說，ExecutorService 會自動提供一個 Thread Pool 和一個用於向其指派任務的 API。這個功能提供了一種非同步執行任務並傳回結果的方式，與執行緒相比要簡單得多。

![](https://media.licdn.com/dms/image/D4E12AQF154MYotES_Q/article-cover_image-shrink_720_1280/0/1658029194332?e=1717632000&v=beta&t=ZWW4_8pQeVuhRpuJxQu6IMI7bzoHvHPikkuPveBE6N0)

任何時候客戶端向 ExecutorService 提交任務，該任務都將放置在工作佇列(Task Queue)中。一旦工作被放入工作佇列中，會產生一個 Future 物件。Thread Pool 中的一個執行緒就會取出該任務並執行任務，並將結果放入完成佇列(圖中未提及)中，然後客戶端使用 Future 從中讀取結果。這是 ExecutorService 、Thread Pool 和 Future 如何在 Java 協同工作中提供基於任務的並行性。

總體 `ExecutorService` 工作流程
1. 提交 1 或多個任務並傳回這些任務的 Future 物件
2. 管理任務和執行程式服務本身的生命週期，例如中斷池中的工作執行緒。 
3. ExecutorService 實例可以處於三種狀態之一 
- Running：透過工廠方法創建後
- Shutting Down：正常或突然關閉後
- Terminated：任務已經完成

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