- [Skróty](#skr-ty)
- [Komendy](#komendy)
- [Biblioteki](#biblioteki)
- [Cache](#cache)
- [Spring](#spring)
    + [WEB:](#web-)
- [Hibernate](#hibernate)
    + [Fetch](#fetch)
    + [Cascade](#cascade)
    + [Encje:](#encje-)
    + [Inne:](#inne-)
- [Kolekcje](#kolekcje)
- [Wątki](#w-tki)
- [JDBC](#jdbc)
- [Moduły](#modu-y)
- [Wersje](#wersje)
- [Projektowanie i dokumentowanie klas przeznaczonych do dziedziczenia](#projektowanie-i-dokumentowanie-klas-przeznaczonych-do-dziedziczenia)
- [Ficzery](#ficzery)
- [Adotacje](#adotacje)
- [Typy zmiennych](#typy-zmiennych)
    + [producer--extends, consumer-super](#producer--extends--consumer-super)
    + [Kontener heterogeniczny](#kontener-heterogeniczny)
- [Zadanie](#zadanie)

# Skróty
```

ctrl + alt + l - formatowanie

Zmiana na raz:
alt + shift + mouseclick lub ctrl + ctrl + up/down lub przytrzymanie środkowego klawisza myszy 

ctrl strzałka - przeskakiwanie całego wyrazu
alt + f1 - select in
ctrl + shit + z - powtórz
ctrl + shift + j - join - jedna linia
2x shift i builder w actions
ctrl + y - delete line
ctrl + f12 - struktura pliku

/////// Przeszukiwanie
ctrl + f - włączenie
enter (lub f3) - następne znalezione
shift + f3 - poprzednie znalezione

/////// Przejścia
ctrl + b (albo f4) - przejście do deklaracji klasy/interfejsu
ctrl - alt + b - przejście do implementacji klasy / interfejsu

/////// Błędy
F2 - następny błąd
ctrl + f1 - dokumentacja błędu
alt + enter - poprawa błędu

/////// Wydzielanie
ctrl + o - wybór metody klas wyższych do nadpisania
ctrl + alt + v - wydzielenie do zmiennej
ctrl + alt + m - wydzielenie do metody
ctrl + alt + c - wydzielenie stałej
ctrl + alf + f - wydzielenie do zmiennej
ctrl + alt + p - zmienna jako parametr

/////// Zmienianie
shift + f6 zmienia wszędzie w kodzie!
/////// Auto uzupełnianie
ctrl + shift + enter - dopełnia nawiasy np. w for czy if, też po wpisaniu warunku przenosi do wpisywania treści
ctrl + alt + t - dodawanie try/catch, if, etc...

/////// Podpowiedzi:
ctrl + space - wyświetlanie podpowiedzi, można też zmienić stałą - wybranie przez tab podmienia tekst, a nie dopisuje
ctrl + shift + space - wyświetlanie podpowiedzi - tylko odpowiednie dla danego kontekstu
2x (ctrl + shift + space) - podpowiedź przy return
ctrl + p - sygnatura metody
ctrl + q - dokumentacja metody
ctrl + shift + i - definicja w popup

/////// Zaznaczanie:
alt + j - zaznacza te same symbole
alt + shift + j - odznacza te same symbole
ctrl + alt + shift + j - zaznacza te same symbole w całym pliku
ctrl + shift + f7 - podświetla wszystkie użycia w aktualnym pliku
ctrl + w - zaznaczenie bloku - zwiększanie
shift + ctrl + w - zaznaczenie bloku - zmniejszenie

/////// Zwijanie:
ctrl + NumPad -/+ - zwiniecie/rozwinięcie aktualnego bloku
ctrl + shift + NumPad -/+  - zwiniecie/rozwinięcie wszystkich bloków

/////// Przenoszenie:
alt + shift + góra/dół - przenoszenie 1 linii
ctrl + shift + góra/dół - przenoszenie metody

```
# Komendy
```
ustawienie wersji: mvn versions:set -DnewVersion=x.y+1.0-SNAPSHOT

C:\apache-maven-3.6.0-bin\apache-maven-3.6.0\bin\mvn package spring-boot:repackage
```
# Biblioteki
```
Lombok - biblioteka, żeby było szybciej przez adnotacje
Guava - duuużo rzeczy
Apache commons
```

# Cache
https://www.baeldung.com/spring-cache-tutorial, trzeba wączyc potem
```java
@Cacheable({"addresses", "directory"}) - jak jest coś w cachu to bierze z cacha, jak nie to dodaje

@CacheEvict(value="addresses", allEntries=true) - usuwa z cachu

@CachePut(value="addresses") - zawsze dodaje i uaktualnia
------------

@Caching(evict = { 
  @CacheEvict("addresses"), 
  @CacheEvict(value="directory", key="#customer.name") })

------------

With the @CacheConfig annotation, you can streamline some of the cache configuration into a single place 
– at the class level – so that you don't have to declare things multiple times:

@CacheConfig(cacheNames={"addresses"})
public class CustomerDataService {
 
    @Cacheable
    public String getAddress(Customer customer) {...}
```
można jeszcze użyć warunków: condition, unless
# Spring
``` java
@Component - przed nazwą klasy - które klasy mają być zainicjowane przez Springa
@Repository - działa jak wyżej, ale żeby programista wiedział że to klasa do operacji crud
@Service - j.w. ale to klasa metody biznesowe dotyczące jakieś logiki
@Scope("prototype") - za każdym razem jest tworzony nowy komponent, domyślnie jest singleton
@Autowired - przed wartością, konstruktorem, bądź seterem, spring tam wsczyknie komponent 

@Qualifier(value="lancelot") - podawany przed zmienną lub przed zmienną w konstruktorze,
dzieki temu jak mamy więcej beenów o takiej samej klasie to wstrzykujemy bean o poddanej nazwie
@Primary jeśli w konfigu to ustawimy dla jakiegoś beena których jest więcej, to wtedy ten będzie wybrany

@PropertySource("classpath:castle.properties") - przed klasą, ustawia źródło wartości
@Value("${my.castle.name:Domyslna nazwa zamku}") - przed wartością - ustawienie jakiejś wartości przez springa w tym przypadku z konfiguracji 

@SpringBootApplication - główna klasa aplikacji
@ImportResource("classpath:config/spring-config.xml") - to jeśli używamy konfiguracji xml
@ComponentScan - można dać przed główną klasą, żeby wypisać miejsca lub klasy, które ma spring zainicjować
@ComponentScan(basePackageClasses = {Starter.class, Castle.class, Quest.class, Knight.class})
@ComponentScan({"com.clockworkjava.kursspring", "com.clockworkjava.component"})

@PostConstruct i @PreDestroy - wywołane po utworzeniu / przed usunięciem komponentu

@Overrride - info dla kompilatora, że nadpisujemy coś

@RunWith(SpringRunner.class)
@SpringBootTest - to i to wyżej nad klasą testującą dodaje kontekst springa, ale wtedy wczytuje się dużo dłużej niż jakby było bez tego

@EnableScheduling - to nad klasą główną
@Scheduled(fixedDelay = 1000) i to nad jakąś metodą pozwoli na wykonywanie tej metody co sekundę, fixRate - czas liczony od momentu uruchomienia, initialDelay - opóźnienie

@Bean(name="lonelyHeartsClubBand")
public CompactDisc sgtPeppers() {
return new SgtPeppers();
} // to w konfiguracji tworzy komponent do springowego kontekstu. Name może zmienić nazwę
//Tak też można od razu coś wstrzyknąć
@Beanpublic CDPlayer cdPlayer() {
return new CDPlayer(sgtPeppers());
}



```    
### WEB:
``` java
@Controller
@RequestMapping("/knights")

public String getKnight(@RequestParam("id") Integer id, Model model) { // jeśli robimy ?id=

@RequestMapping("/knight/delete/{id}")
 public String deleteKnight(@PathVariable("id") Integer id, Model model) { // jeśli robimy /id
```

# Hibernate

### Fetch
Argument fetch określa sposób, w jaki powiązane obiekty są pobierane z bazy. Przyjmuje enum FetchType, który ma dwie wartości:

* **EAGER** – obiekty powiązane z użyciem tego FetchType będą automatycznie wyciągane z bazy przez Hibernate, przy wczytaniu obiektu bazowego
* **LAZY** – obiekty z FetchType.LAZY nie będą pobierane od razu razem z obiektem bazowym, a dopiero wtedy, gdy ich zażądamy.
@OneToMany i @ManyToMany mają domyślnie FetchType.LAZY, to jednak @OneToOne i @ManyToOne mają domyślnie zdefiniowany FetchType.EAGER

### Cascade

Kaskadowanie operacji na encjach oznacza, że jeśli wykonamy konkretną operację na obiekcie to obiekty powiązane relacją też zostaną poddane tej operacji. Jeśli chcemy je włączyć, podajemy do argumentu cascade enum CascadeType, który przyjmuje wartości:

* **PERSIST** – kaskada przy metodzie persist(), czyli zapisywaniu nowego obiektu w bazie
* **MERGE** – kaskada przy metodzie merge(), czyli modyfikowaniu obiektu już istniejącego w bazie
* **REMOVE** – kaskada przy metodzie remove(), czyli usuwaniu obiektu z bazy
* **DETACH** – kaskada przy metodzie detach(), która wyrzuca dany obiekt z puli obiektów oczekujących na zapisanie w bazie
* **REFRESH** – kaskada przy metodzie refresh(), służącej do ponownego załadowywania obiektów z bazy
* **ALL** – kaskada dla wszystkich powyższych operacji

@JsonIgnore - dla jednej strony, żeby nie było nieskończonych pętli

``` java
    persistence.xml w META-INF, lub hibernate.cfg.xml

    EntityManagerFactory factory = Persistence.createEntityManagerFactory("MyPersistence");
    EntityManager entityManager = factory.createEntityManager();
```

```java
Company:
    @OneToOne(cascade = {CascadeType.PERSIST, CascadeType.REMOVE})
    @JoinColumn(name="id_company_detail")
    private CompanyDetail companyDetail;

    @OneToMany(fetch = FetchType.LAZY, mappedBy = "company", cascade = {CascadeType.PERSIST, CascadeType.DETACH, CascadeType.MERGE, CascadeType.REFRESH})
    private List<Property> properties;

    @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @JoinColumn(name="id_company")
    private Set<Department> departments;

    @ManyToMany(fetch = FetchType.LAZY, cascade = {CascadeType.DETACH, CascadeType.MERGE, CascadeType.PERSIST, CascadeType.REFRESH})
    @JoinTable(name = "employee_training", joinColumns = @JoinColumn(name = "id_employee"), inverseJoinColumns = @JoinColumn(name="id_training"))
    private List<Employee> employee;
--------------------------
Property
    @ManyToOne
    @JoinColumn(name="id_company")
    private Company company;
--------------------------
Traning
    @ManyToMany(fetch = FetchType.LAZY, cascade = {CascadeType.DETACH, CascadeType.MERGE, CascadeType.PERSIST, CascadeType.REFRESH})
    @JoinTable(name = "employee_training", joinColumns = @JoinColumn(name = "id_training"), inverseJoinColumns = @JoinColumn(name="id_employee"))
    private List<Employee> employees;
```


### Encje:    

``` java
    @Entity(name = "someThing") - nazwa nie potrzebna
    @Table(name = "someThing") - zmiana domyślnej nazwy tabeli
    
    @Id    // to i to poniżej przed wartością - spring mapuje na pola, - przed geterem - mapuje przez getery i setery
    @GeneratedValue(strategy = GenerationType.AUTO) 
    
    @Transient - nie będzie w bazie
    @Embedded - dla wygody w innej klasie, będzie w tej samej tabeli
    @Column(name = "Opis") // zmiana nazwy kolumny, można tak też inne rzeczy

    @ManyToMany(fetch = FetchType.LAZY, cascade = {CascadeType.DETACH, CascadeType.MERGE, CascadeType.PERSIST, CascadeType.REFRESH})
    @JoinTable(name = "employee_training", joinColumns = @JoinColumn(name = "id_training"), inverseJoinColumns = @JoinColumn(name="id_employee"))
    private List<Employee> employees;
```
### Inne:
``` java    
    @PersistenceContext 
    private EntityManager entityManager;
    
    @Transactional - metoda jest bazodanową transakcją
    entityManager.merge(quest); // zaktualizuje quest  - jeśli quest ma id, lub utworzy jeśli nie ma, i zwraca obiekt zaktualizowany
    entityManager.persist(aga); // persist nic nie zwraca
    entityManager.detach(employee); // odłącza employee od zarządzania przez entityManager, merge może go dołączyć
    
    @Embedded // dołącza pola innej klasy do naszej encji
    private Address address;
    @Embeddable // to jeszcze można dać przed taką klasą
    
   @NamedQueries({
       @NamedQuery(name="Student.getAll", query= "Select s From Student s"),
       @NamedQuery(name="Student.byName", query= "Select s From Student s where s.name = :name"),
   }) // coś takego można przed encją, potem takie odwołanie
    entityManager.createNamedQuery("Student.byName", Student.class).setParameter("name", "Ania").getResultList().forEach(System.out::println);
``` 
# Kolekcje

- Listy:
``` java  
ArrayList<String>(); // tylko jeśli będziemy co najwyżej usuwać elementy z końca
LinkedList<String>();
```    
- Sety - nie mogą mieć duplikatów
``` java  
HashSet - szybki, ale bez kolejności
LinkedHashSet - zapamiętuje kolejność
TreeSet - w kolejności naturalnej  (interfejs Comparable)
```
- Mapy - mapa 2 parametrów
``` java  
HashMap- bez gwarancji kolejności
WeakHashMap - j.w. - z tym, że jak obiektowi dodanemu do mapy ustawimy wartość null to grabage collector może go usunąć 
LinkedHashMap - zapamiętuje kolejność
TreeMap - kolejność naturalna
```
# Wątki
``` java
Executors.newFixedThreadPool() // ExecutorService mające 2 wątki
Executors.newScheduledThreadPool(2) // ScheduledExecutorService mające 2 wątki
executorService.schedule(worker1, 5, TimeUnit.SECONDS); //odpali się po 5 sekundach
executorService.scheduleAtFixedRate(worker3, 0, 6, TimeUnit.SECONDS); // będzie odpalał się co 6 sekund

executorService.submit(worker1);
executorService.shutdown();

 Callable<Integer> answerToEverything = () -> { // może coś zwrócić
 Future<Integer> result = executorService.submit(answerToEverything); // tak możemy przejąc to co zwraca -- taki javascriptowy promise
 result.isDone() // czy już jest wynik
 Integer integer = result.get(); // to zablokuje aplikację do momentu aż future będzie miało wartość
 result.get(4, TimeUnit.SECONDS) // poczeka 4 sekundy, jak nie będzie wyniku to timeoutException
 
List<Future<Integer>> futures = executorService.invokeAll(callableList); // czeka na wszystkie wyniki i je zwraca
Integer integer = executorService.invokeAny(callableList); // zwraca 1 wynik uzyskany wynik

cfuture1.thenCombine(cfuture2, new BiFunction<Long, Long, Object>() { // przyjmuje 2 cfuture, wywołuje je i zwraca wynik
synchronized public void increase() // dostęp do tej funkcji ma tylko 1 wątek na raz, można też tak jako blok w jakieś fukcji synchronized { ...
i można też użyć zmiennych atomic
```
volatile - nie zapewnia wzajemnego wykluczenia, ale gwarantuje, że każdy wątek odczytujący to pole będzie "widział" ostatnio zapisaną wartość

***

Metody, zawierające zmienne dostępne do wielu wątków trzeba albo synchronizować (zapis i odczyt):
```java
public class StopThread {
    private sytatic boolean stopRequested;
    private static synchroznized void requestStop() {
        stopRequest = true;
    }
    private static synchronized boolean stopRequested(){
        return stopRequested;
    }
}
/////////////// tak można używać java.util.concurre.atomic

private static final AtomicLong nextSerialNum = new AtomicLong();
public static long generateSerialNumber() {
     return nextSerialNum.getAndInclement();
}

```


# JDBC
``` java
    Connection connection = DriverManager.getConnection("org.h2.Driver", "", "");
    Statement statement = connection.createStatement();
    
    String insert = "INSERT INTO STUDENT VALUES(" + student.getId() + ",'" + student.getName() + "')";
    statement.execute(insert); 
    
    ResultSet resultSet = statement.executeQuery(select);
```    

# Moduły
Może będzie potrzebny Maven 2 integration plugin.
Przy migracji można użyć rpogramu z bin - jdebs, który wypisze zalezne moduły
W każdym module w src trzeba utworzyć module-info.java:
``` java
module pl.clockworkjava.MainModule {
    requires java.logging;  // co używany
    requires pl.clockworkjava.AccountingModule; // jakieś inne nasze moduły
    requires pl.clockworkjava.SupplyModule;
} 

module pl.clockworkjava.AccountingModule {
    requires java.logging;
    exports pl.clockworkjava.accounting; // to trzeba napisać, żeby wystawić na zewnątrz publiczne metody klas, osobno dla każdej package
    // zawsze trzeba dodawać pełną paczkę (nie wystarczy rodzic)
}
```
Jeśli używamy serwisu z innego modułu
``` java
module pl.clockworkjava.AccountingModule {
    requires pl.clockworkjava.PayrollService; // tu jest sam interfejs serwisu
    requires pl.clockworkjava.PolishPayroll; // tu jedna z implementacji
    exports pl.clockworkjava.accounting; // to że jest paczka accounting tego modułu jest widoczna na zewnątrz accounting

    uses pl.clockworkjava.payroll.PayrollService; // to że używa tego serwisu
}

Potem tak w kodzie mozna dostać się do niego dostać:
         ServiceLoader<PayrollService> services = ServiceLoader.load(PayrollService.class);
         services.findFirst().ifPresent(PayrollService::getCurrency);

// a to implementacja takiego serwisu:
module pl.clockworkjava.PolishPayroll {
    requires pl.clockworkjava.PayrollService;
    provides pl.clockworkjava.payroll.PayrollService with pl.clockworkjava.polishpayroll.PayrollServiceImpl;
    //ten moduł dostarcza implementacji do tego serwisu
}

```
Można tez lepiej, czyli w interfejsie serwisu dodajemy statyczną metodę
``` java
    static PayrollService getInstance(){
        ServiceLoader<PayrollService> services = ServiceLoader.load(PayrollService.class);
        Optional<PayrollService> first = services.findFirst();
        return first.orElseThrow(() -> new RuntimeException("Missing PayrollService implementation"));
    }
    I w module-info oznaczamy że sam siebie używa
    uses pl.clockworkjava.payroll.PayrollService; 
```

# Wersje
```
Java SE 12 = 56 (0x38 hex)
Java SE 11 = 55 (0x37 hex)
Java SE 10 = 54
Java SE 9 = 53
Java SE 8 = 52
Java SE 7 = 51
Java SE 6.0 = 50
Java SE 5.0 = 49
JDK 1.4 = 48
JDK 1.3 = 47
JDK 1.2 = 46
JDK 1.1 = 45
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
# Zadanie
```java
        BufferedReader reader =
                new BufferedReader(new InputStreamReader(System.in));
        System.out.println("Podaj 3 słowa:");
        List<String> words = new ArrayList<>();
        words.add(reader.readLine());
        words.add(reader.readLine());
        words.add(reader.readLine());
        System.out.println(words);
        words.sort(Comparator.comparing(String::toString));
        System.out.println(words);
        words.stream().sorted(Comparator.comparing(String::length).reversed()).forEach(System.out::println);
        words.sort(Comparator.comparing(String::length).reversed());
        System.out.println(words);
```