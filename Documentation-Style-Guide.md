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

## Doxygen Special Commands
Doxygen supports a variety of special commands that enhance the documentation process, making it easier to create detailed and structured documentation directly from annotated source code.</p>
Here’s a brief overview of some commonly used Doxygen commands:

* `@brief`: Provides a short summary or introduction to a class, method, or function. This is the first thing a reader will see, so it should be concise yet descriptive.

* `@param`: Describes one of the parameters of a function or method. Each parameter requires its own @param tag and should include a description of the function of the parameter.
* `@return`: Describes what a function or method returns. It should explain the type of the return value and the conditions under which different values might be returned.
* `@see`: Links to related variables, functions, classes, or files, helping to connect different parts of the documentation.
* `@note`: Highlights important information about the use of a function or method that users should be aware of.
* `@warning`: Indicates potential pitfalls or issues to avoid when using a function or method.
* `@deprecated`: Marks a feature as outdated or deprecated, and if possible, suggests an alternative feature.
* `@details`: Provides a more detailed description of a function, class, or method, complementing the brief introduction given by `@brief`.</p>

These commands are placed within comment blocks directly in the source code, and Doxygen uses them to generate structured documentation automatically.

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
``` </p>

## Generating HTML Documentation with Doxygen
To output your documentation as HTML, which is one of the most common formats for viewing Doxygen-generated documentation, follow these steps:</p>

1. Configuration: Ensure you have a Doxygen configuration file (usually named Doxyfile). You can generate a default Doxyfile by running `doxygen -g` in the command line within your project directory.

2. Edit Doxyfile: Open the generated Doxyfile with a text editor. Set or confirm the following settings to enable HTML output:</p>

```
GENERATE_HTML = YES
HTML_OUTPUT = html
```

This configuration tells Doxygen to generate HTML documentation and output it to a directory called html in your project directory.

Run Doxygen: Execute Doxygen from the command line in your project directory by simply typing:</p>

```
doxygen
```

This will process the source files as specified in your Doxyfile and generate HTML documentation in the html directory.

View Documentation: Open the index.html file in the html directory with any web browser to view your generated documentation. This file serves as the entry point to the rest of the documentation, providing links to various classes, files, and pages created by Doxygen.

Customization: To customize the appearance or structure of the HTML output, you can modify additional HTML-related settings in the Doxyfile, such as HTML_HEADER, HTML_FOOTER, and HTML_STYLESHEET, allowing you to align the documentation appearance with your project's branding or style guidelines.</p>

By incorporating these sections into your style guide, you can help your team members effectively utilize Doxygen to create well-documented, easy-to-navigate HTML documentation for your projects.