The main way of providing configuration to STAPI is through Java properties.

First, follow [[basic setup|Basic setup#data]] guildlines on copying properties file into the right location.

When properties are in place, configuration can be done.

Configuration specific to Spring itself is described in Spring documentation.

## Configuration using profiles
The following profiles can be turned on and off for different effects:

* **etl** - when profile is present, ETL routines will execute the first time application is started. When profile is not present, it is assumed that the database state is right, which might or might not be true.
* **genderize** - whether or not connect to [Genderize.io](https://genderize.io/). When profile is present, connection would be made, and gender of real people will be decided upon responses from this API. If it is not gender accuracy that's currently important, it is advised that this profile be not present. Genderize.io offers 1000 free request a day, a number that could be exceeded when multiple tests are run, but a number well bellow what is needed for single datafeed, which required 150 to 200 API requests to Genderize.io.

Profiles **default, db, source** should always be on.

## Configuration properties
### Database properties
* **stapi.datasource.main.url** - URL of database, check Spring documentation for details
* **stapi.datasource.main.username** - database username
* **stapi.datasource.main.password=stapi** - database password

### Sources
* **source.mediaWiki.memoryAlphaEn.apiUrl** - URL of Memory Alpha API, or it's local fork.
* **source.mediaWiki.memoryBetaEn.apiUrl** - URL of Memory Beta API, or it's local fork.
For the remaining properties, see [[common properties section|configuration#common properties for all MediaWiki sources]].

#### Common properties for all MediaWiki sources
All MediaWiki sources share common properties:
* **source.mediawiki.XXX.minimalInterval** - minimal interval of requests. Default to **auto**. Could be either **auto** or number of milliseconds. If set to **auto**, it will be 0 for local fork, and one second for Wikia's wiki.
* **source.mediaWiki.XXX.logPostpones** - should the fact that API request was postponed be logged. Default to **false**'.
* **source.mediaWiki.XXX.intervalCalculationStrategy** - how should the interval between requests be calculated. Possible values are **FROM_BEFORE_SEND**, and **FROM_AFTER_RECEIVED**. **FROM_BEFORE_SEND** means that the interval will be calculated from before the request was send, and another request will be send, for example, 1000 milliseconds after the last one was send. **FROM_AFTER_RECEIVED** means that the interval will be calculated from after the response was received, and another request will be send, for example, 1000 milliseconds after the last response was received.