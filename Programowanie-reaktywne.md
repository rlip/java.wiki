# Reactor
Mono i Flux to implementacje publishera Mono strumienia reaktywnego.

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