## Overview
* STAPI production code is written in Java, using Spring.
* STAPI tests are written in Groovy, using Spock.
* ETL routines are written using Spring Batch.
* WSDL and XSD contracts are available.
* Swagger definitions are available.
* SOAP services are generated using CXF.
* REST services are generated using JAX-RS.
* Code is built with Gradle.

## Database
STAPI was tested with Oracle Express Edition 11g, and with PostgreSQL 9.4.

Database schema migrations are written using Liquibase, in a manner that _should_ allow it to be ran on any database that supports sequences. In theory, in addition to Oracle Express Edition 11g and PostgreSQL 9.4, STAPI should be possible to run with the following databases, but those were not tested yet: SQL Server, DB2, HSQLDB, H2, Firebird, and Apache Derby. As of now, there are no weird SQL tricks, just plain JPA 2.0 implemented with Hibernate. If you prefer running STAPI on any of the previously untested database, give it a shot and let others know.

To configure database, read the section [[database|Basic setup#database]] from [[basic setup|basic setup]] page.

## Java environment
Java 8 is required for development.

Having [Gradle](https://gradle.org/gradle-download/) installed locally is advised, but not required. For the purpose of this documentation, whenever a command starting with `gradle` is found, the `gradle` part could be replaced with `./gradlew` for people who decide on using Gradle Wrapper present in the repository, instead of installing Gradle.

## Running for the first time
Some of the project code is generated, namely mappers, SOAP entities and services using CXF, and REST entities and services using Swagger. Therefore, before expecting project to work in a IDE, run:

```sh
gradle clean assemble
```

After that, it should be possible to start developement.