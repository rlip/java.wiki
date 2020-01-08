# Spring Cloud Config
https://cloud.spring.io/spring-cloud-config/reference/html/

### Server
Przechowuje konfiguracje mikroserwisów i to dla różnych środowisk
Potrzebny jest:
- klasa cloud server np. z springboota
- repozytorium gita
- spring.appication.name, server.port i spring.cloud.config.server.git.url
- @EnableConfigServer przy @SpringBootApplication
- zapisujemy w gicie nasze propertisy, domyślne + osobno dla każdego środowiska

### Client
Potrzebny jest cloud client
zamiast application.properties można użyć bootstrap.properties i tam
spring.application.nane
spring.cloud.config.url
spring.profiles.active  // które środowisko, można też z parametru uruchomienia jara to ustawić