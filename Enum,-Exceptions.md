# Enum
Typ wyliczeniowy, nie można tworzyć jego instancji. Można dopisywać mu własne funkcje. Ma też metodę toString i values() w standardzie. Można też po prostu wypisać stałe
```java
@Getter
@AllArgsConstructor(access = AccessLevel.PRIVATE)
@FieldDefaults(makeFinal = true, level = AccessLevel.PRIVATE)
enum Periodicity {
    MONTHLY,
    DAILY,
    WEEKLY;

    private static final Map<Integer, Periodicity> periodicityMap = new HashMap<>();

    static {
        periodicityMap.put(0, MONTHLY);
        periodicityMap.put(86_400, DAILY);
        periodicityMap.put(86_400 * 7, WEEKLY);
    }

    @JsonCreator
    static Periodicity forValue(Integer value) {
        return Optional.ofNullable(periodicityMap.get(value))
                .orElseThrow(() -> new InternalErrorException("Invalid periodicity = " + value));
    }

    @JsonValue
    public Integer toValue() {
        for (Map.Entry<Integer, Periodicity> entry : periodicityMap.entrySet()) {
            if (entry.getValue() == this)
                return entry.getKey();
        }
        throw new InternalErrorException("Cannot convert periodicity = " + this.name() + " to value");
    }
```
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

# Exceptions
Handler:
```java
@ControllerAdvice
@Slf4j
class RestControllerExceptionHandler {

    @ExceptionHandler(value = AbstractSubitowException.class)
    public ResponseEntity<RequestErrorBodyDto> handleSubwException(AbstractSubitowException exception) {
        log.debug("Error occurred {}", exception.getMessage());
        return new ResponseEntity<>(RequestErrorBodyDto.from(exception), HttpStatus.valueOf(exception.getHttpStatusCode()));

        
```