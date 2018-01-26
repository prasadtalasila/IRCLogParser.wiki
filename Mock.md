## Why Mock?
Often after we are don writing code, we intend to check if the code is  executing as intended to end to end. The code written may calling 3rd party API's or other modules of the same project. In such a case, we often intend to cross the boundaries between unit testing and integration testing by making real API calls and using real objects. 
Unit tests are about testing the outermost layer of the code. Integration tests are necessary, but the automated unit tests we run should not reach that depth of systems interaction. So, the mocks come in picture here.

## What is Mock?
Mock is the replacement of one or more function calls or objects with Mock calls or objects.