## Overview
* STAPI production code is written in Java, using Spring.
* STAPI tests are written in Groovy, using Spock.
* ETL routines are written using Spring Batch.
* WSDL and XSD contracts are available.
* Swagger definitions are available.
* Code is built with Gradle.

## Database
STAPI was tested with Oracle Express Edition 11g, and with PostgreSQL 9.4.

Database schema migrations are written using Liquibase, in a manner that _should_ allow it to be ran on any database that supports sequences. In theory, in addition to Oracle Express Edition 11g and PostgreSQL 9.4, STAPI should be possible to run with the following databases, but those were not tested yet: SQL Server, DB2, HSQLDB, H2, Firebird, and Apache Derby. As of now, there are no weird SQL tricks, just plain JPA 2.0 implemented with Hibernate. If you prefer running STAPI on any of the previously untested database, give it a shot and let others know.

To configure database, read the section [[database|Basic setup#database]] from [[basic setup|basic setup]] page.

## Java environment
Java 8 is required for development.

Having [Gradle](https://gradle.org/gradle-download/) installed locally is advised, but not required. For the purpose of this documentation, whenever a command starting with `gradle` is found, the `gradle` part could be replaced with `./gradlew` for people who decide on using Gradle Wrapper present in the repository, instead of installing Gradle.

## (Optional) Local MediaWiki instances
Optionally, a local MediaWiki installations, a software that Memory Alpha and Memory Beta uses, could be used to speed up development.

PHP, MySQL (recommended, but other databases could probably be used) will be required.

MediaWiki installation is documented [here](https://www.mediawiki.org/wiki/Manual:Installation_guide). Two copies od MediaWiki are required, one for Memory Alpha, and one for Memory Beta.

Next, download XML dumps from [Memory Alpha](http://memory-alpha.wikia.com/wiki/Special:Statistics) and  [Memory Alpha](http://memory-beta.wikia.com/wiki/Special:Statistics). 

Importing XML dumps is documented [here](https://www.mediawiki.org/wiki/Manual:Importing_XML_dumps).

Edit `server/src/main/resources/application-source.properties` so that `source.mediaWiki.memoryAlphaEn.apiUrl` points
to your copy of Memory Alpha, and `source.mediaWiki.memoryBetaEn.apiUrl` points to your copy of Memory Beta.

## Running for the first time
Some of the project code is generated, namely mappers, SOAP entities and services using CXF, REST entities and services using Swagger, and static JPA metamodel. Therefore, before expecting project to work in a IDE, run:

```sh
gradle clean assemble
```

Then, copy `src/main/resources/source/application-source.properties` a one directory higher, so it's at `server/src/main/resources/application-source.properties`.

After that, it should be possible to start developement. Do so by running `server/src/main/java/com/cezarykluczynski/stapi/server/Application.java` in your IDE.
