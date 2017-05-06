Contributing to STAPI mainly involves writing new code, fixing the existing code, testing and reporting bugs, and proofreading.

## Writing code and fixing bugs
STAPI is written in Java, with tests written in Groovy. Some degree of knowledge of those two languages is therefore a must for anyone who wishes to contribute code to STAPI itself. People working in other languages, can still contribute [[clients]].

For STAPI to be complete, a number of entities ought be created and populated with data. [[Work progress]] page list entities that are yet to be implemented. If you wish to pick one to work on, please do. Dropping an e-mail to [@cezarykluczynski](https://github.com/cezarykluczynski) would be cool, so we won't duplicate any work.

Please note that tests are required for every piece of code. Pull requests won't be accepted until code is covered with tests.

There are tests in the project already. There is also Checkstyle and CodeNarc. Code contributed should comply to rules enforced by those tools. It should build of course, too.

## Testing and reporting bugs
In theory, STAPI has a number of integration tests than guards every endpoint, so data can be obtained from it. Bugs can happen and will happen, however, so every manual test is welcomed. Any bug found can be reported using GitHub issues.

## Reporting data errors
STAPI gathers data from other sources to populate it's tables. 

It could happen that data in those sourced was incorrect. When this is so, data should be fixed in the source. Both Memory Alpha and Memory Beta will gladly accept a contribution that fixes a problem. 

It could also happen that the data in the source was correct, but it was extracted incorrectly, or not extracted at all. If that's the case, an issue should be opened on GitHub, or alternatively, a pull request fixing the issue can be opened. 

## Proofreading
STAPI was not created by a native English speaker, sofixes can to contributed to both documentation stored in this wiki, and to frontend in project's repository (`server/src/main/web/`). The application itself, e.g. logging message and exceptions, is of much less importance.