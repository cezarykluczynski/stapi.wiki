Periodically, database dumps will be made available, typically with every major update of STAPI data. This pages lists available database dumps. 

## Compatibility
Every dump is only compatible with a specific version or versions of STAPI. Compatibile versions are mentioned alongside download links.

## Download links
Dumps are hosted on S3 and can be downloaded directly.

### PostgreSQL
PostgreSQL dumps compatible with PostgreSQL 15.1+:
* [2023-01](https://s3.us-east-2.amazonaws.com/static.stapi/db_dumps/2023-01/postgres.sql) – version used for [2023-11](https://hub.docker.com/r/cezarykluczynski/stapi/tags?page=1&name=2023-01) Docker image version. Compatible with source code version 0.1.1 and up.

PostgreSQL dumps compatible with PostgreSQL 10+ (they work with PostgreSQL 15.1 too):
* [2022-12](https://s3.us-east-2.amazonaws.com/static.stapi/db_dumps/2022-12/postgres.sql) – fully polished version used for [2022-12](https://hub.docker.com/r/cezarykluczynski/stapi/tags?page=1&name=2022-12) Docker image version. Compatible with source code versions 0.0.13, 0.1.0, and 0.1.1.
* [2022-11](https://s3.us-east-2.amazonaws.com/static.stapi/db_dumps/2022-11/postgres.sql) – a bit uncomplete, created during major 2022 update. Compatible with versions 0.0.13 and 0.1.0.

### Oracle (deprecated)
Database dumps are available as zipped Oracle SQL files. They are not compatible with current version of application, and support for them was dropped in December 2022. Compatible Oracle DB version is 11+.
* [2018-06-09](https://s3.us-east-2.amazonaws.com/static.stapi/db_dumps/2018-06-09/stapi_oracle_dump_2018-06-09.zip) – dump from June 09, 2018. Compatible with version 0.0.13+.
* [2017-12-27](https://s3.us-east-2.amazonaws.com/static.stapi/db_dumps/2017-12-27/stapi_oracle_dump_2017-12-27.zip) – dump from December 27, 2017. Compatible with version 0.0.12+.

#### Changing user

STAPI is the default user. To change user, you can run this command:

`cat dump_name.sql | sed -e 's/into STAPI./into STAPI2./g; s/ "STAPI"."/ "STAPI2"."/g;' > dump_with_corrected_user.sql`

Where **STAPI2** is the target user. Note that the phrase **STAPI2** it is present twice in this command.

#### Importing
To import database dump, open SQL Developer as user STAPI (or whathever the user name should be), then enter command `@/path/to/dump.sql` (on Linux) or `@C:\path\to\dump.sql` (on Windows) and hit Ctrl + Enter. Import takes several minutes.

## Other SQL formats
If you are in a strong need of dumps for other database engines to be made available, please [open an issue](https://github.com/cezarykluczynski/stapi/issues).