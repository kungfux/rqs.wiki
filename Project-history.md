This project began in 2012 when I decided to create a tool to simplify the search of requirements stored in Excel files that are used by QA engineers, developers, analytics and other people. It was named _RQS_ and located in the `gui` branch.

When this was done, other people found this tool useful. Since it takes a lot of time to parse Excel files, that was done for every user request, I have created another implementation of the utility that provides web service to perform a search in a second. This time it was named _WebQA_ and located in `webqa` branch.

_WebQA_ worked well but sometimes we experienced exceptions by different reasons. That is why I started working on the next implementation. It is called _Fuse_ and located in `fuse` branch. The work was not stopped and froze before competition because our requirements have highly changed.

The most recent implementation of the utility called _jRQS_ is located in the `java_web_app` branch. Instead of creating web servers ourselves we started to use a Tomcat and Java Server Pages (JSP). The `master` branch contains this Java implementation and is the default one.

Since this repository contains all the implementations, it has 4 main branches and looks like as on the picture below.

![branches](https://user-images.githubusercontent.com/10548881/30167996-c8d61d94-93f0-11e7-84f5-271a47d7e73a.png)