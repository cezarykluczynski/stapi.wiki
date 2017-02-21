This page lists custom Gradle tasks.

## endpointGen
Task for generating scaffold endpoint code. After running the task, code will not compile and has to be corrected by hand, but some time could be saved this way. Two parameters are passed, target entity name and source entity name. Both entities should have the same name as the DB entities from model module, for example, **Movie** or **AstronomicalObject**.

Usage:

**gradle -PsourceEntityName=Comics -PtargetEntityName=ComicStrip endpointGen**