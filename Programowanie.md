# Praktyki
- używać pętli for (jeszcze lepiej foreach) zamiast while żeby ograniczyć zasięg zmiennych, a jeszcze lepiej małych metod
- ThreadLocalRandom zamiast Random
- Poznanie i wykorzystywanie bibliotek
- Używać Bigdecimal (albo kwoty np w groszach i wtedy int) zamiast float i double jeśli potrzebne są dokładne wartości np. 
`final BigDecimal TEN_CENTS = new BigDecimal( ".10");`
- Używać typów prostych zamiast typów opakowanych wszędzie tam gdzie jest to możliwe. Typy proste są mniej skomplikowane i szybsze.
- Unikać typu String, gdy istnieją bardziej odpowiednie typy