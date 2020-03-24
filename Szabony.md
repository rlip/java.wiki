# Thymeleaf
```java
<dependency>   
    <groupId>org.springframework.boot</groupId> 
    <artifactId>spring-boot-starter-thymeleaf</artifactId> 
</dependency>
```
#### dana z atrybutu rządania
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