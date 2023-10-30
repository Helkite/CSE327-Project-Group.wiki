### Coding Standards to be followed  
 
 
## What are Coding Standards and why will we follow them? 
 
1.	Enhance code readability and maintainability. 
2.	Promote consistency in coding style and structure. 
3.	Reduce the likelihood of bugs and errors. 
4.	Improve collaboration in team environments. 
5.	Facilitate effective code reviews. 
6.	Enable automatic documentation generation. 
7.	Ensure code portability and compatibility. 
8.	Contribute to career advancement as a professional developer. 
9.	Encourage adherence to best practices and security measures. 
10.	Simplify debugging and problem resolution. 
11.	Lead to higher-quality and more efficient code. 


##         Coding Standards for PHP
 
 
 
1.	PSR-1: Basic Coding Standard 
•	Class names must be declared in StudlyCaps. 
•	Class constants should be declared in UPPER_CASE. 
•	Method names must be declared in camelCase. 
•	Files should only contain one class. 
•	Files should use the <?php tag, and it should not contain a closing tag ?>. 
•	Namespaces and classes must be in their own files. 
2.	PSR-2: Coding Style Guide 
•	Code must use 4 spaces for indenting, not tabs. 
•	Lines must not exceed 80 characters, and lines with a limit of 120 characters are accepted. 
•	There must be one blank line after the namespace declaration and after the use statements. 
•	Opening braces for classes, methods, and control structures must go on the next line and use the Allman style. 
•	Opening and closing braces must be on their own lines for functions and control structures. 
•	There must be one space on each side of an assignment or logical operator. 
•	There must not be a space before an opening parenthesis of a control structure or function call. 
You can use tools like PHP_CodeSniffer and PHP-CS-Fixer to automatically check and fix your code according to these standards. 
In addition to the PHP-FIG standards, some other coding standards and best practices for PHP include: 
3.	PSR-4: Autoloading Standard 
•	This standard defines a specification for autoloading classes, which is essential for modern PHP applications. It simplifies the process of including the right files when you need to use a class. 
4.	PSR-12: Extended Coding Style Guide (Deprecated) 
•	PSR-12 was proposed as an extended coding style guide that aimed to provide more comprehensive recommendations for coding standards. However, as of my last update, it was not yet widely adopted. 
5.	Use DocBlocks and Annotations 
•	Document your code using PHPDoc comments for classes, methods, and properties. This helps with generating documentation and understanding the purpose of your code. 
6.	Follow the DRY (Don't Repeat Yourself) Principle 
•	Avoid duplicating code. If you find yourself writing the same code in multiple places, consider creating a reusable function or class to encapsulate that logic. 
7.	Consistent Naming Conventions 
•	Be consistent in naming variables, functions, classes, and files. 
Choose descriptive names that make the purpose of your code clear. 8. Error Handling 
•	Use exceptions for error handling, rather than returning error codes. This makes error handling more predictable and easier to manage. 
9. Security Best Practices 
• 	Follow PHP security best practices to protect your code from vulnerabilities, such as SQL injection, cross-site scripting (XSS), and cross-site request forgery (CSRF). 


## Here are some key HTML coding standards and best practices: 



1.	Use Valid HTML: Ensure that your HTML code is valid by following the rules and specifications defined by the HTML standard (usually HTML5). You can use online validation tools like the W3C Markup Validation Service to check for errors. 
2.	Indentation and Formatting: 
•	Use consistent and well-structured indentation for nested elements (e.g., 2 or 4 spaces per level). 
•	Use line breaks and indentation to make the code more readable. 
•	Consider organizing attributes alphabetically for easier maintenance. 
3.	Lowercase Element and Attribute Names: Use lowercase for all HTML element and attribute names. While HTML is case-insensitive, lowercase is considered best practice. 
4.	Quotes for Attribute Values: Always use double quotes (") for attribute values, such as <a href="https://example.com">. 
5.	Self-Closing Tags: Use self-closing tags for void elements, like <img>, <link>, and <input>, to maintain consistency. For example, <img src="image.jpg" alt="Description">. 
6.	Attribute Order: Consistently order attributes for readability. Common orders include class, id, and data-* attributes first, followed by standard attributes like src, alt, href, and others. 
7.	Semantic HTML: 
•	Use HTML elements that reflect the content's meaning. For instance, use <nav> for navigation menus and <section> for content sections. 
•	Avoid using non-semantic elements like <div> for everything. Use them when no more appropriate semantic element is available. 
8.	Proper Nesting: 
•	Ensure that HTML elements are properly nested within each other. 
Open tags should have matching closing tags. 
•	Avoid overlapping or improperly nested elements. 
9.	Accessibility: Make web content accessible by providing appropriate attributes for screen readers and adhering to accessibility guidelines, such as using <alt> attributes for images and <label> elements for form fields. 
10.	Avoid Deprecated Elements: Do not use deprecated or obsolete HTML elements and attributes. For example, avoid <font>, <center>, or inline styles using the style attribute. 
11.	Minimize Inline JavaScript and CSS: Separate your JavaScript and CSS code from HTML whenever possible. Use external files and include them using <script> and <link> tags. 
12.	Character Encoding: Specify the character encoding for your HTML documents using <meta charset="UTF-8"> in the document's <head> section. 
13.	Comments: Add comments to explain complex or non-obvious code sections. These comments can help other developers understand your code. 
14.	Consistent Naming Conventions: Use clear and consistent names for IDs, classes, and other attributes to maintain a uniform naming convention across the project. 
15.	File Structure: Organize your HTML files and assets in a structured directory layout for better project organization. 
16.	Separation of Concerns: Follow the principle of separating content (HTML), presentation (CSS), and behavior (JavaScript) to improve maintainability and scalability. 
 
 
 
## Coding Standards for Javascript  
 
1.	Indentation and Formatting: 
•	Use consistent indentation, typically with 2 or 4 spaces. 
•	Choose a consistent code style, such as the use of semicolons or not. 
2.	Variable Naming: 
•	Use descriptive variable and function names. 
•	Use camelCase for variable and function names (e.g., myVariable, myFunction). 
•	Use uppercase for constants (e.g., MAX_SIZE). 
3.	Comments: 
•	Write clear and concise comments to explain complex code. 
•	Document function parameters and return values. 
•	Avoid unnecessary comments when the code is self-explanatory. 
4.	Braces: 
•	Use consistent brace placement (e.g., opening brace on the same line or a new line). 
•	Use braces for control structures (if, for, while) even for one-liners to enhance code clarity. 
5.	Whitespace: 
•	Use spaces around operators (+, -, =, etc.) for improved readability. 
•	Avoid trailing white spaces. 
6.	Use Strict Mode: 
•	Enable strict mode at the top of your JavaScript files to catch common coding mistakes. 
            "use strict";  
7.	Declaring Variables: 
•	Declare variables at the top of their scope (function or block). 
•	Prefer let or const over var for variable declarations. 
8.	Function Declarations and Expressions: 
•	Use function declarations for named functions and function expressions for anonymous functions. 
•	Add a space between the function name and parentheses for better readability. 
9.	Error Handling: 
•	Always handle exceptions with try...catch blocks when necessary. 
10.	Avoid Global Variables: 
•	Minimize the use of global variables to prevent naming conflicts. 
11.	Modularize Code: 
•	Organize your code into modules to encapsulate functionality and avoid polluting the global namespace. 
12.	Consistent Quoting: 
•	Use single or double quotes consistently for strings. Choose one and stick with it. 
13.	Use === and !==: 
•	Prefer strict equality (===) and inequality (!==) operators over loose equality (==) and inequality (!=) to avoid type coercion issues. 
14.	Use Promises and Async/Await: 
•	Use Promises for asynchronous operations and take advantage of async/await for cleaner asynchronous code. 
15.	ESLint: 
•	Consider using a linter like ESLint to enforce coding standards and catch common errors automatically. 
16.	Code Organization: 
•	Group related code together. 
•	Separate concerns, such as HTML, CSS, and JavaScript, into different files. 
17.	Testing: 
•	Write unit tests for your code to ensure it works as expected. 
•	Consider using a testing framework like Mocha, Jest, or Jasmine. 
18.	Version Control: 
•	Use version control systems like Git to track changes and collaborate with others. 
 
 
 
## Coding standards for CSS (Cascading Style Sheets) are essential to maintain consistent, readable, and maintainable code across projects and teams. Here are some common coding standards and best practices for CSS: 
1.	Indentation and Formatting: 
•	Use consistent indentation, typically with 2 or 4 spaces. 
•	Use a consistent code style, such as placing opening braces on the same line or a new line. 
2.	Comments: 
•	Use comments to describe the purpose of styles, especially for complex or non-obvious rules. 
•	Comment sections of your CSS to improve code organization. 
3.	Meaningful Class and ID Names: 
•	Use descriptive and meaningful class and ID names that reflect the purpose of the HTML element. 
•	Avoid generic names like "container" or "box." 
4.	Separation of Concerns: 
•	Keep your HTML, CSS, and JavaScript in separate files for better maintainability. 
•	Avoid inline styles in HTML. 
5.	Grouping and Ordering: 
•	Group related styles together (e.g., layout, typography, colors). 
•	Arrange rules in a logical order, often starting with layout, followed by typography, and finishing with decorative styles. 
6.	Selector Specificity: 
•	Avoid using overly specific selectors. Prefer class names over ID selectors. 
•	Understand and manage selector specificity to prevent unexpected style conflicts. 
7.	Avoid Over-nesting: 
•	Limit the nesting of selectors in SASS or LESS to prevent overly complex and specific rules. 
8.	Use Shorthand Properties: 
•	Use shorthand properties like margin, padding, and border for cleaner and more concise code. 
9.	Use External Fonts: 
•	Import external fonts through the @font-face rule or link to web fonts. 
•	Avoid using system fonts unless necessary. 
10.	Avoid !important: 
•	Minimize the use of !important as it can make debugging and maintaining styles more challenging. 
11.	Media Queries: 
•	Use media queries to create responsive designs for different screen sizes. 
•	Organize media queries logically, typically from the smallest to the largest screen sizes. 
12.	Use CSS Preprocessors: 
•	Consider using CSS preprocessors like SASS or LESS to take advantage of variables, nesting, and mixins. 
13.	Consistent Naming Conventions: 
•	Adopt a naming convention such as BEM (Block, Element, Modifier) or OOCSS (Object-Oriented CSS) to improve naming consistency. 
14.	Browser Compatibility: 
•	Test your styles in multiple browsers and ensure cross-browser compatibility. 
•	Consider using vendor prefixes for experimental or non-standard properties. 
15.	Minification and Compression: 
•	Minify and compress your CSS for production to reduce file size and improve page loading times. 
16.	Version Control: 
• 	Use version control systems like Git to track changes and collaborate with others on your CSS code. 
17.	Documentation: 
• 	Maintain a documentation file that describes the purpose of classes, IDs, and any specific coding standards used within your project. 
18.	CSS Linters: 
• 	Consider using CSS linting tools like stylelint to automatically enforce coding standards and catch common errors. 
 
