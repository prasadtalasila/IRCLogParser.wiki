## Why Mock?
Often after we are don writing code, we intend to check if the code is  executing as intended to end to end. The code written may calling 3rd party API's or other modules of the same project. In such a case, we often intend to cross the boundaries between unit testing and integration testing by making real API calls and using real objects. 
Unit tests are about testing the outermost layer of the code. Integration tests are necessary, but the automated unit tests we run should not reach that depth of systems interaction. So, the mocks come in picture here.

## What is Mock?
Mock is the replacement of one or more function calls or objects with Mock calls or objects.A mock function call returns a predefined value immediately, without doing any work. A mock object's attributes and methods are similarly defined entirely in the test, without creating the real object or doing any work.
Mocks should be handled very carefully as what value to be returned is entirely decided by the tester.

## Mock Life Cycle
1. Write test as if there were external API calls.
2. Determine which calls to be mocked.(Should be a small number else consider refactoring the code)
3. In the test function, patch the API Calls.
4. Set Responses for these patched calls.
5. Run the test.

## Mock Libraries
1. [unittest.mock](https://docs.python.org/3/library/unittest.mock.html) - for python 3
2. [Mock package](https://mock.readthedocs.io/en/latest/) - for python 2.7 (documentation same as [unittest.mock](https://docs.python.org/3/library/unittest.mock.html))
3. [Mockito Library](http://mockito-python.readthedocs.io/en/latest/)

This guide primarily covers [unittest.mock](https://docs.python.org/3/library/unittest.mock.html) and comparison between the unittest.mock package and Mockito Library.