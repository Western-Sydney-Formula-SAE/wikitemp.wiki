## Purpose
To provide rules and best practice when documenting code whether inside source code, or externally (i.e. Github Wiki)

## Code Comment Rules
1. Each function must have a description briefly summarising its purpose along with a list of inputs and outputs. If a language has Doxygen support, always follow that format.

2. Algorithms or and code inside functions should have a comment summarising their function where code is not self-explanatory or obvious in its nature.</p>
Examples when _not_ to comment: 
    1. Basic Operations (addition, subtraction or basic math ops), 
    2. I/O to console
    3. Function calls (but this can vary)
    4. Other basic common operations.

## What is Doxygen?
Doxygen is a documentation generator, a tool designed to create comprehensive documentation from annotated source code.</p>
It supports multiple programming languages including C++, C, Java, Objective-C, Python, and others. Doxygen extracts documentation from source code comments formatted in a way that Doxygen can parse.</p>

It generates an HTML-based documentation website, LaTex, RTF, or man-pages, making it an essential tool for projects requiring detailed documentation, especially in collaborative environments and open-source projects.

### C / C++ Doxgen Guide
In C / C++, Doxygen comments generally start with "Qt Style" `/**` and end with `*/`.</p> Alternatively per line comments can be used: `//` (try `///` in VSCode for auto doxygen completion thanks to Intellisense).</p>

Below is a basic example of documenting a function:

```
/**
 * @brief Adds two integers and returns the result.
 * 
 * Detailed description, if necessary.
 *
 * @param a First integer to add.
 * @param b Second integer to add.
 * @return Sum of a and b.
 */

int add(int a, int b) {
    return a + b;
}
```
Use @brief for a concise summary and @param and @return to describe parameters and return values, respectively.</p>

### Python Doxygen Guide
For Python, Doxygen can parse "Javadoc-style" comments with certain adjustments.
Here's how you can document Python functions:

```
## @brief A function to add two numbers.
#  @param a The first number.
#  @param b The second number.
#  @return The sum of the two numbers.

def add(a, b):
    return a + b
```