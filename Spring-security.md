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