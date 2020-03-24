- [CodeReview](#codereview)
- [Dobre praktyki](#dobre-praktyki)
- [Praktyki 1](#praktyki-1)
- [Praktyki 2](#praktyki-2)
- [Nazewnictwo](#nazewnictwo)
- [Tworzenie i usuwanie obiektów](#tworzenie-i-usuwanie-obiekt-w)
- [Optional](#optional)
- [FAQ](#faq)
        * [final](#final)
        * [finally](#finally)
        * [finalize](#finalize)
        * [Pola interfejsu](#pola-interfejsu)
        * [Autoboxing](#autoboxing)
        * [Servlet](#servlet)
        * [TDD](#tdd)
        * [SPRING](#spring)
        * [Typy numeryczne](#typy-numeryczne)
        * [Uogólnienia (generyki, generic type)](#uog-lnienia--generyki--generic-type-)
        * [Różnica między == a equals](#r--nica-mi-dzy----a-equals)


# CodeReview
- używać StringUtils.equals do porównywania stringów, nie będzie null pointa
- StringUtils.getBooleanFromString() zamiast porównywania np. do string
- Czy nie puste - StringUtils.isNotEmpty(overdraftAccountIban)
- lepiej porównać "string".equals() niż odwrotnie bo to w cudzysłowiu nie będzie nigdy nullem
- tworzyć statyczne, finalne i niezmienne tablice jeśli nie mają się zmieniać
- public static final TAK_NAYWAC
- można robić elseif żeby było mniej zagnieżdżeń, ale lepiej wyciągnąć do metody
- nie używac pętli for(int i=0; lepiej tą co literuje po każdym elemencie albo stream 
- nie numerować zmiennych, tylko nadawać znaczące nazwy
- if zawsze w klamerkach
- Zamiast listOfSpouses.size() == 0 wydajniej jest użyć isEmpty
- Zamiast toLowerCase().equals("false") mozna uzyć equalsIgnoreCase
- Boolean.TRUE.equals(Boolean.valueOf(regulationsParam))
- StringUtils.in(getParameterValue(parameters, parameterName), parameterValue, parameterValue2)
- jeżeli controller zwraca List<SomeOjbect> to możesz go zawołać asList(restTemplate.postForObject("/path", request,SomeOjbect[].class)) 
```java
    private static final List<String> PRODUCT_GROUP_LIST_TO_EXCLUDE_NO_STANDARD_OFFER;

    static {
        PRODUCT_GROUP_LIST_TO_EXCLUDE_NO_STANDARD_OFFER = Collections.unmodifiableList(Arrays.asList(
                ProductGroup.GPR_CC.name(),
                ProductGroup.GPR_CF.name(),
                ProductGroup.GPR_PL.name(),
                ProductGroup.GPR_OD.name(),
                ProductGroup.GPR_TL.name(),
                ProductGroup.GPR_OL.name(),
                ProductGroup.GPR_IC.name()
        ));
}
```

# Dobre praktyki
- łatwość wprowadzenia zmian i bez naruszania struktury
- luźne wiązania
- możliwość ponownego wykorzystania
- unikać powtórzeń kodu, długich procedur i długich pętli, a także zbyt dużych zagnieżdżeń
- żeby nie było zbyt dużo parametrów w funkcji czy konstruktorze, można użyć buldiera
- żeby w funkcjach był taki sam poziom abstrakcji
- jak klasa łączy kilka słabo powiązanych zakresów odpowiedzialności - trzeba ją podzielić
- konstruktor max 3 elementowy
- klasy niemodyfikowalne (final, bez seterów, klasy zawierające są też niemodyfikowalne)
- czyste funkcje (jak już coś musimy zmienić to zwracamy nowy obiekt)
- unikamy nuli (przez zwracanie Optional)

# Praktyki 1
- Dobrze jest sprawdzić ograniczenia parametrów, dzięki czemu będzie można szybciej wykryć błąd
- Dobre nazwy metod
- Bez długich nazw parametrów
- Lepiej używać interfejsów zamiast klas
- Lepiej dwuelementowe enum niż bool
- Lepiej nie wystawiać takiej samej metody z taką samą liczbą parametrów, a najlepiej ją inaczej nazwać
- Nie zwracać nulli zamiast pustych tablic lub kolekcji


# Praktyki 2
- używać pętli for (jeszcze lepiej foreach) zamiast while żeby ograniczyć zasięg zmiennych, a jeszcze lepiej małych metod
- ThreadLocalRandom zamiast Random
- Poznanie i wykorzystywanie bibliotek
- Używać Bigdecimal (albo kwoty np w groszach i wtedy int) zamiast float i double jeśli potrzebne są dokładne wartości np. 
`final BigDecimal TEN_CENTS = new BigDecimal( ".10");`
- Używać typów prostych zamiast typów opakowanych wszędzie tam gdzie jest to możliwe. Typy proste są mniej skomplikowane i szybsze.
- Unikać typu String, gdy istnieją bardziej odpowiednie typy
- Do łączenia używać StringBuilder zamiast plusa jeśli łączymy dużo zamiennych bo ma lepszą wydajność
- deklarować zmienne jako  interfejs wtedy będą bardziej elastyczne a jak się nie da to jak najwyższa klasa, która ma wszystko co potrzebujemy (wyjątek klasy z wartościami np. String i jak są częścią modelu używającego klas)
# Nazewnictwo
- pakiety z domeną, małymi
- klasy i interfejsy CamelCase, pierwsza duża
- metody i pola CamelCase, pierwsza mała
- stałe (statyczne pole final) - dużymi z podkreślnikami
- nazwy parametrów typu: jedna litera: T dla dowolnego typu, E dla typu elementów kolekcji, K oraz V dla typów kluczy i wartości w odwzorowaniach oraz X dla wyjątków. Typem zwracanym przez funkcję jest najczęściej R. Sekwencją dowolnych typów może być T, U, V lub T1, T2, T3.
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

# Optional
Jeśli tworzymy metodę, która nie zawsze będzie w stanie zwrócić wartość, i wierzymy, że dla użytkowników metody ważne będzie każdorazowe uwzględnienie takiej ewentualności, warto rozważyć zwrócenie obiektu opcjonalnego. Musimy jednak pamiętać o prawdziwych konsekwencjach wydajnościowych związanych ze zwracaniem takich obiektów — w metodach wymagających szczególnie dużej wydajności zwrócenie null lub zgłoszenie wyjątku może okazać się lepszym wyborem. Prawie nigdy nie stosuj obiektów opcjonalnych w sytuacjach innych niż zwracanie wartości.
```java 
// Wykorzystanie obiektu opcjonalnego do zgłoszenia wybranego wyjątku
Toy myToy = max(toys).orElseThrow(TemperTantrumException::new);

# FAQ

##### final
final to modyfikator, którego możemy użyć przy polach, metodach lub klasach. W zależności od tego, gdzie zostanie zastosowany, oznacza on odpowiednio, że do danego pola nie można przypisać innego obiektu w przyszłości, danej metody nie można przysłonić poprzez dziedziczenie lub danej klasy nie można rozszerzyć. Można tez jako argument funkcji - wtedy nie można go zmienić.

##### finally 
finally to elementy bloku try-catch-finally, w którym możemy umieścić kod, który wykona się niezależnie od powodzenia operacji wewnątrz try — jest to dobre miejsce, aby pozamykać otwarte zasoby i ‘wyczyścić’ pamięć.

##### finalize 
finalize() to metoda klasy Object, która jest wywoływana dokładnie raz, zanim obiekt zostanie usunięty z pamięci przez garbage collector (może się jednak zdarzyć, że nie zostanie ona wywołana, ponieważ obiekt nie jest usuwany); ogólnie nie jest najlepszą praktyką polegać na tej metodzie, lepszym rozwiązaniem jest samodzielne zarządzanie cyklem życia obiektu

##### Pola interfejsu
Pola interfejsu są jednocześnie publiczne, statyczne i finalne — trzeba im przypisać wartości już w momencie ich deklaracji. Deklaracja pola interfejsu nie różni się od deklaracji pola klasy. Zgodnie z konwencją przyjmuje się, że nazwy takich pól pisze się wielkimi literami, a poszczególne człony nazwy oddziela się znakiem podkreślenia

##### Autoboxing
Autoboxing to mechanizm języka Java, który pozwala na automatyczną konwersję pomiędzy prymitywami a obiektami odpowiadających typów.


##### Servlet
Servlet to specjalny obiekt, który implementuje interfejs javax.servlet.Servlet — jego zadaniem jest obsługa zapytań HTTP i generowanie odpowiedzi na nie. Wiele frameworków dostarcza już gotową implementację — np. DispatcherServlet w przypadku Spring MVC.


##### TDD
TDD - pisanie oprogramowania stymulowane przez testy.


##### SPRING
Jak działa Spring (a dokładniej jego kontener IoC)?

W momencie uruchomienia aplikacji Spring tworzy tzw. kontekst. W uproszczeniu można powiedzieć, że jest to kolekcja beanów i związanych z nią konfiguracji. Wewnątrz takiego kontekstu beany ‘widzą się’, ale nie widzą obiektów poza nim.

Początkowo znajdują się tam tylko springowe obiekty — w tym sam kontekst. W zależności od konfiguracji w pierwszym kroku inicjowane są kolejne beany — czyli po prostu tworzone są nowe obiekty i rejestrowane w kontekście (można o nim myśleć także jak o swoistej mapie — kontekst bowiem mapuje nazwy (id) na właściwe obiekty). Ten etap realizuje implementacja interfejsu BeanFactory, która często jest samym kontekstem (np. ClasspathXmlApplicationContext).

Po zakończeniu tego kroku do ‘pracy’ wkraczają implementacje BeanPostProcessor — są one odpowiedzialne za ‘automagię’ springa, czyli np nadawanie wartości polom z adnotacją @Autowired (za to odpowiedzialny jest akurat  AutowiredAnnotationBeanPostProcessor). Jest to także sposób, w jaki możemy modyfikować domyślne zachowanie Springa wg własnych potrzeb. W międzyczasie, po wykonaniu pracy przez wszystkie znane kontekstowi implementacje tego interfejsu, wywoływana jest metoda init() beanów (jeśli istnieje), po czym obiekty te mogą wykonać dodatkowe zadania (większość tego nie robi).

W tym momencie inicjowanie jest uznane za zakończone, a aplikacja za uruchomioną.


##### Typy numeryczne
Jakie typy numeryczne są dostępne w Javie i do jakich zastosowań je używamy?

W Javie mamy dostępnych kilka typów numerycznych — w tym prymitywy oraz obiekty. Ponieważ prymitywy posiadają odpowiedniki w obiektach, omówimy tylko te drugie.

Podstawowym interfejsem, które implementują wszystkie typy numeryczne jest java.lang.Number — zawiera on metody pozwalające pobierać wartość jako prymityw int, byte, short itp. Dokładniej o typach liczbowych przeczytacie w tym tygodniu w kolejnym wpisie z cyklu Niezbędnik Juniora, a póki co ograniczymy się do wypisania dostępnych opcji. Do liczb całkowitych możemy użyć Byte, Short, Character, Integer, Long oraz BigInteger, z kolei do reprezentacji liczb zmiennoprzecinkowych służą klasy Float, Double oraz BigDecimal.

##### Uogólnienia (generyki, generic type)
Można uogólniać klasę - zwyczajowo dodaje się literki od T dalej. Można też uogólniać metody
```java
public class Opakowanie<T, v>{
    public T val1;
    public T val1;
}
------------------
public static<U> void show(U val){
      System.out.println(val.toString());
}
```
taki przykład klasy zwracającej losowy element z przekazanej tablicy
```java 
public class Chooser<T> {
   private final List<T> choiceList;
   public Chooser(Collection<T> choices) {
      choiceList = new ArrayList<>(choices);
   }
   public T choose() {
      Random rnd = ThreadLocalRandom.current();
      return choiceList.get(rnd.nextInt(choiceList.size()));
   }
}
```
List<?> is somewhat analogous to List<? extends Object>. So the difference between List<Object> and List<?> is like the difference between List<Number> and List<? extends Number>

##### Różnica między == a equals
Operator == sprawdza tylko czy są to dokładnie te same obiekty, a to nie jest prawda. Stąd metoda equals — jako mechanizm w Javie do porównania, czy obiekty ‘znaczą to samo’ bardziej niż ‘są tym samym obiektem’.


