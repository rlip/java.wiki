
- [Skróty](#Skróty)
- [Komendy](#Komendy)
- [Biblioteki](#Biblioteki)
- [Spring](#Spring)
- [Hibernate](#Hibernate)
- [Kolekcje](#Kolekcje)
- [Wątki](#Wątki)
- [Testy](#Testy)
- [JDBC](#JDBC)
> Programowanie funkcyjne
- [Interfejsy funkcyjne](#JDBC)
- [Predicate](#Predicate)
- [Consumer](#Consumer)
- [Supplier](#Supplier)
- [Function](#Function)
- [BiFunction](#BiFunction)
- [BinaryOperator](#BinaryOperator)
- [Interfejsy prymitywów](#Interfejsy-prymitywów)
- [Optional](#Optional)
>Operacje
- [Stream](#Stream)
- [Filter](#Filter)
- [Map](#Map)
- [forEach,findFirst,anyMatch,allMatch,noneMatch](#forEachfindFirstanyMatchallMatchnoneMatch)
- [Reduce](#Reduce)
- [Collect](#Collect)
- [limit,skip,distinct,sorted,count](#limitskipdistinctsortedcount)
- [Moduły](#Moduły)
>Wzorce-kreacyjne
- [Wzorzec budowniczy](#Wzorzec-budowniczy)
- [Statyczna metoda wytwórcza](#Statyczna-metoda-wytwórcza)
- [Singleton](#Singleton)
>Wzorce-czynnościowe
- [Obserwator](#Obserwator)
- [Strategia](#Strategia)
>Wzorce-strukturalne
- [Adapter](#Adapter)
- [Dekorator](#Dekorator)
- [Fasada](#Fasada)
>FAQ
- [FAQ](#FAQ)
- [Dobre praktyki](#Dobre-praktyki)

# Skróty
```
alt + enter - tam gdzie błąd
ctrl + alt + l - fromatowanie
crtl + o - wybór metody klas wyższych do nadpisania
crtl + alt + v - wydzielenie do zmiennej
ctrl + alt + m - wydzielenie do metody
ctrl + alt + c - wydzielenie stałej
ctrl + alf + f - wydzielenie do zmiennej
alt + shift + mouseclick lub ctrl + ctrl + up/down lub przytrzymanie środkowego klawisza myszy - można wszystko na raz zmieniać
ctrl strzałka - przeskakiwanie całego wyrazu
alt + f1 - select in
ctrl + shit + z - powtórz
ctrl + shift + j - join - jedna linia
2x shift i builder w actions
ctrl + y - delete line
```
# Komendy
```
C:\apache-maven-3.6.0-bin\apache-maven-3.6.0\bin\mvn package spring-boot:repackage
```
# Biblioteki
```
Lombok - biblioteka, żeby było szybciej przez adnotacje
Guava - duuużo rzeczy
Apache commons
```
### JSON, XML, Połączenia, OkHttpClient, Gson, Serializer 
``` java
////// URL
        Proxy proxyTest = new Proxy(Proxy.Type.HTTP, new InetSocketAddress("192.168.0.4", 3128));
        URL url = new URL("https://next.json-generator.com/api/json/get/VyvzEVv0I");
        List<Cloth> clothList = gson.fromJson(new BufferedReader(new InputStreamReader(url.openConnection(proxyTest).getInputStream())), type);
        clothList.stream().forEach(System.out::println);
----------------

import okhttp3.*;
import org.simpleframework.xml.Serializer;
import org.simpleframework.xml.core.Persister;

        OkHttpClient.Builder builder = new OkHttpClient.Builder().proxy(proxyTest);
        OkHttpClient client = builder.build();
Request request = new Request.Builder()
                .url("https://countwordsfree.com/download/xml/60c83afe-48e3-4786-9172-83fc66c96bc9") //xml
                .url("https://next.json-generator.com/api/json/get/VyvzEVv0I") //json
                .build();

        final Gson gson = new Gson();
        final Type type = new TypeToken<List<Cloth>>() {
        }.getType();
        /
        // Response response = client.newCall(request).execute(); //Synchronicznie

        // Asynhronicznie:
        Call call = client.newCall(request);
        call.enqueue(new Callback() {
            public void onResponse(Call call, Response response) throws IOException {
                String data = response.body().string();

                ///////////////// xml
                Serializer serializer = new Persister();
                try {
                    Cloth cloth = serializer.read(Cloth.class, data);
                    System.out.println(cloth);
                } catch (Exception e) {
                    e.printStackTrace();
                }

                ///////////////// json
//                Type type = new TypeToken<List<Cloth>>(){}.getType();
//                List<Cloth> clothList = gson.fromJson(data, type);
//                clothList.stream().forEach(System.out::println);
            }

            public void onFailure(Call call, IOException e) {
                System.out.println("BŁĄD: " + toString());
            }
        });
```


```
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
``` java
    persistence.xml w META-INF, lub hibernate.cfg.xml

    EntityManagerFactory factory = Persistence.createEntityManagerFactory("MyPersistence");
    EntityManager entityManager = factory.createEntityManager();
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
TreeSet - w kolejności naturalnej 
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

# Testy
``` java
@Test - metoda jest testem
@RepetedTest(100) - wykonuje się 100 razy
@ParameterizedTest - zparametryzowany

@Mock - przed parametrem robi taką sztuczna klasę i przed klasą @RunWith(MockitoJUnitRunner.class)
@Disabled("Not implemented yet") 
@DisplayName("1 + 1 = 2") - zmieniana nazwa

 
    @BeforeAll
    public static void init(){
        //Computation expensive steps
        ElectricityMeterTest.electricityMeter = new ElectricityMeter();
    }

    @BeforeEach
    public void setUp(){
        //assure deterministic start environment
        electricityMeter.reset();
    }
    
    @AfterAll
    public void release(){
        //release connections, files, etc.
    }

    @AfterEach
    public void tearDown(){
        electricityMeter.reset();
    }

    @Test
    void addKwh_newMeter_properAction() {
        ElectricityMeter electricityMeter = ElectricityMeterTest.electricityMeter;
        electricityMeter.addKwh(1);
        Assertions.assertEquals(1, electricityMeter.getKwh());
    }
----------------------------------------
//mozna grupować testy
@RunWith(JUnitPlatform.class)
//@SelectPackages("electricity") // tak można cały pakiet
@SelectClasses({
        ElectricityMeterTest.class,
        TwoElectricityMeterTest.class,
})
public class ElectricityMeterSuite {
}
----------------------------------------
//Mocki:
 testCompile "org.mockito:mockito-core:2.+"
 
        electricityMeter = new ElectricityMeter();
        // tak mock zastąpia wszystkie klasy pustym blokiem kodu i nie możemy wykonać żadnych funkcji:
        electricityMeter = Mockito.mock(ElectricityMeter.class);
        // tak można wykożystać istniejący obiekt i tylko nadpisać metody, które ustawimy, ale to nie jest zalecane!
        electricityMeter = Mockito.spy(electricityMeter);
        
        //tak zaślepiamy:
        Mockito.when(electricityMeter.isTariffNow()).thenReturn(true);
----------------------------------------

//testy parametryzowane
@RunWith(Parameterized.class) - przed klasą
// trzeba dodać te wszystkie parametry jako zmienne, konstruktor je ustawiające i metodę która zwraca dane:

    @Parameterized.Parameters
    public static Collection inputData() {
        return Arrays.asList(new Object[][]{{100, false, 100, 0}, ...
        
//a można też tak

 @ParameterizedTest(name = "{0} + {1} = {2}") //inna nazwa
	@CsvSource({
			"0,    1,   1",
			"1,    2,   3",
			"49,  51, 100",
			"1,  100, 101"
	})
 void add(int first, int second, int expectedResult) {  
 
 //lub
@ParameterizedTest
@MethodSource("inputData")
void GivenDependOnTariffWhenKwhAdditionThenTariffCounterIsIncreased(Integer kwhUsedInCase,
                                                                        boolean isTariffInCase,
                                                                        float sumKwhInCase,
                                                                        float sumKwhTariffInCase) {
--------------------------------
 przechwytywanie błędów
    void getHowMoreExpensiveNormalIs() {
        ArithmeticException arithmeticException = Assertions.assertThrows(ArithmeticException.class, () -> {
            ElectricityMeter electricityMeter = ExistElectricityMeterTest.electricityMeter;
            electricityMeter.setCentsForKwh(90);
            electricityMeter.getHowMoreExpensiveNormalIs();
        });
        Assertions.assertEquals(arithmeticException.getMessage(), "/ by zero");
    }
--------------------------------
wielokrotne - mamy kolekcję asercji do sprawdzenia

Assertions.assertAll("Testing Tariff",
                ()-> assertEquals(electricityMeter.getKwhTariff(), 0),
                ()-> assertTrue(electricityMeter.getKwh()%50==0));
--------------------------------
dependencies {
    testCompile group: 'org.junit.jupiter', name: 'junit-jupiter-api', version: '5.4.2'
    testCompile group: 'org.junit.jupiter', name: 'junit-jupiter-params', version: '5.4.2'
    testCompile group: 'org.junit.platform', name: 'junit-platform-suite-api', version: '1.3.2'
    testCompile group: 'org.junit.platform', name: 'junit-platform-runner', version: '1.4.0'
    testRuntime("org.junit.jupiter:junit-jupiter-engine:5.4.2")
    testCompile("org.junit.jupiter:junit-jupiter-api:5.4.2")
    testCompile "org.mockito:mockito-core:2.+"
}

 
```
Powermock - rozszerzenie mokito, np. dodaje testowanie statycznych klas


# JDBC
``` java
    Connection connection = DriverManager.getConnection("org.h2.Driver", "", "");
    Statement statement = connection.createStatement();
    
    String insert = "INSERT INTO STUDENT VALUES(" + student.getId() + ",'" + student.getName() + "')";
    statement.execute(insert); 
    
    ResultSet resultSet = statement.executeQuery(select);
```    

# Programowanie funkcyjne
- klasy niemodyfikowalne (final, bez seterów, klasy zawierające są też niemodyfikowalne)
- czyste funkcje (jak już coś musimy zmienić to zwracamy nowy obiekt)
- unikamy nuli (przez zwracanie Optional)
### Interfejsy funkcyjne
to takie, które posiadają tylko 1 metodę, można go oznaczyć **@FunctionalInterface** i można do nich użyć lambdy:
``` java           
        Movable m1 = new Movable() {
            @Override
            public int move(String direction) {
                return 11;
            }
        };
        Movable m2 = (String direction) -> {
            return 11;
        };
        Movable m3 = (String direction) -> 11; // jak jest 1 linijka to nie piszemy return
        Movable m4 =  direction -> 11; // jak jest 1 argument to nie trzeba podawać jego typu
```
### Predicate
taki interfejs, który zamienia jakiś obiekt na booleana
``` java
        Predicate<Student> isAnia = new Predicate<Student>() {
            @Override
            public boolean test(Student student) {
                return student.getName().equals("Ania");
            }
        };
        Predicate<Student> isUnder30 = student ->  student.getAge() < 30;
        Predicate<Student> isAniaAndUnder30 = isAnia.and(isUnder30);
        Predicate<Student> isAniaORUnder30 = isAnia.or(isUnder30);
        Predicate<Student> isNotAnia = isAnia.negate();
```
### Consumer
bierze jakiś obiekt, wykonuje jakąś operację i nic nie zwraca
``` java
        Consumer<Student> printStudentName = new Consumer<Student>() {
            @Override
            public void accept(Student student) {
                System.out.println(student.getName());
            }
        };

        Consumer<Student> printStudentName = (student) ->  System.out.println(student.getName());
        //można je też łączyć
        printStudentName.andThen(printStudentNameToUppercase))
```
### Supplier
odwrotnie, nie bierze argumentów, coś zwraca
``` java
        Supplier<List<Student>> supplierPredefinedStudents = new Supplier<List<Student>>() {
            @Override
            public List<Student> get() {
                return createData();
            }
        };
        Supplier<List<Student>> supplierPredefinedStudents = () -> createData();
        Supplier<List<Student>> supplierPredefinedStudents = App::createData;
```
### Function
bierze 1 typ obiektu, modyfikuje go i zwraca inny typ obiektu
``` java
        Function<Student,String> getStudentName = new Function<Student, String>() {
            @Override
            public String apply(Student student) {
                return student.getName();
            }
        };

        Function<Student,String> getStudentName2 = student -> student.getName();
        Function<Student,String> getStudentName3 = Student::getName;
```
### BiFunction
bierze 2 typy i zwraca 3
``` java
        BiFunction<String, Student, Integer> bifunction = new BiFunction<String, Student, Integer>() {
            @Override
            public Integer apply(String s, Student student) {
                return null;
            }
        };
```
### BinaryOperator
bierze 2 obiekty i zwraca 1 
``` java
        BinaryOperator<Student> binaryOperator = new BinaryOperator<Student>() {
            @Override
            public Student apply(Student student, Student student2) {
                return null;
            }
        };
```
### Interfejsy prymitywów
żeby nie operować na klasach
``` java
        IntPredicate intPredicate = new IntPredicate() {  //są też inne, a odwrotnie działające mają przedrostek "To"
            @Override
            public boolean test(int value) {
                return false;
            }
        };
```
### Optional
opakowuje inny obiekt, które być, albo może go nie być
``` java        
        Tworzymy:
         
         Optional.ofNullable(zmienna); // tak można stworzyć
         Optional.of(zmienna) // to gdy jesteśmy pewni, że wartość nie jest nullem
         Optional.empty() // pusty
         Optional.get() - pobiera wartość, zwróci wyjątek, jeśli będzie to null
         
        Potem:
        index.ifPresent(new Consumer<Index>() {
            @Override
            public void accept(Index index) {
                System.out.println(index.getName());
            }
        });
        
        Index aa = index.orElse(new Index("aa")); // zwraca index, a jeśli nie ma to nowy index
        Index aa2 = index.orElseGet(new Supplier<Index>() { // zwraca index, a jeśli go nie ma to zwraca suppliera
            @Override
            public Index get() {
                return null;
            }
        });
        index.filter(new Predicate<Index>() {
            @Override
            public boolean test(Index idx) {
                return idx.getName().equals("1234");
            }
        });

        index.filter(idx -> idx.getName().equals("1234")).ifPresent(new Consumer<Index>() {
            @Override
            public void accept(Index index) {
                System.out.println("Znalazłem");
            }
        });
        index.map(i -> i.getName()).filter(iName -> iName.equals("111")).ifPresent(indexNr -> System.out.println(indexNr));
```
# Operacje:
### Stream
Klasa, albo można też zrobić na kolekcjach, jednokrotnego użytku
``` java
        students.stream().filter(isAnia).map(getStudentName).forEach(print);
        // z kolekcji wybieramy te które spełniają filter, następnie 
        // mapujemy wybierając tylko imię i wyświetlamy imię
        TWORZENIE:
        Stream.of("A","B","C"); // wymienione
        students.stream(); // z kolekcji
        Stream.generate(() -> Math.random()).limit(10).forEach((v) -> System.out.println(v));
        Stream.generate(Math::random).limit(10).forEach(System.out::println); //losowy
        Stream.iterate(0, i->i+2).limit(20).forEach(System.out::println); // 20 liczb parzystych
        Są też streemy pymitywów, np InsStreem.rangeClosed(5,100).filter(i->i%2==0).forEach(System.out::println);
```
### Filter
odfiltrowuje dane na streamach, przyjmuje predykat (zwracający booleanna), przepuszcza dane go spełniające
``` java
        Stream<Student> stream = createDataStream();
        stream
                .filter(student -> student.getAge() > 25)
                .filter((student) -> student.getName().equals("Ania"))
                .map(Student::getName)
                .forEach(print);
```
### Map
przyjmuje funkcję (coś co na podstawie jednego obiektu zwraca inny) i mapuje jeden typ obiektu w drugi
``` java
        stream
                .map(student -> student.getIndex())
                .filter(optionalIndex -> optionalIndex.isPresent())
                .map(optionalInddex -> optionalInddex.get())
                .map(index -> index.getName())
                .forEach(System.out::println);
```
Są też mapy do prymitywów:
``` java
                createDataStream().map(Student::getAge).mapToInt(new ToIntFunction<Integer>() {
                    @Override
                    public int applyAsInt(Integer value) {
                        return value + 1;
                    }
                }).forEach(System.out::println);
```
### forEach,findFirst,anyMatch,allMatch,noneMatch
>forEach - przyjmuje consumera (coś co coś przyjmuje i nic nie zwraca)

>findFirst() - zwróci pierwszy obiekt który dotrze do tego momentu w strumieniu

>anyMatch(Predicate<T>) - przyjmuje predykat i zwraca boolana czy jakiś spełnia ten warunek

>allMatch(Predicate<T>) - j.w. tylko sprawdza czy wszystkie obiekty ze strumienia spełniają warunek

>noneMatch(Predicate<T>) - j.w. tylko sprawdza czy wszystkie obiekty ze strumienia nie spełniają warunku
``` java
        Boolean atLeastOneAnia = createDataStream()
                .anyMatch(student -> student.getName().equals("Ania"));
        Boolean allAreAnia = createDataStream()
                .allMatch(student -> student.getName().equals("Ania"));
        Boolean thereIsNotAnyAnia = createDataStream()
                .noneMatch(student -> student.getName().equals("Ania"));
```   
 
### Reduce
 Przyjmuje wartość początkową i binary operator (przyjmujący 2 wartości i zwracający jedną z nich) zwraca jeden łączny wynik Binaryoeratora dla wszystkich elementów
    
``` java

        Double reduce = Stream.generate(Math::random).limit(10)
        //  .reduce(0.0, Double::sum) // to samo co
            .reduce(0.0, new BinaryOperator<Double>() {
            @Override
            public Double apply(Double aDouble, Double aDouble2) {
                return aDouble + aDouble2;
            }
        });
        
        createDataStream().map(student -> student.getAge())
    //          .reduce( (a1, a2) -> a1 > a2 ? a1 : a2) // to samo co
                .reduce(Integer::max)
                .ifPresent(System.out::println);
```
### Collect
zbiera dane i zwraca listę, mapę albo coś innego
``` java
        String agesString = createDataStream().map(student -> student.getAge()).map(age -> age.toString()).collect(Collectors.joining(", "));
        System.out.println(agesString);

        Map<Integer, List<Student>> studentsByAgeMap = createDataStream().collect(groupingBy(Student::getAge));
        studentsByAgeMap.forEach(new BiConsumer<Integer, List<Student>>() {
            @Override
            public void accept(Integer integer, List<Student> students) {
                System.out.println(integer.toString() + ":");
                students.stream().map(Student::getName).forEach(System.out::println);
            }
        });
    }
```

### limit,skip,distinct,sorted,count

>limit(3) - ile elementów przepuścić 

>skip(3) - ile początkowych elementów pominąć

>distinct() - przepuszcza tylko unikalne, bazuje na metodzie equals

>sorted() - bez argumentu - sortuje wg. naturalnego porządku korzysta z metody compareTo

>sorted(Comparator<T>) - można też z własnym comparatorem

>count() - ilość elementów w strumieniu

# Moduły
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
### Praktyki
- konstruktor max 3 elementowy

# Wzorce kreacyjne

### Wzorzec budowniczy
Robimy np. żeby nie robić konstruktorów z wieloma elementami.

Robi się klasę np. HouseBuilder (ctrl+i na konstruktorze i wpisać builder), najlepiej jako statyczną i wewnątrz klasy którą chcemy zrobić.
Tam są wszystkie setery, które zwracają też HouseBuilder, żeby można było je robić jeden za drugim.
Na końcu metoda build, która już stworzy oryginalną klasę i ma wszystko w seterze. 
Konstruktor oryginalnej klasy może być prywatny.
```java
    public class House {
        private String address;
        private Integer floorsNumber;
        private House(String address, Integer floorsNumber) { 
            this.address = address;
            this.floorsNumber = floorsNumber;
        }
        public static class HouseBuilder {
            private String address;
            private Integer floorsNumber = 1; //może być coś domyślnego
            public HouseBuilder setAddress(String address) {
                this.address = address;
                return this;
            }
            public HouseBuilder setFloorsNumber(Integer floorsNumber) {
                this.floorsNumber = floorsNumber;
                return this;
            }
            public House build() {
                return new House(address, floorsNumber);
            }
        }
    }
```
### Statyczna metoda wytwórcza
Pozwala utworzyć obiekt za pomocą innego obiektu np. Boolean.valueOf(), Obiekt z jsona, albo jakieś dom z innego domu.
Metody: from (na podstawie), of (z, np. json, xml), valueOf (jest wartością), instanceOf
	
```java
    FamilyHouse familyHouse = FamilyHouse.from(myHouse);
    
    // i w klasie:

    public static FamilyHouse from(House myHouse) {
        return new FamilyHouse(myHouse.getAddress(), myHouse.getFloorsNumber());
    }
```
```
Zalety statycznych metod wytwórczych:
- posiadają nazwę
- nie jest wymagane utworzenie obiektu
- mogą zwracać typ, który jest podtypem zdefiniowanego, zwracanego typu, i ten zwracany typ może zależeć od parametrów
Wady: 
- nie mogą być dziedziczone i nie można takich metod odróżnić od innych metod statycznych
```
##### Metody:
- from — metoda konwersji typu, która przyjmuje jeden parametr i zwraca obiekt, który posiada tę samą wartość co parametr:
```java
Date d = Date.from(instant);
```
- of — metoda agregująca, która przyjmuje wiele parametrów i zwraca instancję odpowiedniego typu zawierającą wszystkie parametry:
```java
Set<Rank> faceCards = EnumSet.of(JACK, QUEEN, KING);
```
- valueOf — nieco bardziej rozwlekła alternatywa dla from i of, np.:
```java
BigInteger prime = BigInteger.valueOf(Integer.MAX_VALUE);
```
- instance lub instanceOf — zwraca obiekt opisany przez parametr (jeśli istnieje), ale nie można powiedzieć, że ma tę samą wartość:
```java
StackWalker luke = StackWalker.getInstance(options);
```
- create lub newInstance — podobna do instance lub getInstance, poza tym że gwarantuje, iż każda zwracana instancja jest inna od pozostałych:
```java
Object newArray = Array.newInstance(classObject, arrayLen);
```
- getType — podobna do getInstance, ale używana, gdy metoda fabryczna znajduje się w osobnej klasie. Type wskazuje na typ obiektu zwracanego przez metodę fabryczną:
```java
FileStore fs = Files.getFileStore(path);
```
- newType — podobna do newInstance, ale używana, gdy metoda fabryczna znajduje się w osobnej klasie. Type wskazuje na typ obiektu zwracanego przez metodę fabryczną:
```java
BufferedReader br = Files.newBufferedReader(path);
```
- type — zwięzła alternatywa dla getType lub newType:
```java
List<Complaint> litany = Collections.list(legacyLitany);
```    

### Singleton
Jeden obiekt na 1 program, intensywnie używany w większości klas np. log, stan autentyfikacji, cache, repozytoriom,
 coś do śledzenia, coś co się nie zmienia bez względu na miejsce użycia. Trzeba uważać żeby był bezpieczny wątkowo.
```java

public class Logger {
    private static Logger instace;

    private Logger() {
    }

    public static Logger getInstace() {
        return SingletonHolder.INSTANCE;
    }

    public void logToConsole(){

    }

    private static class SingletonHolder {
        private static final Logger INSTANCE = new Logger();
    }
}
```
Można też jako 1 - elementowy enum:
```java
public enum Elvis {
   INSTANCE;
   public void leaveTheBuilding() { ... }
}
```
# Wzorce czynnościowe    

Żeby dzielić duże klasy na mniejsze z 1 odpowiedzialnością i nimi zarządzać.

### Obserwator

Jest obiekt obserwujący i obserwowany. Obserwowany powiadamia obserwującego(cych) o zmianach. Np. obsługa interfejsu użytkownika (jakaś akcja na kliknięciu),
 reakcja na coś (np. zmiany repozytorium), obsługa zmiany w czujnikach. 
 Klasa Observer jest przestarzała, bo nie można jej serializować, nie jest bezpieczna wątkowo, i nie dostarcza zbyt dużo informacji
 You can use PropertyChangeEvent and PropertyChangeListener from java.beans package.
 Można też samemu to zrobić. Czyli w jednej klasie trzymamy tablicę gdzie będą obserwatory - klasy implementujacy jakiś interfejs z 1 funkcją, która na nich będzie wywoływana. Są tam też metody do dodawania, usuwania i powiadomienia obserwatorów. I w zasadzie tyle.
 Tu jest przykład taki ze streemam https://community.oracle.com/docs/DOC-1006738
 
### Strategia

Robimy interfejs(y) np. JobStrategy i jego implementacje np. DoctorJobStrategy. Potem jakiś obiekt będzie miał zmienną(e) typu tego(tych) interfejsu, 
ustawianą gdzieś z zewnątrz. Następnie obiekt ma metodę, w której jest wykonanie akcji na na tamtej zmiennej. 
Czyli można dynamicznie takie strategie ustawiać obiektowi i je zmieniać w razie potrzeby. 
```java
    public interface JobStrategy {
        void doYourJob();
    }
    public class DoctorJobStrategy implements JobStrategy {
        @Override
        public void doYourJob() {
            System.out.println("Work as doctor");
        }
    }
    public class Employee implements TravelStrategy, JobStrategy {
        public JobStrategy jobStrategy;
    
        @Override
        public void doYourJob() {
            jobStrategy.doYourJob();
        }
    }
    public static void main(String[] args) {
        Employee mike = new Employee();
        mike.jobStrategy = new DoctorJobStrategy();
        mike.doYourJob();
    }
```

# Wzorce strukturalne

Wzorce modelujące związki pomiędzy klasami, żeby były luźno powiązane. Łączenie, integracja różnych klas.
### Adapter
Rozszerza funkcjonalność na podstawie innego obiektu. Obiektu starego nie zmieniamy, a nowy adoptowujemy do nowych wymagań.
Można np. połączyć nim różne api, ale raczej unikać żeby nie było za dużego zamieszania.

Robi się nową klasę, która albo rozszerza poprzednią albo ma jako pole tą poprzednią i na niej wywołuje się stare lub noowe fuknkcjonalności
```java
OffitialTrippingEmployee ofMike = new OffitialTrippingEmployee(mike); //rozszerzeamy fukcjonalność mika nie zmieniająć jego klasy
ofMike.goToClient();
-------------------
    public void goToClient() {
        employee.travelToWork(employee);
        System.out.println("Travel to Klient"); // i tu coś nowego
    }
```
### Dekorator
Dekorujemy obiekt dodając mu coś nowego. Robi się to tak, że tworzy się taki łańcuch opakowując klasę inną klasą, a to można dalej opakowywać.
```java
new FreqBonus(new DeadLinieBonus(new SpecialBonus(mike))).getSalary()
``` 
Każda klasa opakowywyjąca dziedziczy po klasie abstrakcyjnej. W której jest zmienna, która będzie zawierać to co do tej pory
 się nazabierało i konstruktor wpisujący to w tą zmienną.
```java
public abstract class Bonus implements Payable{
    private Payable payable;

    Bonus(Payable payable){
        this.payable = payable;
    }
    public int getSalary() {
        return payable.getSalary() + getPaidBonus(payable.getSalary());
    }
    abstract protected int getPaidBonus(int salary);
}
-----------------------------------------
public class SpecialBonus extends Bonus {
    public SpecialBonus(Payable payable) {
        super(payable);
    }

    @Override
    protected int getPaidBonus(int salary) {
        return 1000;
    }
}
``` 
### Fasada
Upraszcza metody które wystawiane dalej, żeby były prostsze, idiotoodporne i żeby nikt nie integrował w wewnętrzny system.
 Można robić kilka poziomów. Dobrze utrzymywać ten sam poziom w fasadach.
```java
public class ApiFacade {
    private EmployeeCreator employeeCreator = new EmployeeCreator(); //to taka fabryka
    private EmployeeDatabase eDataBase = new EmployeeDatabase(); 
    
    public Employee createDoctor(int i) {
       Employee mike = employeeCreator.create(EmployeeCreator.JAKAS_STALA);
       eDatabase.addEmployee(mike);
       return mike;
    }
    public int countSalary(Employee mike){
        //a tu coś jeszcze innego
    }
}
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

# Dobre praktyki
- łatwość wprowadzenia zmian i bez naruszania struktury
- luźne wiązania
- możliwość ponownego wykorzystania
- unikać powtórzeń kodu, długich procedur i długich pętli, a także zbyt dużych zagnieżdżeń
- żeby nie było zbyt dużo parametrów w funkcji czy konstruktorze, można użyć buldiera
- żeby w funkcjach był taki sam poziom abstrakcji
- jak klasa łączy kilka słabo powiązanych zakresów odpowiedzialności - trzeba ją podzielić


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
# Projektowanie i dokumentowanie klas przeznaczonych do dziedziczenia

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