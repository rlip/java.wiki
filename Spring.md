#### ------------ r1 ------------ 
Można w konfigu deklarować coś jako aspekt, i można to tam podłączyć pod jakąś funkcję i wywołać przed albo po niej s35
#### ------------ r3 ------------ 
Można korzystać z profili w konfiguracjach przed nazwą klasy lub metody, s90+. Komponenty bez profili przypisywane są zawsze
```
@Configuration @Profile("dev")
public class DevelopmentProfileConfig
```