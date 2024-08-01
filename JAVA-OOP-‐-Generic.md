## Method

使用方法編寫泛型方法，使不同類型的參數來呼叫它們。編譯器將確保使用的任何類型的正確性。

泛型方法的一些特性:
- 泛型方法在方法聲明的返回類型之前有一個類型參數使用 `<>` 關鍵字。 
- 類型參數可以有邊界
- 泛型方法可以在方法參數中用逗號分隔多個不同的類型參數
- 泛型方法的方法體和普通方法是一樣的

```java
public <T> List<T> fromArrayToList(T[] a) {   
    return Arrays.stream(a).toList();
}
```

方法參數中的 `<T>` 表示方法將處理泛型型別 `T`。

下面，傳遞一個函數，將 `T` 類型元素的陣列轉換為包含 `G` 類型元素的 `List`。
```java
public static <T, G> List<G> fromArrayToList(T[] a, Function<T, G> mapperFunction) {
        return Arrays.stream(a)
            .map(mapperFunction)
            .toList();
}
```

>請注意，Oracle 建議使用大寫字母來表示泛型類型，並選擇更具描述性的字母來表示正式類型。在 Java 集合中，我們使用 T 表示類型，K 表示鍵，V 表示值。
>E - Element (used extensively by the Java Collections Framework, for example ArrayList, Set etc.)
>N - Number
>S,U,V etc. - 2nd, 3rd, 4th types

## Bounded

類型參數是有邊界即可被受限，因此可以限制方法接受的類型。例如，可以指定一個方法接受某個類型及其所有子類（上邊界）或某個類型及其所有父類（下邊界）。

如果由 `T` 擴展的類型之一是類別像是下面範例的 `Number`，必須將其放在邊界列表中的第一位。否則，會導致編譯時錯誤。

下面使用關鍵字 `extends` 來表示類型 `T` 在類別的情況下擴展上限，或者在介面的情況下實現上限。

```java
public static <T extends Number> double mathOperator(T a, T b, BiFunction<T, T, Double> adder) {
        return adder.apply(a, b);
}
```

下面 String 類型會出現 `The method mathOperator(T, T, BiFunction<T,T,Double>) in the type GenericBounded is not applicable for the arguments (String, String, BiFunction<T,T,Double>)Java(67108979)`
```java
        // 使用 Integer 類型
        System.out.println("Sum of Integers: " + mathOperator(5, 10, (x, y) -> x.doubleValue() + y.doubleValue()));
        // 使用 Double 類型
        System.out.println("multiple of Doubles: " + mathOperator(5.5, 10.2, (x, y) -> x.doubleValue() * y.doubleValue()));
        // 使用 Float 類型
        System.out.println("Div of Floats: " + mathOperator(5.5f, 10.2f, (x, y) -> x.doubleValue() / y.doubleValue()));

        // 使用 String 類型
        System.out.println("Sum of String: " + mathOperator("5.5", "10.2", (x, y) -> x.doubleValue() + y.doubleValue())); // error
```