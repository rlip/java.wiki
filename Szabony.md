
|                        |                                           |
|------------------------|-------------------------------------------|
| FreeMarker             | spring-boot-starter-freemarker            |
| Groovy Templates       | spring-boot-starter-groovy-templates      |
| JavaServer Pages (JSP) | Brak (dostarczana przez Tomcat lub Jetty) |
| Mustache               | spring-boot-starter-mustache              |
| Thymeleaf              | spring-boot-starter-thymeleaf             |
 
 
 

# Thymeleaf
```java
<dependency>   
    <groupId>org.springframework.boot</groupId> 
    <artifactId>spring-boot-starter-thymeleaf</artifactId> 
</dependency>
```
#### dana z atrybutu żądania
```java
<p th:text="${message}">Miejsce zarezerwowane dla wiadomości.</p>
```
#### pętle
```java
<div th:each="ingredient : ${wrap}">   
            <input name="ingredients" type="checkbox" th:value="${ingredient.id}" />   
            <span th:text="${ingredient.name}">SKŁADNIK</span><br/> 
</div>
```