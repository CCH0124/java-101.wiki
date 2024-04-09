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
