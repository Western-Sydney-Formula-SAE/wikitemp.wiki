# Testing

When we create software, we're essentially giving a set of instructions for the computer to follow. But how do we know if the computer understands and executes these instructions correctly? This is where testing comes into play.

## Unit Testing

**What is Unit Testing?** Imagine you're building a toy robot. Before you put all its parts together, you'd first make sure each individual part, like an arm or a wheel, works perfectly on its own. That's what unit testing does for software—it checks each small "part" or piece of code (like a function) to ensure it works as expected.

**Why?** By testing each small piece of your software, you can be more confident that all the individual parts are working correctly. This makes it easier to find and fix problems.

## Integration Testing

**What is Integration Testing?** Now, let's say all individual parts of your toy robot work fine. The next step is to see if they work well together. Does the arm attach correctly to the body? Does the wheel roll when connected to the motor? Integration testing for software is similar—it checks how different pieces of code work together.

**Why?** Even if individual parts of software work perfectly, we do not know how they will interact with one another once linked together. Integration testing ensures that the whole system works as intended.

## Continous Integration  (CI)

**What is CI?** Continuous Integration is a development practice where code changes are regularly merged to a central repository. After merging, automated tests and builds are run to ensure that these changes don't introduce errors.

Key Elements:
* Frequent Commits: Developers regularly push their changes (multiple times a day).
* Automated Testing: After each push, tests are automatically run to check for errors.
* Immediate Feedback: If there's an issue with the new code, the system alerts the developer.

Why is CI Important?

* Spot Issues Early: By integrating regularly, problems are detected and fixed sooner, making them easier and cheaper to resolve.
* Consistent Codebase: Everyone's changes are integrated often, ensuring a consistent and updated codebase.
* Faster Delivery: With a stable codebase and fewer errors, features and fixes can be delivered to users more quickly.


## Test Driven Development

![image](https://github.com/wrongwright/western-autonomous/assets/59275389/d5172de2-51c8-4a57-a4a6-507a0d6c1335)


Before writing any code, we first develop relevant unit tests for the code. Each new feature coming down the CI pipeline will have an accompanying set of tests to assert that it is behaving as expected.

The requirements for each feature are enumerated in the relevant document on Confluence. Based on the list requirements for the feature, the developer will iteratively develop the tests and code as per the TDD methodology.
What is TDD?

By combining programming, unit test writing and refactoring, TDD is a structuring practice that allows to obtain a clean code, easy to modify and answering the expressed needs which remains the first priority when developing an application. TDD has 3 phases:

    RED. First write a unit test in failure. The impossibility of compiling is a failure.
    GREEN. Write as soon as possible the production code sufficient to pass this unit test even if it means allowing the “worst” solutions. Of course if a clean and simple solution appears immediately, it must be realized but otherwise it is not serious the code will be improved incrementally during the refactoring phases. The aim here is to obtain as soon as possible the green bar of success of the unit tests.
    REFACTOR. This phase is often neglected but is essential because it eliminates possible code duplications but also makes it possible to make changes in architecture, factorization, presentation… This refactoring concerns both the production code and the test code and must not modify the external behavior of the program, which is materialized by a test execution bar that remains green.

The implementation of these 3 phases is done within 5 main stages which constitute the TDD cycle (Figure below).

Further Reading

[Introduction to Test Driven Development](https://hackernoon.com/introduction-to-test-driven-development-tdd-61a13bc92d92)

[Google Testing Blog - How much testing is enough?](https://testing.googleblog.com/2021/06/how-much-testing-is-enough.html?m=1)