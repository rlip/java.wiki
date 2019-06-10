
# Tworzenie i usuwanie obiektów
- decimal lepszy do liczb od float (błąd zaokrąglenia) 
- 0 i 1 to jedyne dopuszczalne literały, reszta jako stałe
- deklaracja zmiennej blisko użycia,
- w switch jako default błędy
- należy używać typów prostych zamiast opakowanych typów prostych i uważać na niezamierzone operacje autoboxingu
- nie przechowywać referencji do obiektów jeśli nie będą już używane np. w tablicy (można przypisać im wartość null)
- nie należy korzystać z oczyszczaczy, a w przypadku Javy 8 lub wcześniejszej — z finalizatorów, poza mechanizmami „siatek bezpieczeństwa” lub zwalniania niekrytycznych zasobów systemu operacyjnego
- klasa reprezentująca zasób wymagający zamknięcia powinna implementować interfejs AutoCloseable. Potem można robić try z zasobami:
```java
try (InputStream in = new FileInputStream(src);
        OutputStream out = new FileOutputStream(dst)) {
      byte[] buf = new byte[BUFFER_SIZE];
      int n;
      while ((n = in.read(buf)) >= 0)
         out.write(buf, 0, n);
   }
```
- jeśli coś ma być wydajne to zamiast tworzyć ciągle nowe obiekty można zapisać np. pattern do zmiennej finalnej:
```java
public class RomanNumerals {
   private static final Pattern ROMAN = Pattern.compile(
      "^(?=.)M*(C[MD]|D?C{0,3})"
      + "(X[CL]|L?X{0,3})(I[XV]|V?I{0,3})$");
   static boolean isRomanNumeral(String s) {
      return ROMAN.matcher(s).matches();
   }
}
``` 
# Wspólne metody dla obiektów
### equals
x.equals(x) musi zwracać true,
x.equals(null) musi zwracać false,
jak x.equals(y) to y.equals(x)
jak x.equals(y) i y.equals(z) to x.equals(z) 
Trzeba uważać z dziedziczeniem. Zamiast tego można stosować kompozycję - czyli w klasie zapisać obiekt, który miałby być dziedziczony.
Czyli porównać czy jest ten sam obiekt (Float.compare(float, float) dla float, Double.compare(double, double), == dla pozostałych prostych, equals dla obiektów

### cloneable
Jak już jakaś klasa go implementuje to trzeba pamiętać, żeby wywołać super.clone na parencie i skopiować wszystkie jej pola (uważać na referencje). Ale lepiej udostępnić konstruktor kopiujący lub fabrykę kopiującą. Tablice można kopiować przez clone.

### Comparable
Implementować, jeśli obiekty klasy mają jakiś naturalny porządek
```java
private static final Comparator<PhoneNumber> COMPARATOR =
        comparingInt((PhoneNumber pn) -> pn.areaCode)
           .thenComparingInt(pn -> pn.prefix)
           .thenComparingInt(pn -> pn.lineNum);
public int compareTo(PhoneNumber pn) {
   return COMPARATOR.compare(this, pn);
}
```
# Klasy i interfejsy
### Dostępność
- trzeba tworzyć możliwie mało dostępne klasy lub składniki
- oprócz publicznych pól statycznych typu final klasy publiczne nie powinny posiadać pól publicznych
- tablice nie mogą być publicznym polem final, bo można je modyfikować. Lepiej użyć tablicy niemodyfikowalnej, albo zmienić dostęp do tablicy na prywatny i dodać publiczną metodę zwracającą kopię tablicy prywatnej.   
```java
public static final List<Thing> VALUES = Collections.unmodifiableList(Arrays.asList(PRIVATE_VALUES));
-----------
private static final Thing[] PRIVATE_VALUES = { ... };
public static final Thing[] values() {
return PRIVATE_VALUES.clone();
}
```
### akcesory i mutatory (get, set)
Klasy publiczne nie powinny nigdy udostępniać pól modyfikowalnych. Mniej szkodliwe, choć nadal wątpliwe jest udostępnianie pól niemodyfikowalnych przez klasy publiczne. Czasami korzystne jest udostępnianie pól przez klasy prywatne dla pakietu lub klasy prywatne zagnieżdżone, niezależnie od tego, czy są one modyfikowalne, czy nie.

### klasy niezmienne
Nie ulegaj pokusie napisania metody set dla każdej metody get. Klasy powinny być niezmienne, chyba że istnieją poważne powody, aby były one modyfikowalne. Klasy niezmienne posiadają wiele zalet i ich jedyną wadą są potencjalne problemy z wydajnością w niektórych okolicznościach. Jeżeli klasa nie może być niezmienna, powinieneś ograniczyć możliwość modyfikowania takiego obiektu tak mocno, jak tylko jest to możliwe. **Każde pole powinno być oznaczone private final, chyba że istnieją dobre powody, aby tak nie robić.**
Reguły:
1. Nie twórz żadnych metod modyfikujących obiekt,
2. Upewnij się, że klasa nie może zostać rozszerzona.
3. Wszystkie pola jako final i private
4. Jeżeli Twoja klasa posiada jakieś pola, które odwołują się do modyfikowalnych obiektów, zapewnij, że klienty klasy nie będą mogły odczytać referencji do tych obiektów.
```java
// Niezmienna klasa liczby zespolonej
public final class Complex {
   private final float re;
   private final float im;
   public Complex(float re, float im) {
      this.re = re;
      this.im = im;
   }
   // akcesory bez odpowiadających im mutatorów
   public float realPart()      { return re; }
   public float imaginaryPart() { return im; }
   public Complex plus(Complex c) {
      return new Complex(re + c.re, im + c.im);
   }
```
# Dziedziczenie i kompozycja
Dziedziczyć tylko jak jeden obiekt jest uszczegółowieniem 2, w przeciwnym wypadku lepiej robić kompozycję czyli w 2 obiekcie ma być pole prywatne z tym 1, najlepiej jeszcze jak będzie klasa osłonkowa, chroni ona wtedy przed jakimiś zmianami w klasie głównej. 
```java
// Klasa osłonowa - korzysta z kompozycji zamiast dziedziczenia
public class InstrumentedSet<E> extends ForwardingSet<E> {
   private int addCount = 0;
   public InstrumentedSet(Set<E> s) {
      super(s);
   }
   @Override public boolean add(E e) {
      addCount++;
      return super.add(e);
   }
   @Override public boolean addAll(Collection<? extends E> c) {
      addCount += c.size();
      return super.addAll(c);
   }
   public int getAddCount() {
      return addCount;
}
}
// Klasa przekazująca wielokrotnego użytku
public class ForwardingSet<E> implements Set<E> {
   private final Set<E> s;
   public ForwardingSet(Set<E> s) { this.s = s; }
   public void clear()               { s.clear();            }
   public boolean contains(Object o) { return s.contains(o); }
   public boolean isEmpty()          { return s.isEmpty();   }
   public int size()                 { return s.size();      }
   public Iterator iterator()        { return s.iterator();  }
   public boolean add(E e)           { return s.add(e);      }
   public boolean remove(Object o)   { return s.remove(o);   }
   public boolean containsAll(Collection<?> c)
                                  { return s.containsAll(c); }
   public boolean addAll(Collection<? extends E> c)
                                  { return s.addAll(c);      }
   public boolean removeAll(Collection<?> c)
                                  { return s.removeAll(c);   }
   public boolean retainAll(Collection<?> c)
                                  { return s.retainAll(c);   }
   public Object[] toArray()           { return s.toArray();  }
   public <T>[] toArray(T[] a)         { return s.toArray(a); }
   @Override public boolean equals(Object o)     
                                       { return s.equals(o);  }
   @Override public int hashCode()     { return s.hashCode(); }
   @Override public String toString()  { return s.toString(); }
}
Set<Instant> times = new InstrumentedSet<>(new TreeSet<>(cmp));
Set<E> s = new InstrumentedSet<>(new HashSet<>(INIT_CAPACITY));
```
# Projektowanie i dokumentowanie klas przeznaczonych do dziedziczenia

Konstruktory nie mogą wywoływać metod, które można przesłaniać, bo konstruktor klasy nadrzędnej jest wywoływany przed konstruktorem podklasy. Bezpieczne jest wywoływanie metod prywatnych, metod oznaczonych jako final i metod statycznych z poziomu konstruktora, bo żadnej z nich nie można przesłonić. Podobnie metody clone i readObject jak implementujemy Cloneable i Serializable. Na koniec, jeżeli decydujesz się implementować interfejs Serializable w klasie podlegającej dziedziczeniu, a klasa posiada metodę readResolve lub writeReplace, musisz zadeklarować metody readResolve lub writeReplace jako zabezpieczone, a nie jako prywatne. Jeżeli metody te będą prywatne, zostaną bez żadnego ostrzeżenia zignorowane w klasach pochodnych.

# Ficzery
- można importować statycznie, a potem używać np. stałych statycznych bez nazwy klasy: import static com.effectivejava.science.PhysicalConstants.*;
- można używać podkreślnika w długich liczbach, dla lepszej widoczności

# Adotacje
@SuppressWarnings("unchecked") - bez ostrzeżenia rzutowania
@SafeVarargs - stosować jeśli używamy zmienną liczbę parametrów, ale musi ona być bezpieczna. Lepiej zrobić tak: 
```java
static <T> List<T> flatten(List<List<? extends T>> lists) {
List<T> result = new ArrayList<>();
   for (List<? extends T> list : lists)
      result.addAll(list);
   return result;
-----
audience = flatten(List.of(friends, romans, countrymen));
```

# Typy zmiennych
- Nie używać typów surowych np. List, zawsze lepiej zparametryzowane List<String>, żeby była kontrola co wchodzi do listy.

`Tablice są kowiarancyjne: Jeśli Sub jest typem podrzędnym względem Super, to tablica typu Sub[] jest typem podrzędnym względem Super[]`

`Typy ogólne z kolei są niezmiennicze — dla dwóch różnych typów Typ1 i Typ2, List<Typ1> nie jest ani typem podrzędnym, ani nadrzędnym dla List<Typ2>.`

Dodatkowo Typy ogólne są zacierane - po kompilacji nie ma już informacji o type z nawiasów

`Lista parametrów typu, która deklaruje typ parametru, znajduje się pomiędzy modyfikatorami metody a zwracanym typem. W tym przykładzie listą parametrów typu jest <E>, a zwracanym typem jest Set<E>. Konwencja nazewnictwa dla parametrów typu jest dla metod ogólnych taka sama jak dla typów ogólnych (tematy 29. i 68.):`
```java
public static <E> Set<E> union(Set<E> s1, Set<E> s2) {
    Set<E> result = new HashSet<>(s1);
    result.addAll(s2);
    return result;
}
```
### producer--extends, consumer-super
Jeżeli typ parametryzowany reprezentuje producenta T, to należy użyć <? extends T>; jeżeli T jest konsumentem, należy użyć <? super T>. W naszym przykładzie klasy Stack, parametr src metody pushAll produkuje obiekty E do wykorzystania przez Stack, więc odpowiednim typem dla src jest Iterable<? extends E>; parametr dst metody popAll konsumuje obiekty E z Stack, więc odpowiednim typem dla dst jest Collection<? super E>.
```java
-----------------------------
public class Stack<E> {
    private E[] elements;

   // Szablon typu dla parametru służącego jako producent E
   public void pushAll(Iterable<? extends E> src) {  //<? extends E> - tu wymaga dowolny podtyp E jak i sam typ E
      for (E e : src)
         push(e);
   }
   // Typ szablonowy dla parametru służącego jako konsument E
   public void popAll(Collection<? super E> dst) { // tu wymagana jest kolekcja typu bazowego do E, gdzie typ bazowy jest 
   //tak zdefiniowany, że E jest typem bazowym dla samego siebie
      while (!isEmpty())
         dst.add(pop());
   }
}
```
### Kontener heterogeniczny
można robić mapy o dowolnym type
```java
public static void main(String[] args) {
   Favorites f = new Favorites();
   f.putFavorite(String.class, "Java");
   f.putFavorite(Integer.class, 0xcafebabe);
   f.putFavorite(Class.class, Favorites.class);
   String favoriteString = f.getFavorite(String.class);
   int favoriteInteger = f.getFavorite(Integer.class);
   Class<?> favoriteClass = f.getFavorite(Class.class);
   System.out.printf("%s %x %s%n", favoriteString,
   favoriteInteger, favoriteClass.getName());
}
------------
public class Favorites {
   private Map<Class<?>, Object> favorites = new HashMap<>();
   public <T> void putFavorite(Class<T> type, T instance) {
      favorites.put(Objects.requireNonNull(type), instance);
   }
   public <T> T getFavorite(Class<T> type) {
      return type.cast(favorites.get(type));
   }
}
```
# Enum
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