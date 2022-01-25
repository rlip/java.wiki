# Webclient 
Lepiej użyć webkienta niż resttemplate, tak zalecają twórcy. RestClient nie jest już rozwijany

```java
    public List<Movie> retrieveAllMovies() {
        String getAllMoviesUrl = GET_ALL_MOVIES_V1;
        List<Movie> movieList;
        try {
            movieList = webClient.get().uri(getAllMoviesUrl)
                    .retrieve() // actual call is made to the api
                    .bodyToFlux(Movie.class) //body is converted to flux(Represents multiple items)
                    // mono by było jak spodziewamy się 1 wpisu
                    .collectList() // collecting the httpResponse as a list\
                    .block(); // This call makes the Webclient to behave as a synchronous client.

```

# Wiremock
```java

    //wiremock
    testImplementation "com.github.tomakehurst:wiremock-jre8-standalone:2.24.1"
    implementation "com.github.JensPiegsa:wiremock-extension:0.4.0"

-----
@ExtendWith(WirMockExtention.class)
public class MoviesRestClientTest {
    
    @InjectServer
    WireMockServer wireMockServer;

    @ConfigureWiremock
    Options options = wiremockConfig.port(8088)
            .notifier(new ConsoleNotifier(true))
}


```