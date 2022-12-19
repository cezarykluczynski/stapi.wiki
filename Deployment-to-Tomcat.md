**Note**: Although this instruction probably is still valid, it's of little use since the introduction of [Docker images](https://hub.docker.com/r/cezarykluczynski/stapi), and will not be updated.

## Tomcat 8

STAPI deployment was tested with Tomcat 8.5.2. Necessary steps to deploy STAPI to Tomcat are:
* Have a Tomcat installed, preferably the newest 8.x version, but you can try with other versions (and [report an issue](https://github.com/cezarykluczynski/stapi/issues) if it does not work).
* Build war using `gradle clean assemble war`. Your local `application-stapi-custom.properties` file will not be copied inside the war.
* (Optionally) Edit `conf/catalina.properties` of your Tomcat instance, and add `"${catalina.base}/stapi"` to `common.loader` property, if you don't have a folder already where application's configuration is kept.
* Create file `application-stapi-custom.properties` in `stapi` directory on you Tomcat instance, or wherever your configuration files lives. File with than name, even if it's empty, has to be on the classpath for STAPI to start.
* Deploy war using Tomcat Manager, choosing the context path `/`. Using different Context path will deploy the application twice and render main page inaccessible, though the API endpoints will still work.

## Example configuration

Some configuration is usually necessary for STAPI to work on Tomcat.

Example configuration to be put into `application-stapi-custom.properties`:
```
# Probably don't want to run ETL routines on Tomcat
etl.enabled=false

# Database dialect
hibernate.dialect=org.hibernate.dialect.Oracle10gDialect

# URL, username and password for main schema
stapi.datasource.main.jdbcUrl=jdbc:oracle:thin:@/localhost:1521/XE
stapi.datasource.main.username=stapi
stapi.datasource.main.password=stapi

# URL, username and password for metrics schema
stapi.datasource.metrics.jdbcUrl=jdbc:oracle:thin:@//localhost:1521/XE
stapi.datasource.metrics.username=stapi_metrics
stapi.datasource.metrics.password=stapi_metrics

# Where should logs go
logging.log-files-path=../logs/stapi

# Logging all queries might not be the best idea
logging.level.hibernateSql=INFO

# Logging to full should be limited, the full logs with trace level can grow really fast
logging.level.full=INFO
```