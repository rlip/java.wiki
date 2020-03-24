# Equals, Cloneable Comparable
### Equals
x.equals(x) musi zwracać true,
x.equals(null) musi zwracać false,
jak x.equals(y) to y.equals(x)
jak x.equals(y) i y.equals(z) to x.equals(z) 
Trzeba uważać z dziedziczeniem. Zamiast tego można stosować kompozycję - czyli w klasie zapisać obiekt, który miałby być dziedziczony.
Czyli porównać czy jest ten sam obiekt (Float.compare(float, float) dla float, Double.compare(double, double), == dla pozostałych prostych, equals dla obiektów

### Cloneable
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
