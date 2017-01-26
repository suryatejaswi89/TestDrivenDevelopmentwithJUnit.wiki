## Welcome to the TestDrivenDevelopmentwithJUnit wiki!

I just started exploring the Test Driven Development and I find it quite interesting. Here is a step by step procedure to write your own JUnit test cases for your code.

1. Requirements : Eclipse IDE, JUnit jar file which can be downloaded from https://github.com/junit-team/junit4/wiki/Download-and-Install 

2. What is JUnit ?
JUnit is unit test framework that have been developed to write the test cases for Java in java. 

Step - by - step approach to your first JUnit test case:

1. Create a new Java project called JUnittestproject.
2. Create a src folder and declare a package com.junitproject.test
3. Include the JUnit jar library in the project by adding it in the buildpath.
4. Create a java class BasicOperations.java with methods for all the basic arithmetic operations.
5. Create a JUnit test class BasicOperations.java -> right click ->new -> JUnitTest case.
6. Select the class to be tested and click next where you can select all the methods you need to test.
7. The Test class is created with pre-populated tests for the methods.
8. JUnit uses annotations to identify the testcases.
9. In each test case, you need to implement assertEquals method with three arguments - A message, expected output and the actual output.

for Ex:    
    (public static int addition(int a, int b){
    int c = a + b;
    return c;
    })

10. Run the Testclass as JUnit Test.




