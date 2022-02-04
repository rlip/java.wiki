# Enum
Typ wyliczeniowy, nie można tworzyć jego instancji. Można dopisywać mu własne funkcje. Ma też metodę toString i values() w standardzie. Można też po prostu wypisać stałe
```java
@Getter
@AllArgsConstructor(access = AccessLevel.PRIVATE)
enum Periodicity {
    MONTHLY(0),
    DAILY(86_400),
    WEEKLY(86_400 * 7);

    private static final Map<Integer, Periodicity> periodicityMap = Arrays.stream(Periodicity.values())
            .collect(Collectors.toMap(Periodicity::getNumberOfMinutes, periodicity -> periodicity));
    private final Integer numberOfMinutes;

    @JsonCreator
    static Periodicity forValue(Integer value) {
        return Optional.ofNullable(periodicityMap.get(value))
                .orElseThrow(() -> new ParametrizedException("5735c23e-d668", "Invalid periodicity = " + value, HttpStatus.BAD_REQUEST.value()));
    }

    @JsonValue
    public Integer toValue() {
        for (Map.Entry<Integer, Periodicity> entry : periodicityMap.entrySet()) {
            if (entry.getValue() == this) {
                return entry.getKey();
            }
        }
        String errorMessage = "Cannot convert periodicity = " + this.name() + " to value";
        throw new ParametrizedException("c1159291-f68e", errorMessage, HttpStatus.BAD_REQUEST.value());
    }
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

    @ExceptionHandler(value = AbstractException.class)
    public ResponseEntity<RequestErrorBodyDto> handleException(AbstractException exception) {
        log.debug("Error occurred {}", exception.getMessage());
        return new ResponseEntity<>(RequestErrorBodyDto.from(exception), HttpStatus.valueOf(exception.getHttpStatusCode()));

        
```