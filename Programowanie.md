# Praktyki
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