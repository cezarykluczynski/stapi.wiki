Clients, endpoints, and STAPI data are versioned independently.

## Clients ##

[Clients](http://stapi.co/clients) for every language are versioned independently, as only Java client is maintained as part of this repository. It's best to always use newest version of clients and refer to clients individual documentation.

## Endpoints ##

Some REST endpoints have more than one version. This is because model for the underlying entities had changed, and had to be reflected in the API in a non-breaking maner. This means that newest version is always prefered for client application, but for now, the older versions of endpoints will work. Endpoints that have only one version should not be considered deprecated, of course.

SOAP endpoints have only one version, originally created back in 2017, and has since been deprecated, but will keep serving data for the time being.

Java REST client and REST contracts lists endpoints with more than one version. Some endpoints have search V1, but full entity has V2.

IDs from endpoints versions are compatible, of course, because it's still the same data being served.

## Data ##

Data is versioned by the month it was gathered, in `2022-12` format. [Docker images](https://hub.docker.com/r/cezarykluczynski/stapi) are versioned in this maner too. 

Current data version for stapi can be checked [here](http://stapi.co/api/v1/rest/common/dataVersion).

[[Java client]] since version `0.1.0` has a method to check data version.