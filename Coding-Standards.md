## Purpose
This guide outlines a set of generic and language specific rules when writing any code. 

These rules help ensure code is easily maintainable and includes industry standards for writing reliable code in mission critical applications.

## General Rules
1. **No recursion allowed**, use loops instead. The bounds of a recursive function are not immediately clear. Any other structures which do not have an immediately clear bounds or logic flow should also be avoided, if easier to understand alternatives are available to use.

2. **All loops must have an upper bound** (except for main loop). This is to avoid ever having Mission critical code ending up in an infinite loop.
3. **Functions should be no longer than 100 lines** of text. This does not include comments.
4. **Functions should define no more than 10 parameters**
5. **Data objects shall be declared at the smallest possible level of scope**. Global variables are not allowed. It’s always better to pass in any necessary parameters to the function as it makes it independently testable.<br />
[Here are some more reasons why it’s bad practice.](http://wiki.c2.com/?GlobalVariablesAreBad)
6. **Objected oriented structures such as classes should be avoided in all cases**. Core OOP concepts like inheritance and encapsulation create inter-dependencies between functions, making it harder to test individual functions.
7. **Never implicitly convert variables between different types**. (e.g. never change a variable from an `integer` type to a `string` type)
8. Avoid use of dynamic memory (heap) operations after initalisation. The reason is simple: memory allocators, such as `malloc`, and garbage collectors often have unpredictable behaviour that can significantly impact performance.</p>
A notable class of coding errors also stems from mishandling of memory allocation and free routines: forgetting to free memory or continuing to use memory after it was freed, attempting to allocate more memory than physically available, overstepping boundaries on allocated memory etc.<br /><br />
Forcing all applications to live within a fixed, pre-allocated, area of memory can eliminate many of these
problems and make it easier to verify memory use.
9. When writing mission critical code, always follow the Test-Driven-Development (TDD) methodology.
10. Write code with the reader in mind
Our codebase (and most individual components submitted to it) is expected to continue for quite some time. As a result, more time will be spent reading most of our code than writing it.</p>
We explicitly choose to optimise for the experience of our average software engineer reading, maintaining, and debugging code in our codebase rather than ease when writing said code.<br /><br />
When something surprising or unusual is happening in a snippet of code (for example, transfer of pointer ownership), leaving textual hints for the reader at the point of use is extremely valuable.
11. Be as explicit as possible when defining and passing variables (e.g. when passing parameters to function that will not change, use the `const` declaration or equivalent)

## C / C++ Specific Rules
1. Preprocessor directives shall only be used for `#include` statements (to include relevant libraries). Do not use #define to define constants etc.

2. The `#define` Guard
All header files should have #define guards to prevent multiple inclusion. The format of the symbol name should be `<FILE>_H_`.
```
#ifndef FOO_ _H_
#define FOO _H_
...
#endif  // FOO _H_
```

3. Forward Declarations are not allowed in any codebase. Instead, include the headers you need.

4. Inline functions are not allowed. This is to ensure maximum readability.
5. The return value of non-void functions must be checked by each calling function, and the validity of parameters must be checked inside each function.</p>
The only exception to this is where the response to an error would be no different than the response to success, hence there is little point in explicitly checking a return value. This is often the case with calls to `printf` or `close` for example.
6. With few exceptions, place code in a namespace. Namespaces should have unique names based on the project name and if necessary, its path. Do not use inline namespace.</p>
Namespaces subdivide the global scope into distinct, named scopes, and so are useful for preventing name collisions in the global scope. [Read more about namespaces and this rule](https://google.github.io/styleguide/cppguide.html#Namespaces) . 
7. Do not use using-directives (e.g., `using namespace std`). This is to avoid clashes of functions from different namespaces with the same identifier.