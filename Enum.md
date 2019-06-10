Typ wyliczeniowy, nie można tworzyć jego instancji. Moża dopisywać mu własne fukcje. Ma też metodę toString i values() w standardzie.
```java
public enum EmailReportStatus {

    WAITING(1),
    PROCESSING(2),
    COMPLETED(3),
    ERROR(-1);

    private final int codeNr;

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