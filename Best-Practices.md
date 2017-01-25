##Documentation
Without documentation, it is hard to maintain any project and the developers have to re-invent the wheel. Keeping in mind future contributors and developers who will be using IRCLogParser, our aim should be document every piece of code that we write.

Specific to IRCLogParser, the documentation resides in `docs` directory. Before committing ensure to update the documentation by running the command `make html` to update the docs.

Open Issues: [#27](https://github.com/prasadtalasila/IRCLogParser/issues/27)

Closed Issues: [#25](https://github.com/prasadtalasila/IRCLogParser/issues/25)

##Testing
Testing is an important phase in any project, especially ours whose codebase in continuously getting older and larger. Testing is actually an information gathering activity and helps reduce the risks of things going wrong. You could write perfect code but it has so many dependencies which are not necessarily in your control. People might use it differently to how you expected. The platforms it’s used on might be wrongly setup. You might have misunderstood the problem that your code needs to solve etc; the list goes on. Your code could be solving the wrong problem, a changed problem, new information has been thrown in the mix, incorrect assumptions were made.

Specific to IRCLogParser since we will be analysing plethora of logs and we expect a particular trend in all our results we could even use testing to verify our results.

Other than that unit and end-to-end testing will help keep our code bug free.

**Unit Tests**

Unit Tests the smallest unit of functionality, typically a method/function (e.g. given a class with a particular state, calling x method on the class should cause y to happen). Unit tests should be focussed on one particular feature (e.g., calling the pop method when the stack is empty should throw an InvalidOperationException). 

In short, unit tests are as simple as possible, easy to debug, reliable (due to reduced external factors), fast to execute and help to prove that the smallest building blocks of your program function as intended before they're put together. 

**End to end testing**

End-to-end testing is a technique used to test whether the flow of an application right from start to finish is behaving as expected. The purpose of performing end-to-end testing is to identify system dependencies and to ensure that the data integrity is maintained between various system components and systems.

Open Issues: [#28](https://github.com/prasadtalasila/IRCLogParser/issues/28)
 