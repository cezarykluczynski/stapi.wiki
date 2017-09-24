This pages describes how to quickly start using STAPI, without caring for [[contracts]]. If you plan on integrating STAPI into a larger codebase, it would be best to use [[contracts]] to generate your client, or to use one of the existing [[clients]].

## Limits
While the API can be freely used, it usage is limited to 250 requests per hour per IP. In the begining of every hour, every IP gets a new 250 hits to use.

## API layout
Every entity in the API has REST two endpoints, one for searching and one for retrieving an entire entity, along with it's satellites. Available entity are listed on [this page](http://stapi.co/api/) on the bottom, in _Available RESTful services_ section.

## Example request
Take, for example, the Season entity. To get all seasons, one should call this URL: http://stapi.co/api/v1/rest/season/search

There, you will find a season one of The Next Generation, which happens to have UID SAMA0000001633 (entity UID's rarely change over time). So another call to the API renders all episodes from this season: http://stapi.co/api/v1/rest/season?uid=SAMA0000001633
