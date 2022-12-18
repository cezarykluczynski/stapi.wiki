STAPI currently compiles on Java 8. Migration to Java 11, and then to Java 17, is planned.

## Java 11 ##
This page is an incomplete list of prerequisites that have to be met before migration to Java 11 is possible.

* [ ] Hibernate has to be updated to 5.2.12.Final. Usages of deprecated method SessionFactory::getAllClassMetadata has to be replaced.
