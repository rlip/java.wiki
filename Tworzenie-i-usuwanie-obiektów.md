
*     decimal lepszy do liczb od float (błąd zaokrąglenia)
*     0 i 1 to jedyne dopuszczalne literały, reszta jako stałe
*     deklaracja zmiennej blisko użycia,
*     w switch jako default błędy
*     należy używać typów prostych zamiast opakowanych typów prostych i uważać na niezamierzone operacje autoboxingu
*     nie przechowywać referencji do obiektów jeśli nie będą już używane np. w tablicy (można przypisać im wartość null)
*     nie należy korzystać z oczyszczaczy, a w przypadku Javy 8 lub wcześniejszej — z finalizatorów, poza mechanizmami „siatek bezpieczeństwa” lub zwalniania niekrytycznych zasobów systemu operacyjnego
*     klasa reprezentująca zasób wymagający zamknięcia powinna implementować interfejs AutoCloseable. Potem można robić try z zasobami:

`try (InputStream in = new FileInputStream(src);`
        `OutputStream out = new FileOutputStream(dst)) {`
      `byte[] buf = new byte[BUFFER_SIZE];`
      `int n;`
      `while ((n = in.read(buf)) >= 0)`
         `out.write(buf, 0, n);`
   `}`

    jeśli coś ma być wydajne to zamiast tworzyć ciągle nowe obiekty można zapisać np. pattern do zmiennej finalnej:

`public class RomanNumerals {`
   `private static final Pattern ROMAN = Pattern.compile(`
      `"^(?=.)M*(C[MD]|D?C{0,3})"`
      `+ "(X[CL]|L?X{0,3})(I[XV]|V?I{0,3})$");`
   `static boolean isRomanNumeral(String s) {`
      `return ROMAN.matcher(s).matches();`
   `}`
`}`