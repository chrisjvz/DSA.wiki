GoogleTest is a testing framework developed by the Testing Technology team with Google’s specific requirements and constraints in mind. Whether you work on Linux, Windows, or a Mac, if you write C++ code, GoogleTest can help you. And it supports any kind of tests, not just unit tests.
# Basics
**These definitions are inline with GoogleTest but are not necessarily universal**

Test : Exercise a particular program path with specific input values and verify the results

Test Case / Test Suite : Refers to grouping related tests 


# TEST()
- Is a macro meant to define and name a function 
- Use GTest Assertions to check values inside this macro/pseudofunction
- Test result determined by assertions, if any fail, the test fails regardless of whether a single or multiple assertions within this test fail

```
TEST(TestSuiteName, TestName) {
  ... test body ...
}
````

# Test Fixtures
*Ideal when you want to use the SAME data configurations for multiple tests*
- Ensure that every test within fixture runs under the same conditions. Makes tests more reliable 
- Centralizing common setup and teardown code means a fixture reduces redundancy and promotes suite maintainability 
- Fixtures isolate system under test through a controlled environment, essential for accuracy in identifying cause of test failures
Created by subclassing `::testing::Test` and using `Test_F()` macro instead of `TEST()`

### SetUp()
Runs before each test method in the class. It's used to prepare the environment for the test, such as initializing objects and setting up necessary conditions.
### TearDown() 
Runs after each test method in the class completes, regardless of the test's outcome. It's used for cleanup activities, like deallocating resources and resetting external systems.
