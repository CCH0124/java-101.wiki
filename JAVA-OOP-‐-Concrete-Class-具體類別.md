具體類別是使用 `new` 關鍵字來建立實例的類別。

下面是一個類別，其實做了方法，因此可以稱具體類別。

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

    Volvo() {
    }
    
    // methods
    int increaseSpeed(int increment) {
        this.speed = this.speed + increment;
        return this.speed;
    }
    
}
```
可以透過以下實例化
```java
Volvo car = new Volvo();
```

在 JAVA 中，並非所有類型都實作所有方法。對於抽象類別或是介面的類別可以更靈活設計要建立的領域模型。

1. Interface 介面

其是類別的藍圖。從他特性來說，也是未實現的方法的集合。也因為存在未實現方法，因此不能實例化。在 JDK 中 `Map`、`List` 和 `Set` 等都是一個介面。

```java
interface Driveable {
    void honk();
    void drive();
}
```

2. Abstract class 抽象類別

抽象類別也是具有未實作方法的類，儘管它實際上可以同時具有這兩種方法。也因為存在未實作方法，將無法使用 `new` 的關鍵字進行實例化。 JDK 中的抽象類別的一些範例是 `AbstractMap` 或 `AbstractList`。

```java
public abstract class Vehicle {
    public abstract String honk();

    public String drive() {
        return "zoom";
    }
}
```