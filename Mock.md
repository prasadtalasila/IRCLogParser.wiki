## Why Mock?
Often after we are done writing code, we intend to check if the code is  executing as intended end to end. The code written may be calling 3rd party API's or other modules of the same project. In such a case, we often intend to cross the boundaries between unit testing and integration testing by making real API calls and using real objects. 
Unit tests are about testing the outermost layer of the code. So, the mocks come in picture here.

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

## Patching API Calls
Patch can be used as a decorator to the test function, taking a string naming the function that will be patched as an argument.The patch() decorator/context manager makes it easy to mock classes or objects in a module under test. The object you specify will be replaced with a mock (or other object) during the test and restored when the test ends. The mock object is then passed on to the test function. Code eg:
````python
@patch("classA.func1")
def test_func(self,mock_func1)
````
If there are multiple functions to be patched then the decorator closest to the test function declaration is called first and the the first object passed onto the test function definition. Code eg:
````python
@patch("classA.func1")
@patch("classA.func2")
def test_func(self,mock_func2,mock_func1)
````
### What to patch
While patching one needs to be very careful to what one patches. It might not be as obvious as it might seem. There are two ways in which a module is imported. Depending on the way it is imported, the patch calls are made.
#### `import moduleA`
When importing this way the patch call be as follows:
````python
#my_module.py
import moduleA
def func()
````
````python
@patch("moduleA.classX")
def test_func(self,mock_classX)
````
#### `from moduleA import classX`
When importing this way, one must bear in mind that due to the semantics of the from ... import ... statement, the classes and functions are imported into the current namespace. So the patch should be:
````python
#my_module.py
from moduleA import classX
def func()
````
````python
@patch("my_module.classX")
def test_func(self,mock_classX)
````
By default, these arguments are instances of MagicMock, which is unittest.mock's default mocking object. You can define the behavior of the patched function by setting attributes on the returned MagicMock instance.

### MagicMock
MagicMock objects provide a simple mocking interface that allows you to set the return value or other behavior of the function or object creation call that you patched. This allows you to fully define the behavior of the call and avoid creating real objects. We'll now discuss some attributes of MagicMock instance:
#### return_value
The return_value attribute on the MagicMock instance passed into your test function allows you to choose what the patched callable returns. In most cases, you'll want to return a mock version of what the callable would normally return. This can be JSON, an iterable, a value, an instance of the real response object, a MagicMock pretending to be the response object, or just about anything else. When patching objects, the patched call is the object creation call, so the return_value of the MagicMock should be a mock object, which could be another MagicMock.

#### side_effect
Side Effect is used when you want to redirect the API call to another function, to raise an exception, handle multiple calls of the function.  Code eg:
````python
def mock_call(args)
--------------
@patch("classA.func1")
def test_func(self,mock_func1)
mock_func1.call1.side_effect = mock_call
````
#### spec
The MagicMock object behaves as if it has all the attributes of all the API's. For example- You might have to patch the plot function of the matplotlib.pyplot library but accidently patch the savefig function. The MagicMock object returned will still behave as though it has all the attributes of savefig even though we modeled it for plot function.
The solution to this is to spec the MagicMock when creating it, using the spec keyword argument: MagicMock(spec=Response). This creates a MagicMock that will only allow access to attributes and methods that are in the class from which the MagicMock is specced. Attempting to access an attribute not in the originating object will raise an AttributeError, just like the real object would. A safe usage of it is by passing an argument to the patch decorator `@patch("matplotlib.pyplot.plot",autospec=True)`
#### call_args

### Examples
#### Testing void functions with mock
#### Mocking config parameters

### Comparison of unittest.mock and Mockito Library
### References
1. https://docs.python.org/3/library/unittest.mock.html#unittest.mock.Mock.return_value
2. https://blog.fugue.co/2016-02-11-python-mocking-101.html
3. https://stackoverflow.com/questions/16162015/mocking-python-function-based-on-input-arguments