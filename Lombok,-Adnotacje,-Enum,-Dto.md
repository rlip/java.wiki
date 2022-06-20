# Enum
```java
@Getter
@AllArgsConstructor(access = AccessLevel.PRIVATE)
@FieldDefaults(makeFinal = true, level = AccessLevel.PRIVATE)
public enum Action {
    ACTION("action");

    String value;

    static Set<String> PROPER_STRING_REPRESENTATIONS = Arrays.stream(AdminAction.values())
            .map(Action::toString)
            .collect(Collectors.toSet());

    static Set<String> PROPER_STRING_REPRESENTATIONS = Collections.unmodifiableSet(
            Arrays.stream(Country.values())
                    .map(Country::toString)
                    .collect(Collectors.toSet())
    );

    static boolean contains(String value) {
        return PROPER_STRING_REPRESENTATIONS.contains(value);
    }
}
```

# Dto
```java
@AllArgsConstructor(access = AccessLevel.PRIVATE)
@Builder(toBuilder = true)
@Value
class ChallengeDto {
```

# Document
```java
@Document("BlockingConfig")
@Value
@Builder(toBuilder = true)
```

# Property
```java
@ConfigurationProperties(prefix = "trader")
@Builder
@AllArgsConstructor
@NoArgsConstructor
@Data
@FieldDefaults(level = AccessLevel.PRIVATE)
public class TraderProperties {
----
@Builder
@AllArgsConstructor
@NoArgsConstructor
@Data
@FieldDefaults(level = AccessLevel.PRIVATE)
public class Stock {


# Lombock
