- [Profile](#profile)
- [Usuwanie niejednoznaczności](#usuwanie-niejednoznaczno-ci)
- [Zasięg](#zasi-g)
- [Wiązanie właściwości](#wi-zanie-w-a-ciwo-ci)
- [Spring security](#spring-security)
- [Aspekty](#aspekty)

# Profile 
Można korzystać z profili w konfiguracjach przed nazwą klasy lub metody, s90+. Komponenty bez profili przypisywane są zawsze. Ustawia się je jako spring.profiles.active lub gdy nie ustawiona to spring.profiles.default na wiele sposobów s90. Może być aktywnych wile profili na raz.
```java
@Configuration @Profile("dev")
public class DevelopmentProfileConfig
```
W testach profil można tak ustawić:
```java
@ActiveProfiles("dev")
public class PersistenceTest {
```


### Usuwanie niejednoznaczności
- albo @Primary w konfigu

- albo @Qualifier("iceCream") pod @Autowired. iceCream to domyślny kwalifikator klasy IceCream, ale można (i nawet dobrze) tworzyć własne kwalifikatory też za pomocą tej samej adnotacji @Qualifier("iceCream") pod jedną z adnotacji komponentu np. @Component albo też w konfigu pod @Bean. 

- można użyć adnotacji warunkowej @Conditional(xxx.class) z klasą implementującą Condition posiadającą klasę matches, zwracającą true jak komponent ma zostać utworzony. s93

- jeśli to nie wystarcza można tworzyć własne adnotacje będące kwalityfikatorami s103

# Zasięg
Ustawia się za pomocą @Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE) stasowanej z @Bean lub @Component s102
- Singleton — jedna instancja komponentu tworzona dla całej aplikacji;
- Prototype (prototyp) — jedna instancja komponentu tworzona za każdym razem, gdy komponent jest wstrzykiwany lub pobierany z kontekstu aplikacji Springa;
- Session (sesja) — w aplikacji internetowej jedna instancja obiektu utworzona dla każdej sesji;
- Request (żądanie) — w aplikacji internetowej jedna instancja obiektu utworzona
dla każdego żądania.

jak używamy session lub request to trzeba użyć proxy by można te pole tym zainicjalizować przy starcie kontentu, zanim jest sesja czy request s103
```java
@Component
@Scope(
value=WebApplicationContext.SCOPE_SESSION,
proxyMode=ScopedProxyMode.INTERFACES)        // lub ScopedProxyMode.TARGET_CLASS jeśli ShoppingCart  jest klasą
public ShoppingCart cart() {
-----------
@Component
public class StoreService {
@Autowired
public void setShoppingCart(ShoppingCart shoppingCart) {
this.shoppingCart = shoppingCart;
}
...
}
```
# Wiązanie właściwości
```java
@Configuration
@PropertySource("classpath:/com/soundsystem/app.properties")  //deklaracja źródła właściwości
public class ExpressiveConfig {

@Autowired
Environment env;

@Bean
public BlankDisc disc() {
return new BlankDisc(
env.getProperty("disc.title"),   // Pobieranie wartości właściwości
env.getProperty("disc.artist"));
}
```

# Spring security
``` java
@Configuration
@EnableGlobalMethodSecurity(
        securedEnabled = true,
        jsr250Enabled = true,
        prePostEnabled = true)
```

securedEnabled – enables the spring @Secured annotation.
jsr250Enabled – enables the JSR-250 standard java security annotations.
prePostEnabled – enables the spring @PreAuthorize and PostAuthorize annotations.

https://www.baeldung.com/spring-security-method-security

# Aspekty
Można w konfigu deklarować coś jako aspekt, i można to tam podłączyć pod jakąś funkcję i wywołać przed albo po niej s35
Można też aspekterm dodać implementację innego interfejsu jakieś klasie (ten naprawdę to obiektowi ją opakowującemu)

- Before — Funkcjonalność porady jest wykonywana przed wywołaniem metody z poradą.
- After — Funkcjonalność porady jest wykonywana po zakończeniu działania metody z poradą, niezależnie od wyniku jej działania.
- After-returning — Funkcjonalność porady jest wykonywana po prawidłowym zakończeniu metody z poradą.
- After-throwing — Funkcjonalność porady jest wykonywana po zgłoszeniu wyjątku przez metodę z poradą.
- Around — Porada realizuje tę samą funkcjonalność zarówno przed wywołaniem, jak i po zakończeniu metody z poradą. s121, s133

```java
package concert;
public interface Performance {
public void perform();
}

execution(* concert.Performance.perform()) and !bean('woodstock')
//porada aspektu zostanie wpleciona do wszystkich komponentów, które mają nazwę różną od woodstock
```
![rysunek 4.4](https://files.tinypic.pl/i/00999/cfub976vlu6j.png)
![rysunek 4.5](https://files.tinypic.pl/i/00999/6w7qukmaxadi.png)

```java
@Configuration
@EnableAspectJAutoProxy // to potrzebne
@ComponentScan
public class ConcertConfig {
}


@Aspect
public class Audience {
    // Żeby nie powtarzać punktu przecięcia przed każdą klasą to można zrobić tak
    @Pointcut("execution(* concert.Performance.perform(..))")
    public void performance() {
    }

    @Before("performance()")
    public void silenceCellPhones() {
        System.out.println("Widzowie wyciszają telefony komórkowe");
    }

    @Before("performance()")
    public void takeSeats() {
        System.out.println("Widzowie zajmują miejsca");
    }

    @AfterReturning("performance()")
    public void applause() {
        System.out.println("Brawooo! Oklaski!");
    }

    @AfterThrowing("performance()")
    public void demandRefund() {
        System.out.println("Buu! Oddajcie pieniądze za bilety!");
    }
///Albo wszystko w jednej:
    @Around("execution(* concert.Performance.perform(..))")
    public void watchPerformance(ProceedingJoinPoint jp) {
        try {
            System.out.println("Widzowie wyciszają telefony komórkowe.");
            System.out.println("Widzowie zajmują miejsca.");
            jp.proceed();
            System.out.println("Brawooo! Oklaski!");
        } catch (Throwable t) {
            System.out.println("Buu! Oddajcie pieniądze za bilety!");
        }
    }
}
```
### Dodanie implementacji nowego interfejsu klasie
```java
public interface Encoreable {
    void makeBis();
}
----
@Component
public class EncoreableImpl implements Encoreable {
    @Override
    public void makeBis() {
        System.out.println("Robię BIS!!!");
    }
}
----
@Aspect
public class EncoreableIntroducer {
    //value - typ komponentów, które mają implementować interfejs, znak plusa na końcu oznacza,
    // że chodzi o podtyp Performance, a nie o interfejs sam w sobie
    //defaultImpl - identyfikuje klasy, które dostarczą implementacji dla wprowadzenia
    // może tu też być delegate-ref - wtedy podajemy nazwę sprinowego beana
    //Statyczna właściwość opatrzona adnotacją @DeclareParents określa wprowadzany interfejs
    @DeclareParents(value="concert.Performance+", defaultImpl=EncoreableImpl.class)
    public static Encoreable encoreable;
}
----
@Component
public class Starter implements CommandLineRunner {
    @Autowired
    Performance performance;
    @Override
    public void run(String... strings) {
        performance.perform();
        ((Encoreable) performance).makeBis();
    }
}
```
