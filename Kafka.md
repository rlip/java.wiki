* Wiadomości w partycjach są zapisywane w kolejności w jakiej zostały wysłane
* Consumery czytają wiadomości w kolejności w jakiej zostały zapisane w partycji
* Jeśli replication factor wynosi N to consumery i producery mogą tolerować n - 1 zepsutych brokerów, więc dobrze jakby wynosił 3
* Dopóki jest stała liczba partycji to ten sam klucz będzie szedł na tą samą partycję 
-----------------------------
Komendy:
```java
//nowy topic: 
kafka-topics --zookeeper localhost:2181 --topic second_topic 
             --create --partitions 3 --replication-factor 1

//lista topiców:
kafka-topics --zookeeper localhost:2181 --list

//szczegóły topicu:
kafka-topics --zookeeper localhost:2181 --topic first_topic --describe

//dodanie wiadomości do kolejki
kafka-console-producer --broker-list localhost:9092 --topic first_topic
//można dodać jakiś paramter dodając --producer-property acks=all


//czytanie 
kafka-console-consumer --bootstrap-server localhost:9092 --topic first_topic  
//domyślnie czyta tylko nowe, a dodając --from-begining to od początku. 
//przypisujemy consumera do grupy dodając mu parametr --group my-first-application
//Wtedy zawsze czyta tylko nieprzeczytane przez grupę

//lista consumer groups
kafka-consumer-groups --bootstrap-server localhost:9092 --list

//szczegóły danej grupy
kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group my-first-application

```
-----------------------------
![kafkadiag](https://images.tinypic.pl/i/00997/2o1ria6az0ps.png)
-----------------------------
**Topic** - temat jak np. gps_signal

każdy topic może mieć ileśtam partycji

w każdej partycji są wiadomości mające swój topic

wiadomości są tam określony czas, np 2 tygodnie, nie można ich modyfikować

![](https://images.tinypic.pl/i/00997/fzf99njloiam.png)
-----------------------------

**Bokers** - to serwery, mają id - integer

topic rozkłada się na brokery w taki sposób że partycje rozdzielone są na różne borkerach (chyba że jest za mało serwerów)

-----------------------------

**Replication (factor)** - ustawia się na ile borkerów mają się bacupować partycje

jest tylko 1 brocker, który jest liderem i może otrzymywać i przekazywać dane dla jednej partycji, a wszystkie pozostałe ISR (in-sync replica) tylko się synchronizują

Jak Leader się zepsuje to jeden z ISR zostaje nowym leaderem, a jak poprzedni leader wstanie to próbuje zostać liderem z powrotem

![](https://images.tinypic.pl/i/00997/bn8p5fq081qy.png)
-----------------------------
**Producers** - zapisują dane do topiców, automatycznie wiedzą do jakiego brokera i partycji zapisać, nie trzeba tego ustawiać
Są 3 możliwości zapisywania danych przez producerów:
- acks=0 - wysyła bez potwierdzenie - możliwa jest utrata danych
- acks=1 - wysyła z potwierdzeniem - domyślne (ograniczona, ale możliwa utraty danych)
- acks=all - leader i ISR - wysyłają potwierdzenie (bez utraty danych)

Producery mogą wysyłać wiadomości z key. Kafka gwarantuje, że wszystkie wiadomości z takim samym key trafiają na ta samą partycję np. truck_id - jeśli potrzebujemy kolejności. Jeśli nie będzie klucza, to producer wyśle wiadomośc do każdego brokera

-----------------------------
**Consumers** - czytają określony topic identyfikowany przez name.
Dane w ramach jednej partycji czytane są w określonej kolejności.

Mogą być w grupach. Każda consumer z grupy czyta z min. jednej partycji, a jeśli jest więcej consumerów w grupie niż partycji, to niektóre będą nieaktywne

![](https://images.tinypic.pl/i/00997/sudo32go7aw4.png)
-----------------------------
**Consumer Offsets**

Kafka zapisuje offesty consumergroups w topicu: __customer_offsets Kiedy consumer z grupy przetwarza dane otrzymane od Kafki powinien zapisać offesty tych danych w tym topicu - robione automatyczne. Są 3 możliwości zapisywania tych offsetów:
- at most once - consumer committuje offesty od razu jak otrzyma wiadomość - jak coś ujdzie potem nie tak to ta wiadomość jest utracona
- at least once - commituje tylko po tym jak wiadomość zostanie przetworzona (zwykle preferowana) - jak coś pójdzie nie tak to wiadomość zostanie przetworzona ponownie. Trzeba się upewnić, że możliwe ponowne przetworzenie wiadomości nie będzie groźne do systemu
- exact once - tylko pomiędzy kafkami

-----------------------------
**Broker discovery** - wystarczy że klient połączy się z dowolnym borkerem, a otrzyma w metadanych adresy wszystkich borkerów

-----------------------------
**Zookeeper**:
- zarządza brokerami, 
- pomaga w wyznaczeniu lidera, jak poprzedni padnie, 
- wysyła notyfikacje
- kafka nie może pracować bez zookeepera
- defaultowo na produkcji jest 3,5, albo 7 zookeeperów
- też jeden jest liderem - do niego kafka zapisuje, a z pozostałych tylko odczytuje,
- producery i consumery nie zapisują ani nie czytają z zookeperów 
- od wersji 0.10 nie przechowuję offsetów consumerów
