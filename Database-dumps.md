Periodically, database dumps will be made available, typically with every major update of STAPI data. This pages lists available database dumps. 

## Compatibility
Every dump is only compatible with a specific version or versions of STAPI. Compatibile versions are mentioned alongside download links.

## Download links
Dumps are hosted on S3 and can be downloaded directly.

### PostgreSQL
PostgreSQL dumps compatible with PostgreSQL 15.1+:
* [2023-03](https://s3.us-east-2.amazonaws.com/static.stapi/db_dumps/2023-03/postgres.sql) – version used for [2023-03](https://hub.docker.com/r/cezarykluczynski/stapi/tags?page=1&name=2023-03) Docker image version. Compatible with source code version 0.1.2 and up.
* [2023-02](https://s3.us-east-2.amazonaws.com/static.stapi/db_dumps/2023-02/postgres.sql) – version used for [2023-02](https://hub.docker.com/r/cezarykluczynski/stapi/tags?page=1&name=2023-02) Docker image version. Compatible with source code version 0.1.2 and up.
* [2023-01](https://s3.us-east-2.amazonaws.com/static.stapi/db_dumps/2023-01/postgres.sql) – version used for [2023-01](https://hub.docker.com/r/cezarykluczynski/stapi/tags?page=1&name=2023-01) Docker image version. Compatible with source code version 0.1.1 and up.

PostgreSQL dumps compatible with PostgreSQL 10+ (they work with PostgreSQL 15.1 too):
* [2022-12](https://s3.us-east-2.amazonaws.com/static.stapi/db_dumps/2022-12/postgres.sql) – fully polished version used for [2022-12](https://hub.docker.com/r/cezarykluczynski/stapi/tags?page=1&name=2022-12) Docker image version. Compatible with source code versions 0.0.13, 0.1.0, and 0.1.1.
* [2022-11](https://s3.us-east-2.amazonaws.com/static.stapi/db_dumps/2022-11/postgres.sql) – a bit uncomplete, created during a major update in 2022. Compatible with versions 0.0.13 and 0.1.0.

## Other SQL formats
If you are in a strong need of dumps for other database engines to be made available, please [open an issue](https://github.com/cezarykluczynski/stapi/issues).