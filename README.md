# Spring Bean Scopes

Учебный проект: области видимости бинов в контейнере Spring.

## Технологии
- Java 17+
- Maven
- Spring Context 5.3
- JUnit 4

## Что делает
- `helloworld` — singleton: всегда один и тот же объект (`true`)
- `cat` — prototype: каждый раз новый объект (`false`)

## Запуск
1. Открыть проект в IntelliJ IDEA и обновить Maven.
2. Запустить `App`.
3. Тест: запустить `AppTest`.