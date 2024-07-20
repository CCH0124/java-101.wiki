Java Interfac(介面)是一種抽象類型，包含方法和常數變數的集合，用於實現抽象、多態和多重繼承。

```java
package org.example.interfaceclasses.simple;

public interface Vehicle {
    String denied = "TAIWAN";

    default void description() {
        System.out.println("Vehicle description");
    }
    // Abstract method
    void engine();
    // Abstract method
    int price();

    static boolean manufacturer(String name) {
        if (denied.equals(name.toUpperCase())) {
            return false;
        }

        return true;
    }
}
```
類別可使用 `implements` 關鍵字對介面進行實作。

```java
package org.example.interfaceclasses.simple;

public class Volvo implements Vehicle{

    @Override
    public void engine() {
        System.out.println("B420T11");
    }

    @Override
    public int price() {
        return 500;
    }
    
}

```
> Java 介面也代表 IS-A 關係。

## 介面的規則

在介面中，可以使用： 
- 常量變數 
- 抽象方法 
- 靜態方法 
- 預設方法

需要注意：
- 介面無法實例化
- 介面可以是空的，當中沒有方法或變數
- 介面不能定義使用 `final`，它會導致編譯器錯誤
- 介面宣告都應具有 `public` 或 `default` 存取關鍵字，編譯器會自動加入 `abstract` 
- 介面中方法無法使用 `protected` 或 `final` 關鍵字
- 根據定義，介面變數是 public、static 和 final，不允許改變其可見性

> Java 9 之後，在介面中可定義私有方法設計

Java 類別支援單繼承。然而，透過使用介面，可以實現多重繼承。

多態是物件在運行時採取不同形式的能力。即，它是在運行時執行與特定物件類型相關的重寫方法。


