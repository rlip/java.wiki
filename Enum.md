Typ wyliczeniowy, nie można tworzyć jego instancji. Można dopisywać mu własne funkcje. Ma też metodę toString i values() w standardzie. Można też po prostu wypisać stałe
```java
public enum EmailReportStatus {

    WAITING(1),
    PROCESSING(2),
    COMPLETED(3),
    ERROR(-1);

    private final int codeNr; // Kody tez mogą być stringiem

    EmailReportStatus(int codeNr) {
        this.codeNr = codeNr;
    }

    public int getCodeNr() {
        return codeNr;
    }
}
---------------------------
// Implementacja metody fromString dla typu wyliczeniowego
private static final Map<String, Operation> stringToEnum =
        Stream.of(values()).collect(
           toMap(Object::toString, e -> e)); 
// zwraca Operation dla napisu lub null, jeżeli napis jest nieprawidłowy
public static Optional<Operation> fromString(String symbol) {
   return Optional.ofNullable(stringToEnum.get(symbol));
}

```