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
Dumps are hosted on Google Drive. You can ignore unsuccessful preview attemp, and just hit download icon in the top right corner.

* [2017-12-27](https://drive.google.com/file/d/1iVdS4vvSHqVQeqTU9hVSAuxwnhR8DGDA/view?usp=sharing) – dump from December 27, 2017. Compatible with version 0.0.12+.

## Other SQL formats
If you are in a strong need of dumps for other database engines to be made available, please open [an issue](https://github.com/cezarykluczynski/stapi/issues).