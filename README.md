# Reactive CRUD with Thymeleaf

Java 17 · Spring Boot 3.3.3 · Spring WebFlux · Thymeleaf · Reactive MongoDB

Start MongoDB before exercising the CRUD pages. The templates render server-side views while the application accesses MongoDB through the reactive driver.

## Compile with Maven

From the repository root, open the [application module](./spring-boot-webflux/) and run the following commands.

```sh
cd spring-boot-webflux
mvn clean compile
```

Review the [Maven configuration](./spring-boot-webflux/pom.xml) for dependencies and versions. To run the tests after configuring any required services, use `mvn test`.

[Browse related projects](https://github.com/AndresT13#spring-webflux)
