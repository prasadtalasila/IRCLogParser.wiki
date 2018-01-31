### What is Hamcrest?
When writing tests we must maintain right balance between over-specifying the test (and making it
brittle to changes), and not specifying enough (making the test less valuable since it continues to pass even when the
thing being tested is broken). Hamcrest is a tool that allows you to pick out precisely the aspect under test and describe the values it should have. Such tests fail when the behavior of the aspect under test deviates from the expected behavior, yet continue to pass when minor, unrelated changes to the behavior are made.  
Hamcrest allows checking for conditions in your code via existing matchers classes. It also allows you to define your custom matcher implementations.  
### equal_to
Matches if object is equal to a given object.
````python
from hamcrest import *
import unittest
class BiscuitTest(unittest.TestCase):
    def testEquals(self):
        theBiscuit = Biscuit('Ginger')
        myBiscuit = Biscuit('Ginger')
        assert_that(theBiscuit, equal_to(myBiscuit))
    if __name__ == ’__main__’:
        unittest.main()
````