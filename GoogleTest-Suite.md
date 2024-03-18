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


# Assertions
Note: 
* EXPECT_ macros generate nonfatal failures and ALLOW the current function to continue running
* ASSERT_ macros generate fatal failures and ABORT current function
* *All functions come with a EXPECT_ AND ASSERT_ *
## Explicit Success / Failure
### `SUCCEED()`
Explicitly generates a success. DOES NOT ensure the overall test will succeed, since success only occurs if NO assertions fail during a functions execution. Useful for testing control flow as opposed to testing an output.
### `FAIL()`
Generates fatal failure, returns from current function. Can only use in functions that return void
### `ADD_FAILURE()`
Generates non-fatal failure, allows current function to continue
### `ADD_FAILURE_AT( _file_path_ , _line_number_ )`
Generates nonfatal failure at file and line number specified (??)
## Boolean Conditions
### `EXPECT_TRUE( _condition_ )` || `ASSERT_TRUE( _condition_ )`
**Recall: expect == generates nonfatal fail, assert == fatal fail**
Verifies that condition is true
### `EXPECT_FALSE( _condition_ )` || `ASSERT_FALSE( _condition_ )`
Verifies that condition is false 

## Binary Comparison
### `EXPECT_EQ( _var1_ , _val2_ )`
Verifies that val1 == val2 

Performs pointer equality on pointers. Therefore it tests memory location and whether or not they are in the same place rather than whether or not they have the same value
### `EXPECT_NE( _val1_ , _val2_)`
Verifies that val1 != val2
### `EXPECT_LT( _val1_ , _val2_ )`
Verifies that val1<val2
### `EXPECT_LE( _val1_ , _val2_ )`
Verifies that val1<=val2
### `EXPECT_GT( _val1_ , _val2_ )`
Verifies that val1>val2
### `EXPECT_GE( _val1_ , _val2_ )`
Verifies that val1>=val2

## String Comparison
Used to compare C strings. If you want to compare two string objects, use EXPECT_EQ or EXPECT_NE instead

### `EXPECT_STREQ( _str1_ , _str2_ )`
Verifies that two C strings str1 and str2 have the *same contents*
### `EXPECT_STRNE( _str1_ , _str2_ )`
Verifies that the two C strings str1 and str2 have *different contents*
### `EXPECT_STRCASEEQ( _str1_ , _str2_ )`
Verifies that the two C strings str1 and str2 have the *same contents, ignoring case*
### `EXPECT_STRCASENE( _str1_ , _str2_ )`
Verifies that the two C strings str1 and str2 have *different contents, ignoring case*

## Floating-Point Comparison
Used to compare float values
** Due to rounding errors, user needs to carefully choose error bound. GTest provides assertions that use a default error bound based on Units in Last Place (ULPs)
#### Units in Last Place (ULPs)
> If the integer representations of two same-sign floats are subtracted then the absolute value of the result is equal to one plus the number of representable floats between them.

Basically if you subtract the integer representations and get one, then the two floats are as close as they can be without actually being equal. If you get two then they are still really close, with just one float between them

### `EXPECT_FLOAT_EQ( _val1_ , _val2_ )`
Verifies that the two **float** values val1 and val2 are approximately equal, to within **4** ULPs from each other
### `EXPECT_DOUBLE_EQ( _val1_ , _val2_ )`
Verifies that the two **double** values val1 and val2 are approximately equal, to within **4** ULPs from each other.
### `EXPECT_NEAR( _val1_ , _val2_ , _abs_error_ )`
Verifies that the difference between val1 and val2 **does not** exceed the absolute error bound abs_error
* Revisit, dont rly understand this

## Exception Assertions 
These assertions verify that a piece of code throws/doesn't throw an exception. 
- Using these requires that exceptions be enabled in build environment
### `EXPECT_THROW( _statement)_ , _exception_type_ )` 
Verifies that statement throws an exception of type _exception_type_
### `EXPECT_ANY_THROW( _statement_ )`
Verifies that statement throws an exception of _any_ type
### `EXPECT_NO_THROW( _statement_ )`
Verifies that statement does not throw any exception