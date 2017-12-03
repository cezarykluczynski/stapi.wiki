STAPI currently compiles on Java 8. Migration to Java 9 is planned. 

This page is an incomplete list of prerequisites that have to be met before migration to Java 9 is possible.

* [x] [Semaphore](https://semaphoreci.com/) has to be able to built Java 9 projects.
* [ ] [Spring Boot 2.0](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.0-Release-Notes) has to be released, and used. This should imply using Spring Framework 5, stable version.
* [ ] Jacoco has to be updated to version 0.7.9.
* [ ] Hibernate has to be updated to 5.2.12.Final. Usages of deprecated method SessionFactory::getAllClassMetadata has to be replaced.
