# Reactor
Mono i Flux to implementacje publishera Mono strumienia reaktywnego. Można je tworzyć na postawie tablicy, listy, strumienia, czy wartości po przecinku. Dają większe możliwości od strumieni funkcyjnych: filter, map, flatmap (przekształcanie asynchroniczne), ale też distinct, skip, take, generowanie wartości(Flux.range, Flux.interval), parowanie 2 strumieni(zip, mergeWith), wybór pierwszego (first), czy operowanie na czasie jak delay, buforowanie, bądź zebranie wszystkiego do obiektu Flux zawierającego listę\: buffer(), buffer(liczbaEl).

```java
Mono<List<String>> fruitListMono = fruitFlux.collectList(); - tworzy obiekt Mono  zawierający listę, collectMap 
Mono<Map<Character, String>> animalMapMono = animalFlux.collectMap(a -> a.charAt(0));  - tworzy obiekt Mono  zawierający mapę o wygenerowanym w lambdzie kluczu
```

Pozwala zgrupować listę na listy - po 3 elementy i przetwarzać je równolegle
```java
Flux.just(
     "jabłko", "pomarańcza", "banan", "kiwi", "truskawka")
     .buffer(3)
     .flatMap(x -> 
          Flux.fromIterable(x)
         .map(y -> y.toUpperCase())
         .subscribeOn(Schedulers.parallel())
         .log()
     )
.subscribe();

```


```java
Mono.just("Janek")
     .map(n -> n.toUpperCase())
     .map(cn -> "Witaj, " + cn + "!")
     .subscribe(System.out::println);
--------------------
<dependency>
   <groupId>io.projectreactor</groupId>
   <artifactId>reactor-core</artifactId>
</dependency>

<dependency>
   <groupId>io.projectreactor</groupId>
   <artifactId>reactor-test</artifactId>
   <scope>test</scope>
</dependency>

<dependencyManagement>
     <dependencies>
         <dependency>
             <groupId>io.projectreactor</groupId>
             <artifactId>reactor-bom</artifactId>
             <version>Bismuth-RELEASE</version>
             <type>pom</type>
             <scope>import</scope>
         </dependency>
     </dependencies>
</dependencyManagement>
```