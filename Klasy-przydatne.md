### Arrays
* asList
* binarySearch - wyszukuje parametr param w podanej tablicy array[]
* equals - porównuje dwie tablice dowolnych typów
* fill - wypełnia tablicę wartością w pętli

### StringJoiner
Lepszy StringBuilder i StringBuffer
```java
public class StringConcat {
    public static void main(String[] args) {
        StringJoiner joiner = new StringJoiner(",", "{", "}");
        String result = joiner.add("Ania").add("ma").add("kota").toString();
        System.out.println(result);
    }
}
```
String.join(CharSequence delimiter, Iterable<? extends CharSequence> elements) - przyjmuje separator, a drugim argumentem jest obiekt implementujący interfejs Iterable, czyli np. dowolna kolekcja lub tablica Stringów