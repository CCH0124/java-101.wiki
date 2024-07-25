在  OOP 中，類別是物件的藍圖或模板，使用它們來描述實體的類型。物件是有生命的實體，由類別創建。它們在其領域內包含某些狀態，並透過其方法呈現某些行為。

```java
class Volvo {

    // fields
    String type;
    String model;
    String brand;
    int speed;

    // constructor
    Volvo(String type, String model, String brand) {
        this.type = type;
        this.model = model;
        this.brand = brand;
    }
    
    // methods
    int increaseSpeed(int increment) {
        this.speed = this.speed + increment;
        return this.speed;
    }
   
}
```

上面是一台 Volvo 的類別。透過過該類別可以創建多台 Volvo 的車款，類別中使用變數保存狀態，透過建構函式創建一個實體物件。


類別是在編譯時編譯的，但物件是在運行時從類別創建。類別的物件稱為實例，使用建構函式創建並初始化它們

```java
Volvo xc40 = new Volvo("Volvo", "xc40 ", "xc40");
```
