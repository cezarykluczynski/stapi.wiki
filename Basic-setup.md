STAPI could be run by anyone, using resources found free on the internet. Some technical knowledge is required.

## Prequisitions
[Java 8 Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) has to be installed, and JAVA_HOME has to be set.

## Database
STAPI was tested with Oracle Express Edition 11g, and with PostgreSQL 9.4.

You will need a copy of one of the tested database engines. When database engine is installed, create new database using a tool of choice, for example, SQL Developer for Oracle, and PG Admin for PostgreSQL.

**Important note:** when creating database, charset must be set to UTF-8.

Once this is done, [[configure|configuration]] a datasource, a basic information of what database are you using, and where it is located. Copy file application-db.properties from either `server/src/main/resources/database/postgres` or from `server/src/main/resources/database/oracle`, and change password, user name, and, optionally URL (the default URL matches the defaults ports for both PostgreSQL and Oracle DB).

## Data
When database is set, data should be loaded to the empty database. This is done automatically when application is first started.

You have to move data sources configuration to the right location. Minimum is copying `server/src/main/resources/source/application-source.properties` one directory higher, to `server/src/main/resources/application-source.properties`.

To start application, use the following command:
```sh
./gradlew bootRun
```

Loading data could take a couple of hours, but is a one-time process.

## ETL steps configuration
For ETL to work, you should copy `server/src/main/resources/etl/application-etl.properties` one directory higher, to `server/src/main/resources/application-etl.properties`.

## More
To learn more about the other options, see [[development]].
