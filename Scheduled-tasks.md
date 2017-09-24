This page lists scheduled tasks that are part of STAPI. Those are classes responsible for this tasks:

* **EndpointHitsCountingService** - persists raw endpoint hits statistics that were keept in the memory for a short period of time.
* **EndpointHitsReader** - updates summarized endpoint hits statistics shown [on statistics subpage](http://stapi.co/statistics).
* **ExpiredIPLimitsDeletingScheduler** - deletes expired entries in `throttle` table, responsible for keeping track of IP that access the API.
* **ThrottleIPLimitsRegeneratingScheduler** - regenerates API limits for every IP that used API recently.