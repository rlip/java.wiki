# Thymeleaf
```java
<p th:text="${message}">Miejsce zarezerwowane dla wiadomości.</p>
```
```java
<div th:each="ingredient : ${wrap}">   
            <input name="ingredients" type="checkbox" th:value="${ingredient.id}" />   
            <span th:text="${ingredient.name}">SKŁADNIK</span><br/> 
</div>
```