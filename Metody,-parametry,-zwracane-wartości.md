# Praktyki
- Dobrze jest sprawdzić ograniczenia parametrów, dzięki czemu będzie można szybciej wykryć błąd
- Dobre nazwy metod
- Bez długich nazw parametrów
- Lepiej używać interfejsów zamiast klas
- Lepiej dwuelementowe enum niż bool
- Lepiej nie wystawiać takiej samej metody z taką samą liczbą parametrów, a najlepiej ją inaczej nazwać
- Nie zwracać nulli zamiast pustych tablic lub kolekcji

# optional
Jeśli tworzymy metodę, która nie zawsze będzie w stanie zwrócić wartość, i wierzymy, że dla użytkowników metody ważne będzie każdorazowe uwzględnienie takiej ewentualności, warto rozważyć zwrócenie obiektu opcjonalnego. Musimy jednak pamiętać o prawdziwych konsekwencjach wydajnościowych związanych ze zwracaniem takich obiektów — w metodach wymagających szczególnie dużej wydajności zwrócenie null lub zgłoszenie wyjątku może okazać się lepszym wyborem. Prawie nigdy nie stosuj obiektów opcjonalnych w sytuacjach innych niż zwracanie wartości.
```java 
// Wykorzystanie obiektu opcjonalnego do zgłoszenia wybranego wyjątku
Toy myToy = max(toys).orElseThrow(TemperTantrumException::new);
```