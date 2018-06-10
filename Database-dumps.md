Periodically, database dumps will be made available, typically with every major update of STAPI data. This pages lists available database dumps. 

## Compatibility
Every dump is only compatible with a specific version or versions of STAPI. Compatibile versions are mentioned alongside download links.

## Oracle dumps
Database dumps are available as zipped Oracle SQL files. Compatible Oracle DB version is 11+.

### Changing user

STAPI is the default user. To change user, you can run this command:

`cat dump_name.sql | sed -e 's/into STAPI./into STAPI2./g; s/ "STAPI"."/ "STAPI2"."/g;' > dump_with_corrected_user.sql`

Where **STAPI2** is the target user. Note that the phrase **STAPI2** it is present twice in this command.

### Importing
To import database dump, open SQL Developer as user STAPI (or whathever the user name should be), then enter command `@/path/to/dump.sql` (on Linux) or `@C:\path\to\dump.sql` (on Windows) and hit Ctrl + Enter. Import takes several minutes.

### Download links
Dumps are hosted on S3 and can be downloaded directly.

* [2018-06-09](https://s3.us-east-2.amazonaws.com/static.stapi/db_dumps/2018-06-09/stapi_oracle_dump_2018-06-09.zip) – dump from June 09, 2018. Compatible with version 0.0.13+.
* [2017-12-27](https://s3.us-east-2.amazonaws.com/static.stapi/db_dumps/2017-12-27/stapi_oracle_dump_2017-12-27.zip) – dump from December 27, 2017. Compatible with version 0.0.12+.

## Other SQL formats
If you are in a strong need of dumps for other database engines to be made available, please open [an issue](https://github.com/cezarykluczynski/stapi/issues).