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
Patch can be used as a decorator to the test function. Patch takes the name of the function that will be patched as an argument. 
The patch() decorator/context manager makes it easy to mock classes or objects in a module under test. The object you specify will be replaced with a mock (or other object) during the test and restored when the test ends. The mock object is then passed on to the test function. Code eg:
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
The return_value attribute on the MagicMock instance passed into your test function allows you to choose what the patched callable returns. In most cases, you'll want to return a mock version of what the callable would normally return. This can be JSON, an iterable, a value, an instance of the real response object, a MagicMock pretending to be the response object, or just about anything else. When patching objects, then it's essentially patching the object creation call. So, the return value of the MagicMock instance should be a mock object (the object of type for which original call was made but with our desired parameters). This returned object could be another MagicMock object.
````python
classA(obj):
   def myfunc(self,a,b):
       ...
````
````python
@patch("classA.myfunc")
def test_some_func(self,mock_myfunc):
    mock_myfunc.return_value = 3
    print classA.myfunc(10,5)
    #Output: 3
````

#### side_effect
Side Effect is used when you want to redirect the API call to another function, to raise an exception, handle multiple calls of the function.  Code eg:
````python
# redirect the API call to another function
def fake_func(args)
    return sum(args)
@patch("classA.func1")
def test_func(self,mock_func1)
   mock_func1.side_effect = fake_func
   print classA.func1(1,2,3,4)
   # 10
````
````python
# raises an exception
@patch("classA.func1")
def test_func(self,mock_func1)
    mock_func1.side_effect = KeyError
````
````python
# return an iterable(i.e. return a new value each time the function is called)
@patch("classA.func1")
def test_func(self,mock_func1)
    mock_func1.side_effect = [1,2,3,4,5]
    print classA.func1()
    # 1
    print classA.func1()
    # 2
    print classA.func1()
    # 3
    print classA.func1()
    # 4
````
````python
# return an iterable(i.e. return a specific value each time the function is called)
vals = {(1, 2): 1, (2, 3): 2}
def side_effect_return(*args):
    return vals[args]

@patch("classA.func1")
def test_func(self,mock_func1)
    mock_func1.side_effect = side_effect_return
    print classA.func1((1,2)
    # 1
    print classA.func1((2,3)
    # 2
````
#### spec
The MagicMock object behaves as if it has all the attributes of all the API's. For example- You might have to patch the plot function of the matplotlib.pyplot library but accidently patch the savefig function. The MagicMock object returned will still behave as though it has all the attributes of savefig even though we modeled it for plot function.
The solution to this is to spec the MagicMock when creating it, using the spec keyword argument: MagicMock(spec=Response). This creates a MagicMock that will only allow access to attributes and methods that are in the class from which the MagicMock is specced. Attempting to access an attribute not in the originating object will raise an AttributeError, just like the real object would. A safe usage of it is by passing an argument to the patch decorator `@patch("matplotlib.pyplot.plot",autospec=True)`

#### call_args
This is either None (if the mock hasn’t been called), or the arguments that the mock was last called with. This will be in the form of a tuple: the first member is any ordered arguments the mock was called with (or an empty tuple) and the second member is any keyword arguments (or an empty dictionary)

#### mock_calls
mock_calls records all calls to the mock object, its methods, magic methods and return value mocks.

#### assert_called[_once]
 Assert that the function call being was called at least once [exactly once]. Usage not recommended. Instead use `assert mock.call_count == 1`

#### assert_called_[once_]with(*args)
 Assert that the mock was called with the specified arguments. This is especially useful when unit testing a void function.

### Examples
#### Testing void functions with mock
````python
def plot_data (data, output_directory, output_file_name):
    x_data, y_data = (d for d in data)

    x = np.array(x_data)
    y = np.array(y_data)

    plt.figure()
    plt.plot(x, y, 'b-', label="Data")
    
    plt.legend()
    # plt.show()
    saver.check_if_dir_exists(output_directory)
    plt.savefig(output_directory + "/" + output_file_name + ".png")
    plt.close()
````
````python
@patch("matplotlib.pyplot.plot", autospec=True)
@patch("matplotlib.pyplot.savefig", autospec=True)
def test_plot_data(self, mock_savefig, mock_plot):
	data = ([[0, 1, 2, 3, 4, 5, 6, 7, 8], [0, 2, 4, 6, 8, 10, 12, 14, 16]])
	x_data, y_data = (d for d in data)
	x = np.array(x_data)
	y = np.array(y_data)

	vis.plot_data(data, current_dir, 'test')
	np.testing.assert_array_equal(x, mock_plot.call_args[0][0])
	np.testing.assert_array_equal(y, mock_plot.call_args[0][1])
	plt.savefig.assert_called_once_with(current_dir + "/" + "test" + ".png")
````
#### Mocking config parameters
````python
@data(([0, 1, 2, 3, 4, 5], [0, 1, 2, 3, 4, 5], [1, 0, 1, 0]))
@unpack
@patch("lib.config.USE_PYPLOT", 1)
def test_calc_plot_linear_fit_use_pylpot(self, x_in, y_in, expected_result):
	output = vis.calc_plot_linear_fit(x_in, y_in, current_dir, "linear_plot_test")
	# remove the image generated from plot function
	os.remove(current_dir + '/linear_plot_test.png')
	assert np.allclose(output, expected_result)
````
### Console Mock Coding Idioms
1. Do not check for intermediate return values in a function. Follow unittest guidelines of supplying an input and then checking the output of the function. What happens inside the function is supposed to be a black box. This ensures that if in the future the code of the function changes to use some other module but the essence of the function is still the same, then the unittest can be run directly to check if there's any flaw in the new code.

### Comparison of unittest.mock and Mockito Library
1. In mockito you always specify concrete arguments (a call signature), and its outcome, usually a return value via thenReturn or a raised exception via thenRaise. That effectively turns function calls into constants for the time of the test. eg
````python
from mockito import when
# stub `os.path.exists`
when(os.path).exists('/foo').thenReturn(True)
os.path.exists('/foo') # => True
os.path.exists('/bar') # -> throws unexpected invocation
````
2. While in unittest.mock the MagicMock objects assumed to possess all attributes, Mockito is very picky. The test will fail if we try to access a non-existent function.

3. In mockito you can specify return values for each set of call arguments. Using `when....then` the return values of a function can be specified for a specific set of arguments. But in unittest.mock, this can be implemented using `side_effect` by defining a separate module or by arranging the return values in a list so that whenever the first call is made irrespective of the arguments the first value is returned, with second call, the second element in the list is returned and so on.

### References
1. https://docs.python.org/3/library/unittest.mock.html#unittest.mock.Mock.return_value
2. https://blog.fugue.co/2016-02-11-python-mocking-101.html
3. https://stackoverflow.com/questions/16162015/mocking-python-function-based-on-input-arguments